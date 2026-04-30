# Azure DevOps Agent — "unable to get local issuer certificate" on NuGet Tool Installer

## Symptom

The `NuGetToolInstaller@1` task (or any task that downloads from `dist.nuget.org` / `api.nuget.org`) fails with:

```
ERR:unable to get local issuer certificate
```

The error appears suddenly on a previously working agent. Browsers and .NET tooling on the same machine work fine.

## Root Cause

Outbound HTTPS traffic from the agent server is intercepted by a corporate SSL inspection appliance (in our case, a **Logosoft** proxy at `logosoft.ba`, signing with `LOGOSOFT-SUBENT-CA`). The proxy re-signs TLS connections with an internal CA.

Windows and .NET trust this CA because it's installed in the system certificate store. **Node.js does not** — it ships with its own bundled CA list and ignores the Windows trust store by default. Since the Azure DevOps agent runs most tasks (including the NuGet installer) on its embedded Node, those tasks fail TLS validation while everything else on the box keeps working.

This typically starts happening "out of nowhere" when the network team enables SSL inspection, rotates the inspection cert, or deploys a new proxy.

## Why the Initial Diagnosis Was Misleading

Running a .NET-based chain check (`HttpWebRequest` + `X509Chain`) showed the *expected* public chain (`*.nuget.org → Microsoft → DigiCert`), because .NET completes chains using the Windows trust store. This made it look like a missing-public-CA problem.

The real chain — what's actually presented on the wire — was only visible by asking **Node** to dump it via `socket.getPeerCertificate(true)`. That revealed the Logosoft interception.

**Lesson:** when diagnosing Node TLS issues, always dump the chain from Node, not from .NET / PowerShell / browser.

## Fix

Point Node at a PEM bundle containing the intercepting CA (and any intermediates) using the `NODE_EXTRA_CA_CERTS` environment variable.

### 1. Find the intercepting CA in the local store

```powershell
Get-ChildItem Cert:\LocalMachine\Root, Cert:\LocalMachine\CA |
    Where-Object { $_.Subject -match 'LOGOSOFT' -or $_.Issuer -match 'LOGOSOFT' } |
    Select-Object Subject, Issuer, Thumbprint
```

Adjust the `-match` filter to whatever issuer name appears in the chain dump. If nothing comes back, ask the network team for the inspection CA as a `.cer`/`.pem` file.

### 2. Build the PEM bundle

```powershell
$certs = Get-ChildItem Cert:\LocalMachine\Root, Cert:\LocalMachine\CA |
         Where-Object { $_.Subject -match 'LOGOSOFT' -or $_.Issuer -match 'LOGOSOFT' }

$lines = New-Object System.Collections.Generic.List[string]
foreach ($c in $certs) {
    $lines.Add("-----BEGIN CERTIFICATE-----")
    $lines.Add([Convert]::ToBase64String($c.RawData, 'InsertLineBreaks'))
    $lines.Add("-----END CERTIFICATE-----")
}

New-Item -ItemType Directory -Force C:\agent\certs | Out-Null
[System.IO.File]::WriteAllLines('C:\agent\certs\ca-bundle.pem', $lines, [System.Text.Encoding]::ASCII)
```

Use `[System.IO.File]::WriteAllLines` with explicit ASCII — `Out-File` can introduce a BOM that Node rejects.

### 3. Set the env var at machine scope and restart the agent

```powershell
[Environment]::SetEnvironmentVariable('NODE_EXTRA_CA_CERTS','C:\agent\certs\ca-bundle.pem','Machine')
Get-Service vstsagent.* | Restart-Service
```

Machine scope is required because the agent often runs as a service account that doesn't read user-scope env vars.

## Diagnostic Commands (for next time)

### Reproduce the failure with the agent's own Node

The agent's Node is not on PATH — call it by full path. Locate it with:

```powershell
Get-ChildItem -Path C:\agent -Recurse -Filter node.exe -ErrorAction SilentlyContinue | Select-Object FullName
```

Then test:

```powershell
& "C:\agent\<agent-version>\externals\node20_1\bin\node.exe" -e "https=require('https'); https.get('https://dist.nuget.org/win-x86-commandline/latest/nuget.exe', r=>console.log('OK',r.statusCode)).on('error',e=>console.log('FAIL',e.message))"
```

Expected when broken: `FAIL unable to get local issuer certificate`.
Expected when fixed: `OK 200` (or a 3xx redirect).

### Dump the actual TLS chain Node sees on the wire

Save as `C:\agent\certs\chain-check.js` and run with the agent's Node:

```javascript
const https = require('https');
const req = https.request({
  host: 'dist.nuget.org', port: 443, path: '/', method: 'GET',
  rejectUnauthorized: false
}, res => {
  let c = res.socket.getPeerCertificate(true);
  let i = 0;
  const seen = new Set();
  while (c && Object.keys(c).length && !seen.has(c.fingerprint)) {
    seen.add(c.fingerprint);
    const subj = (c.subject && c.subject.CN) || JSON.stringify(c.subject);
    const iss  = (c.issuer  && c.issuer.CN)  || JSON.stringify(c.issuer);
    console.log('[' + i + '] subject=' + subj + ' | issuer=' + iss);
    i++;
    if (c.issuerCertificate && c.issuerCertificate !== c) c = c.issuerCertificate;
    else break;
  }
});
req.on('error', e => console.log('ERR ' + e.message));
req.end();
```

If the issuers shown here don't match expected public CAs (DigiCert, Let's Encrypt, etc.), interception is happening — and the issuer name tells you which CA to bundle.

### Sanity-check the bundle file

```powershell
# Should print: 2D 2D 2D  (three ASCII dashes — start of "-----BEGIN")
$bytes = [System.IO.File]::ReadAllBytes('C:\agent\certs\ca-bundle.pem')
"First 3 bytes: {0:X2} {1:X2} {2:X2}" -f $bytes[0], $bytes[1], $bytes[2]

# Should match the number of certs you bundled
(Select-String -Path C:\agent\certs\ca-bundle.pem -Pattern "BEGIN CERTIFICATE").Count
```

If the first three bytes are `EF BB BF`, the file has a UTF-8 BOM and Node will reject it — rewrite with ASCII encoding.

## Quick Decision Tree

1. Pipeline fails with "unable to get local issuer certificate."
2. Run the Node chain-check script → look at the issuers.
3. Public CA (DigiCert / Microsoft / etc.) → trust-store / Node-bundle problem; upgrade agent or add the public root.
4. Internal/corporate CA (Logosoft, Zscaler, Netskope, etc.) → SSL inspection; bundle that CA via `NODE_EXTRA_CA_CERTS`.
5. Set env var at **Machine** scope, restart agent service, re-run pipeline.

## When This Will Resurface

- Inspection CA is rotated → re-run the bundle-building script and restart the agent.
- New agent server is provisioned without the inspection CA in its store → ask network team for the CA file.
- Agent is upgraded → `NODE_EXTRA_CA_CERTS` persists at machine scope, so it should keep working, but verify after upgrades.

## Emergency Workaround (Unblocks Builds, Doesn't Fix Root Cause)

If you need green builds immediately and can't sort the cert right now:

- Pre-install `nuget.exe` on the agent and add it to PATH.
- Remove the `NuGetToolInstaller@1` task from the pipeline.
- Downstream `NuGetCommand@2` tasks will use the pre-installed `nuget.exe`.

Do **not** use `NODE_TLS_REJECT_UNAUTHORIZED=0` — it disables TLS validation for everything the agent does and is a security hole.
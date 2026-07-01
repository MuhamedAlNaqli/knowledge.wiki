# Hetzner Server: SSH Key Access Issue & Resolution

## The Issue

An SSH key was added to the server *after* it was already created, instead of during setup. As a result:

- SSH login attempts fell back to password authentication instead of using the key.
- Root password login also failed at first with "Permission denied," which turned out to be a separate, secondary issue.
- The root cause was that the public key added to the server's `authorized_keys` file was malformed — likely due to line breaks or formatting issues introduced when pasting the key into the console. This caused SSH to reject it as "not a public key file" and silently fall back to prompting for a password.

## How It Was Resolved

1. **Accessed the server via the Hetzner Cloud web console** (not SSH), since local SSH access wasn't working yet. This provided a way in independent of SSH.

2. **Identified the SSH service name for the OS.** The server runs a Debian-based image (Ubuntu), so the SSH service is called `ssh`, not `sshd` as on RHEL-based systems.

3. **Verified/updated `sshd_config`** to confirm root login and public key authentication were enabled:
   ```
   PermitRootLogin yes
   PubkeyAuthentication yes
   ```
   Then restarted the service:
   ```bash
   systemctl restart ssh
   ```

4. **Checked the local public key's fingerprint** to know what to compare against:
   ```bash
   ssh -i ~/.ssh/id_ed25519 root@server_ip -v
   ```
   The verbose output showed the client correctly offering the key, but the server rejecting it and falling back to password auth — pointing to a server-side problem with `authorized_keys`.

5. **Inspected `authorized_keys` on the server** and found it wasn't recognized as a valid public key file:
   ```bash
   ssh-keygen -lf ~/.ssh/authorized_keys
   ```
   This returned an error instead of a fingerprint, confirming the file was corrupted or malformed.

6. **Rebuilt the file cleanly**:
   - Retrieved the public key cleanly from the local Windows machine:
     ```powershell
     type $env:USERPROFILE\.ssh\id_ed25519.pub
     ```
   - On the server, removed the old file and re-added the key as a single clean line:
     ```bash
     rm ~/.ssh/authorized_keys
     nano ~/.ssh/authorized_keys
     # pasted the key, saved
     ```
   - Reset correct permissions and ownership:
     ```bash
     chmod 700 ~/.ssh
     chmod 600 ~/.ssh/authorized_keys
     chown -R root:root ~/.ssh
     ```

7. **Verified the fix**:
   ```bash
   ssh-keygen -lf ~/.ssh/authorized_keys
   ```
   This now returned a valid fingerprint matching the local key.

8. **Tested login from the local machine** — SSH key-based access worked successfully.

## Follow-up Recommendation

With key-based auth confirmed working, the next step is to disable password authentication entirely (`PasswordAuthentication no` in `sshd_config`, then restart `ssh`) to reduce exposure to brute-force login attempts — testing in a new terminal session before closing the working one, to avoid getting locked out.
# Overview

Ovdje cu opisati moj step by step flow kako sam pravio web aplikaciju.
Od specificnih alata koje sam koristio, hosting providera koje sam kupio do SEO optimizacije koju sam odradio kako bi visoko rangirao na google-u.

# Stack koji je koristen

- .NET 8 (backend)
- Classic Razor (frontend)
- Docker (generisanje potrebnih image-a)
- Docker Compose (orkestracija servisa)
- Caddy (reverse proxy)
- GitHub (versioning)
- G4A (google analytics)
- EmailJS (slanje mailova)
- Google Search Console (za indeksiranje stranice)
- Hetzner (hosting)
- Globalhost (domena)

## Izrada aplikacije

Kao glavna stavka uvijek ide razvoj aplikacije i pravljenje da radi na lokalnom racunaru.
Aplikaciju sam pripremio da bude podrzana za linux operativni sistem jer su iskreno windows hosting provideri dosta skuplji.
Unutar Caddy fila je mapirano da sav saobracaj koji ide na kupljenu domenu ide na docker image koji je podignut na hostingu. 
Detaljnije o Caddy filu cemo u nastavku.

## Konfiguracija EmailJS

Vrlo lahko za konfigurisati, potrebno napraviti template koji se onda salje u javno dostupan EmailJS api.

## Docker
TODO

## Docker compose
TODO

## Hosting

Za hosting sam uzeo Hetzner.
Tacne specifikacije ispod:

Server: CPX22
CPU: 2
RAM: 4
DISK: 80
TRAFIC: 20
PRICE: 7.99EUR

Dodatno sam morao napraviti SSH nalog putem kojeg samo se logovao preko svog PC-a.
Potrebno je napraviti ssh lokalno na pc gdje se generise private i public key, public key se stavi u hetzner.
Login na server ide standardnom komandom ```ssh root@{ip adress}```
Nakon toga sam podesio firewall da podrzava samo portove 22 - SSH, 80 - HTTP, 443 - HTTPS

## Globalhost domena

Proces je tako ovako.
Prvo sam napravio account, nakon toga sam provjerio domenu koju zelim da li je dostupna.
Kada je javilo da je domena slobodna pokenuo sam proces kupovine i uzeo za nekih 39 KM.
Nakon toga sam morao sacekati da prodje uplata nakon cega sam mogao upravljati domenom po zelji.
Glavna stvar koju je bilo potrebno podesiti kako bi se korisnici mogli navigirati sa domene na hosting adresu je bilo da konfigurisem DNS manager.
U DNS manageru sam dodao za @ vrijednost javne IP adrese hetzner hostinga, time sam zatvorio krug navigiranja kroz browser.



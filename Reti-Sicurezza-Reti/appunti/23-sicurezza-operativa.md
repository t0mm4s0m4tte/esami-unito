# Sicurezza Operativa: Firewall, DMZ, VPN e IDS/IPS (Sicurezza 09 — Drago, Castagno)

Fonte: `_moodle-raw/26-27-nuovi/Reti-Sicurezza-Reti/09_operational_security-handout.pdf`.

## 1. Indirizzi IP Pubblici, Privati e Speciali
- **IPv4**: spazio $2^{32}$ (~4,3 miliardi). Gli indirizzi privati (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) non sono instradati su Internet; il **NAT** traduce le connessioni in uscita sull'IP pubblico del router.
- **IPv6**: 128 bit, ogni host ha un indirizzo globale (`2000::/3`) senza NAT; ogni host interno è teoricamente raggiungibile da Internet (una `/64` ha $2^{64}$ indirizzi, difficile da scansionare, ma se un indirizzo trapela in log/DNS è raggiungibile).
- **Intervalli speciali**:
  - Loopback: `127.0.0.0/8` (IPv4), `::1/128` (IPv6).
  - Link-local: `169.254.0.0/16`, `fe80::/10`.
  - Unique local IPv6: `fc00::/7`; CGNAT: `100.64.0.0/10`; Multicast: `224.0.0.0/4`, `ff00::/8`.
  - Documentazione: `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`.

## 2. Firewall, DMZ e Defense in Depth
- **NAT $\ne$ Firewall**: il NAT inoltra qualsiasi connessione in uscita (anche da un host compromesso verso l'attaccante). Un **firewall** applica una politica di sicurezza in entrambe le direzioni con principio **deny by default** (`drop` silenzioso vs `reject` con errore al mittente).
- **DMZ (Demilitarized Zone)**: rete separata su una terza interfaccia del firewall per i server pubblici (es. web server). Se il web server viene compromesso, il traffico verso la rete interna deve attraversare il firewall che lo blocca.
- **Defense in Depth**: il firewall perimetrale non vede il **lateral movement** tra host interni collegati allo stesso switch; servono strati multipli (inclusi **host firewall** su ogni macchina, aggiornamenti e autenticazione).

## 3. Packet Filtering: Stateless vs Stateful
- **Stateless packet filtering**: esamina ogni pacchetto isolatamente (IP sorgente/destinazione, protocollo, porte TCP/UDP, flag TCP come `SYN`/`ACK`). Le regole sono valutate in ordine (first match).
  - **Limite (`lone ACK` / `nmap -sA`)**: un pacchetto con flag `ACK` senza connessione aperta può attraversare una regola stateless per le risposte, provocando un `RST` dall'host interno che rivela la sua presenza.
- **Stateful packet filtering**: mantiene una **connection table** (`conntrack -L` su Linux). I pacchetti appartenenti a una connessione registrata (`established,related`) passano in entrambe le direzioni senza regole sulle porte effimere; i pacchetti anomali (es. `lone ACK`) vengono scartati. Le entry scadono alla chiusura (`FIN`/`TIME_WAIT`, ~2 min) o per timeout (UDP non ha teardown).
- **Linux Netfilter & `nftables`**:
  - 5 hook kernel: `prerouting` (NAT), `input` (host firewall verso processi locali), `forward` (pacchetti instradati), `output` (processi locali), `postrouting` (NAT).
  - Host firewall su `input`: accetta `lo`, `ct state established,related`, `icmp`/`ipv6-icmp` (essenziale per IPv6 Neighbor Discovery), porte esposte (80/443) e SSH solo da rete interna.

## 4. Application Gateways (Proxy) e VPN
- **Application Gateway (Proxy / Reverse Proxy)**: opera a livello applicativo, legge utente, URL e contenuto; apre una propria connessione verso la destinazione. Il firewall deve bloccare le connessioni dirette dei client per impedire il bypass.
- **HTTPS e TLS Interception**: con HTTPS il client invia `CONNECT host:443` e il proxy inoltra byte cifrati senza leggerli. Con **TLS interception** (tipico aziendale), il proxy termina TLS con un certificato firmato da una CA installata sui client, decifrando il traffico (rompe TLS end-to-end).
- **VPN (Virtual Private Network)**: tunnel cifrato dal dispositivo remoto al VPN gateway (es. IPsec, WireGuard, OpenVPN) per accedere a server interni privati senza port forwarding. Attenzione: un laptop compromesso connesso via VPN agisce come host interno.

## 5. Intrusion Detection & Prevention (IDS / IPS)
- **IDS**: riceve una copia del traffico (mirror port / tap) e genera **alert** senza bloccare il traffico (un suo guasto non interrompe la rete). Con HTTPS va posizionato dietro un reverse proxy/WAF che termina TLS.
- **IPS**: posizionato **inline**, scarta i pacchetti malevoli (`drop`). Rischi: falsi positivi bloccano traffico legittimo; sovraccarico rallenta tutta la rete.
- **Posizionamento sensori**: esterno (vede tutto, massimo carico), DMZ (attacchi passati + traffico server compromesso), interno (movimento laterale).
- **Regole Suricata/Snort**: `action header (options)` — es. `alert http any any -> 203.0.113.10 any (msg:"Request for /etc/passwd"; http.uri; content:"/etc/passwd"; sid:1000001;)`.
- **Signature-based vs Anomaly-based**:
  - *Signature-based*: riconosce pattern di attacchi noti; fallisce su attacchi nuovi/varianti (falsi negativi).
  - *Anomaly-based*: apprende il traffico normale e segnala deviazioni; fallisce su attività legittime insolite (falsi positivi, es. backup mensile su nuovo server).

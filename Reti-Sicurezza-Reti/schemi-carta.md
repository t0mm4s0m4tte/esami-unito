# Schemi da Carta — Reti e Sicurezza delle Reti

**Formato:** 1 capitolo = 1 scheda A4 da ricopiare su carta.
**Simboli:** `──▶` flusso / conseguenza | `≠` differenza critica | `⚡` punto chiave d'esame

## Indice

1. [01 — Introduzione alle Reti](#01-introduzione-alle-reti)
2. [02 — Livello di Applicazione](#02-livello-di-applicazione)
3. [03 — Principi di Sicurezza Informatica](#03-principi-di-sicurezza-informatica)
4. [04 — P2P, Video Streaming e CDN](#04-p2p-video-streaming-e-cdn)
5. [05 — Socket Programming (UDP e TCP)](#05-socket-programming-udp-e-tcp)
6. [06 — Fondamenti Crittografici](#06-fondamenti-crittografici)
7. [07 — Autenticazione degli Utenti](#07-autenticazione-degli-utenti)
8. [08 — Ricettario Cap. 2 (HTTP, DNS, Cache, P2P)](#08-ricettario-cap-2-http-dns-cache-p2p)
9. [09 — Livello di Trasporto (UDP, RDT, TCP, QUIC)](#09-livello-di-trasporto-udp-rdt-tcp-quic)
10. [10 — Livello di Rete: Data Plane](#10-livello-di-rete-data-plane)
11. [11 — Livello di Rete: Control Plane](#11-livello-di-rete-control-plane)
12. [12 — Ricettario Sereno (Cap. 1–2)](#12-ricettario-sereno-cap-12)
13. [13 — Controllo degli Accessi](#13-controllo-degli-accessi)
14. [14 — PKI e Certificati Digitali](#14-pki-e-certificati-digitali)
15. [15 — TLS (Transport Layer Security)](#15-tls-transport-layer-security)
16. [16 — Ricettario Cap. 4 (CIDR, VLSM, NAT, Dijkstra)](#16-ricettario-cap-4-cidr-vlsm-nat-dijkstra)
17. [17 — Ricettario Numerico Stile Esame](#17-ricettario-numerico-stile-esame)
18. [18 — Livello di Collegamento e LAN](#18-livello-di-collegamento-e-lan)
19. [19 — Reti Wireless e Mobilità](#19-reti-wireless-e-mobilita)
20. [20 — SSH (Secure Shell)](#20-ssh-secure-shell)
21. [21 — Ricettario Sereno (Cap. 3 e Link Layer)](#21-ricettario-sereno-cap-3-e-link-layer)
22. [22 — Sicurezza Wireless](#22-sicurezza-wireless)
23. [23 — Sicurezza Operativa](#23-sicurezza-operativa)
24. [24 — Malware](#24-malware)
25. [25 — Ricettario Sereno (Network Layer Cap. 4–5)](#25-ricettario-sereno-network-layer-cap-45)

---

## 01 — Introduzione alle Reti

> **Tesi:** Internet è una "rete di reti" a commutazione di pacchetto a 5 livelli con servizio best-effort tra host ai bordi.

### 1. Mappa visiva

```text
NUCLEO (CORE)
├── Packet Switching  : store-and-forward ──▶ buffer overflow ⇒ packet loss (ottimo per traffico bursty)
├── Circuit Switching : risorse riservate end-to-end ──▶ FDM (bande) o TDM (slot)
└── Forwarding ≠ Routing : locale (tabella inoltro) ≠ globale (algoritmi instradamento)

STACK 5 LIVELLI & PDU ⚡
└── Applicazione (Messaggio) ──▶ Trasporto (Segmento) ──▶ Rete (Datagramma) ──▶ Link (Frame) ──▶ Fisico (Bit)
    └── Host: 5 livelli | Router: 3 livelli | Switch: 2 livelli
```

### 2. Formule chiave

| Concetto | Formula | Note |
|---|---|---|
| **Ritardo nodale ⚡** | $d_{nodal} = d_{proc} + d_{queue} + d_{trans} + d_{prop}$ | Somma dei 4 contributi |
| **Trasmissione ⚡** | $d_{trans} = L/R$ | $N$ link uguali, 1 pkt: $N \cdot L/R$ |
| **Propagazione ⚡** | $d_{prop} = d/s$ | $s \approx 2\cdot 10^8$ m/s; satellite $\approx 270$ ms |
| **Intensità traffico** | $I = L \cdot a / R$ | $I \to 1 \Rightarrow d_{queue} \to \infty$ |
| **Throughput** | $\min(R_s, R_c, R/N)$ | Bottleneck link |

### 3. Trappole d'esame

- **$d_{trans}$ ≠ $d_{prop}$:** raddoppiare $L$ raddoppia $d_{trans}$, ma **non cambia** $d_{prop}$.
- **Nomi PDU:** mai scambiare messaggio (L5), segmento (L4), datagramma (L3), frame (L2).

---

## 02 — Livello di Applicazione

> **Tesi:** I processi comunicano via socket (IP + porta) usando HTTP, SMTP/IMAP e DNS sopra TCP o UDP.

### 1. Mappa visiva

```text
WEB & HTTP (TCP 80, pull, stateless + Cookie)
├── Evoluzione : Non persistente (1 obj/TCP) ──▶ HTTP/1.1 (persistente) ──▶ HTTP/2 (frame) ──▶ HTTP/3 (UDP/QUIC)
└── Web Cache  : Client ──▶ Proxy ──▶ (miss) Origine | GET condizionale: If-Modified-Since ──▶ 304 Not Modified

POSTA (SMTP TCP 25 push, ASCII 7-bit, fine CRLF.CRLF) & DNS (UDP 53)
├── SMTP : 220 ──▶ HELO ──▶ MAIL FROM ──▶ RCPT TO ──▶ DATA ──▶ . ──▶ QUIT (accesso pull: IMAP / Webmail)
└── DNS  : Root (13) ──▶ TLD ──▶ Autoritativi (+ Local cache TTL) | Iterativa ≠ Ricorsiva | Record: A, NS, CNAME, MX
```

### 2. Formule & Codici

- **HTTP non persistente:** $2\,RTT + T_{trans}$ per oggetto; **persistente con pipelining:** $2\,RTT + 1\,RTT$.
- **Codici HTTP:** `200` OK · `301` Moved · `304` Not Modified · `400` Bad Request · `404` Not Found · `505` Version.

### 3. Trappole d'esame

- **TLS** sta a livello **applicazione** sopra TCP (non nel livello trasporto OS).
- **HTTP/2** risolve HOL applicativo, ma 1 perdita TCP blocca tutti gli stream → serve **HTTP/3 su UDP**.
- **Header email** (`From:`, `To:`) ≠ **comandi SMTP** (`MAIL FROM`, `RCPT TO`).

---

## 03 — Principi di Sicurezza Informatica

> **Tesi:** La sicurezza porta il rischio a un livello accettabile proteggendo CIA e obiettivi estesi con *defense in depth*.

### 1. Mappa visiva

```text
OBIETTIVI
├── Triade CIA : Confidentiality · Integrity · Availability
└── Estesi     : Authenticity ("chi sei?") · Authorization ("cosa puoi fare?") · Accountability · Non-repudiation

CATENA & CONSEGUENZE
├── Threat sfrutta Vulnerability ──▶ Attack ──▶ Risk = f(Probabilità, Impatto)
└── 4 Conseguenze : Disclosure (Exposure, Interception, Inference, Intrusion) · Deception (Masquerade, Falsif., Repud.)
                    Disruption (Corruption, Obstruction/DoS) · Usurpation (Misappropriation, Misuse)

DIFESA
└── Defense in Depth (strati sovrapposti, no SPOF: preventive · detective · correttive) + Attack Tree
```

### 2. Trappole d'esame

- **Interception ≠ Inference:** Interception legge il contenuto; Inference deduce info da metadati/pattern (es. dimensione pacchetti cifrati).
- **Threat ≠ Vulnerability ≠ Attack:** minaccia potenziale ≠ debolezza ≠ azione effettiva.
- La sicurezza **non elimina** tutte le minacce: porta il rischio a un livello accettabile.

---

## 04 — P2P, Video Streaming e CDN

> **Tesi:** Per scalare file e video si supera il collo di bottiglia del server con P2P, DASH (adattivo lato client) e CDN via DNS.

### 1. Mappa visiva

```text
DISTRIBUZIONE FILE
├── C/S : D_cs  ≥ max( N·F / u_s ,  F / d_min )                          [lineare in N]
└── P2P : D_P2P ≥ max( F / u_s ,  F / d_min ,  N·F / (u_s + Σ u_i) )    [auto-scalabile ⚡]

DASH & CDN
├── DASH : Server spezza in chunk multi-bitrate + manifest ──▶ Client sceglie qualità/server + playout buffer
└── CDN  : Enter deep (tanti nodi in ISP, Akamai) ≠ Bring home (pochi cluster POP)
           Flusso: DNS auth risponde CNAME (CDN) ──▶ DNS CDN dà IP nodo vicino ──▶ HTTP/DASH
```

### 2. Trappole d'esame

- In $D_{P2P}$ **non dimenticare $F/u_s$**: il server deve caricare almeno 1 copia completa.
- In **DASH** è il **client** (non il server) a decidere bitrate e timing.
- La redirezione CDN avviene via **DNS (`CNAME`)** prima della richiesta HTTP.

---

## 05 — Socket Programming (UDP e TCP)

> **Tesi:** UDP usa datagrammi su 1 solo socket senza connessione; TCP usa stream affidabile con 1 socket di benvenuto + 1 socket per client.

### 1. Confronto API (Python 3)

| Aspetto | UDP (`SOCK_DGRAM`) | TCP (`SOCK_STREAM`) |
|---|---|---|
| **Indirizzo dst** | Allegato a ogni `sendto()` | Fissato una volta con `connect()` |
| **Socket server ⚡** | 1 solo socket per tutti | 1 `serverSocket` (benvenuto) + 1 `connectionSocket`/client |
| **Flusso server** | `socket → bind → recvfrom / sendto` | `socket → bind → listen → accept → recv / send` |
| **Flusso client** | `socket → sendto → recvfrom` | `socket → connect → send → recv` |

### 2. Trappole d'esame

- Porte `< 1024` privilegiate (server); `≥ 1024` effimere (client, **no `bind()`** sul client).
- In Python 3 servono `.encode()` in invio e `.decode()` in ricezione (`bytes`).
- In UDP un pacchetto perso blocca `recvfrom()` per sempre (nessuna ritrasmissione).

---

## 06 — Fondamenti Crittografici

> **Tesi:** Crittografia ibrida: simmetrica (AES) per dati, asimmetrica (RSA/ECC/DH) per scambio chiavi e firme, hash/HMAC per integrità.

### 1. Mappa visiva

```text
CIFRATURA
├── Simmetrica (stessa K) : AES (blk 128, key 128/192/256) · DES rotto · MAI modalità ECB!
└── Asimmetrica (Kpub/Kpriv): Cifra con Kpub (confidenzialità) | Firma con Kpriv (auth+integrità+non ripudio)
    └── RSA (serve padding OAEP!) · DH (solo kex) · ECDSA/DSA (solo firma) · ECC (chiavi corte)

HASH & MAC
├── Hash H(M) : unidirezionale, 3 resistenze (preimmagine, 2ª preimmagine, collisione: 2^(n/2) ⚡)
│               MD5/SHA-1 rotti ──▶ usa SHA-2 o SHA-3
└── MAC/HMAC  : tag con chiave K · H(K||M) vulnerabile a length extension ──▶ usa HMAC!
```

### 2. Trappole d'esame

- **MAC ≠ Firma digitale:** il MAC usa chiave condivisa → **nessun non-ripudio**; la firma usa $K_{priv}$ → **sì non-ripudio**.
- **Textbook RSA** senza padding **OAEP** è insicuro (deterministico).
- Un hash semplice `H(M)` non autentica il mittente (chiunque può ricalcolarlo).

---

## 07 — Autenticazione degli Utenti

> **Tesi:** Verifica "chi sei?" (AuthN) prima di AuthZ combinando 4 fattori (sai, possiedi, sei, fai) e protocolli anti-replay.

### 1. Mappa visiva

```text
MODELLO NIST 800-63-3 (es. SPID)
└── RA (identity proofing) ──▶ CSP (emette credenziali) ──▶ Verifier ↔ Relying Party
    └── IAL1–3 (identità) | AAL2 (2 fattori, replay-resistant) vs AAL3 (chiave HW non esportabile)

PASSWORD, TOTP, BIOMETRIA & FIDO2
├── /etc/shadow : salt (anti-rainbow table) + hash lento ($5$/$6$ SHA, $2b$ bcrypt, $y$ yescrypt)
├── TOTP        : Trunc(HMAC-SHA1(K, ⌊time/30⌋)) mod 10⁶ (no segreto in rete)
├── Biometria   : Verifica (1:1) ≠ Identificazione (1:N) · compromesso FMR ↔ FNMR · liveness detection
└── Moderni     : SRP (mutua auth, no pwd in rete) | FIDO2/WebAuthn Passkey (biometria locale sblocca Kpriv)
```

### 2. Trappole d'esame

- Il **salt** non è un segreto: serve a neutralizzare le rainbow table e diversificare password uguali.
- **OAuth 2.0 ≠ OIDC:** OAuth 2.0 è solo **autorizzazione**; serve **OIDC** sopra OAuth 2.0 per l'**autenticazione**.
- Con **FIDO2** i dati biometrici non lasciano mai il dispositivo.

---

## 08 — Ricettario Cap. 2 (HTTP, DNS, Cache, P2P)

> **Uso:** 4 formule pronte per gli esercizi del Capitolo 2.

| Esercizio | Formula / Procedura | Trappola |
|---|---|---|
| **Lettura HTTP GET** | `Host` + path = URL; `Connection: keep-alive` = persistente | L'IP client **non è** nel messaggio HTTP (è nell'header IP) |
| **DNS + HTTP** (1 HTML + $M$ obj) | Non pers. seriale: $(2+2M)RTT_0 + T_{DNS}$ · Pers. no pipe: $(2+M)RTT_0$ · Pipe: $3\,RTT_0$ | Controlla se $M$ include o esclude la pagina HTML |
| **Cache Web** (hit rate $h$) | $\Delta=L/R$, $\beta=a\Delta$, $\beta'=(1-h)\beta$, $d'_{acc}=\frac{\Delta}{1-\beta'}$, $T'=(1-h)(d'_{acc}+d_{Int})$ | Denominatore è **$1 - \beta'$**, non $\beta'$; moltiplica per $(1-h)$ anche $d_{Int}$ |
| **File C/S vs P2P** | Converti tutto in **bit e bit/s** → confronta $N F/u_s$, $F/d_{min}$, $N F/(u_s + N u)$ | Attento a bit (`b`) vs Byte (`B` = 8 bit) |

---

## 09 — Livello di Trasporto (UDP, RDT, TCP, QUIC)

> **Tesi:** Comunicazione processo-processo: UDP è minimale; TCP garantisce flusso byte affidabile, ordinato, con controllo flusso (`rwnd`) e congestione (`cwnd`).

### 1. Mappa visiva

```text
DEMUX & RDT
├── Demux : UDP = (porta dst) | TCP = 4-tupla (IP src, p_src, IP dst, p_dst)
└── RDT   : Stop-and-Wait ──▶ GBN (ACK cumulativi, 1 timer, W ≤ 2^k - 1) ≠ SR (ACK indiv., N timer, W ≤ 2^(k-1) ⚡)

TCP: CONNESSIONE & CONGESTIONE
├── 3-Way Handshake : SYN(x) ──▶ SYNACK(y, ack=x+1) ──▶ ACK(ack=y+1) | Chiusura: FIN/ACK + TIMED_WAIT (2 MSL)
├── Slow Start      : cwnd = 1 MSS, raddoppia ogni RTT fino a ssthresh
├── Cong. Avoidance : +1 MSS / RTT | In volo ≤ min(cwnd, rwnd)
└── Perdite ⚡      : Timeout ──▶ ssthresh=cwnd/2, cwnd=1 | 3 dupACK ──▶ Reno: ssthresh=cwnd/2, cwnd=ssthresh+3 (Fast Rec.)
                      Varianti: CUBIC (Linux), BBR (delay), ECN | QUIC (HTTP/3 su UDP: 1 handshake, no HOL)
```

### 2. Formule chiave

| Concetto | Formula | Parametri |
|---|---|---|
| **Stop-and-Wait** | $U = \frac{L/R}{RTT + L/R}$ | Con pipeline $N$: $N \cdot U$ |
| **EstimatedRTT ⚡** | $(1-\alpha)EstRTT + \alpha\,SampleRTT$ | $\alpha = 0{,}125$ |
| **DevRTT ⚡** | $(1-\beta)DevRTT + \beta\,|SampleRTT - EstRTT|$ | $\beta = 0{,}25$ |
| **TimeoutInterval ⚡** | $EstRTT + 4 \cdot DevRTT$ | — |
| **Throughput TCP** | $\approx \frac{3}{4}\frac{W}{RTT} \approx \frac{1{,}22\cdot MSS}{RTT\cdot\sqrt{L}}$ | $L$ = prob. perdita |

### 3. Trappole d'esame

- In TCP `Seq` conta i **byte** (non i pacchetti); `ACK` è il **prossimo byte atteso**.
- `SampleRTT` **ignora i segmenti ritrasmessi**.
- **Flusso (`rwnd`) ≠ Congestione (`cwnd`):** flusso protegge il ricevente; congestione protegge la rete.

---

## 10 — Livello di Rete: Data Plane

> **Tesi:** Inoltro locale nei router tramite *longest prefix matching* (o SDN OpenFlow), gestendo CIDR, DHCP, NAT, frammentazione IPv4 e IPv6.

### 1. Mappa visiva

```text
ROUTER & INOLTRO
├── Architettura : Input port (lookup TCAM, HOL blocking) ──▶ Switching fabric ──▶ Output port (buffer + scheduling: WFQ)
├── CIDR & LPM ⚡: Aggregazione rotte `a.b.c.d/x` · vince sempre il prefisso più lungo (più bit)
├── DHCP (UDP 67/68): Discover (bcast) ──▶ Offer ──▶ Request ──▶ ACK (IP, mask, gateway, DNS)
└── NAT          : Tabella (IP_priv, p) ↔ (IP_pub, p') · Privati: 10/8, 172.16/12, 192.168/16

IPv4 vs IPv6 & SDN
├── IPv4 : 32 bit, header 20 B, checksum header, frammentazione nei router
├── IPv6 : 128 bit, header fisso 40 B, NO checksum, NO frammentazione nei router, transizione via tunneling
└── SDN  : OpenFlow (`match + action`) unifica router, switch, NAT, firewall via controller
```

### 2. Formule chiave

- **Buffer router:** $B = RTT \cdot C$ (o $RTT \cdot C / \sqrt{N}$ con $N$ flussi).
- **Frammentazione IPv4:** payload max $= \lfloor(\text{MTU}-20)/8\rfloor \cdot 8$; offset in unità di **8 byte**; `MF=1` tranne l'ultimo (`MF=0`).

### 3. Trappole d'esame

- Il riassemblaggio dei frammenti IPv4 avviene **solo a destinazione**, mai nei router intermedi.
- Il NAT viola il principio end-to-end (tocca porte L4) e complica il NAT traversal.

---

## 11 — Livello di Rete: Control Plane

> **Tesi:** Calcola le tabelle di inoltro globalmente con Link-State (Dijkstra/OSPF), Distance-Vector (Bellman-Ford), BGP o controller SDN.

### 1. Mappa visiva

```text
ALGORITMI DI ROUTING
├── Link-State (Dijkstra) ⚡    : Vista globale (flooding) · D(v) = min(D(v), D(w)+c(w,v)) · O(n²) · robusto
└── Distance-Vector (Bellman-F.): Solo vicini · D_x(y) = min_v {c(x,v) + D_v(y)} · count-to-infinity (poisoned reverse)

ROUTING GERARCHICO & GESTIONE
├── Intra-AS (OSPF) : Link-State diretto su IP (no TCP/UDP) · conta la PRESTAZIONE (costo minimo)
├── Inter-AS (BGP)  : Path-vector su TCP (eBGP + iBGP) · domina la POLICY · scelta: Local Pref ──▶ AS-PATH ──▶ Hot Potato
└── ICMP & Gestione : ICMP (8/0 Echo Req, 0/0 Rep, 11/0 TTL=0, 3/3 Port Unreach) · SNMP (UDP) · NETCONF/YANG (TLS)
```

### 2. Trappole d'esame

- **Trasporto protocolli:** OSPF gira **direttamente su IP**; BGP su **TCP**; SNMP su **UDP**; NETCONF su **TLS/TCP**.
- **Hot Potato (BGP):** sceglie il gateway interno col minimo costo OSPF, anche se l'`AS-PATH` esterno è più lungo.
- **Policy BGP:** un ISP non fa transito gratuito tra due altri ISP se nessuno dei due è suo cliente.

---

## 12 — Ricettario Sereno (Cap. 1–2)

> **Uso:** 5 schemi di calcolo ricorrenti negli esercizi del docente (Cap. 1–2).

| Schema | Formula / Regola | Trappola |
|---|---|---|
| **File in volo** ($d_{trans}=d_{prop}$) | $L = C \cdot (d / s)$ | Converti bit → Byte dividendo per 8 |
| **Store-and-forward ($n$ pkt)** | $T_n = T_1 + (n-1)\cdot L/C_{min}$ | Includi header in $L$; $C_{min}$ è il bottleneck |
| **Throughput condiviso** | Quota link $= C/k$; throughput $= \min$ quote sul percorso | Controlla tutti i link condivisi |
| **Binomiale Packet Sw.** | $P(X=n) = \binom{M}{n} p^n (1-p)^{M-n}$ | $P(\ge n) = 1 - \sum_{i=0}^{n-1} P(i)$ |
| **HTTP parallelo su link condiviso** | Rate HTML $= C/(K+1)$; $M$ obj paralleli $= C/(K+M)$ | Aiuta solo su link **condiviso** (ruba quota), non dedicato |

---

## 13 — Controllo degli Accessi

> **Tesi:** Dopo AuthN, applica una policy (DAC, MAC, RBAC, ABAC) via matrice degli accessi, permessi UNIX/ACL POSIX o SELinux.

### 1. Mappa visiva

```text
MATRICE DEGLI ACCESSI (Soggetti × Oggetti)
├── Per colonne : ACL (sull'oggetto — "chi accede a questo file?")
└── Per righe   : Capability List (sul soggetto — "a cosa accede questo utente?")

UNIX / LINUX & MODELLI
├── Permessi UNIX : u/g/o (r=4, w=2, x=1) · PRIMA corrispondenza vince!
│                   Dir: r=ls, x=attraversa, w=crea/cancella file · Setuid (s) · Sticky bit (t, /tmp)
├── ACL POSIX     : setfacl/getfacl (+) · mask:: limita il permesso effettivo di named user/group
└── 4 Modelli ⚡  : DAC (proprietario: chmod/ACL) · MAC (admin/label: Bell-LaPadula NRU/NWD, SELinux)
                    RBAC (ruoli + separation of duties) · ABAC (attributi + contesto)
```

### 2. Trappole d'esame

- **Prima corrispondenza UNIX:** su `----r-----`, il proprietario **non può leggere** anche se è nel gruppo.
- **Cancellare un file** in Linux dipende dal permesso `w` sulla **directory** (salvo sticky bit `t`).
- **`chmod g=...` con ACL attiva** modifica **`mask::`**, non `group::` (`chmod 600` azzera la mask!).
- **DAC vs MAC:** un malware dell'utente aggira DAC; MAC (SELinux) lo blocca (limita anche `root`).

---

## 14 — PKI e Certificati Digitali

> **Tesi:** La PKI lega un nome a una chiave pubblica tramite certificati X.509 firmati da una catena di CA fino a un *trust anchor*.

### 1. Mappa visiva

```text
CATENA DI FIDUCIA & VALIDAZIONE X.509
├── Gerarchia   : Root CA (offline, nel trust store) ──▶ Intermediate CA (online) ──▶ Certificato Server
└── 4 Controlli : 1. Catena → trust anchor · 2. Validità (Not Before/After) · 3. SAN = hostname · 4. EKU corretto

REVOCA, ACME & CERTIFICATE TRANSPARENCY
├── Revoca : CRL (lista CA pesante) | OCSP (query live, leak privacy) | OCSP Stapling (allegato in TLS ⚡)
├── ACME   : Rinnovo automatico (Let's Encrypt) via HTTP-01 o DNS-01 + validazione multi-prospettiva (anti-BGP hijack)
└── CT     : Log pubblici Merkle append-only + ≥ 2 SCT nel certificato (rileva CA compromesse es. DigiNotar)
```

### 2. Trappole d'esame

- Una **Root CA autofirmata** è fidata solo perché è **preinstallata nel trust store**, non per la sua firma.
- Un'estensione `critical` sconosciuta al client impone il **rifiuto obbligatorio** del certificato.
- `curl` di default non controlla la revoca.

---

## 15 — TLS (Transport Layer Security)

> **Tesi:** Protegge connessioni TCP (HTTPS 443) con cifratura AEAD, integrità e autenticazione server (2 RTT in TLS 1.2, 1 RTT in TLS 1.3).

### 1. Confronto TLS 1.2 vs TLS 1.3

| Caratteristica | TLS 1.2 | TLS 1.3 |
|---|---|---|
| **RTT prima dei dati ⚡** | **2 RTT** | **1 RTT** (o 0-RTT con PSK) |
| **Certificato server ⚡** | **In chiaro** | **Cifrato** |
| **Scambio chiavi** | ECDHE (Forward Secrecy) | ECDHE / ibrido post-quantum (`X25519MLKEM768`) |
| **Record** | AEAD o CBC+HMAC | **Solo AEAD** (AES-GCM, ChaCha20-Poly1305) |

### 2. Sicurezza & Trappole d'esame

- **RSA kex ≠ ECDHE:** RSA non ha Forward Secrecy (rimosso in 1.3); in ECDHE la chiave privata del server firma solo il DH effimero.
- **0-RTT (Early Data):** vulnerabile a **replay** e senza forward secrecy → **vietato** per richieste non idempotenti (POST/pagamenti).
- **SNI** viaggia in chiaro nel `ClientHello` (serve per multi-dominio su stesso IP) → cifrato solo con **ECH**.
- **Heartbleed** era un bug di implementazione OpenSSL (lettura 64 KB RAM), non un difetto del protocollo TLS.

---

## 16 — Ricettario Cap. 4 (CIDR, VLSM, NAT, Dijkstra)

> **Uso:** 4 procedure standard per gli esercizi di Livello di Rete.

| Tipo | Procedura secca | Trappola |
|---|---|---|
| **LPM** | Converti IP in binario → vince il prefisso che fa match con **più bit** | Se nessuno fa match, usa `0.0.0.0/0` |
| **VLSM** | Ordina sottoreti **dalla più grande alla più piccola** → $h = \lceil\log_2(H+2)\rceil$ → prefisso `/(32-h)` | Mai dimenticare `+2` (rete + broadcast) |
| **Supernetting** | Scrivi in binario inizio/fine dell'ottetto variabile → conta i bit comuni | I blocchi devono essere contigui e allineati |
| **Dijkstra** | Aggiorna $D(v)=\min(D(v), D(w)+c(w,v))$ → risali $p(v)$ fino al **vicino diretto** | Next-hop = vicino diretto, non $p(z)$ |

---

## 17 — Ricettario Numerico Stile Esame

> **Uso:** Formule lampo per i calcoli trasversali di Reti + Sicurezza.

- **TCP Timeout:** `EstRTT_1 = 0.875·Est_0 + 0.125·Sample_1` → `DevRTT_1 = 0.75·Dev_0 + 0.25·|Sample_1 - EstRTT_1|` (usa **`EstRTT_1` nuovo!**) → `Timeout = Est + 4·Dev`.
- **AIMD / Mathis:** $W_{medio} = \frac{3}{4}W$; pacchetti/ciclo $\approx \frac{3}{8}W^2 \Rightarrow L \approx \frac{1}{\frac{3}{8}W^2}$.
- **Latenza totale da zero (TCP + TLS):** TLS 1.2 = `1 + 2 = 3 RTT` · TLS 1.3 = `1 + 1 = 2 RTT` · TLS 1.3 0-RTT = `1 RTT`.
- **RSA a mano:** $n=pq$, $\phi(n)=(p-1)(q-1)$, $ed \equiv 1 \pmod{\phi(n)}$, cifra $c = m^e \bmod n$, decifra $m = c^d \bmod n$.

---

## 18 — Livello di Collegamento e LAN

> **Tesi:** Trasferisce frame tra nodi adiacenti con CRC, accesso multiplo (ALOHA, CSMA/CD), indirizzi MAC/ARP e switch auto-apprendenti.

### 1. Mappa visiva

```text
ERRORI & ACCESSO MULTIPLO
├── Errori : Parità 2D (corregge 1 bit) · CRC (XOR mod 2, rileva burst ≤ r bit; Ethernet = CRC-32)
├── ALOHA  : Slotted max 1/e ≈ 36,8% | Pure max 1/2e ≈ 18,4%
└── CSMA/CD: Ascolta mentre trasmette + jam 48 bit + backoff K·512 bit times | Condizione: L_min / R ≥ 2τ_max ⚡

MAC (48 bit), ARP & SWITCH L2
├── ARP       : Query broadcast (FF-..-FF) ──▶ Reply unicast (cache ~20 min) · NON attraversa i router!
├── Attr. Rtr : IP src/dst INVARIATI | MAC src/dst CAMBIANO a ogni hop ⚡
└── Switch L2 : Impara su MAC_src · Inoltra/Filtra/Flooding su MAC_dst · full-duplex (0 collisioni)
```

### 2. Trappole d'esame

- **Switch (L2) ≠ Router (L3):** lo Switch propaga i broadcast (ARP/DHCP); il Router **isola** i domini di broadcast.
- Per un host su un'altra sottorete, $A$ fa ARP per il **MAC del default gateway**, mai dell'host remoto.
- **Day in the life of a web request:** `DHCP → ARP (gateway) → DNS → TCP 3-way → HTTP GET`.

---

## 19 — Reti Wireless e Mobilità

> **Tesi:** Il wireless affronta attenuazione, multipath e terminale nascosto con CDMA, CSMA/CA + RTS/CTS e 4 MAC; la mobilità L3 usa Home/Visited Network.

### 1. Mappa visiva

```text
WI-FI IEEE 802.11
├── Scansione : Passiva (Beacon AP) ≠ Attiva (Probe Req/Resp) ──▶ Association ──▶ DHCP
├── CSMA/CA ⚡: No CD (hidden terminal + fading) · DIFS ──▶ backoff (si congela su busy) ──▶ frame ──▶ SIFS ──▶ ACK L2
├── RTS/CTS   : AP risponde CTS broadcast ──▶ zittisce anche hidden terminal
└── 4 MAC ⚡  : Addr1 (dst radio) · Addr2 (src radio) · Addr3 (MAC router/host cablato) · Addr4 (solo ad-hoc)

CDMA & MOBILITÀ L3
├── CDMA     : Codici ortogonali (c¹·c² = 0) · decodifica D_i = (1/M) Σ Z_{i,m} c_m
└── Mobilità : Indirect Routing (Home GW ──▶ tunnel ──▶ Visited GW: trasparente ma triangle routing) ≠ Direct Routing
```

### 2. Trappole d'esame

- **SIFS < DIFS** per dare priorità ad ACK e CTS.
- L'Access Point è un dispositivo **L2**: per questo nel frame 802.11 serve `Addr3` per il MAC del router.
- TCP scambia errori radio per congestione e dimezza `cwnd` → ecco perché 802.11 ha **ACK L2**.

---

## 20 — SSH (Secure Shell)

> **Tesi:** SSH (TCP 22) integra 3 protocolli (Transport, User Auth, Connection) per cifrare, autenticare host/utente e creare tunnel TCP.

### 1. Mappa visiva

```text
3 PROTOCOLLI SSH (TCP 22)
├── 1. Transport  : KEXINIT ──▶ DH firmato da Host Key su Exchange Hash H (Session ID) ──▶ NEWKEYS (AEAD)
├── 2. User Auth  : publickey (client firma H con PR_C, anti-replay!) · password · keyboard-interactive (TOTP)
└── 3. Connection : Multiplexing canali (shell, sftp, port forwarding)

HOST AUTH, TUNNEL & TERRAPIN
├── Host Auth : TOFU (~/.ssh/known_hosts) | Host Certificates (@cert-authority)
├── Tunnel ⚡ : -L (Local: laptop ──▶ servizio remoto) | -R (Remote: server ──▶ laptop dietro NAT)
│               Jump Host (`ssh -J`) ⚡ ≠ Agent Forwarding (`ssh -A`, PERICOLOSO su server non fidati!)
└── Terrapin  : Iniezione IGNORE in chiaro per sfasare seq ──▶ Difesa: Strict KEX (azzera seq su NEWKEYS)
```

### 2. Trappole d'esame

- In `publickey` auth la chiave privata **$PR_C$ non viaggia mai in rete**: il client firma solo $H$.
- Hardening `sshd_config`: `PasswordAuthentication no`, `PermitRootLogin no`, `AllowTcpForwarding no`.

---

## 21 — Ricettario Sereno (Cap. 3 e Link Layer)

> **Uso:** Formule rapide per esercizi su Trasporto e Link Layer.

- **Finestra GBN 100% efficienza:** $W_{\min} = \lceil 1 + 2\tau/T \rceil$ (con $T=L/C$).
- **Checksum UDP 16 bit:** somma parole 16 bit + riporto 17° bit al LSB (*end-around carry*) + inverti bit.
- **Fast Retransmit vs Timeout:** FR vince se $T_0 > t_{FR} - t_{timer}$.
- **Tahoe vs Reno (3 dupACK):** `SYN`/`FIN` = 1 seq, ACK puro = 0 seq; in Reno la discesa `H+3 → H` all'uscita dal Fast Recovery **non è una nuova perdita**!
- **`ssthresh`:** si calcola sempre come **`CWND / 2` al momento della perdita**, mai dimezzando il vecchio `ssthresh`.
- **Slotted ALOHA 4 nodi:** $p_A = p(1-p)^3$; 1° successo allo slot $k$: $(1-p_A)^{k-1} p_A$.
- **MPLS:** separa flussi con stessa destinazione IP su percorsi diversi usando label.

---

## 22 — Sicurezza Wireless

> **Tesi:** Evoluzione Wi-Fi da WEP (rotto) a WPA2 (vulnerabile offline), WPA3 (SAE + PMF) e 802.1X Enterprise.

### 1. Confronto protocolli

| Protocollo | Meccanismo | Vulnerabilità / Difesa |
|---|---|---|
| **WPA2-Personal ⚡** | `PMK = PBKDF2(pwd, SSID)` + 4-way handshake (`ANonce, SNonce, MIC`) | Deauth falsificato + **dizionario offline**; no Forward Secrecy |
| **WPA3-Personal ⚡** | **SAE** (DH su password) + **PMF** obbligatorio | Solo brute-force online; **Forward Secrecy**; no Deauth spoofing |
| **WPA-Enterprise ⚡** | 802.1X + EAP (EAPOL radio / RADIUS cavo) | EAP-TLS (mutuo) o PEAP/TTLS + verifica CA (`geteduroam`) |

### 2. Trappole d'esame

- In 802.1X l'AP **non legge EAP**: fa solo da ponte EAPOL ↔ RADIUS e apre la *controlled port* su ok del server.
- Contro un **Rogue AP eduroam**, se disabiliti la verifica del certificato CA consegni il challenge MSCHAPv2 all'attaccante.

---

## 23 — Sicurezza Operativa

> **Tesi:** Difesa perimetrale e interna: firewall stateful (deny by default), DMZ, proxy/TLS interception, VPN e IDS/IPS.

### 1. Mappa visiva

```text
FIREWALL & NETFILTER (nftables)
├── Politica   : Deny by default (drop silenzioso ≠ reject) + DMZ (isola server pubblici) + host firewall (lateral mov.)
├── Stateless  : Filtra singolo pkt ──▶ vulnerabile a `lone ACK` (nmap -sA provoca RST)
├── Stateful ⚡: Tabella `conntrack` ──▶ fa passare established/related, scarta `lone ACK`
└── 5 Hook     : prerouting (NAT) ──▶ input / forward ──▶ output ──▶ postrouting (NAT)

PROXY, VPN & IDS/IPS
├── Proxy HTTPS : CONNECT (cieco) o TLS Interception (CA aziendale, rompe E2E)
├── IDS ≠ IPS   : IDS passivo (mirror, solo alert) ≠ IPS inline (drop, rischio falsi positivi/SPOF)
└── Rilevamento : Signature (Suricata/Snort: cieco a 0-day) ≠ Anomaly (baseline: falsi positivi su traffico raro)
```

### 2. Trappole d'esame

- **NAT ≠ Firewall:** il NAT lascia uscire tutto (reverse shell, C&C).
- Su **IPv6** bloccare `ipv6-icmp` rompe la rete (serve per Neighbor Discovery).
- Un IDS davanti a traffico HTTPS cifrato non vede il payload → va dietro un reverse proxy/WAF.

---

## 24 — Malware

> **Tesi:** Software ostile (virus, worm, trojan, rootkit, ransomware, botnet); per il teorema di Cohen nessun rilevatore unico basta → difesa multilivello.

### 1. Mappa visiva

```text
TASSONOMIA ⚡
├── Virus   : si auto-replica · serve file ospite + azione utente
├── Worm    : si auto-replica · standalone via rete (modello logistico da/dt = K·a(1-a): slow start 0–10%!)
├── Trojan  : NON si auto-replica · mascherato da app utile
└── Rootkit : nasconde processi/file (inline hooking/trampoline) | Backdoor (es. supply-chain xz su SSH)

RANSOMWARE, BOTNET & RILEVAMENTO
├── Ransomware : Ibrido (AES K_i per file + cifra K_i con PU_A + cancella K_i) ──▶ difesa: backup OFFLINE/immutabili
├── Botnet     : IoT (Mirai) controllati da C&C (P2P + Fast Flux DNS) per DDoS
└── Evasione   : Encrypted ──▶ Polymorphic (muta decryptor) ──▶ Metamorphic (riscrive tutto) ──▶ YARA + sandbox/comportamento
```

### 2. Trappole d'esame

- I **backup online** non proteggono dal ransomware; contro la **double extortion** nemmeno i backup offline bastano.
- **Teorema di Cohen (1994):** nessun singolo programma può rilevare tutti i virus.

---

## 25 — Ricettario Sereno (Network Layer Cap. 4–5)

> **Uso:** Regole critiche per gli esercizi Sereno di Network Layer.

- **Riframmentazione IPv4 ⚡:** mantieni stesso `ID`, somma i nuovi offset all'**offset iniziale del padre**, e l'ultimo sottoframmento eredita il bit **`MF` del padre** (`MF=1` se il padre non era l'ultimo!).
- **VLSM:** verifica prima che $\sum 2^{\lceil\log_2(H_i+2)\rceil} \le 2^{32-p}$, poi assegna dal blocco più grande al più piccolo.
- **Aggregazione CIDR:** due `/k` si aggregano in `/(k-1)` solo se contigui e differiscono **solo nel $k$-esimo bit** (`.0/26 + .64/26 = .0/25` ✅; `.64/26 + .128/26` ❌).
- **Inoltro diretto vs indiretto:** se `(IP_dst AND mask) == (IP_src AND mask)` → ARP su `IP_dst`; altrimenti → ARP sul **default gateway**.
- **BGP Valley-Free:** un AS non fa mai transito gratuito tra due provider o due peer.


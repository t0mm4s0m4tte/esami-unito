# Schemi da Carta — Reti e Sicurezza delle Reti

**Legenda simboli per carta:** `→` implica / passo successivo | `↔` scambio / relazione | `⚡` punto chiave d'esame | `⚠️` trappola / errore comune | `≠` differenza critica.

## Indice dei Capitoli

1. [[01] Introduzione alle reti](#01-introduzione-alle-reti) — Architettura di Internet, packet vs circuit switching, ritardi, throughput, sicurezza base e incapsulamento.
2. [[02] Livello di applicazione](#02-livello-di-applicazione) — Architetture C/S e P2P, HTTP/1.1–3, cookie, cache, SMTP/IMAP e DNS.
3. [[03] Principi di sicurezza informatica](#03-principi-di-sicurezza-informatica) — Triade CIA, obiettivi estesi, terminologia, conseguenze degli attacchi, defense in depth e attack tree.
4. [[04] P2P, Video Streaming e CDN](#04-p2p-video-streaming-e-cdn) — Distribuzione file C/S vs P2P, codifica video, DASH e risoluzione CDN via DNS.
5. [[05] Socket Programming (UDP e TCP)](#05-socket-programming-udp-e-tcp) — Porte, API Python UDP (`SOCK_DGRAM`) vs TCP (`SOCK_STREAM`) e socket di benvenuto.
6. [[06] Fondamenti crittografici](#06-fondamenti-crittografici) — Cifratura simmetrica/asimmetrica, hash, MAC, HMAC, firme digitali e scambio chiavi.
7. [[07] Autenticazione degli utenti](#07-autenticazione-utenti) — Password, salting, token, biometria, challenge-response e MFA.
8. [[08] Esercizi Cap. 2 (Livello Applicazione)](#08-esercizi-cap-2-livello-applicazione) — Ricettario operativo: GET HTTP, DNS+HTTP RTT, cache Web e distribuzione file C/S vs P2P.
9. [[09] Livello di trasporto](#09-livello-di-trasporto) — Multiplexing, UDP, RDT (GBN, SR), TCP (segmenti, RTT, flusso, 3-way handshake, congestione).
10. [[10] Livello di rete: Data Plane](#10-livello-di-rete-data-plane) — Architettura router, IPv4, CIDR/subnetting, DHCP, NAT, IPv6 e SDN/OpenFlow.
11. [[11] Livello di rete: Control Plane](#11-livello-di-rete-control-plane) — Routing Link-State (Dijkstra), Distance-Vector (Bellman-Ford), OSPF, BGP, ICMP e SNMP.
12. [[12] Esercizi Sereno (Cap. 1 e 2)](#12-esercizi-sereno-cap-1-e-2) — Ricettario operativo: ritardi, store-and-forward, circuit/packet switching, HTTP, cache, DNS e SMTP.
13. [[13] Controllo degli accessi](#13-controllo-accessi) — DAC, MAC, RBAC, ABAC, matrice degli accessi, ACL e capability list.
14. [[14] PKI e Certificati Digitali](#14-pki-e-certificati-digitali) — Certificati X.509, CA, catena di fiducia, CRL, OCSP e gestione chiavi pubbliche.
15. [[15] TLS (Transport Layer Security)](#15-tls-transport-layer-security) — Record protocol, handshake TLS 1.2 vs 1.3, cifratura simmetrica derivata e autenticazione.
16. [[16] Esercizi Cap. 4 (Livello di Rete)](#16-esercizi-cap-4-livello-di-rete) — Ricettario operativo: longest prefix match, subnetting CIDR, frammentazione IP e NAT.
17. [[17] Esercizi Numerici Stile Esame](#17-esercizi-numerici-esame) — Ricettario operativo: problemi numerici integrati su ritardi, HTTP, TCP, subnetting e routing.
18. [[18] Livello di collegamento e LAN](#18-livello-di-collegamento-e-lan) — Rilevazione errori (CRC), accesso multiplo (ALOHA, CSMA/CD), indirizzi MAC, ARP, Ethernet, switch e VLAN.
19. [[19] Reti Wireless e Mobilità](#19-reti-wireless-e-mobilita) — Canale radio, 802.11 WiFi (CSMA/CA, RTS/CTS), reti cellulari 4G/5G e gestione mobilità.
20. [[20] SSH (Secure Shell)](#20-ssh-secure-shell) — Architettura a 3 livelli SSH, autenticazione host/utente, chiavi e port forwarding/tunneling.
21. [[21] Esercizi Sereno (Cap. 3 e Link Layer)](#21-esercizi-sereno-cap-3-e-link-layer) — Ricettario operativo: TCP, controllo congestione, CRC, CSMA/CD, ARP e switch learning.
22. [[22] Sicurezza Wireless](#22-sicurezza-wireless) — Minacce WiFi, WEP (fallimenti), WPA/WPA2/WPA3 (4-way handshake, SAE) e IEEE 802.1X.
23. [[23] Sicurezza Operativa](#23-sicurezza-operativa) — Firewall, IDS/IPS, VPN, hardening, backup, incident response e gestione vulnerabilità.
24. [[24] Malware](#24-malware) — Classificazione (virus, worm, trojan, ransomware, botnet, rootkit), propagazione e difese.
25. [[25] Esercizi Sereno (Network Layer Cap. 4–5)](#25-esercizi-sereno-network-layer-cap-4-5) — Ricettario operativo: Dijkstra, Bellman-Ford, count-to-infinity, BGP, CIDR e NAT.

---

## [01] Introduzione alle reti

> **🎯 Idea Centrale:** Internet è una "rete di reti" a commutazione di pacchetto organizzata a livelli che fornisce connettività best-effort tra host ai bordi.

### 1. 🧭 Mappa & Flusso Logico
- **Internet & Protocolli**
  - Host (edge) ↔ packet switch (router/switch) ↔ link (bandwidth $R$)
  - Protocollo: formato + ordine messaggi + azioni su eventi (standard RFC / IETF)
- **Bordo & Accesso**
  - HFC (cavo): condiviso, FDM, asimmetrico (40 Mbps–1,2 Gbps down / 30–100 Mbps up)
  - DSL: linea dedicata fino a DSLAM, FDM voce+dati (24–52 Mbps down / 3,5–16 Mbps up)
  - Mezzi guidati: doppino (TP Cat5/6), coassiale (broadband), fibra ottica (luce, immune rumore)
  - Mezzi non guidati (radio): broadcast, half-duplex, interferenze (WLAN, 4G/5G, Bluetooth, satellite)
- **Nucleo (Core)**
  - Packet switching: store-and-forward → accodamento in buffer → overflow ⇒ packet loss
  - Forwarding (locale, forwarding table) ≠ Routing (globale, algoritmi di instradamento)
  - Circuit switching: risorse riservate end-to-end → FDM (bande) o TDM (slot)
- **Struttura di Internet**
  - Access ISP → ISP regionali → Tier-1 + Content Provider (Google/Akamai) ↔ IXP / peering link
- **Prestazioni & Sicurezza**
  - Ritardo nodale = elaborazione + coda + trasmissione + propagazione
  - Attacchi: packet sniffing (promiscua) | IP spoofing (sorgente falso) | DoS/DDoS (botnet)
  - Difese: autenticazione, cifratura, integrità (firme), VPN, firewall
- **Stack 5 livelli & Incapsulamento**
  - Applicazione (`M`) → Trasporto (`[Ht|M]` segmento) → Rete (`[Hn|Ht|M]` datagramma) → Link (`[Hl|Hn|Ht|M]` frame) → Fisico (bit)
  - Host: 5 livelli | Router: 3 livelli (fino a Rete) | Switch: 2 livelli (fino a Link)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Valore | Note |
|---|---|---|
| Ritardo nodale ⚡ | $d_{nodal} = d_{proc} + d_{queue} + d_{trans} + d_{prop}$ | Somma dei 4 contributi |
| Trasmissione ⚡ | $d_{trans} = \frac{L}{R}$ | $L$ bit, $R$ bps; $N$ link uguali: $N \cdot L/R$ `[INT]` |
| Propagazione ⚡ | $d_{prop} = \frac{d}{s}$ | $d$ lunghezza link, $s \approx 2 \cdot 10^8$ m/s |
| Intensità di traffico ⚡ | $I = \frac{L \cdot a}{R}$ | $a$ pacchetti/s; $I \to 1 \Rightarrow d_{queue} \to \infty$ |
| Throughput end-to-end ⚡ | $\min(R_s, R_c)$ o $\min(R_s, R_c, R/N)$ | Link minimo = bottleneck link |
| Mesh completa ISP | $O(N^2)$ link | Non scala → gerarchia + IXP |
| Satellite geostazionario | $d_{prop} \approx 270\text{ ms}$ | Ritardo end-to-end elevato |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Packet Switching vs Circuit Switching:**
  - SE traffico è *bursty* → USA Packet Switching (condivisione risorse, più utenti, no setup).
  - SE servono garanzie dedicate di banda/ritardo → USA Circuit Switching (ma spreca risorse inattive).
- **Forwarding vs Routing:**
  - Forwarding = azione locale per singolo pacchetto (guarda header → porta uscita).
  - Routing = azione globale che calcola i percorsi e riempie le forwarding table.
- **Trasmissione ($L/R$) vs Propagazione ($d/s$):**
  - $d_{trans}$ dipende da dimensione pacchetto e bitrate; $d_{prop}$ dipende solo da distanza fisica e velocità segnale.
- **FDM vs TDM:**
  - FDM divide la frequenza (tutto il tempo, banda stretta); TDM divide il tempo (slot periodici, tutta la banda).

### 4. 💡 Micro-Esempio Ancora
- **Packet vs Circuit:** link 1 Gbps, utente attivo 10% del tempo a 100 Mbps → Circuit serve **10 utenti**; Packet serve **35 utenti** con $P(>10\text{ attivi}) < 0{,}0004$.
- **Store-and-forward:** $L = 10$ kbit, $R = 100$ Mbps → $d_{trans} = 10^4 / 10^8 = 0{,}1$ ms a salto.
- **Carovana:** 10 auto, casello 12 s/auto ($d_{trans} = 120$ s), 100 km a 100 km/h ($d_{prop} = 60$ min) → tutta la carovana arriva dopo **62 minuti**.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Confondere $d_{trans}$ e $d_{prop}$: raddoppiare $L$ raddoppia $d_{trans}$ ma NON cambia $d_{prop}$.
- ⚠️ Dimenticare lo store-and-forward su $N$ link: con 1 pacchetto e $N$ link uguali, il ritardo di trasmissione è $N \cdot L/R$ `[INT]`.
- ⚠️ Traceroute: `*` indica nessuna risposta (fonte: Moodle, `unito_Chapter_1_v8.2.pdf`, p. 54); la slide chiede perché i ritardi sembrino decrescere tra hop successivi senza dare risposta: `[ASSUNZIONE: da verificare]` variazione di $d_{queue}$ e/o percorsi diversi tra probe indipendenti.
- ⚠️ Scambiare i nomi delle PDU: messaggio (App) ≠ segmento (Trasp) ≠ datagramma (Rete) ≠ frame (Link).

### 6. 🔗 Collegamenti
- **Prerequisiti:** Nessuno (capitolo introduttivo).
- **Si collega a:** [02] Livello di applicazione, [08] Esercizi Cap. 2 (coda $\beta = aL/R$), [12] Esercizi Sereno Cap. 1–2, [17] Esercizi numerici.

---

## [02] Livello di applicazione

> **🎯 Idea Centrale:** I processi sugli host comunicano via socket (IP + porta) usando protocolli applicativi (HTTP, SMTP/IMAP, DNS) sopra TCP o UDP.

### 1. 🧭 Mappa & Flusso Logico
- **Architetture & Socket**
  - Client-Server: server sempre attivo, IP fisso, client non comunicano tra loro
  - P2P: no server fisso, auto-scalabilità, gestione complessa (IP dinamici, churn)
  - Processo ↔ Socket (IP + porta) ↔ Trasporto (OS)
- **Web & HTTP (TCP porta 80)**
  - Stateless → Cookie (`Set-cookie` + `Cookie` + file browser + DB server) aggiungono stato
  - Non persistente (1 oggetto/TCP) → Persistente HTTP/1.1 (più oggetti/TCP) → HTTP/2 (frame interleaved, priorità, push) → HTTP/3 (su UDP, no HOL TCP)
  - Web Cache (proxy): client → cache → (se miss) origine → salva e inoltra
  - GET condizionale: `If-modified-since` → `304 Not Modified` (no dati) o `200 OK`
- **Posta Elettronica**
  - Invio (push): User Agent → Mail Server mittente → (SMTP, TCP 25) → Mail Server destinatario
  - Sessione SMTP: `220` → `HELO` → `MAIL FROM` → `RCPT TO` → `DATA` → `.` (`CRLF.CRLF`) → `QUIT`
  - Accesso (pull): User Agent ↔ Mail Server via IMAP (lascia su server) o Webmail (HTTP)
- **DNS (Database distribuito)**
  - Gerarchia: Root (13 logici) → TLD (`.com`, `.edu`, `.it`) → Autoritativi (+ Local DNS con cache TTL)
  - Iterativa (local interroga tutti a turno) ≠ Ricorsiva (server interrogato risolve a catena)
  - Sicurezza: DDoS (root protetti da cache TLD), spoofing / cache poisoning → DNSSEC (RFC 4033)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Valore | Note |
|---|---|---|
| HTTP non persistente ⚡ | $T = 2\;RTT + T_{trans}$ per oggetto | 1 RTT TCP + 1 RTT req/resp |
| HTTP persistente (pipelining) ⚡ | $T \approx 2\;RTT + 1\;RTT$ `[INT]` | 2 RTT base + 1 RTT per tutti gli oggetti |
| Distribuzione file C/S ⚡ | $D_{cs} \ge \max\left\lbrace\frac{NF}{u_s}, \frac{F}{d_{min}}\right\rbrace$ | Cresce linearmente con $N$ |
| Porte note | HTTP: `80` \| SMTP: `25` | TCP per entrambi |
| Codici HTTP ⚡ | `200` OK \| `301` Moved \| `304` Not Mod \| `400` Bad \| `404` Not Found \| `505` Ver | Prima riga risposta |
| Record DNS (RR) ⚡ | `(name, value, type, ttl)` | `A` (IP), `NS` (auth), `CNAME` (alias), `MX` (mail) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **TCP vs UDP per applicazioni:**
  - SE serve integrità 100% (Web, mail, file) → USA TCP (affidabile, controllo flusso/congestione; + TLS per sicurezza).
  - SE serve basso ritardo e si tollerano perdite (VoIP, gaming, HTTP/3) → USA UDP.
- **HTTP vs SMTP:**
  - HTTP = **pull**, 1 oggetto/risposta, qualsiasi formato; SMTP = **push**, multipart, ASCII 7-bit, fine con `CRLF.CRLF`.
- **DNS Iterativa vs Ricorsiva:**
  - Iterativa carica il Local DNS; Ricorsiva sovraccarica i server ai livelli alti (Root/TLD).
- **Cookie 1ª parte vs 3ª parte:**
  - 1ª parte = sito visitato; 3ª parte = tracker esterno (ad network via `Referrer`, regolato da GDPR).

### 4. 💡 Micro-Esempio Ancora
- **Cache Web:** link 1,54 Mbps, traffico 1,50 Mbps ($U = 0{,}97$, coda = minuti), RTT Internet 2 s. Con cache hit rate $0{,}4$: traffico scende a $0{,}6 \cdot 1{,}50 = 0{,}9$ Mbps ($U = 0{,}58$, coda $\approx$ ms) → ritardo medio $= 0{,}6 \cdot 2{,}01 + 0{,}4 \cdot (\text{ms}) \approx 1{,}2$ s (batte link 154 Mbps).

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ TLS NON è a livello trasporto nello stack OS: è implementato a **livello applicazione** sopra TCP.
- ⚠️ Header email (`From:`, `To:` di RFC 2822) ≠ comandi SMTP (`MAIL FROM`, `RCPT TO` di RFC 5321).
- ⚠️ HTTP/2 risolve HOL blocking applicativo con frame interleaved, ma **una perdita TCP blocca comunque tutti gli stream** → serve HTTP/3 su UDP.
- ⚠️ Note slide HTTP: confermato refuso su PUT ("corpo richiesta POST" in `unito_Chapter_2_v8.2-V2.pdf`, p. 28); Chrome ha abbandonato la disattivazione totale dei cookie 3ª parte lasciando la scelta utente (fonte: https://privacysandbox.google.com/); lo standard HTTP attuale è **RFC 9110** (obsoleta 7231 e parte di 7230, fonte: https://datatracker.ietf.org/doc/html/rfc9110).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [01] Introduzione alle reti.
- **Si collega a:** [04] P2P, Streaming e CDN, [05] Socket Programming, [08] Esercizi Cap. 2, [12] Esercizi Sereno Cap. 1–2.

---

## [03] Principi di sicurezza informatica

> **🎯 Idea Centrale:** La sicurezza gestisce il rischio sugli asset proteggendo la triade CIA e gli obiettivi estesi tramite difesa a strati (defense in depth).

### 1. 🧭 Mappa & Flusso Logico
- **Obiettivi (Triade CIA + Estesi)**
  - Confidentiality (solo autorizzati) | Integrity (dati/sistemi non alterati) | Availability (accesso quando serve, SLA)
  - Estesi: Authenticity (identità) | Accountability (log/audit) | Non-repudiation (no negazione) | Authorization (permessi)
- **Vocabolario & Ruoli**
  - Threat (minaccia) sfrutta Vulnerability (debolezza) → Attack (azione) → Risk (probabilità × impatto)
  - Owner protegge Asset da Adversary usando Countermeasure
  - Avversari: script kiddies | AI-kiddies | cybercriminals | nation-state | insider threats
- **4 Conseguenze degli Attacchi**
  - Unauthorized Disclosure → Exposure, Interception, Inference (metadati), Intrusion
  - Deception → Masquerade, Falsification, Repudiation
  - Disruption → Corruption, Obstruction (DoS, malware)
  - Usurpation → Misappropriation, Misuse
- **Strategia & Analisi**
  - Defense in Depth: strati sovrapposti + riduzione attack surface + no single point of failure + misure preventive/detective/correttive
  - Attack Tree: radice = obiettivo attacco → rami = vettori/passi → foglie = azioni + contromisure

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Relazione / Classificazione | Contromisure chiave |
|---|---|---|
| Rischio ⚡ | $\text{Risk} = f(\text{Probabilità}, \text{Impatto})$ | Ridurre superficie, aumentare profondità |
| Matrice Rischio ⚡ | Superficie Piccola+Profonda = **Basso** \| Grande+Superficiale = **Alto** | Misti = **Medio** |
| Asset: Hardware | Furto (A), disco non cifrato (C), manomissione (I) | Sicurezza fisica, cifratura |
| Asset: Software | Cancellazione (A), copia pirata (C), modifica (I) | Access control, firma codice, QA |
| Asset: Dati | Cancellazione (A), lettura/inferenza (C), fabrication (I) | Cifratura, backup, access control |
| Asset: Comunicazione | Cancellazione/DoS (A), intercettazione (C), modifica/replay (I) | Cifratura, autenticazione, IDS |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Interception vs Inference (entrambe Disclosure):**
  - Interception = leggo il contenuto in transito; Inference = ricavo info indirette da metadati/pattern (es. dimensione pacchetti).
- **Authenticity vs Authorization:**
  - Authenticity = "chi sei?"; Authorization = "cosa puoi fare una volta autenticato?".
- **Preventive vs Detective vs Correttive:**
  - Preventive bloccano prima (cifratura, firewall); Detective rilevano (IDS, log); Correttive ripristinano (backup, incident response).

### 4. 💡 Micro-Esempio Ancora
- **Classificazione caso `[INT]`:** Un attaccante osserva solo la dimensione e la frequenza dei pacchetti cifrati per capire chi parla con chi → viola **Confidentiality**, conseguenza **Unauthorized Disclosure**, minaccia specifica **Inference**.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ La sicurezza NON elimina tutte le minacce: porta il **rischio a un livello accettabile**.
- ⚠️ Non confondere **Threat** (potenziale circostanza/evento) con **Vulnerability** (debolezza sfruttabile) e **Attack** (azione effettiva).
- ⚠️ Anche un sistema su carta non è sicuro al 100% (attacchi fisici); il fattore umano è spesso l'anello più debole.
- ⚠️ `[DA VERIFICARE]` Slide hardware e figura attack tree erano parzialmente illeggibili nell'estrazione PDF (controllare sul libro cap. 1).

### 6. 🔗 Collegamenti
- **Prerequisiti:** Nessuno (introduzione parte Sicurezza).
- **Si collega a:** [06] Fondamenti crittografici, [07] Autenticazione utenti, [13] Controllo accessi, [23] Sicurezza operativa, [24] Malware.

---

## [04] P2P, Video Streaming e CDN

> **🎯 Idea Centrale:** Per distribuire file e video su larga scala si supera il collo di bottiglia del server centrale usando P2P (auto-scalabile), DASH (bitrate adattivo lato client) e CDN geografiche.

### 1. 🧭 Mappa & Flusso Logico
- **Distribuzione File: C/S vs P2P**
  - C/S: server manda $N$ copie → collo di bottiglia $u_s$ → tempo lineare in $N$
  - P2P: ogni peer ridistribuisce → capacità upload totale $= u_s + \sum u_i$ → auto-scalabile
- **Video & Streaming**
  - Compressione: spaziale (dentro frame) + temporale (differenze tra frame) → CBR o VBR
  - Problema rete: banda variabile + jitter → soluzione: **playout buffer** lato client
- **DASH (Dynamic Adaptive Streaming over HTTP)**
  - Server: divide in chunk → codifica a più bitrate → pubblica **manifest file** (URL + qualità)
  - Client: stima banda → sceglie quando chiedere chunk, quale bitrate, da quale server
- **CDN (Content Distribution Network)**
  - Enter deep (tanti server piccoli dentro access ISP, es. Akamai) ≠ Bring home (pochi cluster grandi nei POP, es. Limelight)
  - Flusso DNS-CDN: client chiede `netcinema.com` → DNS auth risponde `CNAME` (`KingCDN.com`) → DNS KingCDN risponde IP nodo vicino → streaming HTTP/DASH

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Valore | Note |
|---|---|---|
| Tempo minimo C/S ⚡ | $D_{cs} \ge \max\left\lbrace\frac{N F}{u_s},\ \frac{F}{d_{min}}\right\rbrace$ | Lineare in $N$ |
| Tempo minimo P2P ⚡ | $D_{P2P} \ge \max\left\lbrace\frac{F}{u_s},\ \frac{F}{d_{min}},\ \frac{N F}{u_s + \sum_{i=1}^N u_i}\right\rbrace$ | Auto-scalabile |
| Codec video (esempi) | MPEG-1: 1,5 Mbps \| MPEG-2: 3–6 Mbps \| MPEG-4: 64 kbps–12 Mbps | CBR o VBR |
| Streaming video | Codifica + DASH + Playout Buffering | Intelligenza nel client |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Client-Server vs P2P:**
  - SE $N$ è grande e i peer hanno buon upload $u_i$ → USA P2P (evita saturazione di $u_s$).
  - SE $d_{min}$ è molto piccolo → entrambi sono limitati dal termine $F/d_{min}$.
- **Enter Deep vs Bring Home (CDN):**
  - Enter deep = massima vicinanza all'utente, gestione più complessa (centinaia di migliaia di server).
  - Bring home = manutenzione più semplice, distanza leggermente maggiore (decine di cluster nei POP).

### 4. 💡 Micro-Esempio Ancora
- **Confronto numerico:** $F = 15$ Gbit, $u_s = 30$ Mbps, $d_{min} = 2$ Mbps → $F/u_s = 500$ s, $F/d_{min} = 7500$ s. Per $N=10$ in C/S: $N F/u_s = 5000$ s, quindi il collo di bottiglia è $d_{min}$ (7500 s). Per $N=100$: $N F/u_s = 50\;000$ s (collo di bottiglia = server).

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ In $D_{P2P}$ dimenticare il termine $F/u_s$: anche nel P2P il server deve caricare **almeno 1 copia** intera del file.
- ⚠️ In DASH è il **client** (non il server) a decidere qualità, timing e nodo CDN leggendo il manifest.
- ⚠️ La redirezione CDN avviene a livello **DNS tramite record CNAME**, prima ancora della richiesta HTTP del video.
- ⚠️ Grafico 2-86 C/S vs P2P verificato (`unito_Chapter_2_v8.2-V2.pdf`, p. 86): con $F/u=1$ h e $u_s=10u$, C/S cresce linearmente (~3,2 h a $N=32$), P2P resta sotto **1 h** (~0,76 h a $N=32$, asintoto a 1 h).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [02] Livello di applicazione (DNS, CNAME, HTTP).
- **Si collega a:** [08] Esercizi Cap. 2 (calcoli $D_{cs}$ e $D_{P2P}$).

---

## [05] Socket Programming (UDP e TCP)

> **🎯 Idea Centrale:** La socket è l'interfaccia (IP + porta) tra applicazione e trasporto: UDP usa datagrammi senza connessione su un solo socket, TCP usa un flusso affidabile con socket di benvenuto + socket per client.

### 1. 🧭 Mappa & Flusso Logico
- **Porte & Tipi**
  - 65.536 porte per host: `< 1024` riservate/privilegiate (20/21 FTP, 23 Telnet, 80 HTTP); `≥ 1024` effimere per client
  - Server = passive opener (porta nota via `bind`) | Client = active opener (porta effimera assegnata da OS)
- **Flusso UDP (`SOCK_DGRAM`)**
  - Server: `socket()` → `bind()` → loop: `recvfrom()` (bloccante, ritorna dati + `clientAddress`) → `sendto(dati, clientAddress)`
  - Client: `socket()` → `sendto(dati, (serverName, serverPort))` → `recvfrom()` → `close()`
- **Flusso TCP (`SOCK_STREAM`)**
  - Server: `socket()` (benvenuto) → `bind()` → `listen(n)` → loop: `accept()` (crea `connectionSocket`) → `recv()` → `send()` → `connectionSocket.close()`
  - Client: `socket()` → `connect((serverName, serverPort))` (handshake) → `send()` → `recv()` → `close()`

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | UDP (`SOCK_DGRAM`) | TCP (`SOCK_STREAM`) |
|---|---|---|
| Indirizzo destinazione ⚡ | Allegato a ogni `sendto()` | Fissato una volta con `connect()` |
| Socket lato server ⚡ | 1 solo socket per tutti i client | 1 socket benvenuto + 1 socket per client |
| Unità dati | Datagramma (messaggio discreto) | Flusso di byte (stream ordinato) |
| Chiamate server | `socket → bind → recvfrom/sendto` | `socket → bind → listen → accept → recv/send` |
| Chiamate client | `socket → sendto → recvfrom` | `socket → connect → send → recv` |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **UDP vs TCP in programmazione:**
  - SE serve consegna ordinata/affidabile senza gestirla a mano → USA `SOCK_STREAM` (TCP).
  - SE servono messaggi veloci senza handshake e l'app gestisce eventuali perdite → USA `SOCK_DGRAM` (UDP).
- **`serverSocket` vs `connectionSocket` (TCP):**
  - `serverSocket` resta sempre in ascolto per nuove connessioni; `connectionSocket` è dedicato al singolo client e va chiuso a fine scambio.

### 4. 💡 Micro-Esempio Ancora
- **Server TCP uppercase (Python 3):**
  - `s = socket(AF_INET, SOCK_STREAM); s.bind(('', 12001)); s.listen(1)`
  - `conn, addr = s.accept(); msg = conn.recv(1024).decode(); conn.send(msg.upper().encode()); conn.close()`

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ In Python 3 `send()`/`sendto()` richiedono `bytes` (`.encode()`), e `recv()`/`recvfrom()` restituiscono `bytes` (`.decode()`).
- ⚠️ Il client di solito **non chiama `bind()`**: il sistema operativo assegna automaticamente una porta effimera (`≥ 1024`).
- ⚠️ In UDP se un datagramma si perde, `recvfrom()` resta bloccato indefinitamente: il trasporto non ritrasmette.
- ⚠️ `[DA VERIFICARE]` Diagramma stati TCP e client con `bind()` esplicito: verificare se inclusi nell'esame.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [02] Livello di applicazione (processi, porte, TCP vs UDP).
- **Si collega a:** [09] Livello di trasporto (demultiplexing, 3-way handshake).

---

## [06] Fondamenti crittografici

> **🎯 Idea Centrale:** La crittografia fornisce confidenzialità (simmetrica/asimmetrica), integrità (hash, MAC/HMAC) e autenticazione/non ripudio (firme digitali) su canali insicuri.

### 1. 🧭 Mappa & Flusso Logico
- **Cifratura Simmetrica**
  - Stessa chiave $K$: $Y = E[K, X] \rightarrow X = D[K, Y]$
  - Principio di Kerckhoffs: sicurezza solo nella chiave, algoritmo pubblico
  - Problema chiave: distribuzione sicura di $K$ → risolta da chiave pubblica
  - Cifrari a blocchi (DES, 3DES, AES) ≠ a flusso (stream, più veloci)
  - Modi d'uso: ECB insicuro (blocchi uguali → cifrati uguali, "pinguino ECB")
- **Funzioni Hash Crittografiche ($h = H(M)$)**
  - Proprietà: unidirezionale, lunghezza fissa, deterministica, effetto valanga
  - 3 Resistenze: preimmagine | seconda preimmagine | collisioni (compleanno: $2^{n/2}$)
  - Famiglie: MD5 (rotto) | SHA-1 (rotto 2017) | SHA-2 (sicuro) | SHA-3 (Keccak)
- **MAC & HMAC**
  - MAC = tag con chiave condivisa $K$ → integrità + autenticazione (unforgeability)
  - $H(K \parallel M)$ vulnerabile a **length extension** → soluzione: **HMAC** (RFC 2104)
- **Chiave Pubblica & Firma Digitale**
  - Coppia $(K_{pub}, K_{priv})$: cifra con $K_{pub}$ (confidenzialità) | firma con $K_{priv}$ (autenticazione + integrità + non ripudio)
  - Algoritmi: RSA (cifratura+firma, richiede padding OAEP) | Diffie-Hellman (solo scambio chiavi) | DSS/DSA/ECDSA (solo firma) | ECC (chiavi corte)
- **Numeri Casuali & Protocolli**
  - PRNG (deterministico, predicibile) ≠ TRNG (sorgente fisica non deterministica)
  - Protocolli: TLS (ibrido), SSH, PGP (web of trust), Signal (forward secrecy), IPsec/WireGuard

### 2. 📐 Formule, Complessità & Parametri Chiave
| Algoritmo / Concetto | Parametri chiave | Stato / Note |
|---|---|---|
| DES / 3DES / AES ⚡ | DES: blk 64, key 56 \| 3DES: blk 64, key 112/168 \| AES: blk 128, key 128/192/256 | DES rotto; AES standard |
| Paradosso compleanno ⚡ | Collisione hash a $n$ bit in $\approx 2^{n/2}$ ops | Non $2^n$! |
| Hash (bit) | MD5: 128 \| SHA-1: 160 \| SHA-2: 224/256/384/512 | Usare SHA-2 o SHA-3 |
| Firma digitale ⚡ | $\text{Sign}(K_{priv}, H(M))$ | Origine + integrità + non ripudio (FIPS 186-4) |
| Attacchi cifratura | Known-PT, Chosen-PT, Chosen-CT, freq, MITM, brute force | + side-channel (tempi, potenza) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Simmetrica vs Asimmetrica:**
  - SE devi cifrare grandi volumi di dati → USA Simmetrica (AES, veloce).
  - SE devi scambiare chiavi o firmare → USA Asimmetrica (RSA/ECC/DH) → insieme = **crittografia ibrida** (TLS).
- **MAC/HMAC vs Firma Digitale:**
  - MAC usa chiave simmetrica condivisa → **NO non-repudiation** (entrambi possono generarlo).
  - Firma usa $K_{priv}$ del mittente → **SÌ non-repudiation** (solo il mittente può firmare).
- **Preimmagine vs Seconda Preimmagine vs Collisione:**
  - Preimmagine: dato $h$, trova $m$. Seconda preimmagine: dato $m_1$, trova $m_2 \neq m_1$. Collisione: trova *qualsiasi* $m_1 \neq m_2$.

### 4. 💡 Micro-Esempio Ancora
- **Length Extension su `Hash(K || M)`:** l'attaccante vede $M =$ `"send $10"` e `MD5("KEY" || M)`. Usando quel MAC come stato interno MD5, genera senza conoscere `"KEY"` un MAC valido per `"send $10" + padding + "send $999 to X"`. **HMAC** impedisce questo attacco.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Mai usare **RSA "a mano" (textbook RSA)**: è deterministico, vulnerabile a messaggi piccoli (radice $e$-esima) e senza integrità → serve padding (**OAEP**).
- ⚠️ Mai usare **AES in modalità ECB** su più blocchi: rivela pattern del testo in chiaro.
- ⚠️ Un hash semplice `H(M)` garantisce solo integrità accidentale, NON autenticazione (chiunque può modificare $M$ e ricalcolare $H(M)$).
- ⚠️ Esempio numerico RSA verificato (`02_crypto_basics-handout.pdf`, p. 35): $p=5, q=11, n=55, e=3, d=27$, $m=7 \to c=13 \to m=7$ (calcolo di $d$ rimandato al corso di Cybersecurity). `[DA VERIFICARE]` Tabella tempi brute-force sulle vecchie slide.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [03] Principi di sicurezza informatica.
- **Si collega a:** [07] Autenticazione utenti (TOTP, password hash), [14] PKI e certificati, [15] TLS, [20] SSH.

---

## [07] Autenticazione degli utenti

> **🎯 Idea Centrale:** L'autenticazione verifica l'identità ("chi sei?") prima dell'autorizzazione ("cosa puoi fare?") combinando fino a quattro fattori e protocolli resistenti al replay.

### 1. 🧭 Mappa & Flusso Logico
- **Modello NIST SP 800-63-3 (Federato, es. SPID)**
  - RA (identity proofing) → CSP (emette credenziali) → Verifier (valida) ↔ Relying Party (servizio)
  - Garanzia: IAL1–3 (identità reale: nessuna / remota / presenza) | AAL1–3 (autenticatore: 1 fattore / 2 fattori / 2 fattori + token HW)
- **4 Fattori & MFA**
  - Qualcosa che **sai** (password/PIN) | **possiedi** (token/smart card) | **sei** (biometria statica) | **fai** (biometria dinamica)
- **Password & `/etc/shadow`**
  - Attacchi: dizionario offline, rainbow table → Difesa: **salt** lungo + hash lento/iterato
  - Evoluzione: UNIX DES (8 char, 12-bit salt, inadeguato) → MD5-crypt (`$1$`) → SHA-256/512 (`$5$`/`$6$`) → bcrypt (`$2a$/$2b$/$2y$`) / yescrypt (`$y$`)
  - Linux PAM (`/etc/pam.d/`): centralizza politiche di autenticazione
- **Token, eID & TOTP**
  - Memory card (solo storage) ≠ Smart card (CPU + ROM/EEPROM/RAM, es. CIE)
  - Protocolli eID: SAML 2.0 (SSO), OIDC + OAuth 2.0 (AuthN + AuthZ), PKI
  - TOTP (RFC 6238): segreto $K$ + intervallo 30 s → codice 6 cifre (no segreto in rete)
- **Biometria**
  - Ciclo: Enrollment → Verifica (1:1) o Identificazione (1:N) → score $s > t$ (soglia)
  - Compromesso: FMR (falsi accetti) ↔ FNMR (falsi rifiuti); rischi: presentation attack, deepfake → liveness detection
- **Challenge-Response & FIDO2**
  - Classico: client invia $U$ → host manda nonce $r$ → client risponde $f(r, h(P))$ (limiti: no mutua auth, password su host)
  - Moderni: **SRP** (no password in rete, mutua auth) | **FIDO2/WebAuthn (Passkey)** (biometria locale sblocca chiave privata)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Valore | Note |
|---|---|---|
| TOTP (RFC 6238) ⚡ | $\text{TOTP}(K,T) = \text{Trunc}(\text{HMAC-SHA1}(K,T)) \bmod 10^6$ | $T = \lfloor \text{Unix time} / 30 \rfloor$ |
| Prefissi `/etc/shadow` ⚡ | `$1$` MD5 \| `$5$` SHA-256 \| `$6$` SHA-512 \| `$2a/b/y$` bcrypt \| `$y$`/`$7$` yescrypt | File leggibile solo da root |
| Benchmark Biometria | Iride: FMR $0{,}00001\%$ \| Impronta: $0{,}01\%$ \| Volto: $0{,}1\%$ \| Voce: $1\text{–}2\%$ | FNMR: $0{,}1\%$ / $1\%$ / $1\%$ / $5\text{–}10\%$ |
| Attacchi & Difese | Host attack → hash+salt \| Replay → OTP/challenge-resp \| MFA fatigue → number matching/rate limit | Es. Uber 2022 (MFA fatigue) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **AuthN vs AuthZ:**
  - AuthN ("chi sei?") viene **sempre prima** di AuthZ ("cosa puoi fare?").
- **Verifica vs Identificazione (biometria):**
  - Verifica = 1:1 ("sei davvero Mario?"); Identificazione = 1:N ("chi tra gli utenti sei?").
- **OAuth 2.0 vs OpenID Connect (OIDC):**
  - OAuth 2.0 è solo **autorizzazione**; serve OIDC sopra OAuth 2.0 per l'**autenticazione**.

### 4. 💡 Micro-Esempio Ancora
- **SPID (modello NIST 800-63-3):** Poste/Aruba = **RA + CSP**; Cittadino = **Claimant**; IdP = **Verifier**; INPS / Università = **Relying Party**.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Il **salt** non è un segreto: serve a rendere inutili le **rainbow table** e a far sì che password uguali abbiano hash diversi.
- ⚠️ Mai salvare template biometrici sul server remoto: con **FIDO2/WebAuthn** la biometria resta sul dispositivo locale.
- ⚠️ AAL2 vs AAL3 verificati (`03_authentication-handout.pdf`, p. 42, NIST SP 800-63B-4): AAL2 = 2 fattori (uno replay-resistant, es. synced passkey con chiave esportabile); AAL3 = chiave in hardware non esportabile e phishing-resistant (security key, smart card+PIN). Curve biometria verificate (p. 36-37: impostori vs genuini con soglia $t$, FMR/FNMR).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [03] Principi di sicurezza, [06] Fondamenti crittografici (hash, HMAC, chiave pubblica).
- **Si collega a:** [13] Controllo degli accessi (AuthZ), [14] PKI e certificati.

---

## [08] Esercizi Cap. 2 (Livello Applicazione)

> **🎯 Idea Centrale:** Ricettario operativo per lettura messaggi HTTP, tempi di risposta DNS+HTTP, dimensionamento web cache e distribuzione file C/S vs P2P.

### 1. 🧭 Ricettario: Lettura Messaggio HTTP GET
- **Tipo esercizio:** Estrarre URL, versione, persistenza e IP da una richiesta HTTP.
- **Procedura:**
  1. Prima riga `GET /path HTTP/1.1` → ricava file (`/path`) e versione (`HTTP/1.1`).
  2. Header `Host: nome.host` → componi URL `http://<Host><path>`.
  3. Header `Connection: keep-alive` → connessione **persistente** (`close` = non persistente).
  4. Header `User-Agent:` → tipo browser/OS del client.
- **Verifica & Trappola:** ⚠️ L'indirizzo **IP del client NON è nel messaggio HTTP** (sta nell'header IP del datagramma sottostante).

### 2. 📐 Ricettario: Tempo di Risposta DNS + HTTP
- **Tipo esercizio:** Calcolare il tempo totale per scaricare 1 pagina HTML + $M$ oggetti piccoli (trascurando $T_{trans}$).
- **Procedura:**
  1. Somma i ritardi DNS in sequenza: $T_{DNS} = RTT_1 + RTT_2 + \dots + RTT_n$.
  2. Pagina HTML base: sempre $2\;RTT_0$ (1 TCP + 1 GET/resp).
  3. Aggiungi gli $M$ oggetti (es. $M = 8$):
     - **Non persistente seriale:** $+ 2M \cdot RTT_0 \Rightarrow (2 + 2M)\;RTT_0 + T_{DNS}$ (per $M=8$: $18\;RTT_0 + T_{DNS}$).
     - **Non persistente con $k$ connessioni parallele:** $+ 2\lceil M/k \rceil \;RTT_0$ (per $M=8, k=5$: 2 round $\Rightarrow 6\;RTT_0 + T_{DNS}$; fonte: Moodle, `SoluzioniProblemCapitolo2.pdf`, p. 4).
     - **Persistente senza pipelining:** $+ M \cdot RTT_0 \Rightarrow (2 + M)\;RTT_0 + T_{DNS}$ (per $M=8$: $10\;RTT_0 + T_{DNS}$).
     - **Persistente con pipelining:** $+ 1\;RTT_0 \Rightarrow 3\;RTT_0 + T_{DNS}$.
- **Verifica & Trappola:** ⚠️ Conta bene se la pagina base è inclusa in $M$ o è "1 pagina + $M$ oggetti".

### 3. ⚖️ Ricettario: Effetto di una Cache Web
- **Tipo esercizio:** Confrontare ritardo medio senza cache vs con cache di hit rate $h$.
- **Procedura:**
  1. Calcola $\Delta = L/R$ (tempo trasmissione oggetto sul link d'accesso).
  2. Calcola intensità di traffico $\beta = a \cdot \Delta = a L / R$.
  3. Senza cache: $d_{accesso} = \frac{\Delta}{1 - \beta}$ → $T_{tot} = d_{accesso} + d_{Internet}$.
  4. Con cache (hit rate $h$, miss rate $1-h$): $\beta' = (1-h)\beta$ → $d'_{accesso} = \frac{\Delta}{1 - \beta'}$.
  5. Ritardo medio pesato: $T'_{tot} = h \cdot d_{LAN} + (1-h) \cdot (d'_{accesso} + d_{Internet})$.
- **Verifica & Trappola:** ⚠️ Errore noto nel PDF: al denominatore usa $1 - \beta'$ (es. $1 - 0{,}384 = 0{,}616$), NON $\beta'$! Esempio ricalcolato: $\Delta=0{,}06$ s, $\beta=0{,}96$, $h=0{,}6 \Rightarrow d'_{acc} = 0{,}06/0{,}616 = 0{,}097$ s $\Rightarrow T'_{tot} = 0{,}4 \cdot 3{,}097 = 1{,}24$ s.

### 4. 💡 Ricettario: Distribuzione File C/S vs P2P
- **Tipo esercizio:** Trovare $D_{cs}$ e $D_{P2P}$ al variare di $N$ e $u_i$.
- **Procedura:**
  1. Converti tutto in **bit e bit/s** (attenzione: $1\text{ Gbit} = 10^9$ bit o $1000$ Mbit; $1\text{ Byte} = 8$ bit).
  2. Calcola i termini base: $F/u_s$ e $F/d_{min}$ (es. $F=15$ Gbit, $u_s=30$ Mbps, $d_{min}=2$ Mbps $\Rightarrow 500$ s e $7500$ s).
  3. **C/S:** $D_{cs} = \max(N F/u_s,\ F/d_{min})$.
  4. **P2P:** $D_{P2P} = \max(F/u_s,\ F/d_{min},\ N F/(u_s + N u))$.
- **Verifica & Trappola:** ⚠️ Controlla sempre quale termine è il massimo (collo di bottiglia). Confermato che il PDF originale (`SoluzioniProblemCapitolo2.pdf`, p. 7) contiene refusi interni nella seconda parte (mescola 100 KB con $15\cdot 1024$ Mbit).

### 5. ⚠️ Trappole Comuni Cap. 2
- ⚠️ Dimenticare di moltiplicare per $(1-h)$ anche $d_{Internet}$ nel ritardo medio con cache.
- ⚠️ Confondere bit (`b`) e Byte (`B`) nei calcoli di $F$ e $R$.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [01] Introduzione alle reti, [02] Livello di applicazione, [04] P2P, Streaming e CDN.
- **Si collega a:** [12] Esercizi Sereno Cap. 1–2, [17] Esercizi numerici stile esame.

---

## [09] Livello di trasporto

> **🎯 Idea Centrale:** Il trasporto fornisce comunicazione logica processo-processo: UDP è minimale senza connessione, mentre TCP garantisce flusso affidabile, ordinato, con controllo di flusso e di congestione.

### 1. 🧭 Mappa & Flusso Logico
- **Multiplexing / Demultiplexing & UDP**
  - UDP demux: solo `(porta dst)` | TCP demux: quadrupla `(IP src, porta src, IP dst, porta dst)`
  - UDP: 8 byte header (src, dst, len, checksum complemento a 1 su 16 bit), no handshake, no stato, no congestione
- **Trasferimento Affidabile (rdt)**
  - `rdt 1.0` (perfetto) → `2.0` (errori: checksum + ACK/NAK, stop-and-wait) → `2.1` (seq 0/1 per ACK/NAK corrotti) → `2.2` (solo ACK con seq) → `3.0` (perdite: timer)
  - Pipelining: **Go-Back-N** (ACK cumulativi, 1 timer, ritrasmette da `n` in poi, rcv scarta fuori ordine) ≠ **Selective Repeat** (ACK individuali, $N$ timer, rcv bufferizza, finestra $W \le 2^{k-1}$ `[INT]`)
- **TCP: Struttura, Affidabilità & Connessione**
  - Flusso byte affidabile, full-duplex, MSS, seq = 1° byte segmento, ACK = prossimo byte atteso (cumulativo)
  - **Fast Retransmit**: 3 ACK duplicati → ritrasmette subito senza aspettare timeout
  - **Controllo di flusso**: ricevente annuncia `rwnd` → mittente limita byte in volo $\le \text{rwnd}$
  - **3-way handshake**: `SYN(seq=x)` → `SYNACK(seq=y, ack=x+1)` → `ACK(ack=y+1)` (evita half-open)
  - **Chiusura**: `FIN` → `ACK` → `FIN` → `ACK` + `TIMED_WAIT` ($2 \times \text{MSL}$)
- **Controllo di Congestione TCP & QUIC**
  - **Slow Start**: `cwnd = 1 MSS`, raddoppia ogni RTT (+1 MSS/ACK) finché `cwnd > ssthresh`
  - **Congestion Avoidance**: lineare (+1 MSS/RTT) → perdita da **Timeout** (`ssthresh = cwnd/2`, `cwnd = 1`, Slow Start) vs **3 dupACK** (`ssthresh = cwnd/2`, `cwnd = ssthresh+3`, Fast Recovery → Reno)
  - Varianti: **CUBIC** (default Linux, curva cubica verso $W_{max}$), **Delay-based / BBR** (usa $RTT_{min}$), **ECN** (network-assisted, bit IP ToS + TCP ECE)
  - **QUIC (HTTP/3)**: su UDP, 1 solo handshake (trasporto+TLS), stream multipli indipendenti (no HOL blocking)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Valore | Note |
|---|---|---|
| Utilizzazione Stop-and-Wait ⚡ | $U_{sender} = \frac{L/R}{RTT + L/R}$ | Con pipeline $N$: $N \cdot U_{sender}$ |
| Finestra SR vs GBN ⚡ | SR: $W \le 2^{k-1}$ `[INT]` \| GBN: $W \le 2^k - 1$ | $k$ = bit numero sequenza |
| EstimatedRTT ⚡ | $(1-\alpha)\cdot EstRTT + \alpha \cdot SampleRTT$ | $\alpha = 0{,}125$ |
| DevRTT ⚡ | $(1-\beta)\cdot DevRTT + \beta \cdot \lvert SampleRTT - EstRTT \rvert$ | $\beta = 0{,}25$ |
| TimeoutInterval ⚡ | $EstimatedRTT + 4 \cdot DevRTT$ | Margine sicurezza |
| Throughput medio TCP ⚡ | $\approx \frac{3}{4}\frac{W}{RTT} \approx \frac{1{,}22 \cdot MSS}{RTT \cdot \sqrt{L}}$ | $L$ = prob. perdita (Mathis) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Go-Back-N vs Selective Repeat:**
  - GBN: ACK cumulativi, 1 solo timer, ricevente semplice (finestra 1), spreca banda su perdite.
  - SR: ACK individuali, $N$ timer, ricevente bufferizza (finestra $N$), ritrasmette solo il pacchetto perso.
- **Controllo di Flusso vs Controllo di Congestione:**
  - Flusso = protegge il **buffer del singolo ricevente** (`rwnd`).
  - Congestione = protegge la **rete condivisa** (`cwnd`); in volo $\le \min(cwnd, rwnd)$ `[INT]`.
- **TCP Tahoe vs TCP Reno:**
  - Su 3 ACK duplicati: Tahoe torna a `cwnd = 1 MSS`; Reno dimezza (`cwnd = ssthresh`) entrando in Fast Recovery.

### 4. 💡 Micro-Esempio Ancora
- **Stop-and-Wait:** $R = 1$ Gbps, $L = 8000$ bit ($L/R = 8\;\mu$s), $RTT = 30$ ms → $U_{sender} = 0{,}008 / 30{,}008 = \mathbf{0{,}00027}$ (0,027%!).
- **Telnet TCP:** A invia `Seq=42, ACK=79, 'C'` → B risponde `Seq=79, ACK=43, 'C'` → A invia `Seq=43, ACK=80`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ La checksum UDP fa somma in complemento a 1 con **wraparound del riporto** e poi inverte tutti i bit; NON garantisce rilevazione di tutti gli errori (es. 2 bit compensativi).
- ⚠️ In TCP `Seq` conta i **byte**, non i pacchetti; `ACK` indica il **prossimo byte atteso**.
- ⚠️ `SampleRTT` **ignora i segmenti ritrasmessi** (ambiguità su quale trasmissione ha generato l'ACK).
- ⚠️ `[DA VERIFICARE]` Automi rdt, dilemma SR e differenze Tahoe/Reno tra slide 121 e 125 da verificare sulle slide grafiche.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [02] Livello di applicazione, [05] Socket Programming.
- **Si collega a:** [10] Livello di rete Data Plane, [17] Esercizi numerici (Es. 9–11), [21] Esercizi Sereno Cap. 3.

---

## [10] Livello di rete: Data Plane

> **🎯 Idea Centrale:** Il data plane inoltra localmente i datagrammi IP nei router tramite longest prefix matching (o match+action SDN), gestendo indirizzamento CIDR, DHCP, NAT, frammentazione e IPv6.

### 1. 🧭 Mappa & Flusso Logico
- **Architettura Router**
  - Input port (fisico + link + lookup TCAM a velocità linea) → Switching fabric (memoria / bus / crossbar) → Output port (buffer + scheduling)
  - Coda in ingresso → **HOL blocking** | Coda in uscita → buffer overflow (tail drop / priority / RED-ECN)
  - Scheduling: FCFS | Priority | Round Robin | **WFQ** (banda garantita proporzionale a $w_i / \sum w_j$)
- **IPv4, CIDR & Sottoreti**
  - Best-effort (no garanzie); header 20 B (+ 20 B TCP = 40 B overhead), TTL (decrementato a ogni hop), checksum solo header
  - Sottorete = interfacce raggiungibili senza router; CIDR `a.b.c.d/x` → aggregazione rotte + **longest prefix matching**
- **DHCP (UDP 67/68) & NAT**
  - DHCP: `Discover` (bcast) → `Offer` → `Request` → `ACK` (assegna IP + mask + gateway + DNS)
  - NAT: mappa `(IP privato, porta) ↔ (IP pubblico NAT, nuova porta)` in tabella NAT; prefissi privati `10/8`, `172.16/12`, `192.168/16`
- **IPv6 & SDN / OpenFlow**
  - IPv6: indirizzi 128 bit, header fisso 40 B, **NO checksum**, **NO frammentazione nei router**, transizione via **tunneling** (IPv6 dentro IPv4)
  - OpenFlow (`match + action`): unifica router, switch, firewall e NAT via flow table programmate da controller SDN
  - Principi Internet: clessidra IP (*thin waist*) + argomento end-to-end (intelligenza ai bordi)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Valore | Note |
|---|---|---|
| Dimensionamento buffer ⚡ | $B = RTT \cdot C$ (RFC 3439) \| $B = \frac{RTT \cdot C}{\sqrt{N}}$ | Con $N$ flussi (fonte: Moodle, `unito_Chapter_4_v8.2.pdf`, p. 33) |
| Frammentazione IPv4 ⚡ | Payload max $= \lfloor(\text{MTU}-20)/8\rfloor \cdot 8$ | Offset in unità di **8 byte**; `MF=1` tranne ultimo (`MF=0`) |
| Indirizzi privati NAT ⚡ | `10.0.0.0/8` \| `172.16.0.0/12` \| `192.168.0.0/16` | Non instradabili su Internet |
| IPv4 vs IPv6 header | IPv4: 20 B (var), 32 bit IP \| IPv6: 40 B (fisso), 128 bit IP | IPv6 senza checksum e framm. |
| DHCP porte | Client: `UDP 68` \| Server: `UDP 67` | Broadcast `255.255.255.255` |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Data Plane vs Control Plane:**
  - Data plane = locale al router, hardware (ns), inoltra pacchetti (forwarding).
  - Control plane = globale, software (ms), calcola percorsi/tabelle (routing tradizionale o SDN).
- **IPv4 vs IPv6:**
  - IPv6 elimina checksum (già in L2/L4) e frammentazione nei router per velocizzare l'inoltro.
- **Pro vs Contro del NAT:**
  - Pro: risparmia IPv4, nasconde rete interna, cambio ISP facile.
  - Contro: viola principio end-to-end (tocca porte L4), complica **NAT traversal** (server dietro NAT).

### 4. 💡 Micro-Esempio Ancora
- **Frammentazione IPv4:** datagramma 4000 B (3980 B dati + 20 B header), $\text{MTU} = 1500$ B → max 1480 B dati/frammento:
  - Frag 1: len `1500`, offset `0`, `MF=1` | Frag 2: len `1500`, offset `185` ($1480/8$), `MF=1` | Frag 3: len `1040` ($1020+20$), offset `370` ($2960/8$), `MF=0`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Nella frammentazione IP l'offset è in **multipli di 8 byte** e i dati di ogni frammento (tranne l'ultimo) devono essere multipli di 8 byte; il riassemblaggio avviene **solo a destinazione**.
- ⚠️ Nel **longest prefix matching**, se due prefissi (`/20` e `/23`) fanno match, vince sempre quello con più bit (`/23`).
- ⚠️ `[DA VERIFICARE]` Tabella modelli di servizio (CBR/ABR/Intserv/Diffserv) e ordine righe flow table SDN sulle slide (formula buffer $RTT\cdot C/\sqrt{N}$ confermata in `unito_Chapter_4_v8.2.pdf`, p. 33).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [09] Livello di trasporto.
- **Si collega a:** [11] Livello di rete Control Plane, [16] Esercizi Cap. 4, [17] Esercizi numerici, [25] Esercizi Sereno Network Layer.

---

## [11] Livello di rete: Control Plane

> **🎯 Idea Centrale:** Il control plane calcola le tabelle di inoltro globalmente tramite algoritmi di routing (Link-State/Dijkstra, Distance-Vector/Bellman-Ford, OSPF, BGP) o un controller SDN centralizzato.

### 1. 🧭 Mappa & Flusso Logico
- **Algoritmi di Routing su Grafo $G=(N,E)$**
  - **Link-State (Dijkstra)**: vista globale via flooding → iterativo: aggiungi $w \notin N'$ con $D(w)$ minimo → aggiorna vicini $D(v) = \min(D(v), D(w)+c_{w,v})$ → $O(n^2)$ confronti, $O(n^2)$ messaggi; rischio **oscillazioni** se costi dipendono dal traffico
  - **Distance-Vector (Bellman-Ford)**: decentralizzato, asincrono → scambia DV solo coi vicini → $D_x(y) = \min_v \{c_{x,v} + D_v(y)\}$
  - DV: buone notizie veloci ≠ cattive notizie lente (**count-to-infinity**; difesa classica: poisoned reverse `[INT]`)
- **Routing Gerarchico: AS, OSPF & BGP**
  - **Intra-AS (OSPF, RFC 2328)**: Link-State, flooding diretto su IP (no TCP/UDP), autenticato; gerarchico (aree + backbone + ABR)
  - **Inter-AS (BGP)**: path-vector su TCP semi-permanente; **eBGP** (tra AS) + **iBGP** (dentro AS)
  - Messaggi BGP: `OPEN` | `UPDATE` | `KEEPALIVE` | `NOTIFICATION` | Attributi: `AS-PATH`, `NEXT-HOP`
  - Scelta rotta BGP: 1) Local preference (policy) → 2) `AS-PATH` più corto → 3) `NEXT-HOP` più vicino (**hot potato**) → 4) altri criteri
- **SDN, ICMP & Gestione di Rete**
  - **SDN**: switch data plane + controller (southbound API OpenFlow, northbound API REST/Intent) + app di controllo (es. ODL, ONOS, Google Orion)
  - **ICMP** (sopra IP): `8/0` Echo Req, `0/0` Echo Rep (ping), `11/0` TTL expired, `3/3` Port unreachable (stop di traceroute)
  - **Gestione**: CLI | **SNMP/MIB** (Get/Set/Response/Trap) | **NETCONF/YANG** (XML su TLS, atomic-commit, `<edit-config>`, `<lock>`)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Valore | Note |
|---|---|---|
| Dijkstra (LS) ⚡ | $D(v) = \min(D(v), D(w) + c_{w,v})$ | $O(n^2)$ (o $O(n\log n)$), $O(n^2)$ msg |
| Bellman-Ford (DV) ⚡ | $D_x(y) = \min_v \{c_{x,v} + D_v(y)\}$ | Iterativo, distribuito, asincrono |
| Codici ICMP ⚡ | `8/0` Echo Req \| `0/0` Echo Rep \| `11/0` TTL=0 \| `3/3` Port Unreach | Traceroute: UDP con TTL=1,2,… fino a `3/3` |
| Messaggi OpenFlow | Ctrl→Sw: `features`, `configure`, `modify-state`, `packet-out` | Sw→Ctrl: `packet-in`, `flow-removed`, `port status` |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Link-State (LS) vs Distance-Vector (DV):**
  - LS: vista globale, $O(n^2)$ messaggi, robusto a errori (ogni router calcola la propria tabella), possibili oscillazioni.
  - DV: solo vicini, convergenza variabile, **count-to-infinity**, poco robusto (un router guasto propaga errori / black-holing).
- **Intra-AS (OSPF) vs Inter-AS (BGP):**
  - Intra-AS = unico amministratore, conta la **prestazione** (costo minimo).
  - Inter-AS = molti amministratori, domina la **policy** (es. no traffico di transito tra altri ISP).

### 4. 💡 Micro-Esempio Ancora
- **Hot Potato Routing (BGP):** router `2d` in AS2 impara via iBGP che `X` è raggiungibile via `2a` o `2c`. Sceglie il gateway con **minimo costo OSPF interno**, anche se ha un `AS-PATH` esterno più lungo.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ OSPF viaggia **direttamente su IP** (non su TCP/UDP); BGP invece usa **TCP**; SNMP usa UDP; NETCONF usa TLS/TCP.
- ⚠️ Un ISP non annuncia a un altro ISP una rotta appresa da un terzo ISP se nessuno dei due è suo cliente (evita traffico di transito gratuito).
- ⚠️ `[DA VERIFICARE]` Costi del primo esempio Dijkstra, secondo esempio slide 28, calcolo DV di `c` a $t=1$ e tabelle slide 120–121 sulle figure PDF.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [10] Livello di rete Data Plane.
- **Si collega a:** [16] Esercizi Cap. 4 (Es. 7), [17] Esercizi numerici (Es. 14–16), [25] Esercizi Sereno Network Layer.

---

## [12] Esercizi Sereno (Cap. 1 e 2)

> **🎯 Idea Centrale:** Ricettario operativo sugli esercizi del docente (Sereno) per ritardi store-and-forward, throughput, commutazione pacchetto/circuito, HTTP, cache, DNS e SMTP.

### 1. 🧭 Ricettario Cap. 1: Ritardi, Store-and-Forward & Pipeline
- **Tipo 1 — File in volo (Francia-USA):** "Ultimo bit esce quando primo bit arriva" → $d_{trans} = d_{prop} \Rightarrow \frac{L}{C} = \frac{d}{s} \Rightarrow L = C \cdot \frac{d}{s}$ (converti bit → Byte dividendo per 8).
- **Tipo 2 — Catena store-and-forward con $n$ pacchetti:**
  1. Calcola $d_{trans}$ e $d_{prop}$ su ogni link (ricorda: payload + header, in bit!).
  2. Calcola $T_1$ = tempo del 1° pacchetto lungo tutta la catena (somma di $d_{trans} + d_{prop} + d_{proc}$).
  3. Se c'è un link collo di bottiglia $C_{min}$ (es. ultimo link $C_3$): ogni pacchetto successivo esce dopo $L/C_{min} \Rightarrow T_n = T_1 + (n-1)\cdot L/C_{min}$.
- **Verifica & Trappola:** ⚠️ Es. 10 Cap. 1: `[INT, DA VERIFICARE con il docente]` il PDF somma le trasmissioni sui 2 canali senza sovrapposizione (157 ms, modello messaggio unico), mentre con pacchetti in pipeline sarebbe 93 ms. ⚠️ Es. 3: formula compatta PDF omette $d_{proc,Z}$ (171,01 vs 171,07 ms).

### 2. 📐 Ricettario Cap. 1: Throughput & Binomiale (Circuit vs Packet)
- **Tipo 3 — Throughput con flussi interferenti:**
  1. Per ogni link sul percorso condiviso da $k$ flussi, calcola quota $C/k$.
  2. Il throughput del flusso è il **minimo** tra tutte le quote lungo il percorso (collo di bottiglia).
- **Tipo 4 — Circuit vs Packet (Binomiale):**
  1. Circuit switching: $N_{max} = \lfloor C / r_{utente} \rfloor$.
  2. Packet switching con $M$ utenti e prob. attivo $p$: $P(\text{esattamente } n) = \binom{M}{n} p^n (1-p)^{M-n}$.
  3. $P(\text{al più } n) = \sum_{i=0}^n P(i)$ | $P(\text{almeno } n) = 1 - \sum_{i=0}^{n-1} P(i)$.
- **Verifica & Trappola:** ⚠️ Es. 6 Cap. 1: il PDF ha un refuso nei coefficienti (`120` invece di `100`) e confonde "almeno $n$" con la somma di "al più $n$" `[INT]`.

### 3. ⚖️ Ricettario Cap. 2: HTTP (Seriale, Persistente, Parallelo su Link Condiviso)
- **Tipo 5 — Tempo recupero 1 HTML + $M$ oggetti:**
  1. Calcola $RTT = 2d/s$, $T_H = L_H/C$, $T_O = L_O/C$.
  2. **Non persistente seriale:** $(2 + 2M)RTT + T_H + M T_O$.
  3. **Persistente seriale:** $(2 + M)RTT + T_H + M T_O$.
  4. **Parallele su link condiviso con $K$ flussi interferenti:**
     - HTML: rate $= C/(K+1)$.
     - $M$ oggetti in parallelo: rate per oggetto $= C/(K+M)$ → $T_{tot} = (2RTT + T_H) + (2RTT + T_O')$.
- **Verifica & Trappola:** ⚠️ Il parallelismo NON aiuta su link dedicato senza altri flussi (Es. 4: banda già satura), ma aiuta molto su link condiviso con altri flussi (Es. 6: da 49,95 s a 12,6 s) perché ruba più quota!

### 4. 💡 Ricettario Cap. 2: Proxy/Cache, DNS, SMTP & P2P Centralizzato
- **Tipo 6 — Proxy con cache (hit rate $P$, miss $Q=1-P$):** $T = P\cdot T_{hit} + Q\cdot T_{miss}$ (con $T_{hit} = l/C + L/C$, $T_{miss} = l/C + l/c + L/c + L/C$).
- **Tipo 7 — DNS & HTTP header:** `A` (IP), `NS` (auth), `CNAME` (alias), `MX` (mail); in risposta HTTP leggi `200 OK`, `Date`, `Last-Modified`, `Content-Length`, `Connection: Keep-Alive`.
- **Tipo 8 — P2P centralizzato (Napster) `[INT]`:** `register(D)` → `search(A→Server)` → risposta IP di D → `get(A→D)` diretto.

### 5. ⚠️ Trappole Comuni (Sereno Cap. 1–2)
- ⚠️ Es. 2 Cap. 1: livelli App e Trasporto si eseguono solo negli **2 end system**; Rete e Link in $2 + \text{n° router}$.
- ⚠️ Es. 5 Cap. 2: il PDF scrive $T_2 = 8{,}08$ ms ma la somma corretta è $8{,}8088$ ms `[INT]`.
- ⚠️ `[DA VERIFICARE]` Molti esercizi (Cap. 1 Es. 4,7,8,9,10; Cap. 2 Es. 1,7,8,9) dipendono da figure sul PDF.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [01] Introduzione alle reti, [02] Livello di applicazione.
- **Si collega a:** [08] Esercizi Cap. 2, [17] Esercizi numerici stile esame.

---

## [13] Controllo degli accessi

> **🎯 Idea Centrale:** Dopo l'autenticazione, il controllo degli accessi applica una policy (DAC, MAC, RBAC, ABAC) tramite matrice degli accessi, permessi UNIX/ACL POSIX o SELinux.

### 1. 🧭 Mappa & Flusso Logico
- **Fondamenti & Rappresentazione**
  - AuthN (chi sei) → Access Control (cosa puoi fare, secondo policy) → Audit (log decisioni)
  - **Matrice degli accessi** (soggetti × oggetti) → memorizzata per colonne (**ACL**, sull'oggetto) o per righe (**Capability**, sul soggetto)
  - **Least Privilege**: ogni soggetto ha solo i diritti strettamente necessari
- **Permessi UNIX & Linux**
  - 9 bit (`u`, `g`, `o` × `r=4, w=2, x=1`): si applica **solo la prima classe che corrisponde**!
  - Directory: `r` = `ls`, `x` = attraversa/accedi per nome, `w` = crea/cancella file (anche se file è read-only!)
  - **Setuid (`s`)**: esegue con `euser` del proprietario (es. `/usr/bin/passwd` su `/etc/shadow`) → rischio bug root → alternativa: **Linux capabilities**
  - **Sticky bit (`t`)**: su directory (es. `/tmp`), solo owner del file, owner dir o root può cancellare
  - **ACL POSIX** (`setfacl`/`getfacl`, segno `+` in `ls -l`): ordine `user::` → named user → group/named group → `other::`; `mask::` limita il max di named user e gruppi
- **Modelli di Controllo**
  - **DAC**: decide il proprietario (`chmod`, ACL, cloud) → vulnerabile a copia file e malware dell'utente
  - **MAC**: impone l'amministratore via clearance/label → **Bell-LaPadula** (riservatezza: *no read up, no write down*); Linux: **SELinux** / AppArmor (limita anche root)
  - **RBAC**: permessi assegnati ai **ruoli** + *separation of duties* (evita conflitti)
  - **ABAC**: decide su **attributi** di soggetto, oggetto e ambiente (es. dipartimento, ora)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Modello / Concetto | Chi decide / Meccanismo | Esempi / Note |
|---|---|---|
| DAC ⚡ | Proprietario dell'oggetto | Bit UNIX, ACL POSIX, Google Drive |
| MAC ⚡ | Amministratore (label/clearance) | Bell-LaPadula (NRU/NWD), SELinux, AppArmor |
| RBAC ⚡ | Amministratore (ruoli) | Kubernetes, ruoli cloud, Separation of Duties |
| ABAC ⚡ | Amministratore (attributi + contesto) | Policy cloud su tag, ora, dipartimento |
| Ottale UNIX ⚡ | `r=4`, `w=2`, `x=1` | `600` = `rw-------` \| `755` = `rwxr-xr-x` |
| Errori comuni | `chmod 777`, privilege creep, account condivisi, usare root sempre | Violano least privilege e audit |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **ACL vs Capability List:**
  - SE devi sapere/revocare "chi accede a questo file?" → USA **ACL** (colonna).
  - SE devi sapere/revocare "a cosa accede questo utente?" → USA **Capability** (riga, es. link condiviso).
- **DAC vs MAC:**
  - DAC fallisce se un programma malevolo gira come `user2` (può copiare `report.txt` in `/tmp` e fare `chmod o+r`).
  - MAC (SELinux) blocca l'accesso anche se il processo è compromesso (o gira come `root`).

### 4. 💡 Micro-Esempio Ancora
- **Trappola `mask::` in ACL POSIX:** `user4` ha `rw-` via `setfacl`. Poi si esegue `chmod g=r report.txt`: con ACL attiva, `chmod g=...` modifica **`mask::`** (non `group::`) → `mask::r--` → permesso effettivo di `user4` diventa `#effective:r--`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ **Prima corrispondenza UNIX:** su un file `----r-----`, il proprietario NON può leggerlo anche se è nel gruppo!
- ⚠️ **Cancellare un file** in Linux dipende dal permesso `w` sulla **directory**, non sul file (salvo **sticky bit `t`**).
- ⚠️ `chmod 600` su un file con ACL azzera `mask::---`, tagliando fuori tutti i named user/group.
- ⚠️ Matrice degli accessi (`04_access_control-handout.pdf`, p. 4) e ruoli RBAC (p. 24: `accountant` `write budget` in conflitto con `auditor` `read budget, read reports`; `analyst` `read/write reports`) verificati sul PDF.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [03] Principi di sicurezza, [07] Autenticazione utenti.
- **Si collega a:** [23] Sicurezza operativa (hardening, least privilege).

---

## [14] PKI e Certificati Digitali

> **🎯 Idea Centrale:** La PKI lega un nome a una chiave pubblica tramite certificati X.509 firmati da una catena di CA fino a un trust anchor, gestendo revoca, rinnovo automatico (ACME) e trasparenza (CT).

### 1. 🧭 Mappa & Flusso Logico
- **Problema & Catena di Fiducia**
  - Chiave pubblica senza nome → vulnerabile a **MITM** → soluzione: **Certificato X.509** firmato da CA
  - **Root CA** (autofirmata, offline, nel *trust store* del client) → firma **Intermediate CA** (online) → firma **Certificato Server**
  - Verifica catena: `issuer` di livello $i$ = `subject` di livello $i+1$ fino al **trust anchor** nello store
- **Formato X.509 (RFC 5280) & Validazione**
  - Campi: Serial Number, Signature Alg, Issuer, Validity (`Not Before`/`Not After`), Subject, Public Key, Signature
  - Estensioni chiave: `SAN` (nomi DNS), `Key Usage` (critical), `Extended Key Usage`, `Basic Constraints` (`CA:FALSE`, critical), `AIA`
  - 4 Controlli client (1 fallito ⇒ rifiuto): 1) Catena → trust anchor | 2) Validità temporale | 3) `SAN` = hostname | 4) `EKU` corretto
- **Revoca & Durata**
  - **CRL**: lista firmata di seriali revocati pubblicata dalla CA (pesante, aggiornata ogni 24h–7gg)
  - **OCSP**: query online per 1 seriale (`good`/`revoked`/`unknown`) → problemi privacy e latenza (+100 ms) → **OCSP Stapling** (lo porta il server nel TLS)
  - Browser oggi: Firefox **CRLite** (tutte le revoche ogni 12h) | Chrome **CRLSets** (sottoinsieme)
  - Durata max ridotta: 398 gg → 200 gg (mar 2026) → 100 gg (mar 2027) → 47 gg (mar 2029); short-lived $\le 7$ gg senza revoca
- **ACME & Certificate Transparency (CT)**
  - **ACME** (RFC 8555, Let's Encrypt): rinnovo automatico via challenge **HTTP-01** (`/.well-known/acme-challenge/t`) o **DNS-01**
  - Attacco validazione: **BGP hijack** → difesa: **validazione multi-prospettiva** ($\ge 3$ punti remoti, $\ge 500$ km)
  - CA compromessa (es. **DigiNotar 2011**) → **CT** (RFC 6962): log pubblici append-only (alberi Merkle) emettono $\ge 2$ **SCT** nel certificato → i **monitor** rilevano certificati fraudolenti

### 2. 📐 Formule, Complessità & Parametri Chiave
| Controllo / Meccanismo | Campo / Standard | Errore / Dettaglio |
|---|---|---|
| Catena / Validità ⚡ | `Issuer`, Firma / `Not Before–After` | `unable to get local issuer` / `expired` |
| Hostname / Uso ⚡ | `SAN` / `Extended Key Usage` | `hostname mismatch` / `unsuitable purpose` |
| CRL vs OCSP vs Stapling | Lista CA vs Query live vs In TLS | Let's Encrypt ha spento OCSP (ago 2025) |
| ACME (RFC 8555) | `HTTP-01` o `DNS-01` | Difeso da multi-perspective validation |
| CT (RFC 6962) | Log Merkle + $\ge 2$ **SCT** | Richiesto da Chrome e Safari |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Root CA vs Intermediate CA:**
  - Root sta **offline** (se rubata serve aggiornare tutti i trust store); Intermediate sta **online** (se compromessa, la Root la revoca senza toccare i trust store).
- **OCSP vs OCSP Stapling:**
  - OCSP rivela alla CA quali siti visiti e aggiunge latenza; Stapling fa allegare lo stato firmato dal server stesso durante TLS (zero leak privacy, zero RTT extra).

### 4. 💡 Micro-Esempio Ancora
- **Catena `www.unito.it`:** Cert 0 (`CN=www.unito.it`, issuer `WE1`, 90 giorni, ECDSA-SHA256) → Cert 1 (`WE1`, issuer `GTS Root R4`) → `GTS Root R4` (nel trust store). Contiene 2 SCT (Google Argon + Cloudflare Nimbus).

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Una **Root CA autofirmata** NON è fidata grazie alla sua firma, ma **solo perché è preinstallata nel trust store**.
- ⚠️ Un'estensione marcata **`critical`** che il client non riconosce impone il **rifiuto obbligatorio** del certificato.
- ⚠️ `curl` di default **non controlla la revoca** (accetta `revoked.badssl.com` finché non passi `--crlfile`).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [06] Fondamenti crittografici (chiave pubblica, firma, hash).
- **Si collega a:** [15] TLS e HTTPS, [17] Esercizi numerici (Es. 18 RSA).

---

## [15] TLS (Transport Layer Security)

> **🎯 Idea Centrale:** TLS protegge le connessioni TCP (es. HTTPS su porta 443) con cifratura AEAD, integrità e autenticazione del server tramite handshake crittografico (2 RTT in TLS 1.2, 1 RTT in TLS 1.3).

### 1. 🧭 Mappa & Flusso Logico
- **Architettura & Record Protocol**
  - Sopra TCP (HTTPS `443`, IMAPS `993`, SMTPS `465`, DoT `853`); QUIC usa handshake TLS 1.3 su UDP `443`
  - Versioni ammesse: **TLS 1.2** e **TLS 1.3** (SSL 2/3, TLS 1.0/1.1 vietati)
  - Record: frammenti max **16 KB** → header 5 B in chiaro (tipo, versione, len) + payload cifrato **AEAD** (es. AES-GCM, ChaCha20-Poly1305) + tag 16 B
  - **Sequence number**: implicito (non trasmesso), entra nel nonce → rileva rimozione/riordino; chiusura con `close_notify`
- **Handshake TLS 1.2 (2 RTT)**
  - Volo 1: `ClientHello` (random, suite, SNI) → `ServerHello`, `Certificate` (**in chiaro**), `ServerKeyExchange` (DH firmato), `ServerHelloDone`
  - Volo 2: `ClientKeyExchange`, `ChangeCipherSpec`, `Finished` → `ChangeCipherSpec`, `Finished` → Dati HTTP
  - `Finished` = MAC su tutti i messaggi handshake → rileva manomissione di `ClientHello`
- **Handshake TLS 1.3 (1 RTT)**
  - Volo 1: `ClientHello` (+ **key share** DH, es. `X25519MLKEM768` post-quantum) → `ServerHello` (+ key share) + **[cifrati]** `EncryptedExtensions`, `Certificate`, `CertificateVerify` (firma), `Finished`
  - Volo 2: client invia `Finished` + **subito dati HTTP** (1 solo RTT!)
- **Forward Secrecy, 0-RTT & Attacchi**
  - **ECDHE** (chiavi effimere cancellate dopo handshake) ⇒ **Forward Secrecy** ≠ scambio **RSA** (se rubi $P_{RS}$ dopo, decifri tutto il passato; rimosso in 1.3, vietato in 1.2)
  - **Session Ticket / PSK** → **0-RTT (Early Data)**: dati nel 1° volo, **NO forward secrecy** e rischio **replay** → solo per GET idempotenti o rifiuto `425 Too Early`
  - **SNI** (nome sito in chiaro nel ClientHello) → **ECH** (cifra ClientHello con chiave da record DNS `HTTPS`)
  - Attacchi storici: **POODLE** (downgrade a SSL 3.0 → difesa: no fallback + sentinel `DOWNGRD` nel random) | **Heartbleed** (bug OpenSSL heartbeat: legge 64 KB di RAM incluse chiavi private)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Caratteristica | TLS 1.2 | TLS 1.3 |
|---|---|---|
| RTT prima dei dati ⚡ | **2 RTT** | **1 RTT** (o 0-RTT con PSK) |
| Certificato server ⚡ | **In chiaro** | **Cifrato** |
| Scambio chiavi | ECDHE (RSA/DHE vietati) | ECDHE, DHE o ibrido post-quantum |
| Protezione record | AEAD o CBC+HMAC | **Solo AEAD** |
| Nome cipher suite | 4 parti (kex, sign, aead, hash) | 2 parti (aead, hash) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Scambio chiavi RSA vs ECDHE:**
  - RSA: client cifra pre-master secret con $P_{US}$ → NO forward secrecy (registra oggi, decifra domani).
  - ECDHE: $P_{RS}$ serve **solo a firmare** il valore DH effimero → SÌ forward secrecy.
- **0-RTT (Early Data) vs 1-RTT:**
  - SE richiesta è non idempotente (es. pagamento, POST) → **VIETATO 0-RTT** (rischio replay).
  - SE richiesta è sicura da ripetere (es. GET statica) → 0-RTT accettabile.

### 4. 💡 Micro-Esempio Ancora
- **Header Record TLS:** `17 03 03 00 4b` → `0x17` (23 = Application Data), `0x0303` (versione compatibilità TLS 1.2), `0x004b` = 75 byte (58 B dati + 1 B tipo reale + 16 B tag AEAD).

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ In TLS 1.3 `ChangeCipherSpec` non attiva nulla: esiste solo per compatibilità con vecchi middlebox.
- ⚠️ Senza **SNI**, un server che ospita più domini sullo stesso IP non sa quale certificato inviare → `handshake failure`.
- ⚠️ **Heartbleed** NON era un difetto del protocollo TLS, ma un bug di implementazione (mancato controllo lunghezza in OpenSSL 1.0.1–1.0.1f).
- ⚠️ `[DA VERIFICARE]` Schemi dei messaggi ricostruiti dalle didascalie delle slide animate; verificare sul PDF.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [06] Fondamenti crittografici, [14] PKI e certificati.
- **Si collega a:** [17] Esercizi numerici (Es. 17 latenza TLS 1.2 vs 1.3), [20] SSH.

---

## [16] Esercizi Cap. 4 (Livello di Rete)

> **🎯 Idea Centrale:** Ricettario operativo per circuiti virtuali, Longest Prefix Match, subnetting VLSM/uguale, aggregazione CIDR, tabelle NAT e Dijkstra.

### 1. 🧭 Ricettario: Circuiti Virtuali (VC) & Longest Prefix Match
- **Tipo 1 — Circuiti Virtuali (VC):**
  1. VC-ID globale su $b$ bit → max $2^b$ VC attivi in tutta la rete.
  2. VC-ID locale per link → ogni switch traduce `VC_in → VC_out` in tabella; con $k$ link e $m$ VC liberi ciascuno ⇒ $m^k$ combinazioni (es. $2^4 = 16$).
- **Tipo 2 — Longest Prefix Match:**
  1. Converti in binario gli ottetti rilevanti dell'IP destinazione.
  2. Confronta dall'alto verso il basso con ogni prefisso della tabella.
  3. Se più prefissi fanno match, scegli quello con **più bit**; se nessuno fa match, usa `otherwise` (`0.0.0.0/0`).

### 2. 📐 Ricettario: Subnetting CIDR (VLSM & Sottoreti Uguali)
- **Tipo 3 — VLSM (sottoreti diseguali, es. 90, 60, 12 host su `/24`):**
  1. Ordina le sottoreti dalla **più grande alla più piccola**.
  2. Per $H$ host utili trova $h = \lceil \log_2(H + 2) \rceil$ (riserva rete + broadcast) → prefisso `/(32 - h)`.
  3. Assegna blocchi contigui allineati a potenze di 2:
     - 90 host → $h=7$ (`/25`, 128 ind): `.0/25` (`.0–.127`)
     - 60 host → $h=6$ (`/26`, 64 ind): `.128/26` (`.128–.191`)
     - 12 host → $h=4$ (`/28`, 16 ind): `.192/28` (`.192–.207`)
- **Tipo 4 — $K$ sottoreti uguali da blocco `/p`:**
  1. Prendi in prestito $s = \lceil \log_2 K \rceil$ bit → nuovo prefisso `/(p + s)`.
  2. Passo nell'ottetto interessato $= 2^{\text{bit host residui nell'ottetto}}$ (es. `/25` in 4 `/27`: passo 32 → `.64`, `.96`, `.128`, `.160`).

### 3. ⚖️ Ricettario: Aggregazione CIDR (Supernetting)
- **Tipo 5 — Blocco minimo per intervallo (es. `172.168.0.0` – `172.171.255.255`):**
  1. Scrivi in binario l'ottetto dove l'intervallo varia: `168 = 10101000`, `171 = 10101011`.
  2. Conta i bit comuni dall'inizio: $8 + 6 = 14 \Rightarrow$ **`172.168.0.0/14`** (`255.252.0.0`).
  3. Reti di classe B (`/16`) contenute: $2^{16-14} = 4$ (`.168`–`.171`).

### 4. 💡 Ricettario: Tabella NAT & Dijkstra
- **Tipo 6 — Tabella NAT:** associa `(IP_WAN, porta_WAN)` ↔ `(IP_LAN, porta_LAN)` univocamente (es. porte 4000, 4001…). Al ritorno, il router sostituisce `IP_dst`/`porta_dst` e ricalcola checksum IP+TCP.
- **Tipo 7 — Dijkstra:** inizializza $N'=\{t\}$, $D(v)=c(t,v)$; a ogni passo scegli $w \notin N'$ con $D(w)$ minimo, aggiorna $D(v)=\min(D(v), D(w)+c(w,v))$, risali $p(v)$ per trovare il **next-hop** in tabella di inoltro.

### 5. ⚠️ Trappole Comuni Cap. 4
- ⚠️ Nel VLSM dimenticare il `+2` (indirizzo di rete e broadcast) o partire dalla sottorete più piccola causando disallineamenti.
- ⚠️ Nella tabella di inoltro da Dijkstra, il next-hop è sempre un **vicino diretto** della sorgente, non il predecessore finale $p(z)$!

### 6. 🔗 Collegamenti
- **Prerequisiti:** [10] Livello di rete Data Plane, [11] Livello di rete Control Plane.
- **Si collega a:** [17] Esercizi numerici stile esame, [25] Esercizi Sereno Network Layer.

---

## [17] Esercizi Numerici Stile Esame

> **🎯 Idea Centrale:** Raccolta operativa dei 20 schemi numerici d'esame (ritardi, HTTP/DNS/cache/P2P, TCP RTT/AIMD/finestre, CIDR/frammentazione/NAT, Dijkstra/DV/BGP, RSA e TLS).

### 1. 🧭 Ricettario: Cap. 1–2 (Ritardi, HTTP, Cache, P2P)
- **Es. 1–4 (Cap. 1):** Prodotto banda-ritardo $L = C \cdot d/v$; pipeline store-and-forward $T_{tot} = t_1 + \tau_1 + (n_1 t_1 + t_2) + \tau_2$; fair-share throughput $= \min_i(C_i / k_i)$; binomiale $P(X>C/r)$.
- **Es. 5–8 (Cap. 2):** HTTP non persistente seriale/parallelo vs persistente; DNS iterativo = somma di tutti gli RTT (hit = solo $RTT_{local}$); Cache $\rho = (1-P)\lambda L/R$, $d_{acc} = (L/R)/(1-\rho)$; $D_{CS}$ vs $D_{P2P}$.

### 2. 📐 Ricettario: Cap. 3 (TCP RTT, AIMD, Finestre GBN/SR)
- **Es. 9 (TCP Timeout):** $\text{EstRTT}\sb 1 = 0{,}875\cdot\text{EstRTT}\sb 0 + 0{,}125\cdot\text{SampleRTT}\sb 1$; $\text{DevRTT}\sb 1 = 0{,}75\cdot\text{DevRTT}\sb 0 + 0{,}25\cdot|\text{SampleRTT}\sb 1 - \text{EstRTT}\sb 1|$; $\text{Timeout} = \text{EstRTT} + 4\cdot\text{DevRTT}$.
- **Es. 10 (AIMD / Mathis):** $W_{medio} = \frac{3}{4}W$; $\text{Throughput}\sb {medio} = \frac{W_{medio}\cdot MSS}{RTT}$; pacchetti/ciclo $\approx \frac{3}{8}W^2 \Rightarrow L \approx \frac{1}{\frac{3}{8}W^2}$.
- **Es. 11 (Finestre su $k$ bit):** GBN $W_S \le 2^k - 1$; SR $W_S \le 2^{k-1}$ (se $W_S > 2^{k-1}$ e tutti gli ACK si perdono, il ricevitore scambia una ritrasmissione per un pacchetto nuovo).

### 3. ⚖️ Ricettario: Cap. 4–5 (CIDR, Frammentazione, Dijkstra, DV, BGP, NAT)
- **Es. 12–14 (Data Plane):** VLSM in ordine decrescente; LPM in binario; Frammentazione IPv4: payload max $= \lfloor(\text{MTU}-20)/8\rfloor\cdot 8$, offset $= \text{byte inizio}/8$, `MF=1` tranne ultimo (`MF=0`).
- **Es. 15–16, 19–20 (Control Plane & NAT):** Dijkstra con tabella passo-passo; DV count-to-infinity ($c(X,Y): 4 \to 60$, $Y$ sceglie $1+5=6$ via $Z$) risolto da **Poisoned Reverse** ($D_Z(X)=\infty$ verso $Y$); BGP supernetting + multihoming (`/22` + `/24` più specifica); NAT: max $\sim 64.512$ connessioni verso lo **stesso** endpoint (5-tupla permette riuso porte verso server diversi).

### 4. 💡 Ricettario: Sicurezza (RSA & Latenza TLS 1.2 vs 1.3)
- **Es. 17 (Latenza TLS):**
  - TLS 1.2 Full: $1\text{ RTT (TCP)} + 2\text{ RTT (TLS)} = 3\text{ RTT}$.
  - TLS 1.3 Standard: $1\text{ RTT (TCP)} + 1\text{ RTT (TLS)} = 2\text{ RTT}$.
  - TLS 1.3 0-RTT (PSK): $1\text{ RTT (TCP)} + 0\text{ RTT (TLS)} = 1\text{ RTT}$.
- **Es. 18 (RSA a mano):** $n = p\cdot q$, $\phi(n) = (p-1)(q-1)$, scegli $e$ coprimo con $\phi(n)$, trova $d$ con $e\cdot d \equiv 1 \pmod{\phi(n)}$; cifra $c = m^e \bmod n$; decifra $m = c^d \bmod n$ (usa elevamento a quadrati successivi).

### 5. ⚠️ Trappole Comuni Esercizi Numerici
- ⚠️ In `DevRTT_1` usa **`EstimatedRTT_1` appena aggiornato** (non `EstimatedRTT_0`).
- ⚠️ In TLS ricorda di sommare **1 RTT di TCP** prima dell'handshake TLS se la domanda chiede la latenza totale da zero.

### 6. 🔗 Collegamenti
- **Prerequisiti:** Tutti i capitoli 01–16.
- **Si collega a:** [21] Esercizi Sereno Cap. 3 & Link Layer, [25] Esercizi Sereno Network Layer.

---

## [18] Livello di collegamento e LAN

> **🎯 Idea Centrale:** Il livello di collegamento trasferisce frame tra nodi fisicamente adiacenti tramite rilevazione errori (CRC), accesso multiplo (ALOHA, CSMA/CD), indirizzi MAC/ARP e switch auto-apprendenti.

### 1. 🧭 Mappa & Flusso Logico
- **Servizi & Rilevazione Errori (NIC)**
  - Servizi: framing, accesso al canale, consegna affidabile (wireless, non Ethernet), controllo flusso, error detection/correction, half/full-duplex
  - Parità 1D (rileva errori dispari) | Parità 2D (rileva 2–3 errori, **corregge 1 bit** all'incrocio riga/colonna)
  - **CRC** (aritmetica mod 2 = XOR): generatore $G$ ($r+1$ bit) → $R = \text{resto}(D\cdot 2^r / G)$ → trasmette $\langle D, R\rangle$ → ricevitore divide per $G$ (resto 0 = ok)
- **Protocolli di Accesso Multiplo (MAC)**
  - Partizionamento: **TDMA** (slot), **FDMA** (bande) → no collisioni, ma inefficienti a basso carico ($R/N$)
  - Accesso casuale: **Slotted ALOHA** (eff. max $1/e \approx 36{,}8\%$) | **Pure ALOHA** ($1/2e \approx 18{,}4\%$) | **CSMA** (ascolta prima, ma $\tau > 0$ causa collisioni) | **CSMA/CD** (ascolta mentre trasmette + jam 48 bit + binary exponential backoff)
  - Taking turns: **Polling** (master, SPOF) | **Token passing** (anello, perdita token)
- **Indirizzi MAC (48 bit), ARP, Ethernet & Switch**
  - MAC piatto 48 bit (24 OUI + 24 NIC; broadcast `FF-FF-FF-FF-FF-FF`) ≠ IP gerarchico 32 bit
  - **ARP**: query **broadcast** ("Chi ha IP X?") → reply **unicast** (MAC di X) → cache con TTL (~20 min)
  - Attraverso un router: **IP src/dst restano invariati**, **MAC src/dst cambiano a ogni hop**!
  - **Ethernet 802.3**: Preamble (8B) | Dst MAC (6B) | Src MAC (6B) | Type (2B) | Data (46–1500B) | CRC (4B); connectionless e unreliable
  - **Switch L2** (plug-and-play, trasparente, full-duplex = 0 collisioni): **self-learning** su `MAC_src` → **forwarding** (porta nota $y \neq x$), **filtering** (stessa porta $x$), **flooding** (sconosciuto o broadcast)
- **Sintesi "A day in the life of a web request"**
  - `DHCP` (IP, mask, gateway, DNS) → `ARP` (MAC del gateway) → `DNS` (IP di google.com) → `TCP 3-way handshake` → `HTTP GET/Reply`

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Valore | Note |
|---|---|---|
| Efficienza Slotted ALOHA ⚡ | $E(p) = Np(1-p)^{N-1}$, max per $p^*=1/N \to \frac{1}{e} \approx 36{,}8\%$ | Pure ALOHA: $\frac{1}{2e} \approx 18{,}4\%$ |
| Condizione CSMA/CD ⚡ | $T_{frame} = \frac{L_{min}}{R} \ge 2\tau_{max}$ | Frame min Ethernet: 64 B = 512 bit (+ 64 bit preambolo) |
| Backoff CSMA/CD ⚡ | $K \in \{0, \dots, 2^m - 1\}$ ($m \le 10$), attesa $K \cdot 512$ bit times | 10 Mbps: 1 bit time $= 0{,}1\;\mu$s |
| CRC ($r+1$ bit $G$) | Rileva tutti i 1-bit, dispari, e **burst $\le r$ bit** | Ethernet usa CRC-32 |
| Tipi Ethernet (`Type`) | `0x0800` IPv4 \| `0x0806` ARP \| `0x86DD` IPv6 | Demultiplexing L2→L3 |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Switch (L2) vs Router (L3):**
  - Switch: plug-and-play, self-learning su MAC piatti, topologia ad albero (STP), **propaga i broadcast** (ARP/DHCP).
  - Router: configurazione IP/subnet, algoritmi routing (OSPF/BGP), grafi arbitrari, **isola i domini di broadcast**.
- **TDMA/FDMA vs Accesso Casuale:**
  - Alto carico (tutti trasmettono) → TDMA/FDMA equi e senza collisioni.
  - Basso carico (1 nodo attivo) → Accesso casuale trasmette a piena banda $R$ (TDMA/FDMA solo $R/N$).

### 4. 💡 Micro-Esempio Ancora
- **Invio attraverso router $R$:** $A$ (`111.111.111.111`) → $B$ (`222.222.222.222`):
  - Hop 1 ($A \to R$): `MAC_src = A`, `MAC_dst = R_int1` | `IP_src = A`, `IP_dst = B`.
  - Hop 2 ($R \to B$): `MAC_src = R_int2`, `MAC_dst = B` | `IP_src = A`, `IP_dst = B` (IP invariati!).

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ ARP **non attraversa i router**: per raggiungere un host su un'altra sottorete, $A$ fa ARP per il **MAC del default gateway**, MAI per il MAC dell'host remoto.
- ⚠️ Lo switch impara guardando il **`MAC_src`** e inoltra/filtra guardando il **`MAC_dst`**.
- ⚠️ `[DA VERIFICARE]` Con il docente se VLAN (802.1Q) e MPLS (presente nell'eserciziario Botta cap. 5/6) rientrano nelle domande teoriche.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [10] Livello di rete Data Plane, [11] Livello di rete Control Plane.
- **Si collega a:** [19] Reti wireless e mobilità, [21] Esercizi Sereno Cap. 3 & Link Layer.

---

## [19] Reti Wireless e Mobilità

> **🎯 Idea Centrale:** I link wireless soffrono attenuazione, multipath e terminale nascosto (risolti da CDMA, CSMA/CA + RTS/CTS e 4 indirizzi MAC in 802.11), mentre la mobilità L3 usa Home/Visited Network e tunneling.

### 1. 🧭 Mappa & Flusso Logico
- **Fisica Wireless & CDMA**
  - Criticità: Path loss $\propto (f\cdot d)^2$ | Multipath (tempo di coerenza $T_c$) | SNR vs BER (**rate adaptation**: QAM256 → QAM16 → BPSK) | **Hidden terminal** ($A$ e $C$ non si sentono, collidono su $B$)
  - **CDMA**: bit $d_i \in \{-1, +1\}$, codici ortogonali $\mathbf{c}^{(1)}\cdot\mathbf{c}^{(2)} = 0$ → codifica $Z_{i,m} = d_i c_m$ → decodifica $D_i = \frac{1}{M}\sum Z_{i,m} c_m$ (annulla interferenza)
- **Wi-Fi IEEE 802.11**
  - BSS (host + AP) | Scansione **passiva** (AP manda *Beacon*) ≠ **attiva** (host manda *Probe Request* → *Probe Response*) → *Association* → DHCP
  - **CSMA/CA** (no CD per potenza locale + hidden terminal): ascolta **DIFS** → se occupato, backoff congelato su busy → invia frame intero → ricevitore attende **SIFS** ($< \text{DIFS}$) → **ACK L2**
  - **RTS/CTS** (opzionale): mittente invia breve `RTS` → AP risponde `CTS` in **broadcast** → tutti (anche hidden terminal) stanno zitti per la durata prenotata
  - **Frame 802.11 (4 MAC)**: `Addr1` (ricevitore radio) | `Addr2` (trasmettitore radio) | `Addr3` (MAC router/host cablato) | `Addr4` (solo ad-hoc) → AP converte 802.11 ↔ Ethernet 802.3
  - Mobilità stessa subnet: stesso IP, switch aggiorna con self-learning | Power management: sleep fino al prossimo beacon (~100 ms)
- **Bluetooth & Mobilità Livello Rete (4G/5G, Mobile IP)**
  - Bluetooth (WPAN <10 m, 2.4 GHz): piconet master + max 7 client attivi (+ parked), polling + TDM (625 $\mu$s) + FDM FHSS (79 canali)
  - Mobilità L3: **Home Network** (HSS / Home Agent + IP permanente) ↔ **Visited Network** (MME / Foreign Agent + Care-of-Address)
  - **Indirect Routing**: corrispondente → Home GW → tunnel IP-in-IP → Visited GW → mobile (trasparente, ma **triangle routing**)
  - **Direct Routing**: corrispondente interroga HSS → invia diretto a Visited GW (no triangle routing, ma non trasparente)
  - **Impatto su TCP**: TCP scambia errori radio/handoff per congestione e dimezza `cwnd` → servono ACK L2 in 802.11

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Valore | Note |
|---|---|---|
| Path loss spazio libero | $\propto (f \cdot d)^2$ | Cresce con frequenza e distanza |
| Decodifica CDMA ⚡ | $D_i = \frac{1}{M}\sum_{m=1}^M Z_{i,m} c_m$ | Ortogonalità: $\sum c_m^{(1)} c_m^{(2)} = 0$ |
| Intervalli 802.11 ⚡ | $\text{SIFS} < \text{DIFS}$ | Garantisce priorità ad ACK e CTS |
| Indirizzi Frame 802.11 ⚡ | `Addr1`=dst radio, `Addr2`=src radio, `Addr3`=MAC router | `Addr4` solo ad-hoc multi-hop |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **CSMA/CD (802.3) vs CSMA/CA (802.11):**
  - 802.3 rileva collisioni e abortisce subito, nessun ACK L2.
  - 802.11 NON può fare CD (fading + hidden terminal), trasmette tutto il frame, usa DIFS/SIFS + **ACK L2** + opzionale RTS/CTS.
- **Indirect Routing vs Direct Routing (Mobilità):**
  - Indirect (usato in 4G/5G e Mobile IP): trasparente al corrispondente, gestisce cambi rete facili, ma ha **triangle routing**.
  - Direct: percorso ottimo, ma non trasparente e complesso se il mobile cambia rete durante la sessione.

### 4. 💡 Micro-Esempio Ancora
- **Traduzione 802.11 → 802.3 nell'AP:** $H_1$ manda al router $R_1$ via AP → frame 802.11 ha `(Addr1=AP, Addr2=H1, Addr3=R1)`. L'AP lo traduce in frame Ethernet con `(MAC_dst=R1, MAC_src=H1)`, restando trasparente a $R_1$.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ In 802.11 il timer di backoff **si congela** quando il canale torna occupato e riprende quando torna libero.
- ⚠️ L'Access Point è un dispositivo di **livello 2** (non un router L3): ecco perché serve `Addr3` nel frame 802.11.
- ⚠️ Wireless ≠ mobilità: un host può essere wireless ma stazionario.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [18] Livello di collegamento e LAN, [09] Livello di trasporto (congestione TCP).
- **Si collega a:** [22] Sicurezza Wireless (WEP, WPA2, WPA3).

---

## [20] SSH (Secure Shell)

> **🎯 Idea Centrale:** SSH (TCP porta 22) sostituisce Telnet integrando 3 protocolli (Transport, User Auth, Connection) per autenticare server/utente, cifrare pacchetti e creare tunnel TCP.

### 1. 🧭 Mappa & Flusso Logico
- **Architettura a 3 Protocolli (su TCP 22)**
  - **1. Transport Layer**: versioni + `KEXINIT` (in chiaro, vince il 1° algoritmo del client presente nel server) → DH/ML-KEM firmato da Host Key $PR_S$ sull'**exchange hash $H$** → `NEWKEYS` (tutto cifrato AEAD `chacha20-poly1305`, anche `packet_length`, + tag 16 B con seq implicito)
  - **2. User Auth** (dentro tunnel cifrato): `password` | **`publickey`** (client firma session ID $H$ con $PR_C$, server verifica con `~/.ssh/authorized_keys` → anti-replay) | `keyboard-interactive` (TOTP) | `hostbased`
  - **3. Connection Protocol**: multiplexa canali (`session` shell/exec/sftp, `direct-tcpip`, `forwarded-tcpip`)
- **Autenticazione Host Server**
  - **TOFU** (`~/.ssh/known_hosts`): verifica manuale fingerprint SHA-256 alla 1ª connessione → poi blocco se chiave cambia (`REMOTE HOST IDENTIFICATION HAS CHANGED!`, causa: reinstallazione/rotazione o MITM)
  - **Host Certificates**: CA interna firma host key → client aggiunge 1 riga `@cert-authority` in `known_hosts`
- **Agent, Jump Host & Port Forwarding**
  - `ssh-agent`: tiene $PR_C$ decifrata in RAM | **`ssh -A` (Agent Forwarding)**: PERICOLOSO (root su server intermedio $S_1$ usa il socket!) → usa **`ssh -J` (Jump Host)**: SSH end-to-end dentro tunnel TCP
  - **Local (`ssh -L p_loc:host:p_dst srv`)**: apre `p_loc` sul client → inoltra al servizio remoto/interno
  - **Remote (`ssh -R p_rem:host:p_dst srv`)**: apre `p_rem` sul server → inoltra indietro al client (bypassa NAT/firewall!)
- **Attacco Terrapin (CVE-2023-48795) & Hardening**
  - MITM inietta `SSH_MSG_IGNORE` in chiaro (+1 seq client) e rimuove `EXT_INFO` cifrato dopo `NEWKEYS` → seq si riallineano!
  - Difesa: **Strict KEX (`kex-strict`)**: chiude su pacchetti imprevisti in KEX + **azzera seq a 0** su `NEWKEYS`

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Opzione | Effetto / Dettaglio |
|---|---|---|
| Exchange Hash $H$ ⚡ | $H = \text{Hash}(\text{ver} \parallel \text{KEXINIT}\sb {c,s} \parallel PU_S \parallel A \parallel B \parallel K)$ | Firmato da $PR_S$; funge da **Session ID** anti-replay |
| Pacchetto binario SSH | `length (4B) \| pad_len (1B) \| payload \| pad (≥4B) \| tag (16B)` | `chacha20-poly1305` cifra anche `length` |
| Hardening `sshd_config` ⚡ | `PasswordAuthentication no`, `PermitRootLogin no` | + `AuthenticationMethods publickey,keyboard-interactive`, `AllowTcpForwarding no` |
| Comandi chiave | `ssh-keygen -t ed25519` \| `ssh-keygen -R host` \| `sshd -T` | `id_ed25519` permessi `0600` |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SSH vs TLS:**
  - TLS copre solo il canale sicuro (autenticazione utente delegata all'app, es. HTTP); SSH include trasporto + **autenticazione utente** + **multiplexing canali/tunnel**.
- **Agent Forwarding (`ssh -A`) vs Jump Host (`ssh -J`):**
  - MAI usare `-A` su server intermedi non fidati (root su $S_1$ dirotta l'agent); usa sempre **`-J`**.
- **Local (`-L`) vs Remote (`-R`) Port Forwarding:**
  - SE devi accedere dal laptop a un servizio interno/remoto → **`-L`**.
  - SE il server remoto deve accedere a un servizio sul tuo laptop dietro NAT → **`-R`**.

### 4. 💡 Micro-Esempio Ancora
- **Local Port Forwarding:** `ssh -N -L 8080:localhost:8000 user@server` → `curl http://localhost:8080/` sul laptop viaggia cifrato su TCP 22 fino a `sshd` sul server, che lo consegna a `127.0.0.1:8000` sul server.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ In `publickey` auth la chiave privata **$PR_C$ non viaggia mai in rete**: il client firma solo $H$ (che cambia a ogni sessione ⇒ zero replay).
- ⚠️ Accettare `yes` alla cieca in TOFU alla prima connessione espone a MITM.
- ⚠️ Consentire TCP 22 sul firewall abilita implicitamente anche tunnel `-L`/`-R` se non limitati in `sshd_config`.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [06] Fondamenti crittografici, [07] Autenticazione utenti, [15] TLS.
- **Si collega a:** [23] Sicurezza operativa (firewall, hardening).

---

## [21] Esercizi Sereno (Cap. 3 e Link Layer)

> **🎯 Idea Centrale:** Ricettario operativo per dimensionamento finestre GBN/SW, interazione `CWND`/`RCWND`, checksum UDP, Fast Retransmit, Tahoe vs Reno, parità 2D, Slotted ALOHA, CSMA/CD, switch e MPLS.

### 1. 🧭 Ricettario Trasporto: GBN, Stop-and-Wait & Tempo TCP
- **Es. 1 (Finestra GBN 100% efficienza):** $T = L/C$, $T_{ciclo} = T + 2\tau \Rightarrow W_{\min} = \lceil 1 + 2\tau/T \rceil$ (es. satellite: $\tau=250$ ms, $T=2$ ms $\Rightarrow W_{\min}=251$). SW: $\eta_{SW} = \frac{1}{1+2a}$ ($a=\tau/T$).
- **Es. 2 (SW con errori $p$ e $T_{ACK}$):** $\eta_{pkt} = 1-p$; $\eta_{tot} = \frac{(1-p)T}{T + 2\tau + T_{ACK}}$ (con timeout minimo).
- **Es. 3 (Trasferimento $N$ segmenti TCP):** trova $W_{\min} = \lceil RTT/T \rceil$; simula round per round (Slow Start fino a `ssthresh`, poi +1/round) finché $W \ge W_{\min}$; i restanti segmenti vanno in continuo ($N_{cont}\cdot T$) + $T_{setup} (2\tau) + 2\tau$ finale.
- **Es. 4 (Stima $C_2, \tau_2$ da 2 misure RTT echo):** imposta sistema lineare su $\text{RTT}(L) = 2L(1/C_1 + 1/C_2) + 2(\tau_1 + \tau_2)$, sottrai per eliminare $\tau_2$ e ricava $C_2$, poi $\tau_2$.

### 2. 📐 Ricettario Trasporto: `CWND`/`RCWND`, Checksum, Fast Retransmit, Tahoe vs Reno
- **Es. 5 (`CWND` + `RCWND` + Timeout):** usa $W_{eff} = \min(\text{CWND}, \text{RCWND})$ a ogni round; al timeout aspetta RTO, poi `ssthresh = CWND/2`, `CWND = 1`.
- **Es. 6 (Checksum UDP 16 bit):** somma le parole a 16 bit, somma il 17° bit di riporto al LSB (*end-around carry*), poi inverti tutti i bit (complemento a 1). Al ricevitore la somma + checksum deve dare `0xFFFF`.
- **Es. 7 (Soglia Timeout $T_0^*$ per Fast Retransmit):** calcola istante partenza timer $t_{timer}$ del segmento perso e istante arrivo 3° DupACK $t_{FR}$ → Fast Retransmit vince se $T_0 > T_0^* = t_{FR} - t_{timer}$.
- **Es. 8–11 (EWMA, Tahoe vs Reno, 3-way Handshake, Problema Inverso):**
  - `SYN` e `FIN` consumano **1 numero di sequenza**; un ACK puro senza dati consuma **0**.
  - Su 3 DupACK: Tahoe → `CWND = 1`; Reno → `CWND = ssthresh` (con inflazione `+3` in Fast Recovery e deflazione a `ssthresh` all'uscita — **non è una nuova perdita!**).

### 3. ⚖️ Ricettario Link Layer: Parità 2D, Slotted ALOHA, ARP & CSMA/CD
- **Parità 2D (P1):** metti i bit in matrice, calcola parità per riga, colonna e angolo; 1 errore singolo si corregge all'incrocio.
- **Slotted ALOHA 4 nodi (P11):** successo di $A$ = $p_A = p(1-p)^3$; qualsiasi nodo = $P = 4p(1-p)^3$; 1° successo di $A$ allo slot $k$ = $(1-p_A)^{k-1} p_A$.
- **ARP inter-LAN (P14):** su ogni tratta `IP_src/dst` fissi, `MAC_src/dst` cambiano; se tabella ARP vuota → query broadcast `FF-..`, reply unicast.
- **CSMA/CD (P17, P15):** attesa backoff $= K \cdot 512 / R$; collisione rilevata se $2\tau - 1 < T_{frame}$ (es. $224+225 = 449 < 576$ bit times).

### 4. 💡 Ricettario Link Layer: Switch Self-Learning & MPLS
- **Switch (P32):** per ogni frame `X → Y`, impara `(MAC_X, porta_X)`; se `MAC_Y` ignoto → **flooding** su tutte le altre porte; se noto → **forwarding** solo sulla porta di `Y`.
- **MPLS (P35):** usa `(in label | out label | dest | out intf)` per separare flussi con la **stessa destinazione IP** su cammini diversi (impossibile con IP puro).

### 5. ⚠️ Trappole Comuni (Sereno Cap. 3 & Link Layer)
- ⚠️ In problema inverso Reno (Es. 11), la discesa da `H+3` a `H` all'uscita dal Fast Recovery **non è una perdita**!
- ⚠️ `ssthresh` si calcola sempre dimezzando **`CWND` al momento della perdita**, MAI dimezzando il vecchio `ssthresh`.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [09] Livello di trasporto, [18] Livello di collegamento e LAN.
- **Si collega a:** [17] Esercizi numerici stile esame, [25] Esercizi Sereno Network Layer.

---

## [22] Sicurezza Wireless

> **🎯 Idea Centrale:** Poiché il mezzo radio è condiviso, Wi-Fi protegge i frame evolvendo da WEP (rotto) a WPA2 (4-way handshake vulnerabile a dizionario offline), WPA3 (SAE + PMF) e 802.1X Enterprise.

### 1. 🧭 Mappa & Flusso Logico
- **Evoluzione & 4 Fasi di Accesso**
  - WEP (rotto) → WPA → **WPA2** → **WPA3**
  - Fasi: 1) *Discovery* (Beacon) → 2) *Authentication* (deriva Master Key) → 3) *Key Distribution* (Server → AP) → 4) *Encryption* (Session Key, flag `Protected`)
- **WPA2-Personal & Attacco Offline**
  - `PSK = PMK = PBKDF2(passphrase, SSID)` → chiave condivisa da tutti (no identità singola, no revoca singola)
  - **4-Way Handshake (EAPOL)**: 1) AP→M: `ANonce` → 2) M deriva `PTK`, manda `SNonce, MIC` → 3) AP verifica, manda `MIC` → 4) M conferma, installano `PTK`
  - **Attacco dizionario offline**: attaccante invia **Deauth** falsificato → cattura `ANonce, SNonce, MIC` in chiaro → testa passphrase offline
- **WPA3-Personal**
  - **SAE (Simultaneous Authentication of Equals)**: DH legato alla password → ogni tentativo deve essere **online** + garantisce **Forward Secrecy**
  - **PMF (Protected Management Frames)**: obbligatorio, autentica i frame di gestione → blocca Deauth falsificati
- **Modalità Enterprise (802.1X), EAP, RADIUS & eduroam**
  - **802.1X**: *controlled port* chiusa finché auth non riesce
  - Trasporto: **EAP** end-to-end (Mobile ↔ Auth Server), incapsulato in **EAPOL** (radio) e **RADIUS** su UDP/IP (cavo, AP non legge EAP)
  - Metodi: **EAP-TLS** (certificati mutui) | **PEAP / EAP-TTLS** (tunnel TLS con cert server + password/MSCHAPv2 dentro)
  - **eduroam & Rogue AP**: routing RADIUS per realm (`@unito.it` via GARR); se client disabilita verifica CA, Rogue AP cattura challenge MSCHAPv2 → difesa: **`geteduroam`**

### 2. 📐 Formule, Complessità & Parametri Chiave
| Protocollo | Meccanismo chiave | Vulnerabilità / Difesa |
|---|---|---|
| WPA2-Personal ⚡ | `PMK = PBKDF2(pwd, SSID)` + 4-way handshake (`PTK`) | Deauth + dizionario offline su `ANonce, SNonce, MIC` |
| WPA3-Personal ⚡ | **SAE** (DH su password) + **PMF** obbligatorio | Solo brute-force online; **Forward Secrecy**; no Deauth spoofing |
| WPA-Enterprise ⚡ | 802.1X + EAP (su EAPOL radio / RADIUS cavo) | EAP-TLS (mutuo) o PEAP/TTLS + verifica CA (`geteduroam`) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **WPA2-Personal vs WPA3-Personal:**
  - WPA2: vulnerabile a cracking offline se catturi il 4-way handshake; no forward secrecy.
  - WPA3: blocca cracking offline (SAE) e Deauth spoofing (PMF), aggiunge forward secrecy.
- **Personal (PSK) vs Enterprise (802.1X):**
  - Personal: stessa password per tutti, nessuna revoca individuale.
  - Enterprise: credenziali individuali verificate da server RADIUS, revoca singola.

### 4. 💡 Micro-Esempio Ancora
- **Attacco Rogue eduroam:** attaccante accende un AP con SSID `eduroam`. Se lo studente ignora/disabilita la verifica del certificato CA del server RADIUS, il client apre il tunnel PEAP verso l'attaccante e gli consegna il challenge-response MSCHAPv2 per cracking offline.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ In 802.1X l'Access Point **non legge il contenuto EAP**: fa solo da ponte da EAPOL (radio) a RADIUS (cavo) e apre la *controlled port* su ok del server.
- ⚠️ In WPA2-Personal `PBKDF2` rallenta il brute-force, ma non impedisce l'attacco a dizionario **offline** una volta catturato l'handshake.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [06] Fondamenti crittografici, [14] PKI e certificati, [19] Reti wireless e mobilità.
- **Si collega a:** [23] Sicurezza operativa.

---

## [23] Sicurezza Operativa

> **🎯 Idea Centrale:** La sicurezza operativa difende l'infrastruttura di rete con defense in depth: firewall stateful, DMZ, proxy/TLS interception, VPN e sistemi IDS/IPS.

### 1. 🧭 Mappa & Flusso Logico
- **Indirizzamento & Firewall / DMZ**
  - IPv4 privato + NAT ≠ Firewall (NAT lascia uscire tutto, anche malware!) | IPv6 globale (`2000::/3`): niente NAT, ogni host è potenzialmente raggiungibile
  - **Firewall**: politica **deny by default** (`drop` silenzioso ≠ `reject` con errore) in entrambe le direzioni
  - **DMZ**: 3ª interfaccia del firewall per server pubblici → isola la rete interna se il server viene compromesso
  - Firewall perimetrale non vede **lateral movement** su stesso switch → servono **host firewall** (defense in depth)
- **Stateless vs Stateful & Netfilter (`nftables`)**
  - **Stateless**: filtra singolo pacchetto (first match) → vulnerabile a **`lone ACK` (`nmap -sA`)** che provoca `RST`
  - **Stateful**: usa **connection table** (`conntrack -L`) → fa passare `established,related` e scarta `lone ACK`
  - **Linux Netfilter** (5 hook): `prerouting` (NAT) → `input` (locale) / `forward` (instradato) → `output` (locale) → `postrouting` (NAT)
- **Proxy, VPN & IDS / IPS**
  - **Application Gateway (Proxy)**: ispeziona L7; con HTTPS usa `CONNECT` (cieco) o **TLS Interception** (CA aziendale sui client, rompe E2E)
  - **VPN** (IPsec, WireGuard, OpenVPN): tunnel cifrato verso rete interna (attenzione: laptop compromesso = host interno!)
  - **IDS** (passivo, mirror/tap, solo alert) ≠ **IPS** (inline, `drop` pacchetti; rischio falsi positivi e latenza)
  - Rilevamento: **Signature-based** (es. Suricata/Snort; fallisce su 0-day → falsi negativi) ≠ **Anomaly-based** (baseline traffico; fallisce su eventi leciti rari → falsi positivi)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Valori / Intervalli | Note |
|---|---|---|
| Indirizzi speciali IPv4/v6 | Loopback `127/8`, `::1` \| Link-local `169.254/16`, `fe80::/10` | CGNAT `100.64/10` \| Doc `192.0.2/24`, `2001:db8::/32` |
| Hook `nftables` ⚡ | `prerouting`, `input`, `forward`, `output`, `postrouting` | In `input` servire `ipv6-icmp` (Neighbor Discovery!) |
| Regola Suricata/Snort | `action header (options)` | Es. `alert http any any -> 203.0.113.10 any (content:"/etc/passwd";)` |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Stateless vs Stateful Firewall:**
  - Stateless: veloce ma cieco allo stato TCP (passa `lone ACK`).
  - Stateful: traccia le connessioni in `conntrack`, blocca pacchetti fuori stato senza aprire porte effimere.
- **IDS vs IPS:**
  - SE non puoi rischiare di bloccare traffico legittimo o aggiungere un SPOF → USA **IDS** (out-of-band).
  - SE devi bloccare attacchi in tempo reale → USA **IPS** (inline), accettando rischio falsi positivi.
- **Signature-based vs Anomaly-based:**
  - Signature = pochi falsi positivi, ma cieco agli attacchi nuovi (falsi negativi).
  - Anomaly = rileva attacchi nuovi, ma genera falsi positivi su traffico lecito insolito (es. backup mensile).

### 4. 💡 Micro-Esempio Ancora
- **Scansione `nmap -sA` (`lone ACK`):** un attaccante manda un TCP `ACK` senza aver aperto connessione. Un firewall **stateless** che permette pacchetti con flag `ACK` (per le risposte) lo lascia passare; l'host interno risponde `RST` rivelandosi vivo. Uno **stateful** lo scarta subito perché non è in `conntrack`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ **NAT NON è un firewall**: permette connessioni in uscita verso l'attaccante (reverse shell, C&C).
- ⚠️ Su IPv6 bloccare tutto `ipv6-icmp` rompe la rete (serve per **Neighbor Discovery**).
- ⚠️ Un IDS davanti a traffico HTTPS cifrato non vede il payload: va messo **dietro un reverse proxy/WAF** che termina TLS.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [03] Principi di sicurezza, [10] Livello di rete Data Plane (NAT, IPv6), [15] TLS.
- **Si collega a:** [24] Malware (rilevamento C&C e scansioni).

---

## [24] Malware

> **🎯 Idea Centrale:** Il malware è software progettato per danneggiare senza consenso (virus, worm, trojan, rootkit, ransomware, botnet); poiché nessun rilevatore trova tutti i virus (Cohen), servono difese multilivello.

### 1. 🧭 Mappa & Flusso Logico
- **Tassonomia Malware**
  - **Virus**: si copia, dentro programma ospite (prepend/append/overwrite), richiede aiuto utente
  - **Worm**: si copia, standalone, entra via rete autonomamente (es. WannaCry su SMB 445)
  - **Trojan**: non si copia, mascherato da app utile, installato dall'utente
  - **Backdoor** (bypassa auth; es. supply-chain `xz` CVE-2024-3094 su SSH) | **Rootkit** (nasconde file/processi via **inline hooking / trampoline**)
- **Crescita Worm, Ransomware & Botnet**
  - **Modello logistico worm**: $\frac{da}{dt} = K a(1-a)$ → *Slow start* (0–10%, unica finestra di difesa) → *Fast spread* (10–90%, esplosione) → *Slow finish*
  - **Ransomware (crittografia ibrida)**: cifra file con AES casuale $K_i$ → cifra $K_i$ con $PU_A$ dell'attaccante → cancella $K_i$; difesa: **backup offline/immutabili** (non basta contro *double extortion*!)
  - **Botnet (es. Mirai 2016)**: IoT con credenziali default (Telnet 23/2323) → controllati da **C&C** per DDoS; resilienza C&C: **P2P** + **Fast Flux DNS**
- **Rilevamento & Difese**
  - **Firme (YARA)** (pattern byte/stringhe) → evase da *encrypted*, *polymorphic* (riscrive decryptor), *metamorphic* (riscrive tutto il codice) → servono **emulatori**
  - **Teorema di Cohen (1994)**: nessun programma singolo può rilevare tutti i virus
  - Difesa combinata: analisi comportamentale + **sandbox** (soggetta a *sandbox evasion*) + rete + patch, least privilege, code signing, firewall

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Meccanismo | Esempi / Note |
|---|---|---|
| Modello logistico worm ⚡ | $\frac{da}{dt} = K a (1 - a)$ | $a$ = frazione infetta; finestra difesa solo in 0–10% |
| Ransomware ibrido ⚡ | $C_i = E_{K_i}(M_i)$, $E_{PU_A}(K_i)$, cancella $K_i$ | Solo $PR_A$ (off-host) decifra; WannaCry usa $PU_V/PR_V$ |
| Evasione firme ⚡ | Encrypted → Polymorphic → Metamorphic | Difesa: emulatori, sandbox, analisi comportamentale |
| Tappe storiche | Morris (1988), Stuxnet (2010), Mirai (2016), WannaCry (2017), `xz` (2024) | `xz` scoperto per ritardo SSH (`0.3s → 0.8s`) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **Virus vs Worm vs Trojan:**
  - Virus = si auto-replica + ha bisogno di un ospite + azione utente.
  - Worm = si auto-replica + standalone + si propaga via rete da solo.
  - Trojan = NON si auto-replica, inganna l'utente fingendosi utile.
- **Polymorphic vs Metamorphic:**
  - Polymorphic cifra il corpo e muta il decryptor; Metamorphic riscrive l'intero codice senza cifratura.

### 4. 💡 Micro-Esempio Ancora
- **Inline Hooking (Rootkit):** il rootkit sovrascrive la prima istruzione di una syscall con un salto al proprio *detour*; il *trampoline* esegue l'istruzione originale, rientra nella syscall, poi il *detour* filtra i file del rootkit prima di restituire la lista al chiamante.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ I **backup online** non proteggono dal ransomware (vengono cifrati o cancellati): servono backup **offline o immutabili**.
- ⚠️ Contro la **double extortion** (cifratura + esfiltrazione con minaccia di pubblicazione), nemmeno i backup offline bastano.
- ⚠️ Un semplice hash del file fallisce appena il malware cambia 1 byte (meglio regole **YARA** + analisi comportamentale).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [03] Principi di sicurezza, [06] Fondamenti crittografici, [23] Sicurezza operativa.
- **Si collega a:** [20] SSH (caso supply-chain `xz`).

---

## [25] Esercizi Sereno (Network Layer Cap. 4–5)

> **🎯 Idea Centrale:** Ricettario operativo sui 18 esercizi ufficiali di Sereno per frammentazione/riframmentazione IPv4, subnetting/VLSM/CIDR, LPM, ARP, NAT/NAPT e routing (Dijkstra, DV, BGP).

### 1. 🧭 Ricettario: Frammentazione & Riframmentazione IPv4 (Es. 1–2)
- **Frammentazione base:**
  1. Payload max per frammento: $D_{\max} = \lfloor (\text{MTU} - 20)/8 \rfloor \cdot 8$.
  2. Numero frammenti: $N = \lceil P / D_{\max} \rceil$; offset in unità di 8 byte; `MF = 1` tranne ultimo (`MF = 0`).
- **Riframmentazione (trappola d'esame!):**
  1. Se un frammento $F_i$ incontra una MTU minore, mantieni lo stesso `ID`.
  2. Somma i nuovi offset all'**offset iniziale di $F_i$**.
  3. ⚠️ L'ultimo sottoframmento eredita il bit **`MF` del frammento padre** (`MF = 1` se $F_i$ non era l'ultimo del datagramma originale!).

### 2. 📐 Ricettario: Subnetting, VLSM & Aggregazione CIDR (Es. 3–7)
- **Subnetting fisso / gerarchico (Es. 3–4):** da `/p` a `/q` genera $2^{q-p}$ sottoreti con $2^{32-q} - 2$ host utili.
- **VLSM (Es. 5):** verifica prima che $\sum 2^{\lceil \log_2(H_i + 2) \rceil} \le 2^{32-p}$ (altrimenti il blocco non basta!), poi assegna dalla **più grande alla più piccola** rispettando l'allineamento binario.
- **Aggregazione CIDR (Es. 6–7):** due blocchi `/k` sono aggregabili in `/(k-1)` **solo se** sono contigui e differiscono **solo nel $k$-esimo bit** (es. `.0/26` + `.64/26` = `.0/25` ✅; `.64/26` + `.128/26` ❌).

### 3. ⚖️ Ricettario: LPM, Inoltro Diretto/Indiretto & NAT vs Proxy (Es. 8–15)
- **LPM & Aggregazione tabella (Es. 8–9):** match se $(D \land M_i) = P_i$; vince il prefisso più lungo. Aggrega prefissi adiacenti con stesso Next Hop e lascia le eccezioni più specifiche.
- **Inoltro diretto vs indiretto (Es. 10–12):**
  - SE `(IP_dst AND mask) == (IP_src AND mask)` → **diretto** (ARP su `IP_dst`).
  - ALTRIMENTI → **indiretto** (ARP sul default gateway; IP invariati, MAC cambiano a ogni hop).
- **NAPT vs Proxy HTTP (Es. 13–15):** NAPT riscrive header L3/L4 (`(IP_priv, p_priv) ↔ (IP_pub, p_NAT)`) + ricalcola checksum; Proxy HTTP opera a L7 terminando la TCP client e aprendone una nuova verso il server.

### 4. 💡 Ricettario: Routing — Dijkstra, Distance Vector & BGP (Es. 16–18)
- **Dijkstra (Es. 16):** costruisci $N'$ iterativamente con $D(v) = \min(D(v), D(w)+c(w,v))$ → estrai `(Dest, Link uscita)`.
- **Distance Vector (Es. 17):** $D_x(y) = \min_v \{c(x,v) + D_v(y)\}$ → attenzione a *count-to-infinity* (mitigato da *poisoned reverse*).
- **BGP (Es. 18):** eBGP/iBGP, `AS-PATH`, `NEXT-HOP`, politica **valley-free** (customer/provider/peer): un AS non fa transito gratuito tra due provider/peer.

### 5. ⚠️ Trappole Comuni (Sereno Network Layer)
- ⚠️ Nella **riframmentazione**, mettere `MF = 0` sull'ultimo sottoframmento di un frammento intermedio è l'errore più frequente!
- ⚠️ Controllare sempre l'**allineamento binario** prima di aggregare due blocchi CIDR (`.64/26` + `.128/26` non si aggregano in `/25`).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [10] Livello di rete Data Plane, [11] Livello di rete Control Plane.
- **Si collega a:** [16] Esercizi Cap. 4, [17] Esercizi numerici stile esame.


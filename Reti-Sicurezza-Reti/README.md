# Reti e Sicurezza delle Reti (9 CFU, 3° anno)

Slide su Drive: Terzo anno/Reti e Sicurezza delle Reti (Slide Deck - Reti, Slide Deck - Sicurezza, Libri). Testo: Kurose-Ross, Computer Networking. Date appelli: ignote.

Appunti in `appunti/`, scritti con l'agente `riassuntore` (mappa degli argomenti, definizioni, formule, esempi, "Cose da saper fare all'esame", "Dubbi"). Convenzione: `[INT]` = integrazione o calcolo mio, non presente nelle fonti (da ricontrollare); `[DA VERIFICARE]` = punto ambiguo.

## Indice
| File | Contenuto |
|---|---|
| [01-introduzione-reti.md](appunti/01-introduzione-reti.md) | Cap. 1: Internet e protocolli, accesso e mezzi fisici, packet/circuit switching, struttura di Internet, ritardo/perdita/throughput, sicurezza, livelli e incapsulamento, storia |
| [02-livello-applicazione.md](appunti/02-livello-applicazione.md) | Cap. 2 (fino a client-server vs P2P): architetture e socket, servizi di trasporto, HTTP, cookie, cache, HTTP/2-3, SMTP/IMAP, DNS |
| [03-principi-di-sicurezza.md](appunti/03-principi-di-sicurezza.md) | Sicurezza, lezione 01: triade CIA e obiettivi estesi, terminologia, avversari, conseguenze degli attacchi, vulnerabilità degli asset, controlli, defense in depth, attack tree |
| [04-p2p-streaming-cdn.md](appunti/04-p2p-streaming-cdn.md) | Cap. 2 (parte finale): tempo di distribuzione client-server vs P2P, codifica video, streaming, DASH, CDN e Netflix |
| [05-socket-programming.md](appunti/05-socket-programming.md) | Socket UDP e TCP, esempio uppercase (Python), confronto fra i due servizi |
| [06-fondamenti-crittografici.md](appunti/06-fondamenti-crittografici.md) | Sicurezza, lezione 02: cifratura simmetrica (DES, 3DES, AES), hash, MAC e HMAC, chiave pubblica (RSA, DH, ECC), firma digitale, numeri casuali, protocolli |
| [07-autenticazione-utenti.md](appunti/07-autenticazione-utenti.md) | Sicurezza, lezione 03: NIST 800-63, password (UNIX, Linux, bcrypt), token e smart card, TOTP, biometria, challenge-response, FIDO2, attacchi e difese |
| [08-esercizi-cap2.md](appunti/08-esercizi-cap2.md) | Soluzioni del cap. 2: GET HTTP, tempi con DNS e HTTP, cache Web, distribuzione file client-server/P2P |
| [09-livello-trasporto.md](appunti/09-livello-trasporto.md) | Cap. 3: multiplexing/demultiplexing, UDP e checksum, rdt 1.0-3.0, Go-Back-N e Selective Repeat, TCP (segmento, RTT, fast retransmit, flusso, handshake), congestione, AIMD, slow start, CUBIC, ECN, QUIC |
| [10-livello-rete-data-plane.md](appunti/10-livello-rete-data-plane.md) | Cap. 4: forwarding e routing, modello di servizio, dentro un router (code, scheduling), IPv4 e frammentazione, indirizzamento, CIDR, DHCP, NAT, IPv6 e tunneling, OpenFlow e match+action, middlebox, argomento end-to-end |
| [11-livello-rete-control-plane.md](appunti/11-livello-rete-control-plane.md) | Cap. 5: control plane per-router e SDN, Dijkstra, distance vector, AS, OSPF, BGP, controller SDN e OpenFlow, ICMP e traceroute, SNMP e NETCONF/YANG |
| [12-esercizi-sereno-cap1-cap2.md](appunti/12-esercizi-sereno-cap1-cap2.md) | Esercizi di Sereno con soluzioni: ritardi, store-and-forward, throughput, commutazione di pacchetto, HTTP persistente, proxy, DNS, P2P (alcune soluzioni da ricontrollare) |
| [13-controllo-accessi.md](appunti/13-controllo-accessi.md) | Sicurezza, lezione 04: matrice, ACL e capability, minimo privilegio, permessi UNIX, setuid, sticky bit, ACL POSIX e maschera, DAC, MAC, RBAC, ABAC |
| [14-pki-certificati.md](appunti/14-pki-certificati.md) | Sicurezza, lezione 05: certificati X.509, catena di fiducia, trust store, validazione, revoca (CRL, OCSP), ACME, mis-issuance, Certificate Transparency |

| [15-tls.md](appunti/15-tls.md) | Sicurezza, lezione 06: TLS e HTTPS, record protocol, handshake TLS 1.2 e 1.3, suite, forward secrecy, ripresa di sessione e 0-RTT, SNI ed ECH, downgrade (POODLE), Heartbleed |
| [16-esercizi-cap4-livello-rete.md](appunti/16-esercizi-cap4-livello-rete.md) | Esercizi del cap. 4 (Botta): circuiti virtuali, longest prefix match, sottoreti CIDR, blocchi /27, aggregazione supernet /14 in 8 sottoreti, tabelle NAT e routing Dijkstra |
| [17-esercizi-numerici-esame.md](appunti/17-esercizi-numerici-esame.md) | 20 esercizi numerici strutturati stile esame (Kurose, Sereno, Botta, Sicurezza): ritardi, HTTP/DNS, Web cache, P2P, TCP AIMD/RTT/timeout, GBN/SR, IPv4 CIDR/NAT/frammentazione, Dijkstra/Distance Vector, RSA, TLS handshake |
| [flashcard.md](flashcard.md) | Pacchetto completo di flashcard (`D: ... / R: ...`) sulle 14 aree del programma (con indicazione esplicita delle lacune su SSH e cap. 6) |

## Fonti usate e lacune
Sono state lette le slide "01 - Introduzione alle Reti" e "02 - Livello di Applicazione" (Slide Deck - Reti) e "01 - Secutiry Principles" (Slide Deck - Sicurezza) da Drive; il Moodle del corso (`_moodle-raw/Reti-Sicurezza-Reti/generale`) ha aggiunto: le slide del cap. 2 di Kurose-Ross (P2P, streaming, CDN, socket), le slide di Sicurezza 02 (fondamenti crittografici) e 03 (autenticazione degli utenti), le soluzioni del cap. 2 e gli esempi di socket in Python/Java. Non ci sono tracce d'esame su Moodle di Reti: il file `tracce.zip` contiene catture Wireshark (ARP, DNS, HTTP, SMTP/IMAP con TLS, ping, traceroute, telnet, FTP), non esami. Il 2026-10-24 è stato letto anche il cap. 3 (`unito_Chapter_3_v8.2.pptx`, 150 slide), coperto da `09`. Non sono stati letti: il cap. 1 di Kurose in pdf (già coperto da `01`), le slide `00_introduzione`, `01_intro_security` (già coperta da `03`), il notebook `cryptography_slides_examples.ipynb`, i sorgenti Java dei socket e le catture pcap. I due libri nella cartella "Libri" di Drive non sono stati usati. Il 2026-11-05 sono stati scaricati da Moodle e riassunti anche: i cap. 4 e 5 di Kurose (`unito_Chapter_4_v8.2.pptx`, `unito_chapter_5_v8.2 1.pptx`) in `10` e `11`, gli esercizi di Sereno dei cap. 1 e 2 (`ExCapitolo1_rivisti.pdf`, `Esercizi Capitolo 2 con soluzioni.pdf`) in `12`, le slide di Sicurezza 04 (`04_access_control-handout.pdf`) e 05 (`05_pki.pdf`) in `13` e `14`. Il 2026-11-12 e 2026-11-18 sono stati integrati da `_moodle-raw/26-27-nuovi/Reti-Sicurezza-Reti/`: `06_tls.pdf` in `15`, `EserciziChapter4.docx` in `16` (con figure PNG e tabelle), e i 20 esercizi numerici strutturati in `17`.

**Lacune note Moodle (da non colmare a memoria)**: `07 - The Secure Shell Protocol` (SSH) non scaricato in locale; capitolo 6 di Kurose (Livello di collegamento / Link Layer) non ancora presente su Moodle.

# 17 - Esercizi numerici strutturati stile esame

Questo eserciziario raccoglie **20 esercizi numerici strutturati stile esame**, formulati per preparare lo scritto di Reti e Sicurezza delle Reti (modalità solo esercizi numerici, target febbraio 2027). Ciascun esercizio è marcato `[STIMA]` per quanto riguarda la formulazione d'esame ed è ancorato rigorosamente ai modelli didattici ufficiali di Kurose-Ross (Capitoli 1–5), Sereno (`ExCapitolo1_rivisti.pdf`, `Esercizi_Capitolo_2_con_soluzioni.pdf`, `SoluzioniProblemCapitolo2.pdf`), Botta (`EserciziChapter4.docx`) e slide di Sicurezza/TLS.

Ogni esercizio riporta la riga `Teoria:` con link ipertestuale al capitolo di riferimento e lo svolgimento matematico passo-passo.

---

## Mappa dei 20 esercizi

| N. | Argomento / Tipologia | Teoria di riferimento |
|---|---|---|
| 1 | Ritardo di trasmissione vs propagazione su link transatlantico | [01](01-introduzione-e-fondamenti.md) / [12](12-esercizi-sereno-cap1-cap2.md) |
| 2 | Store-and-Forward con due router, pacchettizzazione ed elaborazione | [01](01-introduzione-e-fondamenti.md) / [12](12-esercizi-sereno-cap1-cap2.md) |
| 3 | Throughput e collo di bottiglia con flussi interferenti | [01](01-introduzione-e-fondamenti.md) / [12](12-esercizi-sereno-cap1-cap2.md) |
| 4 | Dimensionamento e probabilità di blocco con multiplexing statistico | [01](01-introduzione-e-fondamenti.md) / [12](12-esercizi-sereno-cap1-cap2.md) |
| 5 | Tempo di trasferimento HTTP non persistente vs persistente con pipeline | [02](02-livello-applicazione.md) / [08](08-esercizi-cap2.md) |
| 6 | Tempo di risoluzione DNS gerarchico (iterativo vs ricorsivo) | [02](02-livello-applicazione.md) / [08](08-esercizi-cap2.md) |
| 7 | Ritardo medio con Web Cache proxy (hit rate e intensità di traffico) | [02](02-livello-applicazione.md) / [08](08-esercizi-cap2.md) |
| 8 | Tempo minimo di distribuzione in architetture Client-Server vs P2P | [02](02-livello-applicazione.md) / [08](08-esercizi-cap2.md) |
| 9 | Stima dinamica dell'RTT e del Timeout di ritrasmissione in TCP | [05](05-tcp-trasferimento-affidabile-e-connessione.md) |
| 10 | Throughput medio di TCP in regime di congestione (AIMD / formula $W$) | [06](06-tcp-controllo-flusso-congestione-evoluzione.md) |
| 11 | Prestazioni e dimensione della finestra in Go-Back-N vs Selective Repeat | [04](04-livello-trasporto-e-udp.md) / [05](05-tcp-trasferimento-affidabile-e-connessione.md) |
| 12 | Suddivisione di blocco CIDR in sottoreti diseguali (VLSM) | [10](10-livello-rete-data-plane.md) / [16](16-esercizi-cap4-livello-rete.md) |
| 13 | Tabella di inoltro con matching a prefisso più lungo (Longest Prefix) | [10](10-livello-rete-data-plane.md) / [16](16-esercizi-cap4-livello-rete.md) |
| 14 | Frammentazione IPv4: calcolo di offset, flag MF e payload | [10](10-livello-rete-data-plane.md) |
| 15 | Tabella di traduzione NAT e conservazione delle porte | [10](10-livello-rete-data-plane.md) / [16](16-esercizi-cap4-livello-rete.md) |
| 16 | Algoritmo di Dijkstra per cammini minimi (Link-State) | [11](11-livello-rete-control-plane.md) / [16](16-esercizi-cap4-livello-rete.md) |
| 17 | Algoritmo Distance Vector (Bellman-Ford) e dinamica count-to-infinity | [11](11-livello-rete-control-plane.md) |
| 18 | Aggregazione di rotte BGP ed eliminazione dei prefissi ridondanti | [11](11-livello-rete-control-plane.md) |
| 19 | Crittografia a chiave pubblica RSA: generazione chiavi e cifratura | [14](14-sicurezza-crittografia-controllo-accessi-pki.md) |
| 20 | Handshake TLS 1.2 vs TLS 1.3: calcolo dei tempi di negoziazione (RTT) | [15](15-tls.md) |

---

### Esercizio 1 `[STIMA]`: Ritardo di trasmissione vs propagazione su link transatlantico
Teoria: [01-introduzione-e-fondamenti.md](01-introduzione-e-fondamenti.md) / [12-esercizi-sereno-cap1-cap2.md#capitolo-1](12-esercizi-sereno-cap1-cap2.md#capitolo-1).

**Testo**: Si consideri il trasferimento di un file di dimensione $L$ byte tra due host situati in continenti diversi, collegati da un cavo in fibra ottica sottomarino lungo $d = 6.000\text{ km}$ con velocità di propagazione $v = 2 \cdot 10^8\text{ m/s}$ e capacità $C = 10\text{ Gbps}$.
1. Determinare il ritardo di propagazione $d_{\text{prop}}$.
2. Calcolare la dimensione $L$ in MByte affinché il ritardo di trasmissione $d_{\text{trans}}$ sia esattamente uguale al ritardo di propagazione (prodotto banda-ritardo).

**Svolgimento**:
1. Il ritardo di propagazione è:
   $$d_{\text{prop}} = \frac{d}{v} = \frac{6.000 \cdot 10^3\text{ m}}{2 \cdot 10^8\text{ m/s}} = 0{,}03\text{ s} = 30\text{ ms}$$
2. Ponendo $d_{\text{trans}} = d_{\text{prop}}$:
   $$\frac{L \cdot 8}{C} = d_{\text{prop}} \implies L = \frac{C \cdot d_{\text{prop}}}{8} = \frac{10 \cdot 10^9\text{ bps} \cdot 0{,}03\text{ s}}{8\text{ bit/Byte}} = \frac{3 \cdot 10^8}{8}\text{ Byte} = 37{,}5 \cdot 10^6\text{ Byte}$$
   In MByte decimali ($10^6$ Byte): **37,5 MByte** ($37{,}5\text{ MByte}$, oppure in MiB binari: $37{,}5 \cdot 10^6 / 2^{20} \approx 35{,}76\text{ MiB}$).

---

### Esercizio 2 `[STIMA]`: Store-and-Forward con router, pacchettizzazione ed elaborazione
Teoria: [01-introduzione-e-fondamenti.md](01-introduzione-e-fondamenti.md) / [12-esercizi-sereno-cap1-cap2.md#capitolo-1](12-esercizi-sereno-cap1-cap2.md#capitolo-1).

**Testo**: Un host $A$ deve inviare un file di $9.500\text{ Byte}$ a un host $B$ attraverso due collegamenti in serie separati da un router intermedio $R$ che opera in modalità store-and-forward.
- Capacità di entrambi i link: $C_1 = C_2 = 1\text{ Mbps} = 10^6\text{ bps}$;
- Distanze: $d_1 = 400\text{ km}$, $d_2 = 600\text{ km}$ con velocità di propagazione $v = 2 \cdot 10^8\text{ m/s}$;
- Il file viene suddiviso in pacchetti con payload massimo di $1.500\text{ Byte}$ e ciascun pacchetto ha un header di $100\text{ Byte}$;
- I tempi di elaborazione e accodamento sono trascurabili.
Calcolare il tempo totale end-to-end $T_{\text{tot}}$ affinché $B$ riceva l'intero file.

**Svolgimento**:
1. Suddivisione in pacchetti:
   - $9.500\text{ Byte} = 6 \text{ pacchetti da } 1.500\text{ Byte} + 1 \text{ pacchetto residuo da } 500\text{ Byte}$.
   - Con header di 100 Byte: 6 pacchetti da $L_1 = 1.600\text{ Byte} = 12.800\text{ bit}$ e 1 pacchetto da $L_2 = 600\text{ Byte} = 4.800\text{ bit}$.
2. Tempi di trasmissione sui link:
   - $t_1 = L_1 / C = 12.800 / 10^6 = 12{,}8\text{ ms}$;
   - $t_2 = L_2 / C = 4.800 / 10^6 = 4{,}8\text{ ms}$.
3. Tempi di propagazione:
   - $\tau_1 = 400 \cdot 10^3 / (2 \cdot 10^8) = 2\text{ ms}$;
   - $\tau_2 = 600 \cdot 10^3 / (2 \cdot 10^8) = 3\text{ ms}$.
4. Pipelining store-and-forward:
   - L'ultimo bit dell'ultimo pacchetto viene trasmesso da $A$ all'istante:
     $$T_A = 6 \cdot t_1 + t_2 = 6 \cdot 12{,}8 + 4{,}8 = 76{,}8 + 4{,}8 = 81{,}6\text{ ms}$$
   - Tale bit arriva a $R$ dopo $\tau_1 = 2\text{ ms}$ ($t = 83{,}6\text{ ms}$).
   - Poiché i link hanno pari capacità, sul secondo link l'ultimo pacchetto esce esattamente dopo il suo tempo di trasmissione $t_2 = 4{,}8\text{ ms}$ e si propaga per $\tau_2 = 3\text{ ms}$ verso $B$:
     $$T_{\text{tot}} = T_A + \tau_1 + t_2 + \tau_2 + t_1 \text{ [se il primo pacchetto ha aperto la pipeline]}$$
   - Formula formale della pipeline: il primo pacchetto arriva a $R$ al tempo $t_1 + \tau_1$, da cui $R$ ritrasmette ininterrottamente i successivi:
     $$T_{\text{tot}} = t_1 + \tau_1 + (6 \cdot t_1 + t_2) + \tau_2 = 12{,}8 + 2 + 81{,}6 + 3 = \mathbf{99{,}4\text{ ms}}$$
     (Nota: nel modello semplificato non pipelined presente nel PDF di Sereno la somma cumulativa senza sovrapposizione darebbe $157\text{ ms}$ senza header; all'esame specificare sempre il modello con pipeline).

---

### Esercizio 3 `[STIMA]`: Throughput e collo di bottiglia con flussi interferenti
Teoria: [01-introduzione-e-fondamenti.md](01-introduzione-e-fondamenti.md) / [12-esercizi-sereno-cap1-cap2.md#capitolo-1](12-esercizi-sereno-cap1-cap2.md#capitolo-1).

**Testo**: Si consideri una rete con due flussi attivi tra $A$ e $B$ e un flusso tra $C$ ed $S$. I flussi attraversano una dorsale condivisa tra due router $R_1$ e $R_2$ con capacità $C_{\text{dorsale}} = 10\text{ Mbps}$.
I collegamenti di accesso sono:
- Link $A \to R_1$: $5\text{ Mbps}$;
- Link $C \to R_1$: $4\text{ Mbps}$;
- Link $R_2 \to B$: $6\text{ Mbps}$;
- Link $R_2 \to S$: $8\text{ Mbps}$.
I router dividono la capacità equamente (*fair share*) tra i flussi su ciascun link.
1. Determinare il throughput per ciascuno dei due flussi tra $A$ e $B$.
2. Determinare il throughput del flusso tra $C$ ed $S$.
3. Identificare il collegamento collo di bottiglia per ciascuna coppia.

**Svolgimento**:
1. Tra $A$ e $B$ vi sono 2 flussi. Sul link $A \to R_1$ la capacità di $5\text{ Mbps}$ è divisa tra i 2 flussi: $2{,}5\text{ Mbps}$ per flusso.
   Sul link $R_2 \to B$ la capacità è $6\text{ Mbps}$ (fino a $3\text{ Mbps}$ per flusso).
   Sulla dorsale $R_1 \to R_2$ transitano 3 flussi in totale (2 di $A-B$ e 1 di $C-S$): la quota disponibile è $10 / 3 \approx 3{,}33\text{ Mbps}$ per flusso.
   Il minimo tra le quote è dato dal link $A \to R_1$: **Throughput A-B**: $2{,}5\text{ Mbps}$ per flusso.
2. Il flusso $C \to S$ ha accesso a $4\text{ Mbps}$ sul link $C \to R_1$. Sulla dorsale ha a disposizione $10 - 2 \cdot 2{,}5 = 5\text{ Mbps}$ (o per fair-share almeno $3{,}33\text{ Mbps}$, ma $C \to R_1$ limita a $4\text{ Mbps}$). Sul link $R_2 \to S$ ha $8\text{ Mbps}$.
   Il minimo è dato dal link di accesso $C \to R_1$: **Throughput C-S**: $4\text{ Mbps}$.
3. **Colli di bottiglia**:
   - Per i flussi $A-B$: il link di accesso $A \to R_1$ ($2{,}5\text{ Mbps}$ a testa);
   - Per il flusso $C-S$: il link di accesso $C \to R_1$ ($4\text{ Mbps}$).

---

### Esercizio 4 `[STIMA]`: Dimensionamento e multiplexing statistico (Binomiale)
Teoria: [01-introduzione-e-fondamenti.md](01-introduzione-e-fondamenti.md) / [12-esercizi-sereno-cap1-cap2.md#capitolo-1](12-esercizi-sereno-cap1-cap2.md#capitolo-1).

**Testo**: Un collegamento condiviso ha una capacità totale $C = 20\text{ Mbps}$. Ciascun utente, quando trasmette, genera traffico a velocità costante di $1\text{ Mbps}$, ma trasmette solo per il $10\%$ del tempo ($p = 0{,}1$).
1. Con commutazione di circuito tradizionale, quanti utenti possono essere supportati contemporaneamente senza degradazione?
2. Con commutazione di pacchetto, se vi sono $N = 100$ utenti, esprimere la probabilità che esattamente $k = 15$ utenti trasmettano simultaneamente e la probabilità che il collegamento sia sovraccarico (più di 20 utenti attivi).

**Svolgimento**:
1. Con commutazione di circuito ogni utente richiede una quota dedicata di $1\text{ Mbps}$:
   $$N_{\text{circ}} = \frac{C}{1\text{ Mbps}} = \frac{20}{1} = \mathbf{20\text{ utenti}}$$
2. Con commutazione di pacchetto il numero di utenti attivi $X$ segue una distribuzione binomiale $X \sim B(N, p)$ con $N = 100$ e $p = 0{,}1$:
   $$P(X = 15) = \binom{100}{15} (0{,}1)^{15} (0{,}9)^{85} \approx 0{,}0327\text{ (circa } 3{,}27\%)$$
   La probabilità di congestione/sovraccarico corrisponde a più di 20 utenti attivi:
   $$P(X > 20) = \sum_{k=21}^{100} \binom{100}{k} (0{,}1)^k (0{,}9)^{100-k} \approx 0{,}00117\text{ (circa lo } 0{,}12\%)$$
   Il multiplexing statistico consente di servire 100 utenti con una probabilità di saturazione inferiore all'un percento.

---

### Esercizio 5 `[STIMA]`: Tempo di risposta HTTP non persistente vs persistente
Teoria: [02-livello-applicazione.md](02-livello-applicazione.md) / [08-esercizi-cap2.md](08-esercizi-cap2.md).

**Testo**: Un client richiede a un server web un documento HTML base contenente riferimenti a $8$ oggetti immagine residenti sullo stesso server.
Il tempo di andata e ritorno per la risoluzione DNS è $RTT_{\text{DNS}} = 50\text{ ms}$, mentre il tempo di andata e ritorno verso il web server è $RTT_0 = 40\text{ ms}$. Si assumano tempi di trasmissione e ricezione dei pacchetti trascurabili rispetto all'RTT.
Calcolare il tempo totale di caricamento della pagina web nei seguenti tre scenari:
1. HTTP/1.0 non persistente senza connessioni TCP parallele;
2. HTTP/1.0 non persistente con un massimo di 4 connessioni TCP parallele;
3. HTTP/1.1 persistente con pipelining su una singola connessione TCP.

**Svolgimento**:
1. **HTTP/1.0 non persistente seriale**:
   - Risoluzione DNS: $RTT_{\text{DNS}} = 50\text{ ms}$;
   - Oggetto base HTML: $1\text{ RTT}_0$ (handshake TCP) $+ 1\text{ RTT}_0$ (richiesta/risposta HTTP) $= 2\text{ RTT}_0 = 80\text{ ms}$;
   - Per ciascuno degli 8 oggetti: nuova connessione TCP $\implies 8 \cdot 2\text{ RTT}_0 = 16\text{ RTT}_0 = 640\text{ ms}$;
   - Totale: $50 + 80 + 640 = \mathbf{770\text{ ms}}$.
2. **HTTP/1.0 non persistente con 4 connessioni parallele**:
   - DNS + oggetto base: $RTT_{\text{DNS}} + 2\text{ RTT}_0 = 50 + 80 = 130\text{ ms}$;
   - Gli 8 oggetti vengono scaricati in due round da 4 connessioni parallele: ciascun round impiega $2\text{ RTT}_0$:
     $$2 \cdot (2\text{ RTT}_0) = 4\text{ RTT}_0 = 160\text{ ms}$$
   - Totale: $130 + 160 = \mathbf{290\text{ ms}}$.
3. **HTTP/1.1 persistente con pipelining**:
   - DNS + oggetto base: $RTT_{\text{DNS}} + 2\text{ RTT}_0 = 130\text{ ms}$;
   - Tutti gli 8 oggetti vengono richiesti simultaneamente sulla connessione TCP già aperta: $1\text{ RTT}_0 = 40\text{ ms}$;
   - Totale: $130 + 40 = \mathbf{170\text{ ms}}$.

---

### Esercizio 6 `[STIMA]`: Risoluzione DNS iterativa vs ricorsiva
Teoria: [02-livello-applicazione.md](02-livello-applicazione.md) / [08-esercizi-cap2.md](08-esercizi-cap2.md).

**Testo**: Un host invia una query DNS per risolvere il nome `www.polito.it`.
La gerarchia DNS prevede:
- Local DNS Server ($RTT_{\text{local}} = 5\text{ ms}$ dall'host);
- Root DNS Server ($RTT_{\text{root}} = 30\text{ ms}$ dal Local DNS);
- TLD DNS Server per `.it` ($RTT_{\text{tld}} = 25\text{ ms}$ dal Local DNS);
- Authoritative DNS Server per `polito.it` ($RTT_{\text{auth}} = 20\text{ ms}$ dal Local DNS).
Assumendo che nessuna cache contenga record pregressi:
1. Calcolare il tempo totale di risoluzione con query iterativa gestita dal Local DNS.
2. Calcolare il tempo nel caso in cui il record A sia già presente nella cache locale del Local DNS.

**Svolgimento**:
1. **Query iterativa**:
   - Host $\to$ Local DNS: $RTT_{\text{local}} = 5\text{ ms}$;
   - Local DNS $\to$ Root DNS (riceve referral per `.it`): $RTT_{\text{root}} = 30\text{ ms}$;
   - Local DNS $\to$ TLD `.it` (riceve referral per `polito.it`): $RTT_{\text{tld}} = 25\text{ ms}$;
   - Local DNS $\to$ Authoritative `polito.it` (riceve record A): $RTT_{\text{auth}} = 20\text{ ms}$;
   - Local DNS risponde all'host: compreso nel $RTT_{\text{local}}$.
   - Tempo totale: $RTT_{\text{local}} + RTT_{\text{root}} + RTT_{\text{tld}} + RTT_{\text{auth}} = 5 + 30 + 25 + 20 = \mathbf{80\text{ ms}}$.
2. **Cache hit al Local DNS**:
   - Il Local DNS risponde immediatamente all'host:
     $$T_{\text{hit}} = RTT_{\text{local}} = \mathbf{5\text{ ms}}$$

---

### Esercizio 7 `[STIMA]`: Ritardo medio con Web Cache Proxy e intensità di traffico
Teoria: [02-livello-applicazione.md](02-livello-applicazione.md) / [12-esercizi-sereno-cap1-cap2.md#capitolo-2](12-esercizi-sereno-cap1-cap2.md#capitolo-2).

**Testo**: Una rete locale aziendale è collegata a Internet tramite un link di accesso con capacità $R = 15\text{ Mbps}$.
- La dimensione media degli oggetti web richiesti è $L = 850.000\text{ bit}$;
- La frequenza media di richieste generate dai client interni è di $16\text{ richieste/s}$;
- Il tempo medio per soddisfare una richiesta da un server di origine attraverso Internet (quando la richiesta esce dalla rete locale) è $RTT_{\text{Internet}} = 2\text{ s}$;
- La rete locale dispone di un proxy cache con hit rate $P = 0{,}40$ (il $40\%$ delle richieste viene soddisfatto localmente in un tempo trascurabile $T_{\text{LAN}} \approx 10\text{ ms}$).
Calcolare l'intensità di traffico sul link di accesso e il tempo medio di risposta sperimentato dagli utenti.

**Svolgimento**:
1. **Traffico sul link di accesso con cache**:
   - Poiché il $40\%$ è servito dalla cache, sul link di accesso transita solo il $60\%$ delle richieste ($Q = 1 - P = 0{,}60$):
     $$\lambda_{\text{accesso}} = 16 \cdot 0{,}60 = 9{,}6\text{ richieste/s}$$
2. **Intensità di traffico** $\rho$:
   $$\rho = \frac{\lambda_{\text{accesso}} \cdot L}{R} = \frac{9{,}6 \cdot 850.000}{15.000.000} = \frac{8.160.000}{15.000.000} = \mathbf{0{,}544}$$
3. **Ritardo sul link di accesso** (formula delle code $M/M/1$):
   $$d_{\text{accesso}} = \frac{L/R}{1 - \rho} = \frac{850.000 / 15.000.000}{1 - 0{,}544} = \frac{0{,}0567\text{ s}}{0{,}456} \approx 0{,}124\text{ s} = 124\text{ ms}$$
4. **Tempo medio totale di risposta**:
   - Per le richieste in cache (40%): $T_{\text{hit}} = T_{\text{LAN}} = 10\text{ ms} = 0{,}01\text{ s}$;
   - Per le richieste non in cache (60%): $T_{\text{miss}} = T_{\text{LAN}} + d_{\text{accesso}} + RTT_{\text{Internet}} = 0{,}01 + 0{,}124 + 2{,}0 = 2{,}134\text{ s}$;
   - Tempo medio:
     $$T_{\text{medio}} = P \cdot T_{\text{hit}} + (1 - P) \cdot T_{\text{miss}} = 0{,}40 \cdot 0{,}01 + 0{,}60 \cdot 2{,}134 = 0{,}004 + 1{,}2804 = \mathbf{1{,}284\text{ s}}$$

---

### Esercizio 8 `[STIMA]`: Tempo di distribuzione in architetture Client-Server vs P2P
Teoria: [02-livello-applicazione.md](02-livello-applicazione.md) / [08-esercizi-cap2.md](08-esercizi-cap2.md).

**Testo**: Un server deve distribuire un file di dimensione $F = 15\text{ Gbit}$ a $N = 100$ peer.
- Velocità di upload del server: $u_s = 30\text{ Mbps}$;
- Ciascun peer ha velocità di download $d = 2\text{ Mbps}$ e velocità di upload $u = 1\text{ Mbps}$.
Calcolare il tempo minimo di distribuzione sia in modalità Client-Server che in modalità P2P.

**Svolgimento**:
1. **Modello Client-Server**:
   $$D_{\text{CS}} \ge \max\left\lbrace \frac{N \cdot F}{u_s}, \frac{F}{d_{\text{min}}} \right\rbrace = \max\left\lbrace \frac{100 \cdot 15.000\text{ Mbit}}{30\text{ Mbps}}, \frac{15.000\text{ Mbit}}{2\text{ Mbps}} \right\rbrace$$
   $$D_{\text{CS}} \ge \max\left\lbrace 50.000\text{ s}, 7.500\text{ s} \right\rbrace = \mathbf{50.000\text{ s}}\text{ (circa } 13{,}89\text{ ore)}$$
2. **Modello P2P**:
   $$D_{\text{P2P}} \ge \max\left\lbrace \frac{F}{u_s}, \frac{F}{d_{\text{min}}}, \frac{N \cdot F}{u_s + \sum_{i=1}^N u_i} \right\rbrace$$
   - Terzo termine:
     $$\frac{100 \cdot 15.000}{30 + 100 \cdot 1} = \frac{1.500.000}{130} \approx 11.538{,}46\text{ s}$$
   - Massimo tra i termini: $\max(500\text{ s}, 7.500\text{ s}, 11.538\text{ s}) = \mathbf{11.538\text{ s}}\text{ (circa } 3{,}20\text{ ore)}$.

---

### Esercizio 9 `[STIMA]`: Stima dell'RTT e Timeout in TCP (RFC 6298)
Teoria: [05-tcp-trasferimento-affidabile-e-connessione.md](05-tcp-trasferimento-affidabile-e-connessione.md).

**Testo**: Sia $\text{EstimatedRTT}_0 = 100\text{ ms}$ e $\text{DevRTT}_0 = 10\text{ ms}$ all'istante iniziale. Si assume $\alpha = 0{,}125$ e $\beta = 0{,}25$.
Vengono misurati consecutivamente due valori di SampleRTT: $\text{SampleRTT}_1 = 120\text{ ms}$ e $\text{SampleRTT}_2 = 80\text{ ms}$.
Calcolare l'evoluzione di EstimatedRTT, DevRTT e il rispettivo valore di TimeoutInterval dopo ciascuna misura.

**Svolgimento**:
1. **Dopo la prima misura** ($\text{SampleRTT}_1 = 120\text{ ms}$):
   - $\text{EstimatedRTT}_1 = (1 - 0{,}125) \cdot 100 + 0{,}125 \cdot 120 = 87{,}5 + 15 = \mathbf{102{,}5\text{ ms}}$;
   - $\text{DevRTT}_1 = (1 - 0{,}25) \cdot 10 + 0{,}25 \cdot |120 - 102{,}5| = 7{,}5 + 0{,}25 \cdot 17{,}5 = 7{,}5 + 4{,}375 = \mathbf{11{,}875\text{ ms}}$;
   - $\text{TimeoutInterval}_1 = \text{EstimatedRTT}_1 + 4 \cdot \text{DevRTT}_1 = 102{,}5 + 4 \cdot 11{,}875 = 102{,}5 + 47{,}5 = \mathbf{150\text{ ms}}$.
2. **Dopo la seconda misura** ($\text{SampleRTT}_2 = 80\text{ ms}$):
   - $\text{EstimatedRTT}_2 = 0{,}875 \cdot 102{,}5 + 0{,}125 \cdot 80 = 89{,}6875 + 10 = \mathbf{99{,}69\text{ ms}}$;
   - $\text{DevRTT}_2 = 0{,}75 \cdot 11{,}875 + 0{,}25 \cdot |80 - 99{,}69| = 8{,}90625 + 0{,}25 \cdot 19{,}69 \approx 8{,}906 + 4{,}922 = \mathbf{13{,}83\text{ ms}}$;
   - $\text{TimeoutInterval}_2 = 99{,}69 + 4 \cdot 13{,}83 \approx \mathbf{155\text{ ms}}$.

---

### Esercizio 10 `[STIMA]`: Throughput medio di TCP (AIMD e modello a dente di sega)
Teoria: [06-tcp-controllo-flusso-congestione-evoluzione.md](06-tcp-controllo-flusso-congestione-evoluzione.md).

**Testo**: Una connessione TCP opera su un percorso con $RTT = 100\text{ ms}$ e $MSS = 1.460\text{ Byte} = 11.680\text{ bit}$. La finestra oscilla linearmente in regime di Congestion Avoidance tra $W/2$ e $W$ segmenti, subendo una perdita periodica ogni qual volta raggiunge $W = 60\text{ segmenti}$.
1. Calcolare il throughput minimo, massimo e medio della connessione.
2. Calcolare la probabilità di perdita dei pacchetti $L$ corrispondente a tale finestra secondo la formula approssimata di Mathis: $\text{Throughput} \approx \frac{1{,}22 \cdot MSS}{RTT \cdot \sqrt{L}}$.

**Svolgimento**:
1. **Throughput estremi e medio**:
   - $W_{\text{min}} = W / 2 = 30\text{ segmenti}$; $W_{\text{max}} = 60\text{ segmenti}$;
   - Finestra media: $W_{\text{medio}} = \frac{W_{\text{min}} + W_{\text{max}}}{2} = \frac{30 + 60}{2} = 45\text{ segmenti}$;
   - $\text{Throughput}_{\text{min}} = \frac{30 \cdot 11.680\text{ bit}}{0{,}1\text{ s}} = 3{,}504\text{ Mbps}$;
   - $\text{Throughput}_{\text{max}} = \frac{60 \cdot 11.680\text{ bit}}{0{,}1\text{ s}} = 7{,}008\text{ Mbps}$;
   - $\text{Throughput}_{\text{medio}} = \frac{45 \cdot 11.680\text{ bit}}{0{,}1\text{ s}} = \mathbf{5{,}256\text{ Mbps}}$.
2. **Probabilità di perdita** $L$:
   - Numero di pacchetti trasmessi in un ciclo a dente di sega da $W/2$ a $W$:
     $$N_{\text{ciclo}} = \sum_{k=0}^{W/2} (W/2 + k) \approx \frac{3}{8} W^2 = \frac{3}{8} \cdot 3.600 = 1.350\text{ pacchetti}$$
   - Avvenendo 1 perdita per ciclo: $L = \frac{1}{1.350} \approx \mathbf{0{,}00074}\text{ (circa } 0{,}074\%)$.

---

### Esercizio 11 `[STIMA]`: Go-Back-N vs Selective Repeat: dimensione massima della finestra
Teoria: [04-livello-trasporto-e-udp.md](04-livello-trasporto-e-udp.md) / [05-tcp-trasferimento-affidabile-e-connessione.md](05-tcp-trasferimento-affidabile-e-connessione.md).

**Testo**: Un protocollo a finestra scorrevole impiega un campo numero di sequenza nell'header di dimensione $k = 4\text{ bit}$ (lo spazio dei numeri di sequenza è quindi $\{0, 1, \dots, 15\}$, con modulo $2^4 = 16$).
1. Determinare la massima dimensione della finestra del mittente $N$ ammissibile per il protocollo Go-Back-N (GBN) affinché non vi siano ambiguità nei riscontri.
2. Determinare la massima dimensione della finestra per il protocollo Selective Repeat (SR).
3. Mostrare con un esempio cosa accadrebbe in SR se la dimensione della finestra fosse $N = 9 > 2^{k-1}$.

**Svolgimento**:
1. **Go-Back-N**: Il ricevitore accetta solo pacchetti strettamente in ordine (finestra di ricezione $W_R = 1$). La condizione di non ambiguità è:
   $$W_S \le 2^k - 1 = 16 - 1 = \mathbf{15}$$
2. **Selective Repeat**: Il ricevitore ha finestra di ricezione $W_R = W_S$. La condizione affinché la nuova finestra di ricezione non si sovrapponga a quella precedente in caso di perdita di tutti gli ACK è:
   $$W_S + W_R \le 2^k \implies 2 W_S \le 2^k \implies W_S \le 2^{k-1} = 2^3 = \mathbf{8}$$
3. Se $W_S = 9$: il mittente invia i pacchetti $0, 1, \dots, 8$. Il ricevitore li riceve tutti correttamente e sposta la sua finestra su $[9, 10, \dots, 15, 0, 1]$. Se tutti gli ACK vanno persi, il mittente va in timeout e ritrasmette il pacchetto $0$. Il ricevitore, avendo la finestra che include $0$, scambia erroneamente la copia duplicata del vecchio pacchetto per il nuovo pacchetto $0$ del ciclo successivo.

---

### Esercizio 12 `[STIMA]`: Suddivisione di blocco CIDR in sottoreti diseguali (VLSM)
Teoria: [10-livello-rete-data-plane.md](10-livello-rete-data-plane.md) / [16-esercizi-cap4-livello-rete.md](16-esercizi-cap4-livello-rete.md).

**Testo**: È assegnato il blocco di rete `192.168.10.0/24`. Si devono progettare 4 sottoreti per soddisfare i seguenti fabbisogni di host utili:
- Rete A: 100 host;
- Rete B: 50 host;
- Rete C: 25 host;
- Rete D: 2 host (collegamento punto-punto tra router).
Determinare per ciascuna sottorete: indirizzo di rete con prefisso CIDR, subnet mask, intervallo host assegnabili e indirizzo di broadcast.

**Svolgimento**:
Ordinamento decrescente per fabbisogno:
1. **Rete A (100 host)**:
   - Bit host: $2^7 - 2 = 126 \ge 100 \implies 7\text{ bit}$. Prefisso: $32 - 7 = /25$.
   - **Rete A: `192.168.10.0/25`** (Mask: `255.255.255.128`).
   - Host utili: `192.168.10.1` – `192.168.10.126`. Broadcast: `192.168.10.127`.
2. **Rete B (50 host)**:
   - Bit host: $2^6 - 2 = 62 \ge 50 \implies 6\text{ bit}$. Prefisso: $32 - 6 = /26$.
   - **Rete B: `192.168.10.128/26`** (Mask: `255.255.255.192`).
   - Host utili: `192.168.10.129` – `192.168.10.190`. Broadcast: `192.168.10.191`.
3. **Rete C (25 host)**:
   - Bit host: $2^5 - 2 = 30 \ge 25 \implies 5\text{ bit}$. Prefisso: $32 - 5 = /27$.
   - **Rete C: `192.168.10.192/27`** (Mask: `255.255.255.224`).
   - Host utili: `192.168.10.193` – `192.168.10.222`. Broadcast: `192.168.10.223`.
4. **Rete D (2 host)**:
   - Bit host: $2^2 - 2 = 2 \ge 2 \implies 2\text{ bit}$. Prefisso: $32 - 2 = /30$.
   - **Rete D: `192.168.10.224/30`** (Mask: `255.255.255.252`).
   - Host utili: `192.168.10.225` – `192.168.10.226`. Broadcast: `192.168.10.227`.

---

### Esercizio 13 `[STIMA]`: Inoltro IP e Longest Prefix Match
Teoria: [10-livello-rete-data-plane.md](10-livello-rete-data-plane.md) / [16-esercizi-cap4-livello-rete.md](16-esercizi-cap4-livello-rete.md).

**Testo**: Un router possiede la seguente tabella di routing CIDR:
1. `130.192.0.0/16` $\to$ Interfaccia `eth0`
2. `130.192.64.0/18` $\to$ Interfaccia `eth1`
3. `130.192.64.0/20` $\to$ Interfaccia `eth2`
4. `0.0.0.0/0` (default) $\to$ Interfaccia `eth3`

Determinare l'interfaccia di inoltro per i pacchetti con i seguenti indirizzi IP di destinazione:
- Pacchetto A: `130.192.65.10`
- Pacchetto B: `130.192.120.5`
- Pacchetto C: `130.192.200.1`
- Pacchetto D: `10.0.0.1`

**Svolgimento**:
- **Pacchetto A (`130.192.65.10`)**:
  - Secondo ottetto 192 (match /16). Terzo ottetto: $65_{10} = 01000001_2$.
  - Regola 2 (`/18`): maschera include $01$ $\implies$ match ($64$ è $01000000$).
  - Regola 3 (`/20`): maschera include i primi 4 bit ($0100$) $\implies$ match!
  - Essendo `/20` il prefisso più lungo (lunghezza 20 bit contro 18 e 16), inoltro su **`eth2`**.
- **Pacchetto B (`130.192.120.5`)**:
  - Terzo ottetto: $120_{10} = 01111000_2$.
  - Regola 3 (`/20`): richiede $0100$ nei primi 4 bit (fallisce).
  - Regola 2 (`/18`): richiede $01$ nei primi 2 bit (match!). Inoltro su **`eth1`**.
- **Pacchetto C (`130.192.200.1`)**:
  - Terzo ottetto: $200_{10} = 11001000_2$.
  - Regole 2 e 3 falliscono (richiedono $01$). Corrisponde solo alla regola 1 (`/16`). Inoltro su **`eth0`**.
- **Pacchetto D (`10.0.0.1`)**:
  - Non corrisponde a nessuna regola specifica. Si attiva la rotta di default: inoltro su **`eth3`**.

---

### Esercizio 14 `[STIMA]`: Frammentazione IPv4: calcolo di offset e flag More Fragments
Teoria: [10-livello-rete-data-plane.md](10-livello-rete-data-plane.md).

**Testo**: Un datagramma IPv4 di lunghezza totale $4.000\text{ Byte}$ (incluso un header IP di $20\text{ Byte}$) deve attraversare un collegamento con MTU ($Maximum Transmission Unit$) pari a $1.500\text{ Byte}$.
Determinare quanti frammenti vengono generati, e per ciascun frammento indicare: lunghezza totale, dimensione payload, flag More Fragments (MF) e valore del campo Offset.

**Svolgimento**:
- Dati iniziali: Payload totale da trasportare = $4.000 - 20 = 3.980\text{ Byte}$.
- MTU link = $1.500\text{ Byte}$. Ciascun frammento ha header di $20\text{ Byte}$, per cui il payload massimo per frammento è $1.500 - 20 = 1.480\text{ Byte}$.
- Poiché l'offset conta blocchi da 8 Byte, verifichiamo: $1.480 / 8 = 185$ (esattamente divisibile per 8).
1. **Frammento 1**:
   - Payload: $1.480\text{ Byte}$ (da byte 0 a 1479); Lunghezza totale: $1.500\text{ Byte}$;
   - Flag MF = 1; Offset = $0 / 8 = \mathbf{0}$.
2. **Frammento 2**:
   - Payload: $1.480\text{ Byte}$ (da byte 1480 a 2959); Lunghezza totale: $1.500\text{ Byte}$;
   - Flag MF = 1; Offset = $1.480 / 8 = \mathbf{185}$.
3. **Frammento 3**:
   - Payload residuo: $3.980 - 2 \cdot 1.480 = 3.980 - 2.960 = 1.020\text{ Byte}$ (da byte 2960 a 3979);
   - Lunghezza totale: $1.020 + 20 = 1.040\text{ Byte}$;
   - Flag MF = 0 (ultimo frammento); Offset = $2.960 / 8 = \mathbf{370}$.

---

### Esercizio 15 `[STIMA]`: Algoritmo di Dijkstra (Link-State)
Teoria: [11-livello-rete-control-plane.md](11-livello-rete-control-plane.md) / [16-esercizi-cap4-livello-rete.md](16-esercizi-cap4-livello-rete.md).

**Testo**: Si consideri la rete con nodi $u, v, w, x, y, z$ e matrice dei costi dei link:
- $c(u,v) = 2$, $c(u,w) = 5$, $c(u,x) = 1$;
- $c(v,w) = 3$, $c(v,y) = 1$;
- $c(w,x) = 3$, $c(w,y) = 1$, $c(w,z) = 5$;
- $c(x,y) = 2$;
- $c(y,z) = 2$.
Applicare l'algoritmo di Dijkstra con radice nel nodo $u$ mostrando l'evoluzione di $D(n)$ e $p(n)$ ad ogni passo e determinare l'albero dei cammini minimi e la tabella di inoltro di $u$.

**Svolgimento**:
- **Inizializzazione**: $N' = \{u\}$; $D(v)=2, p=u$; $D(w)=5, p=u$; $D(x)=1, p=u$; $D(y)=\infty$; $D(z)=\infty$.
- **Passo 1**: Minimo nodo $x$ ($D(x)=1$). $N' = \{u, x\}$.
  - Aggiornamenti: $D(w) = \min(5, 1+c(x,w)=1+3=4) \implies D(w)=4, p=x$;
  - $D(y) = \min(\infty, 1+c(x,y)=1+2=3) \implies D(y)=3, p=x$.
- **Passo 2**: Minimo nodo $v$ ($D(v)=2$). $N' = \{u, x, v\}$.
  - Aggiornamento vicini di $v$: $D(y) = \min(3, 2+c(v,y)=2+1=3) \implies D(y)=3$; $D(w) = \min(4, 2+3=5) \implies D(w)=4$.
- **Passo 3**: Minimo nodo $y$ ($D(y)=3$). $N' = \{u, x, v, y\}$.
  - Aggiornamenti: $D(w) = \min(4, 3+c(y,w)=3+1=4) \implies D(w)=4$;
  - $D(z) = \min(\infty, 3+c(y,z)=3+2=5) \implies D(z)=5, p=y$.
- **Passo 4**: Minimo nodo $w$ ($D(w)=4$). $N' = \{u, x, v, y, w\}$.
  - $D(z) = \min(5, 4+5=9) \implies D(z)=5$.
- **Passo 5**: Aggiunta di $z$ ($D(z)=5$).

**Tabella di inoltro di** $u$:
- Verso $v$: costo 2, next-hop $v$;
- Verso $x$: costo 1, next-hop $x$;
- Verso $y$: costo 3, via $x \implies$ next-hop $x$;
- Verso $w$: costo 4, via $x \implies$ next-hop $x$;
- Verso $z$: costo 5, via $y$ (via $x$) $\implies$ next-hop $x$.

---

### Esercizio 16 `[STIMA]`: Distance Vector e dinamica del Count-to-Infinity
Teoria: [11-livello-rete-control-plane.md](11-livello-rete-control-plane.md).

**Testo**: Tre nodi $X, Y, Z$ sono collegati in linea: $X \longleftrightarrow Y \longleftrightarrow Z$.
I costi dei link sono $c(X,Y) = 4$ e $c(Y,Z) = 1$.
1. A regime, quali sono i vettori delle distanze per la destinazione $X$ mantenuti da $Y$ e da $Z$?
2. All'istante $t_0$, il link tra $X$ e $Y$ subisce un improvviso guasto e il suo costo diventa $c(X,Y) = 60$. Descrivere come si manifesta il problema del conteggio all'infinito (*count-to-infinity*) tra $Y$ e $Z$ e spiegare in che modo la tecnica dell'*Inversione Avvelenata* (*Poisoned Reverse*) previene questo loop specifico a 2 nodi.

**Svolgimento**:
1. **A regime**:
   - $Y$ raggiunge $X$ direttamente con costo $D_Y(X) = 4$ (next-hop $X$);
   - $Z$ raggiunge $X$ transitando per $Y$ con costo $D_Z(X) = c(Z,Y) + D_Y(X) = 1 + 4 = 5$ (next-hop $Y$).
2. **Guasto e Count-to-Infinity**:
   - All'istante del guasto ($c(X,Y) = 60$), $Y$ ricalcola la distanza da $X$:
     $$D_Y(X) = \min(c(Y,X), c(Y,Z) + D_Z(X)) = \min(60, 1 + 5) = 6$$
   - $Y$ commette l'errore di instradare verso $Z$, ignorando che la stima di $Z$ ($D_Z(X) = 5$) dipendeva dal percorso attraverso $Y$ stesso!
   - Nel ciclo successivo, $Z$ riceve $D_Y(X) = 6$ e aggiorna $D_Z(X) = 1 + 6 = 7$.
   - L'aggiornamento rimbalza tra $Y$ e $Z$ incrementando il costo di 2 ad ogni passo fino a raggiungere $D_Y(X) > 60$.
3. **Soluzione con Poisoned Reverse**:
   - Poiché $Z$ raggiunge $X$ attraverso $Y$, $Z$ dichiara a $Y$ una distanza infinita: $D_Z(X) = \infty$.
   - Al momento del guasto, $Y$ valuta: $D_Y(X) = \min(60, 1 + \infty) = 60$.
   - Il loop viene interrotto all'istante e $Y$ seleziona immediatamente il valore corretto 60 senza cicli di ricalcolo.

---

### Esercizio 17 `[STIMA]`: Handshake TLS 1.2 vs TLS 1.3: latenza di connessione
Teoria: [15-tls.md](15-tls.md).

**Testo**: Un client web deve stabilire una connessione sicura HTTPS verso un server remoto.
Il tempo di andata e ritorno tra client e server è $RTT = 40\text{ ms}$.
1. Calcolare la latenza totale (espressa in multipli di RTT e in millisecondi) per inviare la prima richiesta HTTP GET protetta nel caso di TLS 1.2 (Full Handshake RSA/DHE classico dopo handshake TCP a 3 vie).
2. Calcolare la medesima latenza nel caso di TLS 1.3 (1-RTT Handshake con scambio chiavi Diffie-Hellman combinato nel `ClientHello`).
3. Qual è il vantaggio offerto dalla modalità 0-RTT (Session Resumption) di TLS 1.3?

**Svolgimento**:
1. **TLS 1.2 Full Handshake**:
   - Handshake TCP: $1\text{ RTT}$ (SYN $\to$ SYN-ACK $\to$ ACK);
   - Handshake TLS 1.2:
     - ClientHello $\to$ ServerHello + Certificate + ServerKeyExchange + ServerHelloDone ($1\text{ RTT}$);
     - ClientKeyExchange + ChangeCipherSpec + Finished $\to$ Server Finished ($1\text{ RTT}$);
   - Totale prima di poter inviare dati applicativi: $1\text{ (TCP)} + 2\text{ (TLS)} = 3\text{ RTT} = 3 \cdot 40 = \mathbf{120\text{ ms}}$.
2. **TLS 1.3 Standard (1-RTT)**:
   - Handshake TCP: $1\text{ RTT}$;
   - Handshake TLS 1.3: il client invia nel `ClientHello` le sue quote crittografiche (Key Share). Il server risponde con `ServerHello`, certificato e `Finished` in $1\text{ RTT}$.
   - Il client può inviare la prima richiesta HTTP GET cifrata subito dopo $1\text{ RTT}$ TLS:
     $$\text{Latenza} = 1\text{ (TCP)} + 1\text{ (TLS)} = 2\text{ RTT} = 2 \cdot 40 = \mathbf{80\text{ ms}}$$
3. **TLS 1.3 0-RTT Resumption**: Se il client ha già visitato il server in precedenza, può inviare i dati applicativi (*Early Data*) contestualmente al `ClientHello` crittografati con la chiave pre-condivisa (PSK), riducendo la fase TLS a **0 RTT aggiuntivi**.

---

### Esercizio 18 `[STIMA]`: Crittografia a chiave pubblica RSA
Teoria: [14-sicurezza-crittografia-controllo-accessi-pki.md](14-sicurezza-crittografia-controllo-accessi-pki.md).

**Testo**: Si generi una coppia di chiavi RSA con i numeri primi $p = 7$ e $q = 11$.
1. Calcolare il modulo $n$ e il valore della funzione toziente di Eulero $\phi(n)$.
2. Scelto l'esponente pubblico $e = 13$, verificare che sia coprimo con $\phi(n)$ e determinare l'esponente privato $d$ tale che $e \cdot d \equiv 1 \pmod{\phi(n)}$.
3. Cifrare il messaggio numerico in chiaro $m = 8$ ottenendo il testo cifrato $c$.
4. Verificare la decifratura calcolando $m' = c^d \pmod n$.

**Svolgimento**:
1. Calcolo di $n$ e $\phi(n)$:
   - $n = p \cdot q = 7 \cdot 11 = \mathbf{77}$;
   - $\phi(n) = (p - 1)(q - 1) = 6 \cdot 10 = \mathbf{60}$.
2. Calcolo di $d$:
   - $\text{MCD}(13, 60) = 1$ (coprimi).
   - Cerchiamo $d$ tale che $13 \cdot d \equiv 1 \pmod{60}$:
     - Per $k=1$: $61 / 13$ non intero; per $k=8$: $13 \cdot d = 8 \cdot 60 + 1 = 481 \implies d = 481 / 13 = \mathbf{37}$.
   - Chiave pubblica: $(n=77, e=13)$; Chiave privata: $(n=77, d=37)$.
3. Cifratura di $m = 8$:
   $$c = m^e \bmod n = 8^{13} \bmod 77$$
   - $8^2 = 64 \equiv -13 \pmod{77}$;
   - $8^4 \equiv (-13)^2 = 169 \equiv 15 \pmod{77}$;
   - $8^8 \equiv 15^2 = 225 \equiv 71 \equiv -6 \pmod{77}$;
   - $8^{13} = 8^8 \cdot 8^4 \cdot 8^1 \equiv (-6) \cdot 15 \cdot 8 = -90 \cdot 8 \equiv (-13) \cdot 8 = -104 \equiv \mathbf{50} \pmod{77}$.
   - Testo cifrato: $c = 50$.
4. Decifratura:
   $$m' = 50^{37} \bmod 77 = \mathbf{8}$$ (il messaggio decifrato coincide con il chiaro iniziale).

---

### Esercizio 19 `[STIMA]`: Aggregazione di rotte BGP ed eliminazione ridondanze
Teoria: [11-livello-rete-control-plane.md](11-livello-rete-control-plane.md).

**Testo**: Un Autonomous System (AS) possiede le seguenti quattro reti contigue:
- `200.10.0.0/24`
- `200.10.1.0/24`
- `200.10.2.0/24`
- `200.10.3.0/24`
1. Esprimere l'annuncio aggregato BGP (CIDR supernetting) che l'AS può diffondere ai propri provider per ridurre la dimensione della tabella di routing globale.
2. Se l'AS assegna la sottorete `200.10.3.0/24` a un cliente che cambia provider ma mantiene il proprio indirizzo IP (*IP multihoming*), come deve configurare gli annunci BGP per garantire la corretta raggiungibilità di tutte le destinazioni?

**Svolgimento**:
1. **Aggregazione**:
   - I terzi ottetti in binario sono:
     - $0_{10} = 00000000_2$
     - $1_{10} = 00000001_2$
     - $2_{10} = 00000010_2$
     - $3_{10} = 00000011_2$
   - I primi 6 bit del terzo ottetto sono identici (`000000`).
   - Lunghezza del prefisso aggregato: $16 + 6 = 22$ bit.
   - Rotta aggregata BGP diffusa: **`200.10.0.0/22`** (sostituisce 4 rotte /24 con una sola riga).
2. **Caso di multihoming**:
   - Il nuovo provider del cliente annuncerà la rotta più specifica `200.10.3.0/24`.
   - L'AS originario deve continuare ad annunciare la supernet `200.10.0.0/22`. Per la regola del *Longest Prefix Match*, il traffico destinato a `200.10.3.0/24` verrà instradato verso il nuovo provider, mentre tutto il traffico destinato a `.0`, `.1` e `.2` continuerà a raggiungere correttamente l'AS originario tramite la rotta `/22`.

---

### Esercizio 20 `[STIMA]`: NAT e conservazione delle porte (Port Overloading)
Teoria: [10-livello-rete-data-plane.md](10-livello-rete-data-plane.md) / [16-esercizi-cap4-livello-rete.md](16-esercizi-cap4-livello-rete.md).

**Testo**: Un router NAT con un solo indirizzo IP pubblico WAN `198.51.100.1` deve gestire contemporaneamente le connessioni di 500 host interni su una rete privata `10.0.0.0/8`.
1. Teoricamente, qual è il numero massimo di connessioni TCP simultanee che il router NAT può supportare verso lo stesso server web remoto (`203.0.113.5:80`)?
2. Spiegare perché la tabella di traduzione NAT memorizza la quadrupla completa (o 5-tupla) e non solo la coppia `(IP_privato, porta_privata)`.

**Svolgimento**:
1. **Numero massimo di connessioni verso lo stesso server**:
   - Una connessione TCP è identificata univocamente dalla 5-tupla:
     $$(\text{IP sorgente, Porta sorgente, IP destinazione, Porta destinazione, Protocollo})$$
   - L'IP sorgente è fissato all'IP pubblico del router NAT (`198.51.100.1`); l'IP e la porta di destinazione sono fissati (`203.0.113.5`, `80`); il protocollo è TCP.
   - Di conseguenza, l'unico grado di libertà per distinguere le connessioni aperte verso quello specifico server è la **porta sorgente WAN** allocata dal router NAT.
   - Poiché il campo porta TCP è a 16 bit ($2^{16} = 65.536$) e sottraendo le porte riservate (0–1023), rimangono disponibili circa $64.512$ **connessioni simultanee verso quel medesimo endpoint**.
2. **Necessità della 5-tupla**:
   - Se due host interni diversi aprono connessioni verso due server web remoti distinti (es. Server A porta 80 e Server B porta 80), il router NAT può riutilizzare la medesima porta sorgente WAN (es. 45000), poiché i pacchetti di ritorno saranno comunque distinti univocamente dall'indirizzo IP del mittente esterno. Memorizzare l'IP e la porta remota permette al NAT di moltiplicare la capacità di connessione ben oltre il limite delle $65.535$ porte locali.

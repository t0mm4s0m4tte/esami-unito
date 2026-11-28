# 19 – Reti wireless e mobilità (Wi-Fi 802.11, CDMA, Bluetooth e gestione della mobilità)

Fonte: slide `7 - Wireless` e `Wireless & Mobility (Botta)` (`Chapter_7_v8.2.pdf`, 57 slide, Moodle Reti e Sicurezza delle Reti 2026/27; Capitolo 7 di Kurose-Ross, *Computer Networking: A Top-Down Approach*, 8ª ed.). Convenzione: `[INT]` = integrazione o calcolo mio, `[DA VERIFICARE]` = punto ambiguo.

## Mappa degli argomenti

- Elementi di una rete wireless (wireless host, base station, wireless link) e modalità infrastruttura vs ad-hoc
- Tassonomia delle reti wireless (single-hop vs multi-hop, con o senza infrastruttura)
- Caratteristiche fisiche dei collegamenti wireless: attenuazione (*path loss*), propagazione multi-percorso (*multipath*) e tempo di coerenza, rapporto segnale-rumore (SNR vs BER), problema del terminale nascosto (*hidden terminal*)
- Code Division Multiple Access (CDMA): codifica con sequenze di chipping ortogonali e decodifica in presenza di interferenza
- WLAN IEEE 802.11 (Wi-Fi):
  - Standard (802.11b/g/n/ac/ax/af/ah), architettura BSS e canali
  - Scansione passiva (beacon) e attiva (Probe Request/Response) per l'associazione all'AP
  - Protocollo di accesso multiplo CSMA/CA (DIFS, SIFS, ACK) e prenotazione RTS/CTS
  - Struttura del frame 802.11 a 4 indirizzi MAC e conversione 802.11 $\leftrightarrow$ 802.3 nell'Access Point
  - Mobilità all'interno della stessa sottorete IP, adattamento dinamico della velocità (*rate adaptation*) e risparmio energetico (*power management*)
- Reti personali Bluetooth: architettura piconet master/client/parked, TDM + FDM frequency hopping
- Gestione della mobilità a livello di rete:
  - Spettro della mobilità, *home network* (HSS / Home Agent) e *visited network*
  - Registrazione della posizione, instradamento indiretto (*indirect routing* con tunneling e *triangle routing*) e instradamento diretto (*direct routing*)
  - Cenni a 4G/5G, Mobile IP (RFC 5944) e impatto del wireless e della mobilità su TCP

---

## 1. Elementi e tassonomia delle reti wireless

Una rete wireless e mobile affronta due sfide distinte: la **comunicazione su collegamento wireless** (trasmissione radio soggetta ad attenuazione, rumore e interferenze) e la **gestione della mobilità** (mantenimento della raggiungibilità e delle connessioni attive quando un nodo cambia il proprio punto di aggancio alla rete). L'architettura di una rete wireless comprende tre componenti fondamentali:
1. **Wireless host**: dispositivi finali (laptop, smartphone, nodi IoT) che eseguono le applicazioni; possono essere in movimento oppure completamente stazionari (*wireless non implica necessariamente mobilità*).
2. **Base station**: stazione fissa tipicamente connessa alla rete cablata che funge da *relay* a livello di collegamento, inoltrando i pacchetti tra l'infrastruttura cablata e gli host wireless presenti nella propria area di copertura (*cell*). Ne sono esempi le torri cellulari 4G/5G e gli **Access Point (AP)** delle reti Wi-Fi 802.11.
3. **Wireless link**: il canale radio che connette i dispositivi mobili alla stazione base (o che funge da dorsale wireless), regolato da un protocollo di accesso multiplo e caratterizzato da bande di frequenza, velocità di trasmissione ($R$) e portate massime molto variabili (da $2\text{ Mbps}$ entro $10\text{ m}$ per Bluetooth, fino a $11\text{ Mbps}$–$14\text{ Gbps}$ entro $30$–$70\text{ m}$ per le generazioni Wi-Fi 802.11b/g/n/ac/ax, e fino a $10\text{ Gbps}$ su raggi di $4$–$15\text{ km}$ per il 5G).

Una rete wireless può operare in **modalità infrastruttura** (*infrastructure mode*), nella quale tutti gli host comunicano attraverso una stazione base collegata alla rete cablata (e il passaggio di un dispositivo mobile dal raggio di copertura di una stazione base a un'altra prende il nome di **handoff** o *handover*), oppure in **modalità ad-hoc**, priva di stazioni base, in cui i nodi trasmettono solo verso altri nodi entro la propria portata radio e si auto-organizzano per instradare i pacchetti tra loro. Incrociando la presenza/assenza di infrastruttura con il numero di salti wireless, si ottiene la tassonomia a quattro quadranti:
- **Single-hop con infrastruttura**: l'host si collega in un solo salto radio a una stazione base connessa a Internet (Wi-Fi 802.11, reti cellulari 4G/5G).
- **Single-hop senza infrastruttura**: i nodi comunicano direttamente tra loro a un salto senza connessione alla rete Internet globale (Bluetooth, reti ad-hoc locali).
- **Multi-hop con infrastruttura**: un host può dover attraversare diversi nodi wireless intermedi (*relay*) per raggiungere la stazione base collegata a Internet (*wireless mesh networks*).
- **Multi-hop senza infrastruttura**: nessuna stazione base; i nodi inoltrano i pacchetti attraverso più salti mobili per comunicare tra loro (**MANET**, *Mobile Ad-hoc Networks*, e **VANET**, reti veicolari).

---

## 2. Caratteristiche fisiche dei collegamenti wireless e terminale nascosto

Rispetto a un cavo in fibra o in rame, la trasmissione radio presenta quattro criticità fisiche fondamentali che condizionano il progetto dei protocolli di livello 2:
1. **Attenuazione del segnale (*Fading / Path Loss*)**: l'onda elettromagnetica perde potenza man mano che si propaga nello spazio libero. La perdita di percorso nello spazio libero (*free-space path loss*) cresce proporzionalmente a $(f \cdot d)^2$, dove $f$ è la frequenza della portante e $d$ la distanza tra trasmettitore e ricevitore: frequenze più elevate o distanze maggiori comportano un'attenuazione molto più severa.
2. **Propagazione multi-percorso (*Multipath propagation*)**: il segnale radio si riflette sul suolo, sugli edifici e sugli ostacoli, cosicché al ricevitore giungono più repliche dello stesso impulso lungo cammini di lunghezza diversa (il percorso diretto in visibilità ottica *Line-of-Sight*, LOS, seguito dalle copie riflesse con leggero ritardo), sfocando il segnale ricevuto. Si definisce **tempo di coerenza $T_c$** l'intervallo di tempo durante il quale un bit rimane presente sul canale al ricevitore: poiché i tempi di coerenza di bit successivi non possono sovrapporsi senza generare interferenza intersimbolica, $T_c$ limita la massima velocità di trasmissione raggiungibile ed è inversamente proporzionale sia alla frequenza sia alla velocità di movimento del ricevitore.
3. **Interferenze e rapporto Segnale/Rumore (SNR vs BER)**: le bande radio condivise subiscono interferenze da altre reti e da apparecchiature elettromagnetiche (motori, forni a microonde). Il **Signal-to-Noise Ratio (SNR)**, misurato in decibel ($\text{dB}$), esprime il rapporto tra la potenza del segnale utile e la potenza del rumore di fondo: un SNR più alto rende più agevole estrarre il segnale e riduce il **Bit Error Rate (BER)** (la probabilità che un bit venga decodificato in modo errato). Fissata la tecnica di modulazione del livello fisico, aumentando la potenza di trasmissione cresce l'SNR e diminuisce il BER. Viceversa, al variare dell'SNR durante il movimento dell'utente, il nodo può adattare dinamicamente la modulazione: ad alto SNR conviene una modulazione densa e veloce come **QAM256** ($8\text{ Mbps}$), mentre se l'utente si allontana e l'SNR scende, per non far esplodere il BER occorre ripiegare su modulazioni più robuste ma più lente come **QAM16** ($4\text{ Mbps}$) o **BPSK** ($1\text{ Mbps}$).
4. **Problema del terminale nascosto (*Hidden Terminal Problem*) e fading**: si considerino tre nodi $A$, $B$ e $C$ disposti in linea, tali che $A$ e $B$ si sentano a vicenda e $C$ e $B$ si sentano a vicenda, ma un ostacolo fisico o l'attenuazione della distanza impedisca ad $A$ e $C$ di percepire i rispettivi segnali radio. Se $A$ sta trasmettendo verso $B$ e $C$ ascolta il canale, $C$ lo percepisce erroneamente come libero e inizia a trasmettere a sua volta verso $B$: i due segnali collidono sull'antenna di $B$, senza che né $A$ né $C$ possano accorgersi direttamente della collisione.

---

## 3. Code Division Multiple Access (CDMA)

Il **CDMA** è un protocollo a partizionamento del canale basato sulla divisione per codice (*code set partitioning*), ampiamente impiegato nelle tecnologie cellulari e wireless: tutti gli utenti condividono contemporaneamente **la stessa banda di frequenza e gli stessi slot temporali**, ma a ciascun utente è assegnato un **codice univoco** (detto *chipping sequence*), scelto in modo da essere matematicamente **ortogonale** ai codici degli altri utenti.

Nel modello matematico del CDMA, i bit di dati e i componenti del codice vengono rappresentati in forma bipolare con valori $+1$ e $-1$ (invece di $1$ e $0$). Ogni slot di un bit di dati $d_i \in \{-1, +1\}$ è suddiviso in $M$ mini-slot, e il codice del mittente è un vettore $\mathbf{c} = (c_1, c_2, \dots, c_M)$ di $M$ elementi con $c_m \in \{-1, +1\}$:
- **Codifica al mittente**: durante lo slot $i$, nel mini-slot $m$ ($m = 1, \dots, M$) il trasmettitore invia il prodotto $Z_{i,m} = d_i \cdot c_m$.
- **Decodifica al ricevitore (singolo mittente)**: il ricevitore conosce il codice $\mathbf{c}$ del mittente e calcola il prodotto scalare normalizzato tra il vettore ricevuto e il codice stesso:
  $$D_i = \frac{1}{M} \sum_{m=1}^{M} Z_{i,m} \cdot c_m = \frac{1}{M} \sum_{m=1}^{M} (d_i \cdot c_m) \cdot c_m = d_i \cdot \frac{1}{M} \sum_{m=1}^{M} c_m^2 = d_i \cdot \frac{M}{M} = d_i$$
  poiché $c_m^2 = (\pm 1)^2 = 1$ per ogni $m$.
- **Decodifica in presenza di più mittenti simultanei**: se due trasmettitori 1 e 2 trasmettono contemporaneamente i bit $d_i^{(1)}$ e $d_i^{(2)}$ usando due codici ortogonali $\mathbf{c}^{(1)}$ e $\mathbf{c}^{(2)}$ (tali che $\sum_{m=1}^{M} c_m^{(1)} c_m^{(2)} = 0$), i segnali nel canale radio si sommano linearmente producendo in ogni mini-slot $Z_{i,m} = d_i^{(1)} c_m^{(1)} + d_i^{(2)} c_m^{(2)}$. Quando il ricevitore applica il codice $\mathbf{c}^{(1)}$ del primo mittente, il contributo interferente del secondo mittente si annulla esattamente grazie all'ortogonalità dei codici:
  $$D_i^{(1)} = \frac{1}{M} \sum_{m=1}^{M} \left(d_i^{(1)} c_m^{(1)} + d_i^{(2)} c_m^{(2)}\right) c_m^{(1)} = d_i^{(1)} \frac{1}{M}\sum_{m=1}^{M} \big(c_m^{(1)}\big)^2 + d_i^{(2)} \frac{1}{M}\sum_{m=1}^{M} c_m^{(2)} c_m^{(1)} = d_i^{(1)} + 0 = d_i^{(1)}$$

---

## 4. Reti locali wireless IEEE 802.11 (Wi-Fi)

### Architettura BSS, canali e associazione (scansione attiva e passiva)

Tutti gli standard della famiglia IEEE 802.11 — da **802.11b** ($11\text{ Mbps}$ a $2.4\text{ GHz}$) e **802.11g** ($54\text{ Mbps}$ a $2.4\text{ GHz}$) fino a **802.11n / Wi-Fi 4** ($600\text{ Mbps}$ su $2.4$ e $5\text{ GHz}$), **802.11ac / Wi-Fi 5** ($3.47\text{ Gbps}$ a $5\text{ GHz}$), **802.11ax / Wi-Fi 6** ($14\text{ Gbps}$) e agli standard a lungo raggio **802.11af/ah** ($1\text{ km}$) — condividono la medesima architettura di livello 2 e il medesimo protocollo di accesso multiplo **CSMA/CA**.

L'elemento costruttivo di base di una LAN 802.11 è il **Basic Service Set (BSS)** (detto anche cella), che in modalità infrastruttura è formato da uno o più host wireless e da una stazione base centrale chiamata **Access Point (AP)**, a sua volta connessa a uno switch o a un router della rete cablata. Lo spettro radio (ad esempio la banda $2.4\text{ GHz}$) è suddiviso in più **canali**; l'amministratore assegna un canale all'AP, con il rischio di interferenza co-canale se un AP adiacente sceglie una frequenza uguale o parzialmente sovrapposta.

Quando un host wireless entra nella rete, deve **associarsi** a un AP prima di poter inviare o ricevere dati, scoprendo gli AP presenti mediante due modalità di scansione dei canali:
- **Scansione passiva (*Passive Scanning*)**: (1) gli AP trasmettono periodicamente in broadcast dei **beacon frame** contenenti il nome della rete (**SSID**, *Service Set Identifier*) e l'indirizzo MAC dell'AP; (2) l'host ascolta i canali, sceglie l'AP (tipicamente quello con segnale più forte) e gli invia un frame di **Association Request**; (3) l'AP selezionato risponde con un frame di **Association Response** confermando l'associazione.
- **Scansione attiva (*Active Scanning*)**: (1) l'host trasmette attivamente in broadcast su tutti i canali un frame di **Probe Request**; (2) tutti gli AP in ascolto rispondono con un frame di **Probe Response**; (3) l'host sceglie l'AP e invia l'**Association Request**; (4) l'AP risponde con l'**Association Response**.

Una volta associato (ed eseguita l'eventuale autenticazione), l'host avvia normalmente il protocollo **DHCP** attraverso l'AP per ottenere un indirizzo IP appartenente alla sottorete dell'AP.

### Protocollo MAC 802.11: CSMA/CA e prenotazione RTS/CTS

A differenza di Ethernet 802.3 (che usa CSMA/CD), **in 802.11 non è possibile utilizzare la Collision Detection (CD)** per due motivi: primo, la potenza del segnale trasmesso dall'antenna locale sovrasta di molti ordini di grandezza il debole segnale ricevuto dagli altri nodi attenuato dal fading, rendendo troppo costoso costruire hardware radio full-duplex capace di rilevare collisioni mentre trasmette; secondo, anche se l'adattatore potesse ascoltare mentre trasmette, a causa del **terminale nascosto** e dell'attenuazione non sarebbe comunque in grado di rilevare le collisioni che avvengono presso il ricevitore. Perciò 802.11 punta ad **evitare le collisioni (*Collision Avoidance*, CSMA/CA)** e trasmette sempre l'intero frame una volta iniziata l'emissione, richiedendo inoltre un **ACK esplicito di livello 2** per ogni frame unicast ricevuto correttamente.

L'algoritmo **CSMA/CA** opera come segue:
1. **Lato mittente**: l'host ascolta il canale.
   - Se il canale viene percepito **libero per un intervallo continuo pari a DIFS** (*Distributed Inter-frame Space*), il mittente trasmette l'intero frame dati.
   - Se il canale viene percepito **occupato** (subito o durante il DIFS), il mittente sceglie un valore di **backoff casuale** ed entra nel conto alla rovescia: il timer decrementa **solo mentre il canale è libero** e viene congelato ogni volta che il canale torna occupato. Quando il timer raggiunge lo zero, il mittente trasmette l'intero frame e attende l'ACK.
2. **Lato ricevitore**: se il frame viene ricevuto integro (verifica CRC positiva), il destinatario attende un brevissimo intervallo **SIFS** (*Short Inter-frame Space*, con $\text{SIFS} < \text{DIFS}$ in modo che nessun altro nodo in attesa di DIFS possa intromettersi) e trasmette un frame di **ACK** a livello di collegamento.
3. Se il mittente riceve l'ACK, la trasmissione è conclusa (e se ha un altro frame da inviare deve comunque partire dal passo di backoff casuale del punto 1 per non monopolizzare il canale). Se il mittente **non riceve l'ACK** entro il timeout, raddoppia l'ampiezza dell'intervallo da cui estrae il backoff casuale e ripete il conto alla rovescia.

Per mitigare il problema del terminale nascosto sui frame dati lunghi, 802.11 prevede un meccanismo opzionale di prenotazione del canale tramite brevi pacchetti **RTS/CTS** (*Request-to-Send / Clear-to-Send*):
1. Prima di inviare il frame dati, il mittente $A$ trasmette all'AP un breve frame **RTS** (usando CSMA) in cui indica la durata complessiva di trasmissione richiesta (dati + ACK). Due RTS possono ancora collidere tra loro, ma essendo cortissimi lo spreco di canale è minimo.
2. L'AP risponde trasmettendo in **broadcast** un frame **CTS** che viene udito da **tutti** i nodi della cella, inclusi i terminali nascosti (come $B$) che non avevano sentito l'RTS di $A$.
3. Il CTS autorizza $A$ a trasmettere il frame dati e ordina a tutte le altre stazioni di **astenersi dal trasmettere** per l'intera durata prenotata (finché l'AP non invia l'ACK finale dopo un SIFS).

### Struttura del frame 802.11 a 4 indirizzi MAC e traduzione con 802.3

La caratteristica più singolare dell'header di un frame 802.11 (oltre a `Frame Control` da 2 byte, `Duration` da 2 byte per la prenotazione RTS/CTS, `Seq Control` da 2 byte per numerare i frame nella consegna affidabile, `Payload` da $0..2312\text{ byte}$ e `CRC` da 4 byte) è la presenza di **quattro campi per indirizzi MAC da 6 byte ciascuno** (`Address 1`, `Address 2`, `Address 3`, `Address 4`).

Perché servono tre indirizzi MAC in modalità infrastruttura (`Address 4` è usato solo in modalità ad-hoc multi-hop)? Perché **l'Access Point è un dispositivo di livello 2 (come uno switch), non un router di livello 3**: il router di primo salto $R_1$ collegato all'AP tramite uno switch Ethernet non sa dell'esistenza dell'AP e vede l'host wireless $H_1$ come se fosse direttamente connesso alla stessa sottorete Ethernet. Quando $H_1$ invia un datagramma verso Internet passando per l'AP e per l'interfaccia del router $R_1$:
- **`Address 1` (6 byte)**: indirizzo MAC del nodo wireless o AP che deve **ricevere** questo frame radio ($\text{MAC}_{\text{AP}}$ quando $H_1 \to \text{AP}$; $\text{MAC}_{H_1}$ quando $\text{AP} \to H_1$).
- **`Address 2` (6 byte)**: indirizzo MAC del nodo wireless o AP che **trasmette** questo frame radio ($\text{MAC}_{H_1}$ quando $H_1 \to \text{AP}$; $\text{MAC}_{\text{AP}}$ quando $\text{AP} \to H_1$).
- **`Address 3` (6 byte)**: indirizzo MAC dell'**interfaccia del router $R_1$** (o dell'host cablato) a cui l'AP è collegato ($\text{MAC}_{R_1}$ quando $H_1$ invia verso il router; oppure il MAC sorgente originario quando il frame arriva dalla LAN cablata verso $H_1$).

Quando l'AP riceve da $H_1$ il frame Wi-Fi 802.11 con `(Addr1 = AP, Addr2 = H1, Addr3 = R1)`, per inoltrarlo sul cavo verso il router $R_1$ deve **convertirlo in un frame Ethernet 802.3 standard** (che ha solo due indirizzi: `MAC dst` e `MAC src`): grazie ad `Address 3`, l'AP sa di dover porre nel frame Ethernet `MAC src = Addr2 (H1)` e `MAC dst = Addr3 (R1)`, scomparendo in modo completamente trasparente agli occhi del router $R_1$.

### Funzionalità avanzate: mobilità nella stessa sottorete, rate adaptation e power management

- **Mobilità nella stessa sottorete IP**: se un host $H_1$ si sposta fisicamente dalla cella `BSS 1` (AP 1) alla cella `BSS 2` (AP 2) ed entrambi gli AP sono collegati allo **stesso switch Ethernet** (quindi alla medesima sottorete IP), l'**indirizzo IP di $H_1$ rimane invariato** e le connessioni TCP attive non cadono. Lo switch Ethernet aggiorna automaticamente la porta su cui inoltrare i frame diretti a $H_1$ grazie al normale meccanismo di **self-learning** del Capitolo 6 non appena vede arrivare il primo frame trasmesso da $H_1$ attraverso la porta di `AP 2`.
- **Rate adaptation**: come visto nella Sezione 2, la stazione base e il dispositivo mobile monitorano continuamente SNR e BER e cambiano dinamicamente la tecnica di modulazione del livello fisico (es. da QAM256 a QAM16 o BPSK quando l'utente si allontana dall'AP e il BER supera la soglia, o viceversa quando si avvicina).
- **Power management**: per risparmiare batteria, un nodo mobile può inviare all'AP un frame con il bit di *power management* a 1 per comunicare *"vado in modalità sleep fino al prossimo beacon frame"*. L'AP mette in buffer eventuali frame destinati a quel nodo; l'host si risveglia un istante prima del successivo beacon frame (trasmesso ogni ~100 ms), legge nel beacon la lista dei nodi per cui l'AP ha frame in attesa e, se il proprio indirizzo è in lista, rimane sveglio per riceverli, altrimenti torna immediatamente a dormire fino al beacon successivo.

### Reti personali Bluetooth (PAN)

**Bluetooth** è una tecnologia WPAN (*Wireless Personal Area Network*) ad-hoc senza infrastruttura con raggio inferiore a $10\text{ m}$, pensata per sostituire i cavi di periferiche (cuffie, mouse, tastiere). Opera nella banda radio non licenziata ISM a $2.4$–$2.5\text{ GHz}$ fino a $3\text{ Mbps}$ ed è organizzata in una **piconet** con architettura **master / client** (fino a 7 dispositivi client attivi $C$ più dispositivi inattivi in modalità risparmio energetico **parked** $P$). L'accesso al canale è governato da **polling centralizzato** del master combinato con **TDM** (slot temporali da $625\text{ }\mu\text{s}$) e **FDM con Frequency Hopping Spread Spectrum (FHSS)**: il trasmettitore salta da uno slot al successivo attraverso **79 canali di frequenza** secondo una sequenza pseudo-casuale nota al master, riducendo al minimo le interferenze con altre piconet o reti Wi-Fi vicine.

---

## 5. Gestione della mobilità a livello di rete

Dal punto di vista del livello di rete, la mobilità copre uno spettro continuo: da **nessuna mobilità** (un laptop che viene spento, spostato in un'altra rete e riacceso ottenendo un nuovo IP da DHCP, o che si muove entro lo stesso AP / stessa sottorete) fino all'**alta mobilità**, in cui un dispositivo attraversa più reti di provider diversi **mantenendo attive le connessioni TCP in corso** durante lo spostamento.

La sfida fondamentale dell'alta mobilità è: se un nodo mobile cambia rete di aggancio, come fa un corrispondente remoto (*correspondent*) a sapere dove inoltrare i datagrammi? Gestire la mobilità nei router del core di Internet (facendo annunciare ai protocolli di routing la posizione individuale di miliardi di smartphone) non è scalabile. La soluzione adottata nelle architetture cellulari (4G/5G) e in Mobile IP sposta la funzionalità ai bordi introducendo quattro concetti:
- **Home network**: la rete "di casa" con cui l'utente mobile ha un abbonamento permanente (identificata nella scheda SIM dall'IMSI). Contiene un database di riferimento (**HSS**, *Home Subscriber Server* in 4G/5G, o **Home Agent** in Mobile IP) che conserva l'identità dell'utente e la sua posizione attuale, e un gateway (**Home Gateway / P-GW**) associato all'**indirizzo IP permanente** del mobile (es. `128.119.40.186`).
- **Visited network**: qualsiasi altra rete in cui il nodo mobile si trova attualmente in *roaming*, dotata di un proprio **Mobility Manager** (MME) e di un **Visited Network Gateway** (S-GW / Foreign Agent) che assegna al mobile un indirizzo locale temporaneo (**Care-of-Address** o NAT IP, es. `10.0.0.99`).

### Registrazione, Indirect Routing e Direct Routing

Quando il nodo mobile entra in una rete visitata, esegue una **procedura di registrazione in due passi**: (1) il mobile si associa con il *Visited Mobility Manager* locale; (2) il *Visited Mobility Manager* contatta l'*HSS* della *Home Network* per registrare la posizione corrente del mobile. A questo punto esistono due approcci per instradare i datagrammi dal corrispondente al mobile:

1. **Instradamento indiretto (*Indirect Routing*)**:
   - **(Passo 1)** Il corrispondente è completamente all'oscuro della mobilità: indirizza i datagrammi all'indirizzo IP permanente del mobile (`128.119.40.186`), che vengono instradati normalmente verso la **Home Network**.
   - **(Passo 2)** L'*Home Gateway* intercetta i datagrammi, consulta l'HSS per conoscere il gateway della rete visitata e li inoltra attraverso un **tunnel IP-in-IP** (incapsulando il datagramma originale dentro un nuovo datagramma indirizzato al *Visited Network Gateway*).
   - **(Passo 3)** Il *Visited Network Gateway* decapsula il datagramma e lo consegna al nodo mobile.
   - **(Passo 4)** I pacchetti di risposta del mobile verso il corrispondente possono tornare indietro attraverso l'*Home Gateway* ($4a$) oppure essere inviati direttamente dal *Visited Gateway* al corrispondente ($4b$).
   - **Pro e Contro**: è **totalmente trasparente al corrispondente** e mantiene intatte le connessioni TCP anche se il mobile cambia più volte rete visitata (basta aggiornare il tunnel tra Home Gateway e nuovo Visited Gateway). Soffre tuttavia dell'inefficienza del **routing triangolare (*triangle routing*)**: anche se il corrispondente e il mobile si trovano nella stessa città (o nella stessa rete visitata), i pacchetti devono viaggiare fino alla Home Network (magari in un altro continente) e tornare indietro.

2. **Instradamento diretto (*Direct Routing*)**:
   - **(Passi 1–2)** Prima di iniziare a comunicare, il corrispondente interroga l'HSS della Home Network e ottiene l'indirizzo nella rete visitata (*Care-of-Address*) in cui il mobile si trova in quel momento.
   - **(Passi 3–4)** Il corrispondente invia i datagrammi **direttamente** al *Visited Network Gateway*, che li consegna al mobile.
   - **Pro e Contro**: **elimina il routing triangolare**, ma **non è trasparente al corrispondente** (che deve implementare il protocollo per interrogare la Home Network) e introduce una complessità notevole se il mobile si sposta in una seconda rete visitata a metà di una sessione attiva (richiedendo un *anchor gateway* nella prima rete visitata o una nuova notifica al corrispondente).

Nelle reti **4G/5G** e nello standard **Mobile IP (RFC 5944)** si adotta l'**instradamento indiretto tramite tunnel** (in Mobile IP l'*Home Agent* svolge il ruolo combinato di HSS e Home P-GW, mentre il *Foreign Agent* svolge quello di MME e Visited S-GW, con registrazione tramite estensioni ICMP).

### Impatto del wireless e della mobilità su TCP

Sebbene dal punto di vista logico il modello *best-effort* di IP permetta a TCP e UDP di funzionare senza modifiche su collegamenti wireless e mobili, dal punto di vista delle **prestazioni** TCP soffre pesantemente: i collegamenti wireless presentano frequenti perdite di pacchetti dovute a **bit error (BER elevato)** e a brevi interruzioni durante gli **handoff** tra celle. Poiché il controllo di congestione di TCP (Tahoe/Reno/CUBIC) interpreta **qualsiasi perdita di segmento (timeout o 3 DupACK) come un sintomo di congestione dei buffer dei router**, ad ogni errore radio TCP dimezza inutilmente la propria finestra di congestione (`cwnd` e `ssthresh`), crollando in throughput proprio quando il canale radio avrebbe invece bisogno di ritrasmissioni rapide (motivo per cui il livello 2 Wi-Fi 802.11 maschera la maggior parte degli errori radio con ACK e ritrasmissioni locali veloci prima che scatti il timeout TCP).

---

## Esercizi svolti collegati

I meccanismi di accesso multiplo wireless, l'efficienza dei protocolli a contesa e le prestazioni di TCP in presenza di perdite e ritardi sono applicati in:
- [21 – Esercizi svolti: Livello di Trasporto (Sereno Cap. 3) e Livello di Collegamento (Botta Cap. 5/6)](21-esercizi-sereno-cap3-link-layer.md) (Esercizi 2, 5, 7 e 9: impatto della probabilità di errore $p$ dei pacchetti sull'efficienza temporale e reazione di TCP Tahoe/Reno a perdite e interruzioni temporanee del collegamento).

---

## Cose da saper fare all'esame

- Spiegare le quattro differenze fisiche tra un link wireless e un link cablato (path loss $\propto (fd)^2$, multipath e tempo di coerenza $T_c$, curva SNR vs BER con adattamento BPSK/QAM16/QAM256, problema del terminale nascosto).
- Eseguire a mano la **codifica e decodifica CDMA** per uno o due mittenti simultanei dati i bit $d_i \in \{-1,+1\}$ e i vettori di chipping ortogonali $\mathbf{c}^{(1)}, \mathbf{c}^{(2)}$, verificando che il prodotto scalare annulla il segnale interferente.
- Confrontare **CSMA/CD (802.3)** e **CSMA/CA (802.11)**: spiegare i due motivi per cui 802.11 non può fare Collision Detection, descrivere il ruolo di **DIFS**, **SIFS** e **ACK**, e tracciare lo scambio **RTS/CTS** spiegando come risolve il terminale nascosto.
- Descrivere il significato dei **4 indirizzi MAC** nel frame IEEE 802.11 (`Addr1` ricevitore radio, `Addr2` trasmettitore radio, `Addr3` interfaccia del router, `Addr4` ad-hoc) e mostrare come l'Access Point traduce il frame 802.11 in un frame Ethernet 802.3 verso il router.
- Distinguere **scansione passiva** (beacon dall'AP) e **scansione attiva** (Probe Request dall'host) nell'associazione 802.11, e spiegare perché lo spostamento di un host tra due AP collegati allo stesso switch non richiede il cambio di indirizzo IP.
- Disegnare e confrontare **Indirect Routing** e **Direct Routing** nella gestione della mobilità (4 passi ciascuno, ruolo di Home Network/HSS e Visited Network, trasparenza verso il corrispondente e problema del *triangle routing*) e spiegare perché le perdite su link wireless degradano il throughput di TCP.

---

## Dubbi

- Nelle slide `Chapter_7_v8.2.pdf` la sezione dettagliata sull'architettura cellulare 4G/5G (slide 41–70 della numerazione originale Kurose-Ross, tra pagina 38 e pagina 41 del PDF) è stata sostituita nel deck del docente da due slide su Bluetooth (`Class 22: 38–40`), mantenendo poi i riferimenti a P-GW e HSS nella sezione di Mobility Management (pagine 47–55). Attenersi alle slide effettivamente incluse nel PDF del corso.

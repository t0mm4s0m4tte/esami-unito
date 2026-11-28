# 18 – Il livello di collegamento e le reti locali (Link Layer e LAN)

Fonte: slide `6 - Link Layer` (`unito_chapter_6_v8.2.pptx`, 72 slide, Moodle Reti e Sicurezza delle Reti 2026/27; Capitolo 6 di Kurose-Ross, *Computer Networking: A Top-Down Approach*, 8ª ed.). Convenzione: `[INT]` = integrazione o calcolo mio, `[DA VERIFICARE]` = punto ambiguo.

## Mappa degli argomenti

- Introduzione e servizi del livello di collegamento (framing, accesso al canale, consegna affidabile, controllo di flusso, rilevazione e correzione errori, half/full-duplex)
- Implementazione hardware/software nella scheda di rete (NIC)
- Rilevazione e correzione degli errori: bit di parità (1D e 2D), Internet checksum, Cyclic Redundancy Check (CRC)
- Collegamenti point-to-point e broadcast; protocolli di accesso multiplo (MAC)
  - Partizionamento del canale: TDMA, FDMA
  - Accesso casuale: Slotted ALOHA, ALOHA, CSMA, CSMA/CD con binary exponential backoff
  - Passaggio del testimone (taking turns): polling, token passing
- Indirizzamento MAC a 48 bit e protocollo ARP (nella stessa sottorete e attraverso un router)
- Ethernet (IEEE 802.3): struttura del frame, proprietà del servizio, standard fisici
- Switch Ethernet: tabella di inoltro, self-learning, filtering/forwarding, interconnessione, confronto con i router
- Sintesi globale dello stack: un giorno nella vita di una richiesta Web (DHCP, ARP, DNS, TCP, HTTP)

---

## 1. Introduzione, servizi e implementazione nella NIC

Nel linguaggio del livello di collegamento (layer 2), qualsiasi dispositivo che esegue lo stack di protocolli fino a questo livello — inclusi host, router, switch e access point Wi-Fi — prende il nome di **nodo** (*node*), mentre i canali di comunicazione che connettono nodi fisicamente adiacenti lungo un percorso sono detti **collegamenti** (*links*). L'unità dati di livello 2 è il **frame**, che incapsula il datagramma ricevuto dal livello di rete. La responsabilità specifica del livello di collegamento consiste nel trasferire un datagramma da un nodo a un nodo fisicamente adiacente lungo un singolo collegamento fisico. Poiché i singoli tratteggi di un cammino end-to-end possono adottare tecnologie eterogenee (ad esempio Wi-Fi 802.11 sul primo salto, poi Ethernet cablata 802.3 fino al router di bordo), un datagramma IP può viaggiare incapsulato in frame di tipo diverso su ogni collegamento, e ciascun protocollo di collegamento offre servizi propri.

I servizi che un protocollo di livello di collegamento può fornire comprendono sei funzioni principali:
1. **Framing e accesso al collegamento**: incapsulamento del datagramma di rete all'interno di un frame mediante l'aggiunta di un'intestazione (*header*) e di una coda (*trailer*), identificazione dei confini del frame e gestione dell'accesso al mezzo se il canale è condiviso. Gli indirizzi contenuti nell'header del frame per identificare sorgente e destinazione sul singolo salto sono gli **indirizzi MAC** (distinti dagli indirizzi IP).
2. **Consegna affidabile tra nodi adiacenti**: ottenuta tramite riscontri (ACK) e ritrasmissioni. Viene raramente impiegata sui collegamenti cablati a basso tasso di errore (fibra ottica, doppino Ethernet), dove il recupero è demandato ai livelli superiori, mentre è fondamentale sui collegamenti wireless (come il Wi-Fi 802.11), caratterizzati da tassi d'errore elevati, per evitare che ogni bit corrotto richieda una ritrasmissione end-to-end a livello TCP.
3. **Controllo di flusso**: regolazione della velocità d'invio tra nodi adiacenti per impedire che il trasmettitore saturi il buffer del ricevitore.
4. **Rilevazione degli errori** (*error detection*): attenuazione del segnale e rumore elettromagnetico possono invertire alcuni bit; il trasmettitore aggiunge bit di controllo e il ricevitore scarta il frame o ne richiede la ritrasmissione se rileva un'alterazione.
5. **Correzione degli errori** (*error correction*): il ricevitore non solo individua la presenza di errori, ma localizza esattamente i bit corrotti e li corregge direttamente (*Forward Error Correction*, FEC) senza bisogno di ritrasmissione.
6. **Half-duplex e full-duplex**: nella modalità half-duplex i due estremi del collegamento possono trasmettere entrambi, ma non contemporaneamente; in full-duplex trasmettono simultaneamente senza interferire.

In ogni host il livello di collegamento è implementato in una scheda di interfaccia di rete (**NIC**, *Network Interface Card*, o controller integrato sul chip della scheda madre) che racchiude sia il livello di collegamento sia il livello fisico. La NIC si collega al bus di sistema dell'host (ad esempio PCI) e costituisce un'unità ibrida di hardware, firmware e software: in trasmissione il controller preleva il datagramma dalla memoria dell'host, lo incapsula in un frame aggiungendo i bit di controllo degli errori e lo invia sul mezzo fisico secondo il protocollo di accesso al canale; in ricezione verifica l'integrità del frame, gestisce l'eventuale trasferimento affidabile ed estrae il datagramma per passarlo al sistema operativo e alla CPU.

---

## 2. Rilevazione e correzione degli errori: Parità, Checksum e CRC

Dato un blocco di $d$ bit di dati $D$ (che può includere anche campi d'intestazione), il mittente calcola un campo di ridondanza **EDC** (*Error Detection and Correction bits*) e trasmette la coppia $\langle D, \text{EDC}\rangle$ sul collegamento. Il destinatario riceve una sequenza potenzialmente alterata $\langle D', \text{EDC}'\rangle$ e verifica se $\text{EDC}'$ è coerente con $D'$. Nessuno schema di rilevazione è infallibile al 100%: esiste sempre una probabilità residua che una particolare configurazione di errori multipli trasformi un frame valido in un altro frame altrettanto valido agli occhi dell'algoritmo. Un campo EDC più lungo aumenta la capacità di rilevazione e correzione, al prezzo di un maggiore overhead di trasmissione.

### Controllo di parità (1D e 2D)

Nel **controllo di parità a singolo bit** (1D), ai $d$ bit di dati si affianca un unico bit di parità scelto in modo che il numero complessivo di bit uguali a $1$ sia pari (*parità pari*, *even parity*) oppure dispari (*parità dispari*, *odd parity*). Se il ricevitore conta un numero dispari di $1$ in uno schema a parità pari, sa con certezza che si è verificato un numero dispari di errori su bit; tuttavia, qualsiasi numero pari di errori (ad esempio due bit invertiti) lascia invariata la parità e passa inosservato.

Nella **parità bidimensionale** (2D), i $d$ bit di dati vengono disposti in una matrice di $i$ righe e $j$ colonne. Per ciascuna riga si calcola il relativo bit di parità di riga, per ciascuna colonna il bit di parità di colonna, e un ulteriore bit nell'angolo inferiore destro chiude la parità dell'ultima riga/colonna. Se durante la trasmissione si inverte **un singolo bit** in posizione $(r, c)$, sia la parità della riga $r$ sia la parità della colonna $c$ risulteranno violate: l'intersezione tra la riga e la colonna in errore identifica univocamente il bit alterato, consentendo al ricevitore non solo di rilevare ma anche di **correggere** qualsiasi errore singolo senza ritrasmissione (oltre a rilevare qualsiasi combinazione di due o tre errori nella matrice).

### Cyclic Redundancy Check (CRC)

Il **Controllo a Ridondanza Ciclica (CRC)**, adottato in Ethernet, Wi-Fi 802.11 e numerosi altri standard, opera interpretando le stringhe di bit come polinomi a coefficienti in aritmetica modulo 2 ($\text{GF}(2)$), dove l'addizione e la sottrazione non producono riporti né prestiti e coincidono entrambe con l'operazione logica **XOR** ($\oplus$) bit a bit.

Mittente e ricevitore concordano a priori un polinomio **generatore** $G$ di $r + 1$ bit, il cui bit più significativo e il cui bit meno significativo devono essere uguali a $1$. Dato un blocco di dati $D$ di $d$ bit, l'obiettivo del mittente è calcolare una sequenza $R$ di $r$ bit di controllo (*CRC bits*) tale che la parola complessiva di $d + r$ bit trasmessa sul canale, pari a $D \cdot 2^r \oplus R$ (ossia $D$ seguito da $R$ in coda), risulti **esattamente divisibile per $G$** in aritmetica modulo 2 (resto zero).

Poiché in aritmetica modulo 2 l'addizione e la sottrazione coincidono con lo XOR:
$$D \cdot 2^r \oplus R = Q \cdot G \iff D \cdot 2^r = Q \cdot G \oplus R$$
Questo significa che $R$ è semplicemente il **resto della divisione modulo 2** di $D \cdot 2^r$ (ovvero la stringa $D$ seguita da $r$ zeri) per il generatore $G$:
$$R = \text{resto}\left(\frac{D \cdot 2^r}{G}\right)$$
Il ricevitore divide l'intero frame ricevuto $\langle D', R'\rangle$ per lo stesso generatore $G$: se il resto è diverso da zero, è stato rilevato un errore; se il resto è zero, il frame viene accettato. Gli standard internazionali definiscono generatori $G$ da 8, 12, 16 e 32 bit (Ethernet e 802.11 impiegano un CRC-32 a 32 bit): un CRC con generatore di $r + 1$ bit opportunamente scelto è in grado di rilevare tutti gli errori a singolo bit, tutti gli errori su un numero dispari di bit e **tutti gli errori a raffica (*burst errors*) di lunghezza inferiore o uguale a $r$ bit**.

---

## 3. Collegamenti broadcast e protocolli di accesso multiplo (MAC)

I collegamenti di livello 2 si dividono in due categorie:
- **Collegamenti punto-punto** (*point-to-point*): connettono un singolo mittente a un singolo ricevitore alle due estremità di un cavo dedicato (ad esempio un collegamento full-duplex tra una porta di uno switch Ethernet moderno e una scheda di rete, oppure un link Point-to-Point Protocol, PPP). Non essendoci contesa sul mezzo, non occorre coordinare l'accesso.
- **Collegamenti broadcast** (*shared medium*): più nodi condividono lo stesso mezzo trasmissivo fisico (il cavo coassiale nella Ethernet classica a bus, la tratta upstream HFC nelle reti via cavo, o lo spettro radio nelle WLAN Wi-Fi 802.11, nelle reti cellulari 4G/5G e nei collegamenti satellitari). Quando un frame viene trasmesso sul canale, tutti gli altri nodi connessi ne ricevono una copia.

In un canale broadcast condiviso, se due o più nodi trasmettono contemporaneamente, i loro segnali si sovrappongono al ricevitore provocando una **collisione**: nessuno dei frame coinvolti può essere decodificato e il tempo di trasmissione va sprecato. Un **protocollo di accesso multiplo** (*Multiple Access Control*, MAC) è un algoritmo distribuito che stabilisce quando ciascun nodo è autorizzato a trasmettere, con il vincolo che ogni eventuale coordinamento deve avvenire attraverso il canale condiviso stesso (senza alcun canale di controllo separato *out-of-band*).

Dato un canale broadcast con capacità complessiva $R\text{ bit/s}$, un protocollo MAC ideale dovrebbe soddisfare quattro proprietà:
1. quando un solo nodo ha dati da inviare, trasmette a pieno ritmo $R\text{ bit/s}$;
2. quando $M$ nodi hanno dati da inviare, ciascuno ottiene una banda media pari a $R/M\text{ bit/s}$;
3. il protocollo è completamente decentralizzato (nessun nodo master che possa rappresentare un single point of failure e nessuna necessità di sincronizzare gli orologi globali);
4. è semplice da implementare.

I protocolli MAC reali si classificano in tre grandi famiglie: **partizionamento del canale**, **accesso casuale** e **passaggio del testimone** (*taking turns*).

### 3.1 Protocolli a partizionamento del canale: TDMA e FDMA

- **TDMA** (*Time Division Multiple Access*): il tempo sul canale è suddiviso in cicli (*timeframe*) ripetuti, e ciascun ciclo è ripartito in $N$ slot temporali di durata fissa (pari al tempo necessario per trasmettere un pacchetto), uno per ciascuna delle $N$ stazioni della rete. Ogni stazione trasmette esclusivamente nel proprio slot assegnato a ogni giro.
- **FDMA** (*Frequency Division Multiple Access*): lo spettro di frequenza del canale da $R\text{ bit/s}$ viene suddiviso in $N$ bande di frequenza distinte, ciascuna con capacità $R/N\text{ bit/s}$ assegnata stabilmente a una stazione.

Entrambi gli schemi eliminano completamente le collisioni e sono perfettamente equi ad alto carico (quando tutte le $N$ stazioni hanno sempre pacchetti da trasmettere), ma soffrono di una grave inefficienza a basso carico: gli slot temporali o le bande di frequenza assegnati alle stazioni inattive rimangono inutilizzati (*idle*), e anche se una sola stazione ha dati da trasferire, è costretta a trasmettere alla velocità ridotta $R/N$ invece che a pieno ritmo $R$.

### 3.2 Protocolli ad accesso casuale: ALOHA, CSMA e CSMA/CD

Nei protocolli ad accesso casuale il canale non viene suddiviso a priori: quando un nodo è pronto a trasmettere, invia il frame all'intera velocità $R\text{ bit/s}$ del canale. Se due nodi trasmettono contemporaneamente si verifica una collisione, e il protocollo specifica come rilevarla e come ritrasmettere il frame dopo un ritardo casuale.

#### Slotted ALOHA e ALOHA puro

Nello **Slotted ALOHA** si assumono cinque condizioni: (1) tutti i frame hanno la stessa lunghezza $L$ bit; (2) il tempo è diviso in slot di durata $L/R$ secondi (un frame per slot); (3) i nodi iniziano a trasmettere esclusivamente all'inizio di uno slot; (4) i nodi sono sincronizzati sugli inizi degli slot; (5) se due o più nodi trasmettono nello stesso slot, tutti i nodi rilevano la collisione prima del termine dello slot.

Quando un nodo riceve un nuovo frame, lo trasmette nel prossimo slot. Se non c'è collisione, la trasmissione ha successo; se c'è collisione, il nodo ritrasmette il frame in ciascuno degli slot successivi in modo indipendente con probabilità $p$ (e resta in silenzio con probabilità $1-p$) finché non ottiene un successo. La randomizzazione è indispensabile: se tutti i nodi in collisione ritrasmettessero deterministicamente nello slot successivo, colliderebbero all'infinito.

Se vi sono $N$ nodi attivi, la probabilità che **un determinato nodo** abbia successo in uno slot (ovvero trasmetta lui con probabilità $p$ mentre tutti gli altri $N-1$ nodi tacciono con probabilità $(1-p)^{N-1}$) vale:
$$P(\text{successo di un nodo specifico}) = p(1-p)^{N-1}$$
Poiché gli eventi di successo dei singoli $N$ nodi in uno stesso slot sono mutuamente esclusivi, la probabilità che **uno qualsiasi degli $N$ nodi** abbia successo in uno slot — che coincide con l'**efficienza** $E(p)$ del protocollo (frazione di slot non sprecati in collisioni o silenzi) — è:
$$E(p) = Np(1-p)^{N-1}$$
Per trovare il valore ottimo $p^*$ che massimizza l'efficienza, si annulla la derivata prima rispetto a $p$:
$$\frac{dE}{dp} = N(1-p)^{N-1} - Np(N-1)(1-p)^{N-2} = N(1-p)^{N-2}\big(1 - p - p(N-1)\big) = N(1-p)^{N-2}(1 - Np) = 0 \implies p^* = \frac{1}{N}$$
Sostituendo $p^* = 1/N$ e passando al limite per un numero molto grande di nodi attivi ($N \to \infty$), ricordando il limite notevole $\lim_{N\to\infty}(1 - 1/N)^N = 1/e$:
$$\lim_{N\to\infty} E(p^*) = \lim_{N\to\infty} N \cdot \frac{1}{N}\left(1 - \frac{1}{N}\right)^{N-1} = \lim_{N\to\infty} \frac{(1 - 1/N)^N}{1 - 1/N} = \frac{1}{e} \approx 0.368 \quad (36.8\%)$$
Anche con una scelta perfetta di $p$, al massimo il $36.8\%$ degli slot trasporta frame utili (su un canale da $10\text{ Mbps}$ il throughput massimo effettivo è $3.68\text{ Mbps}$), mentre il restante $63.2\%$ va perso in slot vuoti o in collisioni. Nell'**ALOHA puro** (non slotted, privo di sincronizzazione: ogni nodo trasmette appena ha un frame), la finestra di vulnerabilità alle collisioni raddoppia a due tempi di trasmissione di frame, la probabilità di successo di un nodo scende a $p(1-p)^{2(N-1)}$ e l'efficienza asintotica massima si dimezza a $\frac{1}{2e} \approx 0.184$ ($18.4\%$).

#### CSMA e CSMA/CD

ALOHA è poco efficiente perché un nodo trasmette alla cieca anche mentre un altro nodo sta già parlando. Il **CSMA** (*Carrier Sense Multiple Access*) introduce la regola dell'ascolto della portante (*listen before transmit*):
- se il canale è percepito libero (*idle*), il nodo inizia a trasmettere il frame;
- se il canale è percepito occupato (*busy*), il nodo rimanda la trasmissione finché il canale non torna libero.

Tuttavia, **l'ascolto della portante non elimina le collisioni** a causa del **ritardo di propagazione finito $\tau$** sul mezzo fisico. Se il nodo B inizia a trasmettere all'istante $t_0$ e il nodo C, situato a una certa distanza sul cavo, ascolta il canale all'istante $t_1 < t_0 + \tau$ (prima che il fronte d'onda del primo bit di B abbia raggiunto C), C percepisce erroneamente il canale come libero e avvia la propria trasmissione, provocando una collisione. Nel CSMA semplice i due nodi continuano a trasmettere i rispettivi frame fino alla fine, sprecando l'intero tempo di trasmissione di entrambi i pacchetti.

Il **CSMA/CD** (*CSMA with Collision Detection*), utilizzato nella Ethernet cablata condivisa, aggiunge la rilevazione delle collisioni durante la trasmissione (*listen while talking*):
1. L'adattatore Ethernet riceve il datagramma dal livello di rete, costruisce il frame e ascolta il canale: se è libero avvia la trasmissione, se è occupato attende che diventi libero e poi trasmette.
2. Se l'intero frame viene trasmesso senza rilevare energia estranea sul mezzo, la trasmissione è completata.
3. Se durante la trasmissione l'adattatore rileva il segnale di un'altra stazione, **interrompe immediatamente la trasmissione** del frame e invia un breve segnale di disturbo (**jam signal**, 48 bit) per assicurarsi che tutti gli altri trasmettitori si accorgano della collisione.
4. Dopo aver abortito, l'adattatore entra nella fase di **binary exponential backoff**: dopo l'$m$-esima collisione consecutiva subita dallo stesso frame (con $m$ limitato a 10 per l'ampiezza dell'insieme), estrae a caso con probabilità uniforme un intero $K \in \{0, 1, 2, \dots, 2^m - 1\}$ e attende un tempo pari a **$K \cdot 512$ bit times** (su Ethernet a $10\text{ Mbps}$ un *bit time* vale $0.1\text{ }\mu\text{s}$, quindi $512\text{ bit times} = 51.2\text{ }\mu\text{s}$) prima di tornare al passo 1 per riascoltare il canale.

Affinché il mittente $A$ si accorga sempre di qualsiasi collisione prima di aver terminato la trasmissione del proprio frame (altrimenti crederebbe erroneamente che il frame sia arrivato intatto), la durata di trasmissione del frame $T_{\text{frame}} = L_{\min}/R$ deve essere **almeno pari al doppio del massimo ritardo di propagazione** $2\tau_{\max}$ tra i due estremi del bus: nel caso peggiore, l'ultimo nodo $B$ inizia a trasmettere un istante prima che il primo bit di $A$ lo raggiunga (a $t = \tau_{\max} - \varepsilon$), e il segnale di collisione di $B$ raggiunge $A$ all'istante $t = 2\tau_{\max} - \varepsilon$. Da qui nasce il requisito della **dimensione minima del frame Ethernet** di $64\text{ byte} = 512\text{ bit}$ (più i $64\text{ bit}$ di preambolo, per un totale di $576\text{ bit times}$).

### 3.3 Protocolli a passaggio del testimone: Polling e Token Passing

I protocolli *taking turns* combinano i vantaggi del partizionamento del canale (efficienza ed equità ad alto carico) e dell'accesso casuale (piena velocità $R$ quando un solo nodo è attivo):
- **Polling**: un nodo master centralizzato interroga a turno (*poll*) i nodi client invitandoli a trasmettere fino a un numero massimo di frame; è impiegato ad esempio in Bluetooth. I suoi punti deboli sono l'overhead dei messaggi di polling, la latenza di attesa del proprio turno e il fatto che il master costituisce un *single point of failure*.
- **Token passing**: un piccolo frame speciale di controllo detto **token** circola sequenzialmente da un nodo al successivo lungo un anello logico (Token Ring, FDDI). Un nodo può trasmettere frame dati solo mentre trattiene il token, dopodiché lo inoltra al vicino. Evita il master centralizzato, ma la perdita del token o il guasto di un nodo dell'anello può bloccare l'intera rete e richiede procedure dedicate di rigenerazione.

---

## 4. Indirizzamento MAC, protocollo ARP e instradamento tra sottoreti

### Indirizzi MAC a 48 bit

Un indirizzo IP (a 32 bit in IPv4) è un indirizzo gerarchico di livello 3 assegnato all'interfaccia in funzione della sottorete IP a cui è attualmente connessa (paragonabile a un indirizzo postale, che cambia se ci si trasferisce). Al contrario, ogni interfaccia di rete LAN (scheda Ethernet o Wi-Fi) possiede un **indirizzo MAC** (*Media Access Control*, detto anche indirizzo LAN o fisico) lungo **48 bit** ($6\text{ byte}$), generalmente inciso nella ROM della NIC alla fabbricazione e scritto in notazione esadecimale a coppie separate da trattini o due punti (ad esempio `1A-2F-BB-76-09-AD`, dove ogni cifra esadecimale rappresenta 4 bit). L'IEEE assegna a ciascun produttore un prefisso univoco di 24 bit (*Organizationally Unique Identifier*, OUI), mentre il produttore numera gli ultimi 24 bit garantendo l'unicità globale. L'indirizzo MAC ha una struttura piatta (*flat*, paragonabile al codice fiscale): una scheda può essere spostata da una LAN a un'altra conservando il medesimo indirizzo MAC. L'indirizzo MAC speciale con tutti i 48 bit posti a $1$ (`FF-FF-FF-FF-FF-FF`) è l'**indirizzo broadcast** di livello 2: qualsiasi interfaccia sulla LAN che riceva un frame con destinazione `FF-FF-FF-FF-FF-FF` lo passa al livello superiore.

### Il protocollo ARP (Address Resolution Protocol)

Quando un nodo $A$ vuole inviare un datagramma IP a un nodo $B$ appartenente alla **stessa sottorete IP** (ad esempio `137.196.7.0/24`), $A$ conosce l'indirizzo IP di $B$ ma per costruire il frame Ethernet deve inserire nell'header di livello 2 l'indirizzo MAC dell'interfaccia di $B$. La traduzione da indirizzo IP a indirizzo MAC all'interno della stessa LAN è svolta dal protocollo **ARP**:
1. Ogni host e router sulla LAN mantiene in memoria una **tabella ARP** (*ARP cache*) contenente triple $\langle\text{Indirizzo IP}; \text{Indirizzo MAC}; \text{TTL}\rangle$, dove il TTL (*Time To Live*, tipicamente 20 minuti) indica dopo quanto tempo la voce viene scartata.
2. Se l'indirizzo IP di $B$ (`137.196.7.14`) non è presente nella tabella ARP di $A$ (`137.196.7.23`, MAC `71-65-F7-2B-08-53`), il modulo ARP di $A$ costruisce un pacchetto **ARP Query** ("Chi ha l'IP `137.196.7.14`? Rispondi a `137.196.7.23` / `71-65-F7-2B-08-53`") e lo incapsula in un frame Ethernet avente come indirizzo MAC di destinazione l'indirizzo **broadcast `FF-FF-FF-FF-FF-FF`**.
3. Tutti i nodi della LAN ricevono il frame broadcast e lo passano al proprio modulo ARP, ma solo il nodo $B$ riconosce il proprio indirizzo IP e risponde con un pacchetto **ARP Reply** contenente il proprio indirizzo MAC (`58-23-D7-FA-20-B0`), incapsulato in un frame Ethernet **unicast** indirizzato direttamente al MAC di $A$ (`71-65-F7-2B-08-53`).
4. $A$ riceve la risposta, inserisce la corrispondenza nella propria tabella ARP e può finalmente trasmettere il frame contenente il datagramma IP destinato a $B$.

ARP è un protocollo *plug-and-play* (le tabelle si popolano automaticamente senza configurazione manuale) e opera a cavallo tra il livello di collegamento e il livello di rete: un messaggio ARP viaggia incapsulato direttamente nel payload di un frame Ethernet.

### Walkthrough: invio di un datagramma verso un'altra sottorete tramite un router

Supponiamo che l'host $A$ (`IP: 111.111.111.111`, `MAC: 74-29-9C-E8-FF-55`) sulla Sottorete 1 voglia inviare un datagramma IP all'host $B$ (`IP: 222.222.222.222`, `MAC: 49-BD-D2-C7-56-2A`) sulla Sottorete 2, passando attraverso un router $R$ che possiede due interfacce:
- interfaccia 1 sulla Sottorete 1: `IP: 111.111.111.110`, `MAC: E6-E9-00-17-BB-4B`;
- interfaccia 2 sulla Sottorete 2: `IP: 222.222.222.220`, `MAC: 1A-23-F9-CD-06-9B`.

La sequenza esatta delle operazioni mostra come **gli indirizzi IP rimangano invariati da sorgente a destinazione finale, mentre gli indirizzi MAC cambino ad ogni salto (*hop*)**:
1. L'host $A$ crea il datagramma IP con `IP src = 111.111.111.111` e `IP dst = 222.222.222.222`. Consultando la propria tabella di inoltro e la subnet mask, $A$ rileva che la destinazione $B$ si trova su un'altra sottorete e che il gateway di primo salto (*first-hop router*) è `111.111.111.110`.
2. Per incapsulare il datagramma in un frame sulla Sottorete 1, $A$ deve indirizzare il frame di livello 2 all'interfaccia del router $R$, **non** al MAC di $B$. Se la tabella ARP di $A$ è vuota, $A$ esegue una query ARP broadcast per scoprire il MAC associato all'IP `111.111.111.110`, ottenendo `E6-E9-00-17-BB-4B`.
3. $A$ trasmette sulla Sottorete 1 il frame Ethernet con `MAC src = 74-29-9C-E8-FF-55` e `MAC dst = E6-E9-00-17-BB-4B` (contenente il datagramma `IP src = 111.111.111.111`, `IP dst = 222.222.222.222`).
4. L'interfaccia 1 del router $R$ riceve il frame, verifica che il `MAC dst` coincide con il proprio, decapsula il datagramma IP e lo passa al livello di rete (IP) del router.
5. Il livello IP di $R$ consulta la propria tabella di inoltro per `222.222.222.222` e stabilisce che il datagramma deve uscire dall'interfaccia 2 sulla Sottorete 2.
6. L'interfaccia 2 di $R$ consulta la propria tabella ARP per trovare il MAC dell'IP `222.222.222.222` (eseguendo una query ARP broadcast sulla Sottorete 2 se necessario), ottiene `49-BD-D2-C7-56-2A` e incapsula il datagramma in un **nuovo frame Ethernet** con `MAC src = 1A-23-F9-CD-06-9B` (l'interfaccia di uscita di $R$) e `MAC dst = 49-BD-D2-C7-56-2A` (il MAC di $B$).
7. L'host $B$ riceve il frame sulla Sottorete 2, estrae il datagramma IP e lo consegna allo stack superiore.

---

## 5. Ethernet (IEEE 802.3) e Switch a livello di collegamento

### Struttura del frame Ethernet e servizio

Ethernet domina il mercato delle LAN cablate grazie alla semplicità, al basso costo e alla capacità di scalare da $10\text{ Mbps}$ fino a $400\text{ Gbps}$ mantenendo il medesimo formato di frame. Un frame Ethernet IEEE 802.3 è composto da sei campi:

| Campo | Dimensione | Funzione |
|---|---|---|
| **Preamble** | 8 byte | 7 byte con pattern `10101010` seguiti da 1 byte *Start Frame Delimiter* `10101011`: serve a sincronizzare gli orologi di trasmettitore e ricevitore |
| **Destination Address** | 6 byte | Indirizzo MAC a 48 bit del destinatario (o `FF-FF-FF-FF-FF-FF` per broadcast); la NIC scarta in hardware qualsiasi frame con MAC diverso dal proprio e non broadcast |
| **Source Address** | 6 byte | Indirizzo MAC a 48 bit della scheda mittente |
| **Type** | 2 byte | Identifica il protocollo di livello superiore incapsulato nel campo dati (es. IPv4 `0x0800`, ARP `0x0806`, IPv6 `0x86DD`) per consentire il demultiplexing al ricevitore |
| **Data (Payload)** | 46 – 1500 byte | trasporta il datagramma IP (MTU standard di 1500 byte; se il datagramma è inferiore a 46 byte viene aggiunto *padding* per raggiungere la lunghezza minima di 64 byte header+dati+CRC) |
| **CRC** | 4 byte | CRC-32 calcolato su header e payload; se il controllo fallisce il frame viene silenziosamente scartato |

Ethernet fornisce un servizio **senza connessione** (*connectionless*, nessun handshake preliminare tra NIC mittente e ricevente) e **non affidabile** (*unreliable*, la NIC ricevente non invia né ACK né NAK a livello 2; se un frame viene scartato per errore di CRC, l'eventuale recupero spetta interamente a TCP a livello di trasporto).

### Switch Ethernet: self-learning e filtering/forwarding

Uno **switch Ethernet** è un dispositivo di livello 2 attivo che opera in modalità *store-and-forward* sui frame Ethernet, esaminando gli indirizzi MAC di livello 2 e inoltrando selettivamente ciascun frame solo verso il collegamento di uscita appropriato. Gli switch sono **trasparenti** agli host e ai router (che non sanno della loro presenza e non indirizzano mai un frame al MAC dello switch) e sono completamente *plug-and-play*. Nelle LAN moderne a stella, ogni host è connesso a una porta dedicata dello switch tramite un collegamento punto-punto full-duplex: **ogni porta dello switch costituisce un dominio di collisione isolato**, perciò non si verificano mai collisioni tra trasmissioni su porte diverse e più coppie di host (ad esempio $A \to A'$ e $B \to B'$) possono trasmettere simultaneamente alla massima velocità del link.

Lo switch mantiene una **switch table** (tabella di commutazione) le cui voci sono triple $\langle\text{Indirizzo MAC dell'host}; \text{Interfaccia/Porta per raggiungerlo}; \text{Timestamp/TTL}\rangle$. La tabella viene costruita dinamicamente tramite l'algoritmo di **auto-apprendimento (*self-learning*) e filtraggio/inoltro (*filtering/forwarding*)**:
1. **Self-learning (sul MAC sorgente)**: ogni volta che un frame con indirizzo sorgente $\text{MAC}_{\text{src}}$ arriva sull'interfaccia $x$, lo switch apprende che l'host $\text{MAC}_{\text{src}}$ è raggiungibile attraverso la porta $x$ e registra (o aggiorna) la voce $(\text{MAC}_{\text{src}}, x, \text{TTL})$ nella switch table.
2. **Filtering / Forwarding (sul MAC destinazione)**: lo switch cerca l'indirizzo di destinazione $\text{MAC}_{\text{dst}}$ nella switch table:
   - **se la voce non è presente** (oppure se $\text{MAC}_{\text{dst}}$ è broadcast `FF-FF-FF-FF-FF-FF`), lo switch effettua il **flooding**, inoltrando una copia del frame su **tutte** le interfacce attive tranne quella $x$ da cui il frame è arrivato;
   - **se la voce è presente** e associa $\text{MAC}_{\text{dst}}$ a una porta $y \ne x$, lo switch inoltra selettivamente il frame **solo** sull'interfaccia $y$ (*forwarding*);
   - **se la voce è presente** e associa $\text{MAC}_{\text{dst}}$ alla stessa porta $x$ da cui il frame è arrivato, significa che il frame ha già raggiunto il destinatario sul segmento condiviso locale e lo switch lo **scarta** (*filtering*).

Lo stesso identico algoritmo funziona senza modifiche anche quando più switch vengono **interconnessi gerarchicamente** ad albero (ad esempio switch di accesso collegati a uno switch di aggregazione).

### Confronto tra Switch (Layer 2) e Router (Layer 3)

| Caratteristica | Switch Ethernet (Livello 2) | Router IP (Livello 3) |
|---|---|---|
| **Livello operativo** | Livello di collegamento (esamina header frame MAC) | Livello di rete (esamina header datagramma IP) |
| **Costruzione tabelle** | Auto-apprendimento (*self-learning*) + *flooding* su indirizzi MAC piatti | Algoritmi di routing (OSPF, BGP) o rotte statiche su prefissi IP gerarchici |
| **Configurazione** | *Plug-and-play*, trasparente agli host | Richiede configurazione di indirizzi IP e prefissi di sottorete; visibile come gateway |
| **Topologia e broadcast** | Limitato a una topologia ad albero (*Spanning Tree Protocol* per evitare tempeste di broadcast cicliche); propaga i frame broadcast (ARP, DHCP) su tutta la LAN | Gestisce topologie a grafo arbitrarie con percorsi multipli e *TTL* nel pacchetto; **isola i domini di broadcast** di livello 2 |

---

## 6. Sintesi completa: "A day in the life of a web request"

La sezione conclusiva del capitolo riunisce l'intero stack di protocolli (applicazione, trasporto, rete, collegamento) seguendo passo passo cosa accade quando uno studente collega il proprio laptop a una rete universitaria e apre nel browser la pagina `http://www.google.com`:

1. **Ottenimento della configurazione IP tramite DHCP**: il laptop appena collegato non possiede ancora un indirizzo IP, né conosce la maschera di sottorete, l'IP del router di default (*first-hop router*) e l'IP del server DNS locale. Il client DHCP genera un messaggio **DHCP Request** (Discover), lo incapsula in un segmento **UDP** (porta destinazione 67, sorgente 68), in un datagramma **IP** (`IP src = 0.0.0.0`, `IP dst = 255.255.255.255` broadcast) e in un frame **Ethernet** con `MAC dst = FF-FF-FF-FF-FF-FF`. Lo switch effettua il flooding del frame broadcast su tutte le porte (apprendendo nel frattempo nella propria switch table il MAC del laptop sulla porta d'ingresso). Il router, che ospita il server DHCP della rete scolastica (`68.80.2.0/24`), riceve il frame, decapsula fino a DHCP e risponde con un **DHCP ACK** contenente l'IP assegnato al laptop, l'IP del first-hop router e l'IP del server DNS. Poiché lo switch ha già appreso la porta del laptop, il frame di risposta viene inoltrato direttamente al client senza flooding.
2. **Risoluzione ARP del gateway predefinito (prima di DNS e HTTP)**: per risolvere il nome `www.google.com`, il laptop prepara una **DNS Query** (incapsulata in UDP porta 53 e in un datagramma IP destinato al server DNS esterno nella rete dell'ISP Comcast). Poiché il server DNS si trova fuori dalla sottorete locale, il laptop deve inviare il frame di livello 2 al **first-hop router**, di cui conosce l'indirizzo IP (grazie a DHCP) ma non ancora l'indirizzo MAC. Il laptop trasmette quindi in broadcast (`FF-FF-FF-FF-FF-FF`) una **ARP Query** chiedendo il MAC del router; il router risponde in unicast con una **ARP Reply** fornendo l'indirizzo MAC della propria interfaccia LAN.
3. **Risoluzione del nome tramite DNS**: ora il laptop può incapsulare il datagramma IP della DNS Query in un frame Ethernet indirizzato al MAC del router. Lo switch inoltra il frame al router; il router estrae il datagramma IP e lo instrada attraverso la rete dell'ISP (usando tabelle di inoltro popolate da protocolli intra-dominio come RIP/OSPF/IS-IS e inter-dominio come **BGP**) fino al server DNS. Il server DNS risponde con un messaggio **DNS Reply** contenente l'indirizzo IP del web server di Google (`64.233.169.105`).
4. **Apertura della connessione TCP (Three-Way Handshake)**: il browser apre una socket TCP verso `64.233.169.105` sulla porta 80 inviando un segmento **TCP SYN** (incapsulato in IP e nel frame Ethernet diretto al MAC del router, già presente nella cache ARP del laptop). Il web server di Google risponde con un **TCP SYN-ACK**, e il laptop completa l'handshake con il terzo segmento **TCP ACK**.
5. **Richiesta e risposta HTTP**: il browser invia sulla socket TCP il messaggio **HTTP GET**, che viaggia incapsulato in TCP, IP ed Ethernet fino al router e attraverso Internet fino al server Google; il server invia l'**HTTP Reply** con il codice HTML della pagina, che risale lo stack del laptop e viene finalmente renderizzato a schermo.

---

## Esercizi svolti collegati

I concetti teorici di questo capitolo sono applicati con esercizi numerici e di progetto svolti passo passo in:
- [21 – Esercizi svolti: Livello di Trasporto (Sereno Cap. 3) e Livello di Collegamento (Botta Cap. 5/6)](21-esercizi-sereno-cap3-link-layer.md) (Sezione 2: Parità bidimensionale, Internet checksum su stringa ASCII, derivazione analitica dell'efficienza di Slotted ALOHA $1/e$, calcolo delle probabilità per 4 nodi in Slotted ALOHA, assegnazione IP/MAC e walkthrough ARP su 3 LAN e 2 router, attesa di binary exponential backoff CSMA/CD con $K=100$, verifica di rilevazione collisione CSMA/CD su bus Ethernet 10 Mbps, tabella di self-learning di uno switch a 6 porte e tabelle di inoltro MPLS per traffic engineering).

---

## Cose da saper fare all'esame

- Calcolare la matrice di parità bidimensionale (pari o dispari) per una sequenza di bit e mostrare come localizzare e correggere un errore a singolo bit.
- Eseguire la divisione polinomiale in aritmetica modulo 2 (XOR senza riporti) per calcolare gli $r$ bit di **CRC** $R$ dati il messaggio $D$ e il generatore $G$ di $r+1$ bit, e verificare il resto nullo al ricevitore.
- Dimostrare analiticamente che l'efficienza di **Slotted ALOHA** con $N$ nodi attivi $E(p) = Np(1-p)^{N-1}$ è massima per $p^* = 1/N$ e tende a $1/e \approx 36.8\%$ per $N \to \infty$, e calcolare le probabilità di successo al primo tentativo in uno slot specifico per un numero finito di nodi.
- Spiegare perché il ritardo di propagazione $\tau$ provoca collisioni in CSMA, come opera l'algoritmo di **binary exponential backoff** in CSMA/CD (calcolando il tempo di attesa $K \cdot 512 / R$ per un dato $K$ e una data velocità $R$) e perché il frame Ethernet minimo di 576 bit times garantisce la rilevazione della collisione prima della fine della trasmissione ($T_{\text{frame}} \ge 2\tau$).
- Tracciare passo passo una comunicazione tra due host su sottoreti diverse separate da uno o più router, scrivendo per ogni tratta i valori esatti di `IP src`, `IP dst`, `MAC src` e `MAC dst` e indicando in quali punti scattano query ARP broadcast e reply ARP unicast.
- Compilare la **switch table** di uno o più switch Ethernet interconnessi (inizialmente vuota) a fronte di una sequenza di frame scambiati tra host, specificando per ogni passo quali voci vengono apprese e su quali porte il frame viene inoltrato (flooding, forwarding selettivo o filtering).
- Elencare nell'ordine cronologico esatto tutti i protocolli e i messaggi scambiati nel caso di studio **"A day in the life of a web request"** (DHCP $\to$ ARP $\to$ DNS $\to$ TCP 3-way handshake $\to$ HTTP).

---

## Dubbi

- Nelle slide `unito_chapter_6_v8.2.pptx` non sono presenti le slide opzionali di fine capitolo su VLAN (802.1Q), MPLS e reti di Data Center, ma nell'eserciziario di Botta (`EserciziCapitolo5.pdf`, Problema P35) compare un esercizio sulle tabelle di commutazione MPLS (risolto per intero nel file esercizi `21`). `[DA VERIFICARE]` con il docente se MPLS e VLAN rientrano nelle domande teoriche dello scritto.

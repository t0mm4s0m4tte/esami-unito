# 16 - Esercizi del Capitolo 4 (Livello di Rete)

Fonte: `EserciziChapter4.docx` (docente Prof. Botta / Kurose-Ross, Capitolo 4 *Livello di rete*). Comprende esercizi su circuiti virtuali, indirizzamento CIDR, subnetting, matching a prefisso più lungo, NAT (Network Address Translation) e tabelle di routing (Dijkstra / Least Cost Path).

Teoria di riferimento:
- [10 - Livello di rete: Data Plane](10-livello-rete-data-plane.md) (infrastruttura router, indirizzamento IPv4, subnetting, CIDR, NAT, frammentazione);
- [11 - Livello di rete: Control Plane](11-livello-rete-control-plane.md) (algoritmi di routing, Dijkstra / Link-State, Distance Vector, BGP, SDN).

---

## Mappa degli esercizi

- [Esercizio 1: Circuiti Virtuali (VC) e identificatori VC](#esercizio-1-circuiti-virtuali-vc-e-identificatori-vc)
- [Esercizio 2: Inoltro basato su prefisso più lungo (Longest Prefix Match)](#esercizio-2-inoltro-basato-su-prefisso-più-lungo-longest-prefix-match)
- [Esercizio 3: Progettazione di sottoreti CIDR](#esercizio-3-progettazione-di-sottoreti-cidr)
- [Esercizio 4: Assegnazione di blocchi e sottoreti /27](#esercizio-4-assegnazione-di-blocchi-e-sottoreti-27)
- [Esercizio 5: Aggregazione CIDR e suddivisione in 8 sottoreti](#esercizio-5-aggregazione-cidr-e-suddivisione-in-8-sottoreti)
- [Esercizio 6: Traduzione degli indirizzi di rete (NAT)](#esercizio-6-traduzione-degli-indirizzi-di-rete-nat)
- [Esercizio 7: Tabelle di inoltro e cammini minimi (Dijkstra)](#esercizio-7-tabelle-di-inoltro-e-cammini-minimi-dijkstra)

---

## Esercizio 1: Circuiti Virtuali (VC) e identificatori VC

Teoria: [10 - Livello di rete: Data Plane](10-livello-rete-data-plane.md#architettura-del-router-e-data-plane).

<p align="center">
<img src="img/16-image1.png" width="580" alt="Schema rete a circuiti virtuali con 4 collegamenti e switch"><br>
<sub><i>Figura 1: Rete a circuiti virtuali con commutatori di pacchetto e link multipli (Fonte: EserciziChapter4.docx).</i></sub>
</p>

### Testo
Si consideri una rete a commutazione di circuito virtuale (VC) in cui ogni collegamento fisico supporta fino a un massimo di $2^8 = 256$ VC simultanei.
1. Se un nodo centralizzato assegna un identificatore di VC univoco a livello globale per l'intera rete, qual è il numero massimo di VC attivi contemporaneamente?
2. Se invece ogni collegamento assegna localmente e in modo indipendente i numeri di VC dall'insieme $\{0, 1, \dots, 2^8 - 1\}$, in che modo i router gestiscono l'inoltro lungo il percorso?
3. Si consideri lo scenario mostrato in Figura 2 in cui quattro link hanno ciascuno 2 numeri di VC disponibili.

<p align="center">
<img src="img/16-image3.png" width="520" alt="Topologia di rete con link e combinazioni di numeri VC"><br>
<sub><i>Figura 2: Assegnazione di VC lungo quattro link indipendenti (Fonte: EserciziChapter4.docx).</i></sub>
</p>

### Soluzione
1. **Assegnazione centralizzata globale**: Il nodo centralizzato può scegliere qualsiasi numero di VC libero dall'insieme $\{0, 1, \dots, 255\}$. Con identificatore globale univoco, non è possibile avere più di 256 VC attivi nell'intera rete senza che si verifichi un conflitto di numerazione su link condivisi.
2. **Assegnazione locale per link (traduzione VC)**: Ciascun collegamento alloca i numeri di VC in modo indipendente nell'intervallo $[0, 255]$. Di conseguenza, un singolo VC avrà con elevata probabilità un numero identificativo differente su ciascun link attraversato. Ogni commutatore lungo il cammino consulta la propria tabella di traduzione VC e sostituisce il campo VC-ID del pacchetto in arrivo con il nuovo VC-ID associato al link di uscita.
3. Se ciascuno dei 4 link dispone di 2 numeri di VC disponibili, il numero totale di combinazioni ammissibili lungo la catena è $2^4 = 16$ (un esempio di combinazione è `(10, 00, 00, 10)`).

---

## Esercizio 2: Inoltro basato su prefisso più lungo (Longest Prefix Match)

Teoria: [10 - Livello di rete: Data Plane](10-livello-rete-data-plane.md#indirizzamento-ipv4-e-struttura-degli-indirizzi).

<table>
<tr>
<td valign="top">

### Testo
Si consideri una tabella di inoltro di un router con le seguenti regole a prefisso binario:

| Prefisso Match | Interfaccia di uscita |
|---|:---:|
| `11100000 00` | 0 |
| `11100000 01000000` | 1 |
| `11100000 01` | 2 |
| `11100001 01` | 2 |
| *otherwise* (default) | 3 |

Determinare l'interfaccia di uscita per i seguenti indirizzi IP di destinazione applicando la regola del *Longest Prefix Match*:
- Indirizzo 1: `11100000 01100000 ...`
- Indirizzo 2: `11100000 01000000 ...`
- Indirizzo 3: `11100001 00000000 ...`

</td>
<td valign="top" align="center">

<img src="img/16-image4.png" width="420" alt="Struttura di inoltro con tabella prefissi e interfacce"><br>
<sub>Figura 3: Struttura di matching prefissi IP (Fonte: EserciziChapter4.docx).</sub>

</td>
</tr>
</table>

### Soluzione
1. **Indirizzo 1 (`11100000 01100000...`)**:
   - I primi 10 bit sono `11100000 01`, che corrispondono alla voce 3 (`11100000 01`).
   - La voce 2 richiede che i successivi bit siano `000000`, mentre qui abbiamo `100000`.
   - Di conseguenza, il prefisso più lungo corrispondente è la voce 3 $\rightarrow$ **Interfaccia 2**.
2. **Indirizzo 2 (`11100000 01000000...`)**:
   - I primi 10 bit corrispondono alla voce 3 (`11100000 01`).
   - I primi 16 bit corrispondono esattamente alla voce 2 (`11100000 01000000`).
   - Essendo 16 bit più lungo di 10 bit, prevale la voce 2 $\rightarrow$ **Interfaccia 1**.
3. **Indirizzo 3 (`11100001 00000000...`)**:
   - I primi 8 bit sono `11100001`, ma i bit 9-10 sono `00` (la voce 4 richiede `01`).
   - Nessuna regola specifica corrisponde $\rightarrow$ si attiva la regola di default (*otherwise*) $\rightarrow$ **Interfaccia 3**.

---

## Esercizio 3: Progettazione di sottoreti CIDR

Teoria: [10 - Livello di rete: Data Plane](10-livello-rete-data-plane.md#indirizzamento-ipv4-e-struttura-degli-indirizzi).

<p align="center">
<img src="img/16-image5.png" width="600" alt="Assegnazione sottoreti IP dal blocco 223.1.17.0/24"><br>
<sub><i>Figura 4: Partizionamento dell'arco 223.1.17.0/24 in sottoreti (Fonte: EserciziChapter4.docx).</i></sub>
</p>

### Testo
Si consideri il blocco CIDR `223.1.17.0/24` (in binario: `11011111 00000001 00010001 00000000`). Si devono ricavare tre sottoreti che soddisfino i seguenti requisiti:
- Sottorete 1: deve supportare fino a 60 host;
- Sottorete 2: deve supportare fino a 90 host;
- Sottorete 3: deve supportare fino a 12 host.

### Soluzione
1. **Sottorete 2 (la più grande: 90 host)**:
   - Servono almeno $\lceil \log_2(90 + 2) \rceil = 7$ bit per la parte host ($2^7 - 2 = 126 \ge 90$).
   - Maschera: $32 - 7 = /25$ (lunghezza prefisso 25 bit).
   - Assegnazione: `223.1.17.0/25` (intervallo da `223.1.17.0` a `223.1.17.127`).
2. **Sottorete 1 (60 host)**:
   - Servono $\lceil \log_2(60 + 2) \rceil = 6$ bit per gli host ($2^6 - 2 = 62 \ge 60$).
   - Maschera: $32 - 6 = /26$.
   - Assegnazione nella seconda metà libera: `223.1.17.128/26` (intervallo da `223.1.17.128` a `223.1.17.191`).
3. **Sottorete 3 (12 host)**:
   - Servono $\lceil \log_2(12 + 2) \rceil = 4$ bit per gli host ($2^4 - 2 = 14 \ge 12$).
   - Maschera: $32 - 4 = /28$.
   - Assegnazione nello spazio rimanente: `223.1.17.192/28` (intervallo da `223.1.17.192` a `223.1.17.207`) oppure `223.1.17.224/28`.

---

## Esercizio 4: Assegnazione di blocchi e sottoreti /27

Teoria: [10 - Livello di rete: Data Plane](10-livello-rete-data-plane.md#indirizzamento-ipv4-e-struttura-degli-indirizzi).

<p align="center">
<img src="img/16-image6.png" width="600" alt="Sottoreti di eguale dimensione /27 nel blocco 128.119.40.64/25"><br>
<sub><i>Figura 5: Suddivisione del blocco 128.119.40.64/25 in quattro sottoreti /27 (Fonte: EserciziChapter4.docx).</i></sub>
</p>

### Testo
Dato il blocco di indirizzi `128.119.40.64/25`, suddividerlo in quattro sottoreti di uguale dimensione.
1. Qual è la subnet mask in notazione slash per ciascuna sottorete?
2. Quali sono gli indirizzi di rete e gli intervalli di indirizzi assegnabili per ciascuna delle 4 sottoreti?

### Soluzione
Il blocco di partenza `/25` possiede $32 - 25 = 7$ bit host ($2^7 = 128$ indirizzi totali, da `.64` a `.191`).
Per ottenere 4 sottoreti di eguale dimensione occorre prendere in prestito $\log_2(4) = 2$ bit dal campo host:
- Nuova lunghezza prefisso: $25 + 2 = /27$ (ciascuna con $2^{32-27} = 2^5 = 32$ indirizzi totali, di cui 30 utili per gli host).

Le quattro sottoreti risultano:
1. **Subnet 1**: `128.119.40.64/27` (intervallo `.64` – `.95`, host utili `.65` – `.94`);
2. **Subnet 2**: `128.119.40.96/27` (intervallo `.96` – `.127`, host utili `.97` – `.126`);
3. **Subnet 3**: `128.119.40.128/27` (intervallo `.128` – `.159`, host utili `.129` – `.158`);
4. **Subnet 4**: `128.119.40.160/27` (intervallo `.160` – `.191`, host utili `.161` – `.190`).

---

## Esercizio 5: Aggregazione CIDR e suddivisione in 8 sottoreti

Teoria: [10 - Livello di rete: Data Plane](10-livello-rete-data-plane.md#indirizzamento-ipv4-e-struttura-degli-indirizzi).

### Testo
Con riferimento all'indirizzamento IP classless, si consideri l'arco di indirizzi IP da `172.168.0.0` a `172.171.255.255`.
1. Scrivere sia in notazione `[indirizzo, subnet mask]` che in notazione slash il blocco CIDR più piccolo in grado di contenere tale arco.
2. Quante reti storiche di classe B sono contenute in tale arco di indirizzi?
3. Suddividere l'arco di indirizzi in 8 sottoreti di uguale dimensione (`sub1`, `sub2`, ..., `sub8`). Scrivere in notazione slash gli indirizzi delle 8 sottoreti ottenute.

### Soluzione
1. **Blocco CIDR minimo**:
   - Analisi del secondo ottetto in binario:
     - $168_{10} = 10101000_2$
     - $171_{10} = 10101011_2$
   - I primi 6 bit del secondo ottetto sono identici (`101010`).
   - Lunghezza prefisso: $8 + 6 = 14$ bit $\rightarrow$ `/14`.
   - Subnet mask: i primi 14 bit a 1 corrispondono a `255.252.0.0`.
   - Notazione: `[172.168.0.0, 255.252.0.0]` oppure **`172.168.0.0/14`**.
2. **Reti di classe B contenute**:
   - Una rete di classe B ha prefisso `/16` (maschera `255.255.0.0`).
   - Il secondo ottetto varia da 168 a 171 inclusi, corrispondenti esattamente a **4 reti di classe B**:
     - `172.168.0.0/16`
     - `172.169.0.0/16`
     - `172.170.0.0/16`
     - `172.171.0.0/16`
3. **Suddivisione in 8 sottoreti di uguale dimensione**:
   - A partire dal blocco `/14`, per ottenere 8 sottoreti occorrono $\log_2(8) = 3$ bit aggiuntivi: nuova maschera $14 + 3 = /17$.
   - Poiché ogni ottetto ha 8 bit, un passo sul 17° bit (il primo bit del terzo ottetto) vale $2^{24-17} = 2^7 = 128$:
     - `sub1: 172.168.0.0/17`
     - `sub2: 172.168.128.0/17`
     - `sub3: 172.169.0.0/17`
     - `sub4: 172.169.128.0/17`
     - `sub5: 172.170.0.0/17`
     - `sub6: 172.170.128.0/17`
     - `sub7: 172.171.0.0/17`
     - `sub8: 172.171.128.0/17`

---

## Esercizio 6: Traduzione degli indirizzi di rete (NAT)

Teoria: [10 - Livello di rete: Data Plane](10-livello-rete-data-plane.md#nat-network-address-translation).

<p align="center">
<img src="img/16-image8.png" width="600" alt="Architettura NAT con rete domestica e indirizzo pubblico"><br>
<sub><i>Figura 6: Scenario di rete domestica con router NAT (Fonte: EserciziChapter4.docx).</i></sub>
</p>

### Testo
Si consideri una rete domestica collegata a Internet tramite un router NAT con indirizzo pubblico WAN `128.119.40.86`. All'interno della LAN sono presenti tre host con indirizzi privati `192.168.1.1`, `192.168.1.2`, `192.168.1.3`; l'interfaccia interna del router ha indirizzo `192.168.1.4`.
Ciascun host avvia due connessioni TCP contemporanee verso server remoti. Si compili la tabella di traduzione NAT associando le porte WAN a partire da 4000 in avanti.

### Soluzione
La tabella di traduzione NAT memorizza la quadrupla costituita dall'indirizzo IP privato, dalla porta sorgente LAN, dall'indirizzo IP pubblico e dalla porta WAN mappata univocamente:

| Lato WAN (Indirizzo IP, Porta) | Lato LAN (Indirizzo IP Privato, Porta) |
|---|---|
| `128.119.40.86, 4000` | `192.168.1.1, 3345` |
| `128.119.40.86, 4001` | `192.168.1.1, 3346` |
| `128.119.40.86, 4002` | `192.168.1.2, 3445` |
| `128.119.40.86, 4003` | `192.168.1.2, 3446` |
| `128.119.40.86, 4004` | `192.168.1.3, 3345` |
| `128.119.40.86, 4005` | `192.168.1.3, 3546` |

Quando arriva un pacchetto di risposta dall'esterno con porta di destinazione `4002`, il router NAT consulta la tabella, sostituisce l'indirizzo IP di destinazione con `192.168.1.2` e la porta con `3445`, ricalcola il checksum dell'header IP e TCP e inoltra il frame sulla LAN.

---

## Esercizio 7: Tabelle di inoltro e cammini minimi (Dijkstra)

Teoria: [11 - Livello di rete: Control Plane](11-livello-rete-control-plane.md#algoritmo-di-dijkstra-link-state).

<table>
<tr>
<td valign="top">

### Testo
Si consideri il grafo di rete pesato mostrato in Figura 7, con nodi $u, v, w, x, y, z, t$.
Applicando l'algoritmo di Dijkstra a partire dal nodo sorgente $t$, determinare i costi dei cammini minimi $D(n)$ verso tutti gli altri nodi, i rispettivi predecessori $p(n)$ e la tabella di inoltro finale (*forwarding table*) per il nodo $t$.

</td>
<td valign="top" align="center">

<img src="img/16-image14.png" width="400" alt="Grafo di routing con nodi e pesi degli archi"><br>
<sub>Figura 7: Topologia di rete con pesi dei link (Fonte: EserciziChapter4.docx).</sub>

</td>
</tr>
</table>

### Soluzione
Esecuzione dell'algoritmo di Dijkstra con nodo radice $t$:
1. **Inizializzazione**:
   - $N' = \{t\}$
   - Per tutti i vicini di $t$: $D(u) = c(t,u) = 2$, $D(v) = 4$, $D(w) = 5$; per gli altri $D(\cdot) = \infty$.
2. **Passo 1**:
   - Minimo fuori da $N'$: nodo $u$ con $D(u) = 2$.
   - $N' = \{t, u\}$. Aggiornamento vicini di $u$: $D(x) = \min(\infty, 2 + c(u,x))$.
3. **Iterazioni successive**:
   - Vengono aggiunti nell'ordine i nodi $v$ (costo 4), $w$ (costo 5), $x$ e $y$ (costo 7), e infine $z$ (costo 15).

La **tabella di inoltro finale del nodo $t$** (che indica per ogni destinazione la linea di uscita / next-hop immediato e il costo totale) risulta:

| Destinazione | Next-hop (interfaccia d'uscita) | Costo totale minimo |
|:---:|:---:|:---:|
| **u** | $u$ | 2 |
| **v** | $v$ | 4 |
| **w** | $u$ | 5 |
| **x** | $v$ | 7 |
| **y** | $y$ | 7 |
| **z** | $x$ | 15 |

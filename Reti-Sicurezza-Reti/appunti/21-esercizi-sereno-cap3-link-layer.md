# 21 – Esercizi svolti: Livello di Trasporto (Sereno Cap. 3) e Livello di Collegamento (Botta Cap. 5/6)

Fonte: fogli ufficiali di esercizi con soluzioni caricati su Moodle (corso `Reti&Sic 26/27`, id 3685):
1. `Esercizi capitolo 3 (Sereno) - con soluzioni` (`EserciziTransportLayerConSoluzioni.pdf`, 120 pagine, 11 esercizi completi sul livello di trasporto);
2. `Esercizi livello di collegamento (Botta)` (`EserciziCapitolo5.pdf`, 12 pagine, 8 esercizi risolti da Kurose-Ross su parità 2D, checksum, Slotted ALOHA, ARP/routing inter-LAN, CSMA/CD, self-learning switch e MPLS).

Teoria: [09 – Livello di trasporto](09-livello-trasporto.md), [18 – Livello di collegamento e LAN](18-livello-collegamento-lan.md).

---

## Parte I – Esercizi sul Livello di Trasporto (Prof. M. Sereno)

Teoria: [09 – Livello di trasporto](09-livello-trasporto.md) (sezioni su checksum UDP, rdt/Stop-and-Wait, Go-Back-N, segmento TCP, stima RTT EWMA, handshake a tre vie, Fast Retransmit e controllo di congestione Tahoe/Reno).

### Esercizio 1 – Dimensionamento della finestra Go-Back-N ed efficienza Stop-and-Wait su link satellitare

**Testo.** Un collegamento via satellite geostazionario ha capacità $C = 1\text{ Mbit/s}$ e ritardo di propagazione unidirezionale $\tau = 250\text{ ms}$. Si trasmettono frame di lunghezza $L = 2000\text{ bit}$ con protocollo Go-Back-N a timeout, trascurando il tempo di trasmissione degli ACK, i ritardi di elaborazione e gli errori sul canale. Determinare: (a) la dimensione minima $W_{\min}$ della finestra di trasmissione Go-Back-N per ottenere la massima efficienza temporale ($100\%$); (b) la massima efficienza trasmissiva e il throughput ottenibili con un protocollo Stop-and-Wait.

**Soluzione.** Il tempo di trasmissione di un singolo frame sul canale vale:
$$T = \frac{L}{C} = \frac{2000\text{ bit}}{10^6\text{ bit/s}} = 2\text{ ms}$$
Il rapporto tra ritardo di propagazione e tempo di trasmissione è $a = \tau / T = 250 / 2 = 125 \gg 1$. Se il primo frame inizia ad essere trasmesso a $t = 0$, la sua trasmissione termina a $t = T = 2\text{ ms}$, arriva completamente al ricevitore a $t = T + \tau = 252\text{ ms}$ e il relativo ACK (di durata trascurabile) ritorna al mittente all'istante:
$$T_{\text{ciclo}} = T + 2\tau = 2 + 2 \cdot 250 = 502\text{ ms}$$
Con una finestra di $W$ frame, il mittente può trasmettere consecutivamente per un tempo $T_{\text{finestra}} = W \cdot T$ senza attendere ACK. Affinché la trasmissione non si interrompa mai ($T_{\text{idle}} = 0$, efficienza $\eta_{\text{GBN}} = \min(1, WT/(T+2\tau)) = 1$), il primo ACK deve arrivare prima o esattamente al termine della trasmissione del $W$-esimo frame:
$$W \cdot T \ge T + 2\tau \implies W \ge 1 + \frac{2\tau}{T} \implies W_{\min} = \left\lceil 1 + \frac{2\tau}{T}\right\rceil = \left\lceil 1 + \frac{500}{2}\right\rceil = 251\text{ frame}$$
*(Interpretazione tramite prodotto banda-ritardo: $\text{BDP} = C \cdot 2\tau = 10^6 \cdot 0.5 = 500\;000\text{ bit} = 250\text{ frame}$ in volo; aggiungendo il primo frame in trasmissione si ottiene $W_{\min} = 1 + \text{BDP}/L = 251\text{ frame}$, a cui corrisponde un throughput utile $X_{\text{GBN}} = C = 1\text{ Mbit/s}$).*

Con il protocollo **Stop-and-Wait** ($W = 1$), invece, in ogni ciclo di durata $T_{\text{ciclo}} = 502\text{ ms}$ il mittente trasmette dati utili per soli $T = 2\text{ ms}$ e trascorre il $99.602\%$ del tempo in attesa dell'ACK:
$$\eta_{\text{SW}} = \frac{T}{T + 2\tau} = \frac{1}{1 + 2a} = \frac{2}{502} = \frac{1}{251} \approx 0.00398 = 0.398\%, \qquad X_{\text{SW}} = \eta_{\text{SW}} \cdot C = \frac{10^6}{251} \approx 3.984\text{ kbit/s}$$

---

### Esercizio 2 – Stop-and-Wait su canale con errori e tempo di trasmissione dell'ACK non trascurabile

**Testo.** Un canale introduce errori sui pacchetti dati in ragione di $1$ ogni $10$ tentativi ($p = 0.1$), mentre gli ACK non subiscono errori. Si usa Stop-and-Wait con timeout minimo, assumendo tempo di trasmissione di un pacchetto pari a $T$, ritardo di propagazione unidirezionale $\tau = nT$, tempo di trasmissione dell'ACK $T_{\text{ACK}} = T$, ritardi di elaborazione trascurabili e scarto silenzioso dei pacchetti errati al ricevitore. Determinare: (a) l'efficienza in termini di pacchetti $\eta_{\text{pkt}}$; (b) l'efficienza temporale complessiva $\eta_{\text{tot}}$ in funzione di $n$.

**Soluzione.**
**(a)** Su $N_{\text{tot}} = 10$ tentativi di trasmissione, in media $N_{\text{ok}} = 9$ hanno successo e $N_{\text{err}} = 1$ va ritrasmesso. L'efficienza in termini di numero di pacchetti è quindi:
$$\eta_{\text{pkt}} = \frac{N_{\text{ok}}}{N_{\text{tot}}} = 1 - p = \frac{9}{10} = 0.9 = 90\%$$
**(b)** In un ciclo corretto che inizia a $t = 0$, il pacchetto finisce di essere trasmesso a $T$, arriva a destinazione a $T + \tau$, l'ACK viene trasmesso fino a $T + \tau + T_{\text{ACK}}$ e arriva completamente al mittente all'istante:
$$T_{\text{ciclo}} = T + 2\tau + T_{\text{ACK}} = T + 2nT + T = 2T(1 + n)$$
Con **timeout minimo** (pari a $T_0^{(\text{inizio})} = T + 2\tau + T_{\text{ACK}}$ se il timer parte a inizio trasmissione, oppure $T_0^{(\text{fine})} = 2\tau + T_{\text{ACK}} = T(1+2n)$ se parte a fine trasmissione), anche un ciclo errato in cui non arriva l'ACK dura esattamente $T_{\text{ciclo,err}} = T_{\text{ciclo}} = 2T(1+n)$ prima che scatti la ritrasmissione. Su 10 cicli di durata totale $T_{\text{tot}} = 10 \cdot T_{\text{ciclo}}$, il tempo speso a trasmettere i 9 pacchetti corretti è $T_{\text{utile}} = 9T$. L'efficienza temporale complessiva vale pertanto:
$$\eta_{\text{tot}} = \frac{T_{\text{utile}}}{T_{\text{tot}}} = \frac{9T}{10(T + 2nT + T)} = \frac{9T}{20T(1 + n)} = \frac{9}{20(1 + n)} = \frac{0.45}{1 + n}$$
*(Nota: $\eta_{\text{tot}} = \eta_{\text{pkt}} \cdot \eta_0$, dove $\eta_0 = \frac{1}{2(1+n)}$ è l'efficienza temporale in assenza di errori. Anche per $n = 0$ si ha $\eta_{\text{tot}} = 45\%$ perché metà del tempo di ogni ciclo è occupata dalla trasmissione dell'ACK $T_{\text{ACK}} = T$. In generale, con parametri $a = \tau/T$, $b = T_{\text{ACK}}/T$ ed eventuale margine di timeout extra $\Delta \ge 0$, vale $\eta_{\text{tot}} = \frac{(1-p)T}{T + 2\tau + T_{\text{ACK}} + p\Delta} = \frac{1-p}{1 + 2a + b + p(\Delta/T)}$).*

---

### Esercizio 3 – Tempo di trasferimento di 100 segmenti TCP tra Slow Start, Congestion Avoidance e trasmissione continua

**Testo.** L'host A apre una connessione TCP verso B su un collegamento diretto con capacità $C = 1\text{ Mbit/s}$ e ritardo di propagazione $\tau = 3.1\text{ ms}$, per trasferire $N = 100$ segmenti di dimensione $\text{MSS} = 1000\text{ bit}$. Header, segmenti dell'handshake di apertura e ACK hanno dimensione trascurabile; non vi sono perdite, la finestra del ricevitore non limita la trasmissione, la finestra iniziale è $W_0 = 1\text{ MSS}$ e la soglia è $\text{SSTHRESH} = 5\text{ MSS}$. Nel modello a round, `cwnd` raddoppia a ogni round in Slow Start (senza superare `SSTHRESH`) e cresce di $1\text{ MSS}$ per round in Congestion Avoidance. Calcolare il tempo totale dall'invio del SYN alla ricezione dell'ultimo ACK da parte di A.

**Soluzione.**
1. **Parametri temporali e apertura connessione**: il tempo di trasmissione di un segmento è $T = \text{MSS}/C = 1000 / 10^6 = 1\text{ ms}$, mentre il Round Trip Time di un segmento dati è $\text{RTT} = T + 2\tau = 1 + 6.2 = 7.2\text{ ms}$. Nel Three-Way Handshake (segmenti di durata trascurabile), A invia `SYN` a $t=0$, B riceve `SYN` e risponde `SYN+ACK` a $t=\tau$, e A riceve `SYN+ACK` all'istante **$T_{\text{setup}} = 2\tau = 6.2\text{ ms}$**, iniziando subito a trasmettere il primo segmento dati insieme al terzo segmento `ACK` dell'handshake.
2. **Condizione di trasmissione continua**: la trasmissione all'interno di un round diventa continua (senza tempi morti di attesa dell'ACK) quando $W \cdot T \ge \text{RTT}$, ossia per:
   $$W_{\min} = \left\lceil \frac{\text{RTT}}{T}\right\rceil = \left\lceil \frac{7.2\text{ ms}}{1\text{ ms}}\right\rceil = 8\text{ MSS}$$
3. **Evoluzione dei primi 6 round (transitorio con inattività)**: partendo da $W_1 = 1\text{ MSS}$ con $\text{SSTHRESH} = 5\text{ MSS}$, la sequenza della finestra `cwnd` nei primi 6 round (ciascuno di durata $\text{RTT} = 7.2\text{ ms}$) è:
   - Round 1 (Slow Start): $W_1 = 1\text{ MSS}$ ($T_{\text{busy}} = 1\text{ ms}$, $T_{\text{idle}} = 6.2\text{ ms}$, cumulativo $= 1$);
   - Round 2 (Slow Start): $W_2 = 2\text{ MSS}$ ($T_{\text{busy}} = 2\text{ ms}$, $T_{\text{idle}} = 5.2\text{ ms}$, cumulativo $= 3$);
   - Round 3 (Slow Start): $W_3 = 4\text{ MSS}$ ($T_{\text{busy}} = 4\text{ ms}$, $T_{\text{idle}} = 3.2\text{ ms}$, cumulativo $= 7$);
   - Round 4 (Congestion Avoidance, limitato da $\text{SSTHRESH}=5$): $W_4 = 5\text{ MSS}$ ($T_{\text{busy}} = 5\text{ ms}$, $T_{\text{idle}} = 2.2\text{ ms}$, cumulativo $= 12$);
   - Round 5 (Congestion Avoidance): $W_5 = 6\text{ MSS}$ ($T_{\text{busy}} = 6\text{ ms}$, $T_{\text{idle}} = 1.2\text{ ms}$, cumulativo $= 18$);
   - Round 6 (Congestion Avoidance): $W_6 = 7\text{ MSS}$ ($T_{\text{busy}} = 7\text{ ms}$, $T_{\text{idle}} = 0.2\text{ ms}$, cumulativo $= 25$).
   Nei primi 6 round vengono quindi trasmessi $N_{\text{iniziale}} = 1+2+4+5+6+7 = 25\text{ segmenti}$ in un tempo $T_{\text{iniziale}} = 6 \cdot \text{RTT} = 6 \cdot 7.2 = 43.2\text{ ms}$ (con un tempo di inattività totale $T_{\text{idle}} = 43.2 - 25 = 18.2\text{ ms}$).
4. **Fase di trasmissione continua e tempo totale**: all'inizio del Round 7 la finestra raggiunge $W_7 = 8\text{ MSS} \ge W_{\min}$, perciò i restanti $N_{\text{continua}} = 100 - 25 = 75\text{ segmenti}$ vengono trasmessi ininterrottamente a piena capacità del link in un tempo $T_{\text{continua}} = 75 \cdot T = 75\text{ ms}$. Una volta emesso l'ultimo bit del 100° segmento (all'istante $T_A = 6.2 + 43.2 + 75 = 124.4\text{ ms}$), occorre attendere un ritardo $\tau$ perché arrivi a B ($T_B = 127.5\text{ ms}$) e un ulteriore ritardo $\tau$ perché l'ultimo ACK torni ad A:
   $$T_{\text{tot}} = T_{\text{setup}} + T_{\text{iniziale}} + T_{\text{continua}} + 2\tau = 6.2 + 43.2 + 75 + 6.2 = \mathbf{130.6\text{ ms}}$$
   *(Verifica col metodo alternativo: $T_{\text{tot}} = T_{\text{setup}} + N\cdot T + T_{\text{idle}} + 2\tau = 6.2 + 100 + 18.2 + 6.2 = 130.6\text{ ms}$; throughput medio complessivo $X = 100\;000\text{ bit} / 0.1306\text{ s} \approx 765.7\text{ kbit/s}$).*

---

### Esercizio 4 – Identificazione di capacità e ritardo di propagazione di un link tramite misure di RTT (Echo store-and-forward)

**Testo.** Gli host A e B sono collegati attraverso un router store-and-forward $R_1$. Il primo link ($A\text{--}R_1$) ha capacità $C_1 = 80\text{ kbit/s}$ e ritardo di propagazione $\tau_1 = 10\text{ ms}$; il secondo link ($R_1\text{--}B$) ha capacità incognita $C_2$ e ritardo di propagazione incognito $\tau_2$. A invia a B due messaggi di echo di lunghezza $l_1 = 1000\text{ B}$ e $l_2 = 1500\text{ B}$ (B risponde immediatamente con un messaggio della stessa lunghezza della richiesta) e misura $\text{RTT}_1 = 780\text{ ms}$ e $\text{RTT}_2 = 1130\text{ ms}$. Determinare $C_2$ e $\tau_2$.

**Soluzione.** Convertiamo le lunghezze dei due messaggi in bit:
$$L_1 = 1000 \cdot 8 = 8000\text{ bit}, \qquad L_2 = 1500 \cdot 8 = 12\,000\text{ bit}$$
Poiché $R_1$ opera in modalità *store-and-forward* e i collegamenti sono simmetrici, nella tratta di andata ($A \to R_1 \to B$) un messaggio di $L$ bit impiega $T_{AB}(L) = \frac{L}{C_1} + \tau_1 + \frac{L}{C_2} + \tau_2$, e altrettanto nella tratta di ritorno ($B \to R_1 \to A$). Il Round Trip Time complessivo è quindi lineare in $L$:
$$\text{RTT}(L) = 2\left(\frac{L}{C_1} + \tau_1 + \frac{L}{C_2} + \tau_2\right) = 2L\left(\frac{1}{C_1} + \frac{1}{C_2}\right) + 2(\tau_1 + \tau_2)$$
Esprimendo i tempi in $\text{ms}$ e le capacità in $\text{kbit/s} = \text{bit/ms}$, i tempi di trasmissione sul primo link valgono $L_1/C_1 = 8000/80 = 100\text{ ms}$ e $L_2/C_1 = 12\;000/80 = 150\text{ ms}$. Impostiamo il sistema sulle due misure:
$$\begin{cases} 780 = 2\left(100 + 10 + \dfrac{8000}{C_2} + \tau_2\right) = 220 + \dfrac{16\,000}{C_2} + 2\tau_2 \\ 1130 = 2\left(150 + 10 + \dfrac{12\,000}{C_2} + \tau_2\right) = 320 + \dfrac{24\,000}{C_2} + 2\tau_2 \end{cases} \implies \begin{cases} 560 = \dfrac{16\,000}{C_2} + 2\tau_2 \\ 810 = \dfrac{24\,000}{C_2} + 2\tau_2 \end{cases}$$
Sottraendo la prima equazione dalla seconda si elimina $2\tau_2$:
$$810 - 560 = \frac{24\,000 - 16\,000}{C_2} \implies 250 = \frac{8000}{C_2} \implies C_2 = \frac{8000}{250} = \mathbf{32\text{ kbit/s}}$$
Sostituendo $C_2 = 32\text{ kbit/s}$ nella prima equazione ($16\;000 / 32 = 500\text{ ms}$):
$$560 = 500 + 2\tau_2 \implies 2\tau_2 = 60 \implies \tau_2 = \mathbf{30\text{ ms}}$$

---

### Esercizio 5 – Interazione tra Controllo di Congestione (`CWND`) e Controllo di Flusso (`RCWND`) con Timeout

**Testo.** Su una connessione TCP già attiva si deve trasferire un file di $39.5\text{ kB}$ con $\text{MSS} = 500\text{ B}$ (quindi $N = 39\;500 / 500 = 79\text{ segmenti}$), $\text{RTT} = 500\text{ ms} = 0.5\text{ s}$ e timeout $\text{RTO} = 2\text{ RTT} = 1\text{ s}$. Condizioni iniziali a $t = 0$: $\text{RCWND} = 12\text{ kB} = 24\text{ MSS}$, $\text{SSTHRESH} = 8\text{ kB} = 16\text{ MSS}$, $\text{CWND} = 500\text{ B} = 1\text{ MSS}$. All'istante $t = 3\text{ s}$ tutti i segmenti trasmessi nel nuovo round vengono persi; all'istante $t = 4.5\text{ s}$ il ricevitore riduce la finestra annunciata a $\text{RCWND} = 2\text{ kB} = 4\text{ MSS}$. La finestra effettiva di invio in ogni round è $W_{\text{eff}} = \min(\text{CWND}, \text{RCWND})$. Determinare l'evoluzione delle finestre e il tempo totale di trasferimento del file.

**Soluzione.** Seguiamo l'evoluzione round per round (1 round $= 0.5\text{ s}$):

| Istante inizio round $t\text{ (s)}$ | `CWND` (MSS) | `RCWND` (MSS) | `SSTHRESH` (MSS) | $W_{\text{eff}} = \min(\text{CWND}, \text{RCWND})$ | Esito del round | Segmenti confermati (cumulativo) |
|---|---|---|---|---|---|---|
| $0.0$ | $1$ | $24$ | $16$ | $1$ | OK (Slow Start) | $1$ |
| $0.5$ | $2$ | $24$ | $16$ | $2$ | OK (Slow Start) | $3$ |
| $1.0$ | $4$ | $24$ | $16$ | $4$ | OK (Slow Start) | $7$ |
| $1.5$ | $8$ | $24$ | $16$ | $8$ | OK (Slow Start) | $15$ |
| $2.0$ | $16$ | $24$ | $16$ | $16$ | OK (Cong. Avoid.) | $31$ |
| $2.5$ | $17$ | $24$ | $16$ | $17$ | OK (Cong. Avoid.) | $48$ |
| **$3.0$** | **$18$** | **$24$** | **$16$** | **$18$** | **TUTTI I 18 SEGMENTI PERSI** | $48$ (invariato) |
| $3.5$ | — | $24$ | $16$ | — | Attesa scadenza RTO ($2\text{ RTT} = 1\text{ s}$, da $3.0$ a $4.0\text{ s}$) | $48$ |
| **$4.0$** | **$1$** | **$24$** | **$9$** | **$1$** | Scade RTO: $\text{SSTHRESH} = 18/2 = 9$, $\text{CWND} = 1$ | $49$ (1 ritrasmesso) |
| **$4.5$** | **$2$** | **$4$** | **$9$** | **$2$** | Ricevitore riduce $\text{RCWND} = 4\text{ MSS}$ | $51$ (+2 ritrasmessi) |
| **$5.0$** | **$4$** | **$4$** | **$9$** | **$4$** | Inizia fase *receiver-limited* ($W_{\text{eff}} = 4$) | $55$ (+4) |
| $5.5 \dots 8.0$ | $8, 9, 10\dots$ | $4$ | $9$ | $4\text{ MSS/round}$ | 6 ulteriori round da $4\text{ MSS}$ ciascuno ($6 \times 4 = 24\text{ MSS}$) | $55 + 24 = \mathbf{79}$ (a $t = 8.5\text{ s}$) |

All'istante $t = 5.0\text{ s}$ sono stati confermati $51\text{ MSS}$ e ne restano $79 - 51 = 28\text{ MSS}$. Poiché da $t = 5.0\text{ s}$ in poi la finestra effettiva è bloccata dal controllo di flusso a $W_{\text{eff}} = \min(\text{CWND}, 4) = 4\text{ MSS/round}$, occorrono esattamente $28 / 4 = 7\text{ round}$ (pari a $7 \times 0.5\text{ s} = 3.5\text{ s}$, da $t = 5.0\text{ s}$ a $t = 8.5\text{ s}$) per completare il trasferimento.
- **Tempo complessivo**: $T_{\text{tot}} = 3\text{ s (primi 6 round)} + 1\text{ s (RTO)} + 1\text{ s (2 round post-RTO)} + 3.5\text{ s (7 round receiver-limited)} = \mathbf{8.5\text{ s}}$ ($17\text{ RTT}$).
- **Segmenti totali trasmessi**: $79 + 18\text{ persi} = 97\text{ MSS}$ ($\eta_{\text{pkt}} = 79/97 \approx 81.44\%$). **Goodput medio**: $G = \frac{39\;500 \cdot 8\text{ bit}}{8.5\text{ s}} \approx \mathbf{37.18\text{ kbit/s}}$ (mentre in assenza della perdita a $t=3\text{ s}$ il file sarebbe terminato a $t = 4.0\text{ s}$, prima ancora della riduzione di `RCWND`).

---

### Esercizio 6 – Calcolo e verifica dell'Internet Checksum UDP a 16 bit con riporti (end-around carry)

**Testo.** Calcolare il checksum UDP a 16 bit della sequenza di 48 bit formata dalle tre parole:
$W_1 = \texttt{1110011001100110}$ (`0xE666`), $W_2 = \texttt{1101010101010101}$ (`0xD555`), $W_3 = \texttt{1000010001000101}$ (`0x8445`), mostrando la gestione dei riporti (*end-around carry*) e la verifica al ricevitore.

**Soluzione.**
1. **Somma di $W_1$ e $W_2$**:
   $$\texttt{0 1110011001100110} + \texttt{0 1101010101010101} = \texttt{1 1011101110111011} \quad (\texttt{0xE666} + \texttt{0xD555} = \texttt{0x1BBBB})$$
   Si genera un riporto `1` sul 17° bit, che va sommato al bit meno significativo (*end-around carry*):
   $$S_{12} = \texttt{1011101110111011} + \texttt{1} = \texttt{1011101110111100} \quad (\texttt{0xBBBC})$$
2. **Somma con la terza parola $W_3$**:
   $$\texttt{0 1011101110111100} + \texttt{0 1000010001000101} = \texttt{1 0100000000000001} \quad (\texttt{0xBBBC} + \texttt{0x8445} = \texttt{0x14001})$$
   Sommando nuovamente il riporto `1` al bit meno significativo si ottiene la somma finale in complemento a uno:
   $$S = \texttt{0100000000000001} + \texttt{1} = \texttt{0100000000000010} \quad (\texttt{0x4002})$$
3. **Complemento a uno (inversione bit a bit)**:
   $$K = \overline{S} = \mathbf{\texttt{1011111111111101}} \quad (\texttt{0xFFFF} - \texttt{0x4002} = \mathbf{\texttt{0xBFFD}})$$
4. **Verifica al ricevitore**: il destinatario somma in complemento a uno tutte le parole ricevute più il checksum $K$:
   $$S_{\text{RX}} = (W_1 \oplus W_2 \oplus W_3) \oplus K = \texttt{0100000000000010} + \texttt{1011111111111101} = \mathbf{\texttt{1111111111111111}} \quad (\texttt{0xFFFF})$$
   Poiché tutti i 16 bit sono uguali a `1`, non vengono rilevati errori (attenzione: se due bit nella stessa posizione di colonna si invertono in direzione opposta, es. `0xE666 -> 0xE667` con $+1$ e `0xD555 -> 0xD554` con $-1$, le due variazioni si compensano e l'errore doppio non viene rilevato dal checksum).

---

### Esercizio 7 – Soglia di Timeout $T_0^*$ per l'attivazione del Fast Retransmit e numerazione byte TCP

**Testo.** Su una connessione TCP instaurata ($\text{SN}_A = 1000, \text{SN}_B = 500$, $\text{MSS} = 1500\text{ B}$, $\tau = 10\text{ ms}$, tempo di trasmissione di un segmento MSS pari a $T_s = 1.5\tau = 15\text{ ms}$, tempo di trasmissione di un ACK pari a $T_a = T_s / 2 = 7.5\text{ ms}$), la stazione A riceve dall'applicazione un primo blocco di $4500\text{ B}$ a $t = 0$ e un secondo blocco di $4000\text{ B}$ a $t_1 = 3.5T_s = 52.5\text{ ms}$. Il **secondo segmento ($S_2$) viene perso**. Il timer di ritrasmissione di un segmento parte al termine della sua trasmissione. Determinare il valore di soglia del timeout $T_0^*$ oltre il quale il Fast Retransmit (3 ACK duplicati) interviene prima della scadenza del timeout, e l'istante di ricezione dell'ACK cumulativo finale.

**Soluzione.**
1. **Segmentazione e Sequence Numbers (orientati ai byte)**:
   - Primo blocco ($4500\text{ B} = 3 \times 1500\text{ B}$), trasmesso senza pause tra $t = 0$ e $t = 3T_s = 45\text{ ms}$:
     - $S_1$: $\text{SN}_1 = 1000$ (byte `1000..2499`, $1500\text{ B}$), trasmesso in $[0, 15]\text{ ms}$ $\to$ **Ricevuto** (genera ACK originale con `AN = 2500`, ricevuto da A a $t = 15 + 2\tau + T_a = 15 + 20 + 7.5 = 42.5\text{ ms}$);
     - $S_2$: $\text{SN}_2 = 2500$ (byte `2500..3999`, $1500\text{ B}$), trasmesso in $[15, 30]\text{ ms}$ $\to$ **PERSO** (il suo timer di ritrasmissione parte a fine trasmissione: **$t_{\text{timer}} = 2T_s = 30\text{ ms}$**);
     - $S_3$: $\text{SN}_3 = 4000$ (byte `4000..5499`, $1500\text{ B}$), trasmesso in $[30, 45]\text{ ms}$ $\to$ **Ricevuto fuori ordine** (genera **1° DupACK** con `AN = 2500`, ricevuto da A a $t_{\text{dup},1} = 45 + 27.5 = 72.5\text{ ms}$).
   - Dopo $7.5\text{ ms}$ di inattività ($[45, 52.5]\text{ ms}$), a $t_1 = 52.5\text{ ms}$ arriva il secondo blocco ($4000\text{ B} = 1500 + 1500 + 1000\text{ B}$, dove l'ultimo segmento da $1000\text{ B}$ ha durata $T_s' = \frac{2}{3}T_s = 10\text{ ms}$):
     - $S_4$: $\text{SN}_4 = 5500$ (byte `5500..6999`, $1500\text{ B}$), trasmesso in $[52.5, 67.5]\text{ ms}$ $\to$ genera **2° DupACK** (`AN = 2500`), ricevuto da A a $t_{\text{dup},2} = 67.5 + 27.5 = 95\text{ ms}$;
     - $S_5$: $\text{SN}_5 = 7000$ (byte `7000..8499`, $1500\text{ B}$), trasmesso in $[67.5, 82.5]\text{ ms}$ $\to$ genera **3° DupACK** (`AN = 2500`), ricevuto da A all'istante:
       $$t_{\text{FR}} = t_{\text{dup},3} = t_1 + 2T_s + 2\tau + T_a = 52.5 + 30 + 20 + 7.5 = \mathbf{110\text{ ms}}$$
     - $S_6$: $\text{SN}_6 = 8500$ (byte `8500..9499`, $1000\text{ B}$), trasmesso in $[82.5, 92.5]\text{ ms}$ $\to$ genera 4° DupACK (`AN = 2500`) a $120\text{ ms}$.
2. **Soglia del Timeout $T_0^*$ e ACK cumulativo finale**:
   Il timer di $S_2$ è partito a $t_{\text{timer}} = 30\text{ ms}$ e scade a $t_{\text{TO}} = 30 + T_0$. Affinché il Fast Retransmit ($t_{\text{FR}} = 110\text{ ms}$) scatti prima del timeout ($t_{\text{FR}} < t_{\text{TO}}$), deve valere:
   $$T_0 > T_0^* = t_{\text{FR}} - t_{\text{timer}} = 110 - 30 = \mathbf{80\text{ ms}} \quad (= 8\tau)$$
   Ritrasmettendo $S_2$ (`SN = 2500`, $1500\text{ B}$) a $t_{\text{FR}} = 110\text{ ms}$, B lo riceve a $110 + 15 + 10 = 135\text{ ms}$, ricompone l'intero flusso contiguo `1000..9499` grazie ai segmenti $S_3..S_6$ già bufferizzati e invia l'**ACK cumulativo finale con `AN = 9500`**, che giunge ad A all'istante $t_{\text{final}} = 110 + 15 + 20 + 7.5 = \mathbf{152.5\text{ ms}}$.

---

### Esercizio 8 – Stima del Round Trip Time tramite Media Mobile Esponenzialmente Pesata (EWMA)

**Testo.** Una connessione TCP parte da una stima $\text{RTT}_{\text{av}}(0) = 15\text{ ms}$ e riceve quattro misure consecutive di RTT pari a $18, 23, 24, 32\text{ ms}$. Calcolare la stima aggiornata dopo ciascun riscontro con parametro $\alpha = 1/8 = 0.125$.

**Soluzione.** La legge di aggiornamento EWMA assegna peso $1 - \alpha = 7/8 = 87.5\%$ alla stima precedente e peso $\alpha = 1/8 = 12.5\%$ alla nuova misura:
$$\text{RTT}_{\text{av}}(n) = \frac{7}{8}\text{RTT}_{\text{av}}(n-1) + \frac{1}{8}\text{RTT}_{\text{last}}(n) = \text{RTT}_{\text{av}}(n-1) + \frac{1}{8}\big[\text{RTT}_{\text{last}}(n) - \text{RTT}_{\text{av}}(n-1)\big]$$
- **$n = 1$** ($\text{RTT}_{\text{last}}(1) = 18\text{ ms}$): $\text{RTT}_{\text{av}}(1) = \frac{7}{8}(15) + \frac{1}{8}(18) = 13.125 + 2.25 = \mathbf{15.375\text{ ms}}$;
- **$n = 2$** ($\text{RTT}_{\text{last}}(2) = 23\text{ ms}$): $\text{RTT}_{\text{av}}(2) = \frac{7}{8}(15.375) + \frac{1}{8}(23) = 13.453125 + 2.875 = 16.328125 \approx \mathbf{16.328\text{ ms}}$;
- **$n = 3$** ($\text{RTT}_{\text{last}}(3) = 24\text{ ms}$): $\text{RTT}_{\text{av}}(3) = \frac{7}{8}(16.328125) + \frac{1}{8}(24) = 14.287109 + 3 = 17.287109 \approx \mathbf{17.287\text{ ms}}$;
- **$n = 4$** ($\text{RTT}_{\text{last}}(4) = 32\text{ ms}$): $\text{RTT}_{\text{av}}(4) = \frac{7}{8}(17.287109) + \frac{1}{8}(32) = 15.126221 + 4 = 19.126221 \approx \mathbf{19.126\text{ ms}}$.

*(Commento: sviluppando la ricorrenza in forma chiusa $\text{RTT}_{\text{av}}(n) = (1-\alpha)^n \text{RTT}_{\text{av}}(0) + \sum_{k=1}^{n} \alpha(1-\alpha)^{n-k}\text{RTT}_{\text{last}}(k)$, dopo 4 campioni il valore iniziale $15\text{ ms}$ conserva ancora un peso pari a $(7/8)^4 \approx 58.62\%$, il che spiega l'effetto passa-basso che smorza il picco a $32\text{ ms}$).*

---

### Esercizio 9 – Confronto tra TCP Tahoe e TCP Reno su 40 RTT con 3 DupACK e Timeout

**Testo.** Tracciare `cwnd` e `ssthresh` per **TCP Tahoe** ($W_T, H_T$) e **TCP Reno** ($W_R, H_R$) nei primi 40 RTT, partendo a $t = 1\text{ RTT}$ da $\text{cwnd} = 1\text{ MSS}$, $\text{ssthresh} = 16\text{ MSS}$ e timeout $T_0 = 2\text{ RTT}$, con i seguenti eventi: (i) un segmento inviato a $13\text{ RTT}$ viene perso e rilevato a $14\text{ RTT}$ tramite **3 ACK duplicati**; (ii) nell'intervallo $(14, 15)\text{ RTT}$ la rete è fuori servizio (nessun incremento di `cwnd`, ritrasmissione con successo alla ripresa); (iii) nell'intervallo $(23, 25)\text{ RTT}$ la rete va nuovamente fuori servizio e la perdita viene rilevata tramite **scadenza del timeout** ($T_0 = 2\text{ RTT}$, quindi a $25\text{ RTT}$).

**Soluzione.**
1. **Fase $1 \le n \le 13\text{ RTT}$ (Tahoe e Reno coincidono)**:
   - *Slow Start* ($1..5\text{ RTT}$): $W(1)=1, W(2)=2, W(3)=4, W(4)=8, W(5)=16\text{ MSS}$ (raggiunta la soglia $H=16$).
   - *Congestion Avoidance* ($5..13\text{ RTT}$): crescita lineare $+1\text{ MSS/RTT}$ fino a **$W_T(13) = W_R(13) = 16 + (13 - 5) = 24\text{ MSS}$**.
2. **Prima perdita a $14\text{ RTT}$ (rilevata con 3 DupACK) e blackout $(14,15)\text{ RTT}$**:
   Entrambi dimezzano la soglia a **$H_T(14) = H_R(14) = 24 / 2 = 12\text{ MSS}$**, ma divergono sulla finestra:
   - **TCP Tahoe** non ha il Fast Recovery e azzera la finestra ripartendo da Slow Start: **$W_T(14) = W_T(15) = 1\text{ MSS}$**;
   - **TCP Reno** esegue il Fast Recovery e dimezza la finestra al valore della nuova soglia: **$W_R(14) = W_R(15) = 12\text{ MSS}$**.
3. **Fase $15 \le n \le 23\text{ RTT}$**:
   - **TCP Tahoe**: riparte in *Slow Start* da $W_T(15)=1 \to W_T(16)=2 \to W_T(17)=4 \to W_T(18)=8 \to W_T(19)=\min(16, 12) = 12\text{ MSS}$ (raggiunge $H_T=12$), poi sale in *Congestion Avoidance* fino a **$W_T(23) = 12 + (23 - 19) = 16\text{ MSS}$**.
   - **TCP Reno**: parte già da $W_R(15)=12=H_R$ e sale linearmente in *Congestion Avoidance* per tutti gli 8 RTT fino a **$W_R(23) = 12 + (23 - 15) = 20\text{ MSS}$** (4 MSS di vantaggio su Tahoe!).
4. **Seconda perdita in $(23,25)\text{ RTT}$ (rilevata per Timeout a $25\text{ RTT}$) e fase $25 \le n \le 40\text{ RTT}$**:
   Durante l'attesa del timeout ($n=24$), le finestre restano congelate ($W_T(24)=16, W_R(24)=20$). Alla scadenza del timeout a **$n = 25\text{ RTT}$**, **entrambi i protocolli riportano `cwnd` a $1\text{ MSS}$ e ripartono da Slow Start**, ma con soglie diverse perché avevano quantità diverse di dati in volo al momento del guasto:
   - **TCP Tahoe**: **$H_T(25) = 16 / 2 = 8\text{ MSS}$**, $W_T(25) = 1 \to W_T(26)=2 \to W_T(27)=4 \to W_T(28)=8\text{ MSS}$ (raggiunge $H_T=8$), poi sale linearmente fino a **$W_T(40) = 8 + (40 - 28) = \mathbf{20\text{ MSS}}$**.
   - **TCP Reno**: **$H_R(25) = 20 / 2 = 10\text{ MSS}$**, $W_R(25) = 1 \to W_R(26)=2 \to W_R(27)=4 \to W_R(28)=8 \to W_R(29)=\min(16, 10) = 10\text{ MSS}$ (raggiunge $H_R=10$), poi sale linearmente fino a **$W_R(40) = 10 + (40 - 29) = \mathbf{21\text{ MSS}}$**.

---

### Esercizio 10 – Three-Way Handshake TCP e consumo dello spazio dei numeri di sequenza

**Testo.** L'host A avvia l'apertura di una connessione TCP verso B inviando un primo segmento senza dati applicativi con $\text{SYN} = 1$ e $\text{Seq} = x$. Indicare i flag attivi, il Sequence Number e l'Acknowledgment Number del secondo segmento ($B \to A$) e del terzo segmento ($A \to B$), motivando il consumo dei numeri di sequenza.

**Soluzione.**
- **Segmento 1 ($A \to B$)**: $\text{SYN} = 1, \text{ACK} = 0, \text{Seq} = x$. Il flag `SYN` occupa **1 posizione logica** nello spazio dei numeri di sequenza di A anche in assenza di byte di payload, affinché la sua ricezione possa essere confermata in modo non ambiguo.
- **Segmento 2 ($B \to A$, risposta a)**: **$\text{SYN} = 1, \text{ACK} = 1, \text{Seq} = y, \text{Ack} = x + 1$**, dove $y = \text{ISN}_B$ è il numero di sequenza iniziale scelto in modo indipendente da B. Il valore $\text{Ack} = x + 1$ conferma la ricezione del SYN di A.
- **Segmento 3 ($A \to B$, risposta b)**: **$\text{SYN} = 0, \text{ACK} = 1, \text{Seq} = x + 1, \text{Ack} = y + 1$**. Il valore $\text{Ack} = y + 1$ conferma il SYN di B. Poiché **un ACK puro (senza dati, senza `SYN` e senza `FIN`) non consuma alcuna posizione nello spazio dei numeri di sequenza** ($\text{Seq}_{\text{next}} = \text{Seq} + L + I_{\text{SYN}} + I_{\text{FIN}}$), anche il primo segmento dati applicativo inviato successivamente da A partirà dallo stesso numero di sequenza **$\text{Seq} = x + 1$**.

---

### Esercizio 11 – Problema inverso sul grafico di TCP Reno con inflazione esplicita in Fast Recovery

**Testo.** Dal grafico della finestra di congestione $W(n)$ di TCP Reno su 40 round (dove gli effetti di un evento nel round $n$ sono visibili all'inizio del round $n+1$ e il Fast Recovery mostra l'inflazione temporanea $W = H_{\text{new}} + 3\text{ MSS}$ seguita dalla deflazione $W = H_{\text{new}}$ all'uscita), si osserva la seguente traiettoria: $W(1..4) = 1, 2, 4, 8$; crescita lineare $W(4..10) = 8 \to 14$; crollo a $W(11) = 1$, poi $W(12)=2, W(13)=4, W(14)=7$; crescita lineare $W(14..24) = 7 \to 17$; discesa a $W(25) = 11.5$ e poi a $W(26) = 8.5$; crescita lineare $W(26..29) = 8.5 \to 11.5$; crollo a $W(30) = 1$, poi $W(31)=2, W(32)=4, W(33)=5.75$; crescita lineare $W(33..38) = 5.75 \to 10.75$; crollo a $W(39) = 1, W(40) = 2$. Rispondere alle 6 domande d'esame.

**Soluzione completa delle 6 domande.**
1. **Intervalli in Slow Start** (crescita esponenziale con $W(n) < H(n)$): **Round `1–3`, `11–13`, `30–32`, `39–40`**.
2. **Intervalli in Congestion Avoidance** (crescita lineare $+1\text{ MSS/round}$ a partire dal round in cui viene toccata la soglia): **Round `4–10`, `14–24`, `26–29`, `33–38`**.
3. **Round in Fast Recovery**: **Round `25`** (infatti al round 24 la finestra valeva $W(24) = 17\text{ MSS}$; la nuova soglia è $H(25) = 17/2 = 8.5\text{ MSS}$, durante il round 25 la finestra è inflazionata di $+3\text{ MSS}$ a $W(25) = 8.5 + 3 = 11.5\text{ MSS}$, e all'inizio del round 26 l'arrivo dell'ACK di recupero rimuove l'inflazione riportando $W(26) = H(25) = 8.5\text{ MSS}$, che **non è una nuova perdita** ma l'uscita dal Fast Recovery!).
4. **Round in cui le perdite sono rilevate tramite Timeout** (riconoscibili dal crollo a $W(n+1) = 1\text{ MSS}$): **durante i round `10`, `29` e `38`** (con effetti osservabili all'inizio dei round `11`, `30` e `39`).
5. **Round in cui le perdite sono rilevate tramite 3 ACK duplicati**: **durante il round `24`** (con ingresso in Fast Recovery all'inizio del round `25`).
6. **Aggiornamenti di `ssthresh`** (valore iniziale $H(1) = 8\text{ MSS}$, dedotto dal passaggio a crescita lineare al round 4; ricordando che $H_{\text{new}} = W_{\text{old}}/2$ si calcola sempre sui dati in volo $W_{\text{old}}$ e mai dimezzando il vecchio `ssthresh`):
   - **Inizio round `11`** (dopo timeout al round 10 con $W(10)=14$): **$H(11) = 14 / 2 = \mathbf{7\text{ MSS}}$**;
   - **Inizio round `25`** (dopo 3 DupACK al round 24 con $W(24)=17$): **$H(25) = 17 / 2 = \mathbf{8.5\text{ MSS}}$** *(si noti che la soglia aumenta da $7$ a $8.5$ perché $W(24)=17 > 14$!)*;
   - **Inizio round `30`** (dopo timeout al round 29 con $W(29)=11.5$): **$H(30) = 11.5 / 2 = \mathbf{5.75\text{ MSS}}$**;
   - **Inizio round `39`** (dopo timeout al round 38 con $W(38)=10.75$): **$H(39) = 10.75 / 2 = \mathbf{5.375\text{ MSS}}$**.

---

## Parte II – Esercizi sul Livello di Collegamento (Prof. M. Botta – Cap. 5/6)

Teoria: [18 – Livello di collegamento e LAN](18-livello-collegamento-lan.md).

### 1. Parità bidimensionale pari (Problem 1)

Dato il contenuto informativo di 16 bit `1110 1011 1001 1101` organizzato in una matrice $4 \times 4$ con schema a **parità pari** (*even parity*), calcolare i bit di parità di riga (colonna a destra), di colonna (riga in basso) e l'angolo inferiore destro:

```text
1 1 1 0  | 1   (tre '1' nella riga 1 -> bit di parità = 1)
1 0 1 1  | 1   (tre '1' nella riga 2 -> bit di parità = 1)
1 0 0 1  | 0   (due '1' nella riga 3 -> bit di parità = 0)
1 1 0 1  | 1   (tre '1' nella riga 4 -> bit di parità = 1)
---------+--
0 0 0 1  | 1   (parità delle 4 colonne: 0, 0, 0, 1; parità finale = 1)
```

Il campo minimo dei bit di parità contiene i 9 bit finali (`1, 1, 0, 1` per le righe e `0001 1` per l'ultima riga).

### 2. Internet Checksum a 16 bit della stringa ASCII `"Link Layer"` (Problem P3)

I 10 caratteri ASCII a 8 bit di `"Link Layer"` vengono raggruppati in 5 parole da 16 bit (`"Li"`, `"nk"`, `" L"`, `"ay"`, `"er"`):
- `L` (`01001100`) `i` (`01101001`) $+$ `n` (`01101110`) `k` (`01101011`) $= \texttt{10111010 11010100}$
- $+ \text{` `}$ (`00100000`) `L` (`01001100`) $= \texttt{11011011 00100000}$
- $+ \text{`a`}$ (`01100001`) `y` (`01111001`) $= \texttt{00111100 10011010}$ *(con overflow e wrap-around del riporto $+1$)*
- $+ \text{`e`}$ (`01100101`) `r` (`01110010`) $= \texttt{10100010 00001100}$ (somma finale).
Il complemento a uno della somma fornisce il checksum: **`01011101 11110011`**.

### 3. Derivazione dell'efficienza di Slotted ALOHA e sistema a 4 nodi (Problem P8 e P11)

- **P8**: come dimostrato nella Sezione 3.2 di [18 – Livello di collegamento e LAN](18-livello-collegamento-lan.md), massimizzando $E(p) = Np(1-p)^{N-1}$ tramite $E'(p) = N(1-p)^{N-2}(1 - Np) = 0$ si ottiene $p^* = 1/N$ e $\lim_{N\to\infty} E(p^*) = 1/e$.
- **P11**: quattro nodi attivi $A, B, C, D$ competono in Slotted ALOHA trasmettendo in ogni slot con probabilità $p$. La probabilità che un nodo specifico (es. $A$) abbia successo in un singolo slot è $p(A) = p(1-p)^3$, mentre la probabilità che un qualsiasi nodo abbia successo in uno slot (eventi disgiunti) è $P(\text{successo}) = 4p(1-p)^3$:
  - **(a)** Probabilità che $A$ abbia successo per la prima volta nello slot 5: $\big(1 - p(1-p)^3\big)^4 \cdot p(1-p)^3$;
  - **(b)** Probabilità che un nodo qualsiasi ($A, B, C$ o $D$) abbia successo nello slot 4: $4p(1-p)^3$;
  - **(c)** Probabilità che il primo successo assoluto del sistema avvenga nello slot 3: $\big(1 - 4p(1-p)^3\big)^2 \cdot 4p(1-p)^3$;
  - **(d)** Efficienza del sistema a 4 nodi: $4p(1-p)^3$.

### 4. Indirizzamento IP/MAC e walkthrough ARP attraverso 3 LAN e 2 Router (Problem P14)

Tre LAN sono interconnesse in serie da due router (`Subnet 1` con host $A, B$ collegata a `Router 1`; `Subnet 2` con host $C, D$ tra `Router 1` e `Router 2`; `Subnet 3` con host $E, F$ collegata a `Router 2`):
- **Assegnazione IP e MAC (a, b)**:
  - *Subnet 1 (`192.168.1.xxx`)*: Host $A$ (`192.168.1.001`, MAC `00-..`), Interfaccia sx `Router 1` (`192.168.1.002`, MAC `22-..`), Host $B$ (`192.168.1.003`, MAC `11-..`).
  - *Subnet 2 (`192.168.2.xxx`)*: Host $C$ (`192.168.2.001`, MAC `44-..`), Interfaccia dx `Router 1` (`192.168.2.002`, MAC `33-..`), Interfaccia sx `Router 2` (`192.168.2.003`, MAC `55-..`), Host $D$ (`192.168.2.004`, MAC `66-..`).
  - *Subnet 3 (`192.168.3.xxx`)*: Host $E$ (`192.168.3.001`, MAC `77-..`), Interfaccia dx `Router 2` (`192.168.3.002`, MAC `88-..`), Host $F$ (`192.168.3.003`, MAC `99-..`).
- **Invio di un datagramma da Host $E$ a Host $B$ con tabelle ARP già popolate (c)**:
  1. La tabella di inoltro di $E$ stabilisce che il datagramma per `192.168.1.003` va inviato al gateway `192.168.3.002` (`Router 2`).
  2. L'adattatore di $E$ incapsula il datagramma in un frame Ethernet con `MAC src = 77-..` e `MAC dst = 88-..`.
  3. `Router 2` riceve il frame, estrae il datagramma IP e consulta la propria tabella di inoltro, che indica come prossimo salto `192.168.2.002` (`Router 1`) attraverso l'interfaccia `192.168.2.003`.
  4. `Router 2` trasmette sulla Subnet 2 un nuovo frame Ethernet con `MAC src = 55-..` e `MAC dst = 33-..`.
  5. `Router 1` riceve il frame, estrae il datagramma e lo inoltra sulla Subnet 1 in un terzo frame Ethernet con `MAC src = 22-..` e `MAC dst = 11-..`, che viene ricevuto dall'Host $B$.
- **Caso con tabella ARP di $E$ inizialmente vuota (d)**: prima del passo 2, il modulo ARP di $E$ deve risolvere l'IP `192.168.3.002`. $E$ invia sulla Subnet 3 una **ARP Query** incapsulata in un frame Ethernet broadcast (`FF-FF-FF-FF-FF-FF`); `Router 2` la riceve e risponde a $E$ con una **ARP Reply** incapsulata in un frame Ethernet unicast con destinazione `77-77-77-77-77-77` contenente il proprio MAC `88-88-88-88-88-88`, dopodiché il flusso prosegue come in (c).

### 5. Attesa di backoff CSMA/CD e rilevazione collisione su bus Ethernet (Problem P17 e Problem 15)

- **P17 (Tempo di attesa binary exponential backoff)**: dopo una collisione CSMA/CD, con valore estratto $K = 100$, l'adattatore attende $100 \times 512 = 51\;200\text{ bit times}$.
  - Su Ethernet a **$10\text{ Mbps}$**: $\frac{51.2 \times 10^3\text{ bit}}{10 \times 10^6\text{ bit/s}} = \mathbf{5.12\text{ ms}}$.
  - Su Ethernet a **$100\text{ Mbps}$**: $\frac{51.2 \times 10^3\text{ bit}}{100 \times 10^6\text{ bit/s}} = \mathbf{512\text{ }\mu\text{s}}$.
- **Problem 15 (Rilevazione collisione garantita prima di fine frame)**: i nodi $A$ e $B$ sono su uno stesso bus Ethernet a $10\text{ Mbps}$ con ritardo di propagazione $\tau = 225\text{ bit times}$. $A$ inizia a trasmettere a $t = 0$ un frame di dimensione minima pari a $512 + 64\text{ (preambolo)} = 576\text{ bit times}$ (quindi terminerebbe la trasmissione a $t = 576$). Nel caso peggiore assoluto, $B$ inizia a trasmettere all'ultimo istante utile prima che il primo bit di $A$ lo raggiunga, cioè a $t = 224\text{ bit times}$. Il primo bit di $B$ raggiunge l'antenna di $A$ all'istante:
  $$t_{\text{collisione in } A} = 224 + 225 = \mathbf{449\text{ bit times}} < 576\text{ bit times}$$
  Poiché $449 < 576$, **$A$ rileva sempre la collisione e abortisce la trasmissione prima di aver terminato l'invio del frame**.

### 6. Tabella di Self-Learning di uno Switch Ethernet a 6 porte (Problem P32)

Uno switch con tabella inizialmente vuota collega gli host $A, B, C, D, E$ e il router $F$. Evoluzione per la sequenza di 4 eventi:

| Evento | Stato appreso nella Switch Table | Link su cui il frame viene inoltrato | Motivazione |
|---|---|---|---|
| **(i) $B$ invia un frame a $E$** | Lo switch apprende l'interfaccia associata a $\text{MAC}_B$ | **$A, C, D, E$ ed $F$** (flooding) | La tabella era vuota: lo switch non conosce l'interfaccia di $E$ e inonda tutte le porte tranne quella di $B$ |
| **(ii) $E$ risponde con un frame a $B$** | Lo switch apprende l'interfaccia associata a $\text{MAC}_E$ (ora conosce $B, E$) | **Solo $B$** | L'interfaccia per raggiungere $\text{MAC}_B$ è già stata appresa al passo (i) |
| **(iii) $A$ invia un frame a $B$** | Lo switch apprende l'interfaccia associata a $\text{MAC}_A$ (ora conosce $B, E, A$) | **Solo $B$** | L'interfaccia di $\text{MAC}_B$ è già nota nella switch table |
| **(iv) $B$ risponde con un frame ad $A$** | La switch table rimane invariata (rinfresca il TTL di $B$) | **Solo $A$** | L'interfaccia di $\text{MAC}_A$ è stata appena appresa al passo (iii) |

### 7. Traffic Engineering con tabelle di commutazione MPLS (Problem P35)

In una rete di 6 router abilitati a **MPLS** ($R_6$ e $R_5$ collegati a $R_4$, che ha l'interfaccia `0` verso $R_3$ e l'interfaccia `1` verso $R_2$, entrambi connessi a $R_1$ che porta alla destinazione $A$), si vuole instradare il traffico per $A$ proveniente da $R_6$ lungo il cammino superiore **$R_6 \to R_4 \to R_3 \to R_1$** e quello proveniente da $R_5$ lungo il cammino inferiore **$R_5 \to R_4 \to R_2 \to R_1$** (impossibile con il normale forwarding IP basato sulla sola destinazione $A$, perché in $R_4$ entrambi i flussi hanno la stessa destinazione $A$!).
Le tabelle di *label switching* `(in label | out label | dest | out interface)` risolvono il problema assegnando etichette distinte ai due flussi in ingresso a $R_4$:
- **$R_6$**: `(in: - | out: 7 | dest: A | intf: 0)` (etichetta i pacchetti per $A$ con label `7`);
- **$R_5$**: `(in: - | out: 5 | dest: A | intf: 0)` (etichetta i pacchetti per $A$ con label `5`);
- **$R_4$** (biforcazione in base alla `in label`):
  - `(in: 7 | out: 10 | dest: A | intf: 0)` $\to$ devia il traffico di $R_6$ sull'interfaccia `0` verso $R_3$ con label `10`;
  - `(in: 5 | out: 8 | dest: A | intf: 1)` $\to$ devia il traffico di $R_5$ sull'interfaccia `1` verso $R_2$ con label `8`;
  - `(in: - | out: 12 | dest: D | intf: 0)` (per la destinazione $D$ dietro $R_3$).
- **$R_3$**: `(in: 10 | out: 6 | dest: A | intf: 1)` e `(in: 12 | out: 9 | dest: D | intf: 0)`;
- **$R_2$**: `(in: 8 | out: 6 | dest: A | intf: 0)`;
- **$R_1$**: `(in: 6 | out: - | dest: A | intf: 0)` (rimuove l'etichetta MPLS e consegna ad $A$).

---

## Cosa resta da integrare

Tutti i file PDF, PPTX e DOCX attualmente presenti su Moodle per il corso `Reti&Sic 26/27` (Capitoli 1–7 di Kurose-Ross, Lezioni 01–07 di Sicurezza inclusi TLS e SSH, ed eserciziari di Sereno Cap. 1–3 e di Botta Cap. 2, 4 e 5/6) sono ora integralmente letti e riassunti negli appunti `01`–`21`. Restano non riassunti unicamente gli archivi di laboratorio opzionali (`tracce.zip` con catture pcap Wireshark e `cryptography_slides_examples.ipynb`).

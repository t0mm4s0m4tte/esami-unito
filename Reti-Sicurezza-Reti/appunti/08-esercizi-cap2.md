# 08 - Esercizi del capitolo 2 (livello applicazione) e soluzioni

Fonte: `SoluzioniProblemCapitolo2.pdf` dal Moodle del corso (`_moodle-raw/Reti-Sicurezza-Reti/generale`). Il PDF contiene **solo le soluzioni**, senza i testi dei problemi (sono quelli di Kurose-Ross, cap. 2): in questo file ogni esercizio è ricostruito dalla soluzione, e dove l'enunciato non si ricava dal testo estratto è segnato [DA VERIFICARE sul PDF e sul libro]. Il testo estratto ha perso diverse formule (i valori RTT). Non sono tracce d'esame datate: non ne ho trovate nel Moodle di Reti. Il file `tracce.zip` della stessa cartella contiene **catture di pacchetti** (pcap/pcapng: ARP, DNS, HTTP, SMTP e IMAP con TLS, ping, traceroute, telnet, FTP), da aprire con Wireshark, non esami; non le ho analizzate.

## Mappa

- [Esercizio 1: vero/falso](#esercizio-1-verofalso)
- [Esercizio 2: lettura di un messaggio HTTP GET](#esercizio-2-lettura-di-un-messaggio-http-get)
- [Esercizio 3: tempo di risposta con DNS e HTTP](#esercizio-3-tempo-di-risposta-con-dns-e-http)
- [Esercizio 4: effetto di una cache Web](#esercizio-4-effetto-di-una-cache-web)
- [Esercizio 5: distribuzione client-server e P2P](#esercizio-5-distribuzione-client-server-e-p2p)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)

Teoria collegata: [02-livello-applicazione.md](02-livello-applicazione.md) (HTTP, cookie, cache, DNS) e [04-p2p-streaming-cdn.md](04-p2p-streaming-cdn.md) (distribuzione di file).

## Esercizio 1: vero/falso

Le risposte nel PDF sono a) F (il client invia 4 richieste, una per il testo e tre per le immagini), b) T (due pagine distinte sullo stesso server possono usare la stessa connessione persistente), c) F (con connessioni non persistenti ogni richiesta usa una connessione TCP separata), d) F (`Date:` indica quando la risposta è stata generata, non l'ultima modifica che è `Last-Modified:`), e) F (es. `304 Not Modified` o risposte a `HEAD` hanno corpo vuoto) (fonte: Moodle, `SoluzioniProblemCapitolo2.pdf`, p. 1).

## Esercizio 2: lettura di un messaggio HTTP GET

Dato un messaggio di richiesta, la soluzione ricava che la richiesta è per `http://gaia.cs.umass.edu/cs453/index.html`: il campo `Host:` indica il nome del server e `/cs453/index.html` il nome del file. Il browser usa HTTP/1.1 (lo dice l'intestazione della prima riga) e chiede una **connessione persistente** (`Connection: keep-alive`). L'indirizzo IP dell'host che manda la richiesta **non** si ricava dal messaggio HTTP: è una domanda trabocchetto, perché serve il datagramma IP che trasporta il segmento TCP che trasporta il GET. Il campo `User-Agent` (Mozilla/5.0 su Windows) serve perché il server possa mandare la versione adatta al browser. Teoria: la struttura dei messaggi HTTP e le connessioni persistenti in [02](02-livello-applicazione.md).

## Esercizio 3: tempo di risposta con DNS e HTTP

Il tempo per ottenere l'indirizzo IP dall'host name è $RTT_{1} + RTT_{2} + \dots + RTT_{n}$ (le query DNS in sequenza). Una volta noto l'IP, un $RTT_{0}$ serve per stabilire la connessione TCP e un altro $RTT_{0}$ per richiedere e ricevere il piccolo oggetto: il tempo totale per il primo oggetto è quindi $RTT_{1} + \dots + RTT_{n} + 2\,RTT_{0}$. Con 8 oggetti piccoli referenziati dalla pagina, la soluzione distingue tre casi (verificati sul PDF, fonte: Moodle, `SoluzioniProblemCapitolo2.pdf`, p. 4): (a) HTTP non persistente senza connessioni parallele: ogni oggetto costa $2\,RTT_{0}$, quindi $18\,RTT_{0} + \sum RTT_{i}$ per pagina e otto oggetti; (b) non persistente con 5 connessioni parallele: la pagina costa $2\,RTT_{0}$ e gli 8 oggetti si scaricano in due round da $2\,RTT_{0}$ ($5 + 3$), quindi $6\,RTT_{0} + \sum RTT_{i}$; (c) persistente senza pipeline: $10\,RTT_{0} + \sum RTT_{i}$ ($2\,RTT_{0}$ per la pagina e $1\,RTT_{0}$ per ciascuno degli 8 oggetti).

## Esercizio 4: effetto di una cache Web

Il problema confronta il ritardo con e senza cache istituzionale. Dati ricavabili dalla soluzione: oggetti di 850.000 bit, link di accesso a 15 Mbps, 16 richieste al secondo, ritardo Internet di 3 secondi. Il tempo di trasmissione di un oggetto è $L/R = 850.000 / 15.000.000 \approx 0{,}06$ s (valore arrotondato usato nel PDF); l'**intensità di traffico** sul link è $\beta = 16 \cdot 0{,}06 \approx 0{,}96$; il ritardo medio di accesso è $\Delta/(1-\beta) = 0{,}06/(1-0{,}96) = 1{,}5$ s; il tempo di risposta medio è $1{,}5 + 3 = 4{,}5$ s.

Con una cache che soddisfa il 60% delle richieste, il traffico sul link di accesso si riduce al 40%: $\beta = 0{,}4 \cdot 0{,}96 = 0{,}384$. Il PDF scrive $0{,}06/[1-(0{,}4)(0{,}96)] = 0{,}15625$ s, ma $0{,}06/0{,}384 = 0{,}15625$: sembra una svista nel calcolo (il denominatore corretto è $1-0{,}384 = 0{,}616$). **Ricalcolato**: ritardo di accesso $0{,}06/0{,}616 \approx 0{,}097$ s; tempo di risposta per i miss $0{,}097 + 3 \approx 3{,}097$ s; tempo medio $= 0{,}6 \cdot 0 + 0{,}4 \cdot 3{,}097 \approx$ **1,24 s** (contro i 1,2625 s del PDF). In entrambi i casi la conclusione è la stessa: la cache riduce il tempo medio da 4,5 s a circa 1,2-1,3 s. Teoria: cache Web e GET condizionale in [02](02-livello-applicazione.md); la formula $\Delta/(1-\beta)$ è il ritardo di coda con intensità di traffico $\beta = a L/R$, vista nel cap. 1 ([01](01-introduzione-reti.md)).

## Esercizio 5: distribuzione client-server e P2P

Le formule usate dal PDF sono $D_{cs} = \max\{ N F/u_s ,\ F/d_{min} \}$ e $D_{P2P} = \max\{ F/u_s ,\ F/d_{min} ,\ N F/(u_s + \sum u_i) \}$, già spiegate in [04-p2p-streaming-cdn.md](04-p2p-streaming-cdn.md). I dati dell'esempio sono $F = 15$ Gbit, $u_s = 30$ Mbps, $d_{min} = 2$ Mbps, e velocità di upload dei peer di 300 kbps, 700 kbps o 2 Mbps; $N = 10, 100, 1000$. Valori che si leggono con certezza: $F/u_s = 15\cdot1000\text{ Mbit} / 30\text{ Mbps} = 500$ s; $F/d_{min} = 15000\text{ Mbit} / 2\text{ Mbps} = 7500$ s. Il resto del PDF contiene effettivamente refusi interni nella seconda parte (mescola `F = 100 KB` con `15 * 1024 Mbits` e `F/dmin = 15 * 1024 / 07 = 21943`; confermato visivamente, fonte: Moodle, `SoluzioniProblemCapitolo2.pdf`, p. 7). Schema di soluzione da applicare: per ogni coppia $(N, u)$ si calcolano i tre termini e si prende il massimo; in client-server domina $N F/u_s$ per $N$ grande, in P2P domina il termine $N F/(u_s + N u)$ quando $u$ è piccolo.

## Cose da saper fare all'esame

- Leggere un messaggio di richiesta HTTP e ricavare nome del server, file, versione, tipo di connessione e client; sapere che l'IP del client non è nel messaggio HTTP.
- Calcolare il tempo di risposta di una pagina con N oggetti in HTTP non persistente (con e senza connessioni parallele) e persistente, includendo i RTT del DNS.
- Calcolare il ritardo medio con e senza cache usando $\beta = a L/R$ e $\Delta/(1-\beta)$, ricordando che i miss pagano anche il ritardo di Internet.
- Calcolare il tempo di distribuzione di un file con le formule client-server e P2P e dire quale termine è il collo di bottiglia.

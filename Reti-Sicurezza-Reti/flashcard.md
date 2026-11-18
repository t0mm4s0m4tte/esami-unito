# Flashcard - Reti e Sicurezza delle Reti

Formato: `D:` domanda / `R:` risposta. Fonte: `appunti/` (file 01–17). `[STIMA]` = formulazione stimata stile esame; `[DA VERIFICARE]` = punto ambiguo nelle fonti.

> **Lacune note del materiale**: Il capitolo 6 di Kurose (Livello di collegamento / Link Layer) e le lezioni su SSH (`07 - The Secure Shell Protocol`) e malware non sono ancora presenti nei file Moodle 2026/27.

---

## 01 - Architettura di Rete e Ritardi Nodal

D: Quali sono le quattro componenti del ritardo nodale totale?
R: 1) Ritardo di elaborazione ($d_{\text{proc}}$); 2) Ritardo di accodamento ($d_{\text{queue}}$); 3) Ritardo di trasmissione ($d_{\text{trans}} = L/R$); 4) Ritardo di propagazione ($d_{\text{prop}} = d/v$).

D: Qual è la differenza fisica tra ritardo di trasmissione e ritardo di propagazione?
R: Il ritardo di trasmissione ($L/R$) è il tempo necessario al trasmettitore per iniettare tutti i bit del pacchetto sul mezzo fisico; il ritardo di propagazione ($d/v$) è il tempo che il singolo bit impiega per viaggiare dal mittente al destinatario alla velocità della luce nel mezzo.

D: Come si definisce l'intensità di traffico in una coda e cosa accade quando tende a 1?
R: $\rho = a \cdot L / R$ (dove $a$ è la frequenza media di arrivo pacchetti, $L$ la lunghezza e $R$ la capacità). Se $\rho \to 0$ il ritardo di coda è quasi nullo; se $\rho \to 1$ il ritardo di accodamento cresce asintoticamente all'infinito; se $\rho > 1$ la coda satura e si hanno perdite sistematiche di pacchetti.

D: Perché la commutazione di pacchetto è più efficiente della commutazione di circuito?
R: Perché sfrutta il multiplexing statistico allocando la banda solo su richiesta dinamica (on-demand), evitando che la capacità rimanga inutilizzata durante i periodi di inattività degli utenti (*bursty traffic*).

## 02 - Livello Applicazione (HTTP, DNS, Mail)

D: Qual è la differenza tra HTTP non persistente e persistente?
R: In HTTP non persistente (HTTP/1.0 default) ciascuna coppia richiesta/risposta richiede l'apertura e chiusura di una connessione TCP separata ($2\text{ RTT}$ per oggetto); in HTTP persistente (HTTP/1.1 default) più oggetti vengono trasferiti sulla medesima connessione TCP aperta ($1\text{ RTT}$ per oggetto con pipeline).

D: Come funziona il meccanismo di caching condizionale in HTTP?
R: Il client invia un header `If-Modified-Since` con la data dell'ultima versione in cache. Se la risorsa non è mutata, il server risponde con `304 Not Modified` senza inviare il corpo, risparmiando banda.

D: Qual è la gerarchia dei server DNS?
R: 1) Root DNS Server; 2) Top-Level Domain (TLD) DNS Server (es. `.it`, `.com`); 3) Authoritative DNS Server (dell'organizzazione). I Local DNS Server interrogano questa gerarchia per conto dei client.

D: Differenza tra query DNS ricorsiva e iterativa?
R: Ricorsiva: il server interrogato si fa carico di ottenere la risposta definitiva interrogando gli altri server; Iterativa: il server risponde indicando l'indirizzo IP del prossimo server DNS da contattare (*referral*).

## 03 - P2P e Distribuzione Contenuti

D: Perché il tempo minimo di distribuzione di un file in P2P scala meglio di Client-Server?
R: In Client-Server il tempo cresce linearmente con il numero di client $N$ ($D \ge N \cdot F / u_s$); in P2P ogni client che scarica contribuisce con la propria banda di upload $u_i$, mantenendo il tempo limitato anche quando $N \to \infty$.

## 04 - Livello Trasporto e UDP

D: Quali garanzie offre UDP rispetto a TCP?
R: UDP offre solo multiplazione/demultiplazione mediante porte e controllo errori opzionale con checksum. Non garantisce consegna affidabile, né ordine, né controllo di flusso o congestione (minimo overhead di header: 8 byte contro i 20 di TCP).

## 05 - TCP: Affidabilità e Controllo di Flusso

D: Come calcola TCP la stima dinamica dell'RTT e del timeout di ritrasmissione?
R: Usa una media esponenziale ponderata (EWMA): $\text{EstimatedRTT} = (1-\alpha)\text{EstimatedRTT} + \alpha \text{SampleRTT}$ ($\alpha = 0{,}125$). La variabilità è $\text{DevRTT} = (1-\beta)\text{DevRTT} + \beta |\text{SampleRTT} - \text{EstimatedRTT}|$ ($\beta=0{,}25$). Il timeout è $\text{TimeoutInterval} = \text{EstimatedRTT} + 4 \cdot \text{DevRTT}$.

D: Qual è il criterio di Fast Retransmit in TCP?
R: La ricezione di 3 ACK duplicati consecutivi (4 ACK identici in totale) per lo stesso numero di sequenza innesca la ritrasmissione immediata del segmento mancante prima che scada il timer di timeout.

D: Come funziona il controllo di flusso in TCP?
R: Il ricevitore invia nel campo `rwnd` (Receive Window) dell'header TCP la quantità di spazio libero nel proprio buffer di ricezione. Il mittente limita i dati non riscontrati a $\text{LastByteSent} - \text{LastByteAcked} \le \text{rwnd}$.

## 06 - TCP: Controllo di Congestione (AIMD, CUBIC)

D: Come funziona la fase di Slow Start in TCP?
R: La variabile `cwnd` parte da $1\text{ MSS}$ e raddoppia ad ogni RTT (cresce di $1\text{ MSS}$ per ogni ACK ricevuto) fino a raggiungere la soglia `ssthresh`.

D: Qual è la legge di controllo AIMD (Additive Increase Multiplicative Decrease)?
R: In Congestion Avoidance, `cwnd` cresce linearmente di $1\text{ MSS}$ per RTT (Additive Increase); in caso di rilevamento di perdita da triplo ACK duplicato, `cwnd` viene dimezzata e `ssthresh` impostata al nuovo valore (Multiplicative Decrease).

D: Perché la formula del throughput di TCP è inversamente proporzionale a $\sqrt{L}$?
R: Nel modello matematico a dente di sega (formula di Mathis), l'area del triangolo tra una perdita e la successiva scala quadraticamente rispetto alla finestra $W$, da cui deriva $\text{Throughput} \approx \frac{1{,}22 \cdot MSS}{RTT \cdot \sqrt{L}}$.

## 07 - Livello di Rete: Data Plane e IPv4

D: Cos'è il Longest Prefix Match e perché viene utilizzato nei router?
R: È la regola per cui, quando un indirizzo IP di destinazione corrisponde a più voci nella tabella di inoltro CIDR, il router sceglie la voce con il prefisso binario più lungo (più specifico).

D: Come gestisce IPv4 la frammentazione dei pacchetti?
R: Se un datagramma supera la MTU del link, viene suddiviso. Ogni frammento mantiene lo stesso identificatore `ID`, un flag `MF` (More Fragments) a 1 (tranne l'ultimo che ha MF=0) e un campo `Fragment Offset` misurato in unità di blocchi da 8 byte. Il riassemblaggio avviene solo all'host di destinazione finale.

D: Come funziona il NAT (Network Address Translation)?
R: Il router NAT sostituisce l'indirizzo IP e la porta sorgente privati della LAN con il proprio IP pubblico WAN e una porta univoca generata dinamicamente, registrando la mappatura nella tabella NAT per instradare i pacchetti di ritorno.

## 08 - Livello di Rete: Control Plane e Routing

D: Qual è la differenza architetturale fondamentale tra Link-State e Distance Vector?
R: Link-State (Dijkstra): ogni nodo conosce l'intera mappa globale della rete e calcola i cammini minimi localmente; Distance Vector (Bellman-Ford): ogni nodo conosce solo le stime dei costi dei propri vicini diretti e si scambia vettori di distanza in modo iterativo e distribuito.

D: Cos'è il problema del "Count-to-Infinity" in Distance Vector e come si mitiga?
R: Si verifica a seguito di un aumento di costo o rottura di un link: due nodi si aggiornano reciprocamente credendo che l'altro abbia un percorso alternativo, incrementando il costo all'infinito. Si mitiga con l'Inversione Avvelenata (*Poisoned Reverse*) per loop a due nodi e con la definizione di infinito a 16 hop (come in RIP).

D: Qual è la differenza tra protocolli intra-AS (IGP) e inter-AS (EGP)?
R: Gli IGP (OSPF, RIP) operano all'interno di un singolo Autonomous System con l'obiettivo di ottimizzare le prestazioni e i costi; gli EGP (BGP-4) operano tra AS differenti e le decisioni di instradamento sono guidate primariamente da policy economiche e accordi commerciali di peering/transito.

## 09 - Sicurezza: Crittografia Simmetrica e Asimmetrica

D: Qual è la differenza operativa tra cifrari a blocchi (AES) e cifrari a flusso?
R: I cifrari a blocchi cifrano gruppi fissi di bit (es. 128 bit per AES) mediante modalità operative come CBC o GCM; i cifrari a flusso generano una sequenza pseudocasuale infinita di bit (*keystream*) combinata con lo XOR bit a bit sul testo in chiaro.

D: Come garantisce la riservatezza e l'autenticità la crittografia asimmetrica (RSA)?
R: Riservatezza: il mittente cifra con la chiave pubblica del destinatario (solo il destinatario con la sua chiave privata può decifrare); Autenticità/Firma: il mittente cifra l'hash con la propria chiave privata (chiunque con la chiave pubblica del mittente può verificare la firma).

## 10 - Integrità e Autenticazione (MAC, HMAC, FIDO2)

D: Cos'è un Message Authentication Code (MAC) e come si costruisce HMAC?
R: Un MAC garantisce integrità e autenticità dell'origine condividendo una chiave segreta $K$. HMAC applica una funzione hash crittografica due volte con padding interno ed esterno: $\text{HMAC}(K, m) = H((K \oplus \text{opad}) \parallel H((K \oplus \text{ipad}) \parallel m))$.

D: Qual è il principio di sicurezza dell'autenticazione FIDO2 / WebAuthn?
R: Elimina le password condivise sui server: si basa su crittografia asimmetrica dove la chiave privata non lascia mai il dispositivo utente (token hardware o enclave sicuro) e l'autenticazione è vincolata all'origine del dominio (*origin binding*), azzerando gli attacchi di phishing.

## 11 - PKI e Certificati Digitali X.509

D: Cosa attesta un certificato digitale X.509 e chi ne garantisce la validità?
R: Attesta il legame indissolubile tra l'identità di un'entità (es. nome a dominio del server) e la sua chiave pubblica. È firmato digitalmente da un'Autorità di Certificazione (CA) fidata, la cui chiave pubblica è preinstallata nel trust store del sistema operativo o browser.

D: Come si verifica la revoca di un certificato digitale?
R: 1) CRL (Certificate Revocation List): lista periodica firmata dalla CA scaricata dal client; 2) OCSP (Online Certificate Status Protocol): interrogazione online in tempo reale; 3) OCSP Stapling: il server web allega la risposta OCSP firmata dalla CA nel messaggio di handshake TLS.

## 12 - Transport Layer Security (TLS 1.2 vs TLS 1.3)

D: Quanti RTT richiede l'handshake di TLS 1.2 rispetto a TLS 1.3 prima dell'invio dei dati applicativi?
R: TLS 1.2 richiede $2\text{ RTT}$ crittografici (più $1\text{ RTT}$ per il TCP SYN/ACK, totale $3\text{ RTT}$); TLS 1.3 riduce l'handshake crittografico a $1\text{ RTT}$ (totale $2\text{ RTT}$ con TCP), supportando la modalità 0-RTT per connessioni riaperte con PSK.

D: Quali algoritmi obsoleti sono stati rimossi in TLS 1.3 per garantire Forward Secrecy?
R: È stato rimosso lo scambio di chiavi basato su cifratura RSA statica e le curve non sicure, imponendo l'uso esclusivo di scambi di chiavi effimeri Diffie-Hellman (ECDHE / DHE).

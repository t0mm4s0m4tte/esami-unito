# 20 – Il protocollo Secure Shell (SSH)

Fonte: slide `07 - The Secure Shell Protocol` (`07_ssh.pdf`, 107 pagine / 34 slide numerate, Moodle Reti e Sicurezza delle Reti 2026/27; docenti Idilio Drago e Paolo Castagno). Convenzione: `[INT]` = integrazione o calcolo mio, `[DA VERIFICARE]` = punto ambiguo.

## Mappa degli argomenti

- Il problema del login remoto in chiaro (Telnet, rlogin) e la collocazione di SSH nello stack rispetto a TLS
- I tre protocolli interni di SSH su TCP porta 22:
  1. **Transport Layer Protocol**: scambio stringhe di versione, negoziazione algoritmi (`KEXINIT`), scambio chiavi Diffie-Hellman autenticato dalla host key ($PU_S$) e dall'exchange hash $H$, messaggio `NEWKEYS`, formato dei pacchetti binari e cifratura autenticata (`chacha20-poly1305`)
  2. **User Authentication Protocol**: metodi (`password`, `publickey`, `keyboard-interactive`, `hostbased`), autenticazione a chiave pubblica con `~/.ssh/authorized_keys` e firma di $H$, `ssh-agent`, rischi dell'Agent Forwarding (`ssh -A`) e alternativa Jump Host (`ssh -J`)
  3. **Connection Protocol**: canali multiplexati, sessioni (`shell`, `exec`, `sftp`/`scp`), Local Port Forwarding (`ssh -L`) e Remote Port Forwarding (`ssh -R`), implicazioni per i firewall
- Autenticazione dell'host server: **Trust On First Use (TOFU)**, `~/.ssh/known_hosts`, cambio chiave / MITM (`ssh-keygen -R`) e **Host Certificates** firmati da una CA interna (`@cert-authority`)
- Attacco **Terrapin (CVE-2023-48795)** sulla manipolazione dei sequence number, contromisura **Strict Key Exchange** (`kex-strict`) e hardening del server (`sshd_config`)

---

## 1. Login remoto e architettura stratificata di SSH vs TLS

Quando un amministratore si collega da un laptop (`192.168.1.99`) a un server remoto (`192.168.1.254`) per eseguirvi comandi (*remote login*), i protocolli storici come **Telnet** e **rlogin** trasmettono la password, i comandi digitati e il relativo output interamente in chiaro: qualsiasi dispositivo o attaccante lungo il percorso di rete può intercettare le credenziali e leggere o alterare la sessione.

**Secure Shell (SSH)**, standardizzato nella versione **SSH-2** (RFC 4251–4254) e in ascolto di default sulla **porta TCP 22**, risolve il problema eseguendo tre operazioni in sequenza: autentica il server, cifra e autentica ogni singolo pacchetto in transito, e infine autentica l'utente all'interno del tunnel cifrato. Una singola connessione TCP sulla porta 22 trasporta contemporaneamente shell interattive, esecuzione di singoli comandi, copie di file (`sftp` e, da OpenSSH 9.0, anche `scp`) e connessioni TCP inoltrate (*tunnels*).

Dal punto di vista dello stack protocollare, è fondamentale il **confronto tra TLS e SSH**:
- **TLS** copre unicamente il livello di trasporto sicuro (scambio chiavi, autenticazione del server tramite certificato X.509, cifratura e integrità del canale), lasciando all'applicazione soprastante (es. HTTP) il compito di autenticare l'utente (ad esempio tramite password in un web form) e di gestire i flussi applicativi.
- **SSH** integra invece al proprio interno, sopra TCP porta 22, **tre protocolli stratificati**:
  1. **Transport Layer Protocol**: esegue la negoziazione degli algoritmi, lo scambio delle chiavi crittografiche, l'autenticazione del server e garantisce confidenzialità e integrità di tutti i pacchetti successivi.
  2. **User Authentication Protocol**: gira **dentro** il canale già cifrato dal livello di trasporto e permette all'utente client di dimostrare la propria identità al server.
  3. **Connection Protocol**: gira sopra il protocollo di autenticazione e multiplexa più **canali logici** indipendenti all'interno dell'unica connessione SSH cifrata (per shell, comandi, SFTP e port forwarding).

---

## 2. Il Transport Layer Protocol e il formato dei pacchetti binari

### Fasi iniziali della connessione e negoziazione degli algoritmi (`KEXINIT`)

Subito dopo il completamento del Three-Way Handshake TCP sulla porta 22, client e server si scambiano **in chiaro** due messaggi preliminari:
1. **Stringhe di versione** (*version strings*, es. `SSH-2.0-OpenSSH_10.6p1 Debian-1`): identificano la versione del protocollo (`2.0`) e il software installato.
2. **Messaggi `KEXINIT` (*Key Exchange Init*)**: poiché client e server possono supportare suite crittografiche differenti, ciascuna parte invia in chiaro il proprio messaggio `KEXINIT` contenente le liste degli algoritmi supportati, **ordinate per preferenza** decrescente, per ciascuna categoria:
   - *Key exchange* (es. `mlkem768x25519-sha256`, che combina ECDH X25519 con il meccanismo post-quantum **ML-KEM** resistente ai computer quantistici);
   - *Host key* (algoritmo della chiave pubblica del server, es. `ssh-ed25519`, `rsa-sha2-512`);
   - *Encryption* client$\to$server e server$\to$client (es. `chacha20-poly1305@openssh.com`, `aes256-gcm@openssh.com`);
   - *MAC* e *Compression* (se si sceglie un cifrario AEAD come `chacha20-poly1305` che autentica già il messaggio, non viene negoziato alcun MAC separato e compare `<implicit>`).

La regola di selezione è deterministica: per ciascuna categoria, **entrambi i lati scelgono il primo algoritmo nella lista del client che è presente anche nella lista del server** (ad esempio, se `ssh-ed25519` è all'11° posto su 20 nella lista del client ma è l'unica host key posseduta dal server, viene selezionato `ssh-ed25519`).

### Scambio delle chiavi, Exchange Hash $H$ e messaggio `NEWKEYS`

Il protocollo Diffie-Hellman (o la sua variante ibrida post-quantum) da solo non protegge da un attacco Man-in-the-Middle (MITM), perché il client non saprebbe chi ha generato il valore pubblico ricevuto. SSH lega quindi lo scambio di chiavi alla **Host Key** del server (coppia di chiavi asimmetriche del server: pubblica $PU_S$, privata $PR_S$):
1. Il client genera il proprio valore effimero pubblico $A$ e lo invia nel messaggio `Key Exchange Init`.
2. Il server genera il proprio valore effimero $B$, calcola il segreto condiviso $K$ e calcola un hash crittografico **$H$** (*exchange hash*) sull'intero scambio avvenuto finora:
   $$H = \text{Hash}\big(\text{version strings} \parallel \text{KEXINIT}_{\text{client}} \parallel \text{KEXINIT}_{\text{server}} \parallel PU_S \parallel A \parallel B \parallel K\big)$$
   Il server **firma $H$ con la propria chiave privata $PR_S$** e invia al client nel messaggio `Key Exchange Reply` la tripla $\big(PU_S,\; B,\; \text{Sign}_{PR_S}(H)\big)$.
3. Il client calcola a sua volta $K$ e l'hash $H$, verifica la firma del server usando $PU_S$ e controlla che $PU_S$ appartenga effettivamente a quel server (tramite `known_hosts` o certificato). Se un attaccante attivo lungo il percorso avesse sostituito $B$ con un proprio valore $B_A$ o avesse alterato la lista degli algoritmi nei messaggi `KEXINIT` in chiaro, l'hash $H$ calcolato dal client risulterebbe diverso da quello firmato dal server e, non possedendo $PR_S$, l'attaccante non potrebbe falsificare la firma.
4. Entrambe le parti inviano il messaggio **`NEWKEYS`**: da quel preciso istante in poi, ogni pacchetto successivo viaggia cifrato e autenticato con le nuove chiavi simmetriche derivate da $K$ e da $H$. L'hash $H$ del primo scambio di chiavi rimane inoltre fissato per tutta la durata della connessione come **identificatore univoco della sessione** (*session identifier*).

### Formato dei pacchetti binari e cifratura `ChaCha20-Poly1305`

Dopo `NEWKEYS`, ogni messaggio SSH (ad esempio la richiesta di avvio del servizio `ssh-userauth`, lunga $17\text{ byte}$: $1\text{ byte}$ di codice tipo `5`, $4\text{ byte}$ con la lunghezza `12` della stringa, e i $12\text{ byte}$ `"ssh-userauth"`) viene incapsulato in un **pacchetto binario** così strutturato:
- **`packet_length` ($4\text{ byte}$)**: lunghezza in byte del resto del pacchetto (esclusi i 4 byte di `packet_length` stesso e il tag MAC finale).
- **`padding_length` ($1\text{ byte}$)**: numero di byte di riempimento casuale in coda.
- **`payload`**: il messaggio utile (es. $17\text{ byte}$).
- **`random padding` (almeno $4\text{ byte}$)**: byte casuali aggiunti affinché la dimensione totale del pacchetto (o della parte cifrata) sia un multiplo della dimensione del blocco (es. multiplo di $8\text{ byte}$: con payload da $17\text{ byte}$ e $1\text{ byte}$ di `padding_length`, aggiungendo $6\text{ byte}$ casuali si ottiene $1 + 17 + 6 = 24\text{ byte}$, multiplo di 8).

Con il cifrario **`chacha20-poly1305@openssh.com`**:
- **ChaCha20** cifra non solo il corpo del pacchetto ($24\text{ byte}$), ma **anche i $4\text{ byte}$ del campo `packet_length` usando una chiave dedicata separata**, cosicché i confini e le dimensioni dei pacchetti rimangano nascosti a un osservatore sulla rete.
- **Poly1305** aggiunge in coda un **tag di autenticazione da $16\text{ byte}$** (portando il pacchetto totale a $4 + 24 + 16 = 44\text{ byte}$), calcolato sul testo cifrato e sul **numero di sequenza del pacchetto** (un contatore a 32 bit mantenuto implicitamente da client e server e mai trasmesso in rete): in questo modo qualsiasi pacchetto modificato, rimosso, duplicato o riordinato fa fallire la verifica del tag.

Un osservatore che cattura il traffico con Wireshark (`tshark`) legge in chiaro solo le stringhe di versione e i messaggi `KEXINIT` e `Key Exchange`; dopo `NEWKEYS` vede unicamente le lunghezze totali dei pacchetti TCP e i tempi di arrivo, senza poter distinguere l'utente, i comandi digitati o l'output restituito.

---

## 3. Autenticazione dell'Host Server: TOFU, `known_hosts` e Host Certificates

A differenza dei server Web in HTTPS/TLS, nella configurazione predefinita la chiave pubblica $PU_S$ del server SSH **non è accompagnata da un certificato X.509** firmato da una Certification Authority globale. Come fa dunque il client a sapere che la chiave $PU_S$ ricevuta durante il key exchange appartiene davvero al server e non a un attaccante MITM? SSH adotta due modelli alternativi:

### 1. Trust On First Use (TOFU) e `~/.ssh/known_hosts`

Alla **prima connessione** assoluta verso un server, il client `ssh` non trova alcuna chiave associata a quell'indirizzo nel proprio file locale `~/.ssh/known_hosts`. Il client sospende allora la connessione prima dell'autenticazione utente, calcola l'**impronta (*fingerprint*)** della chiave ricevuta (il suo hash SHA-256 codificato in Base64, es. `SHA256:0bRdGgo7DfUQKnd...`) e chiede all'utente:
`Are you sure you want to continue connecting (yes/no/[fingerprint])?`
- L'amministratore (o lo sviluppatore che si collega per la prima volta a `github.com`, i cui fingerprint ufficiali sono pubblicati su `docs.github.com`) confronta l'impronta mostrata a schermo con quella letta direttamente sul server (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) o pubblicata su un canale sicuro. Un utente che risponde `yes` alla cieca senza controllare accetta l'eventuale chiave di un attaccante MITM presente sulla rete al primo collegamento.
- Dopo la risposta `yes`, il client salva in modo permanente la coppia $\langle\text{indirizzo/porta del server},\; PU_S\rangle$ in `~/.ssh/known_hosts` (su Debian/Ubuntu il nome dell'host viene offuscato tramite hash HMAC con l'opzione `HashKnownHosts`, interrogabile con `ssh-keygen -lF '[host]:port'`).
- A **ogni connessione successiva**, `ssh` confronta silenziosamente la chiave presentata dal server con quella memorizzata in `known_hosts`:
  - se coincidono, il login prosegue senza domande;
  - **se la chiave è diversa**, `ssh` mostra il celebre avviso `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` e **interrompe immediatamente la connessione** (*strict host key checking*) prima che la password o la firma dell'utente vengano inviate.

Il cambio di chiave può avere due cause che `ssh` da solo non può distinguere: una **causa legittima** (il server è stato reinstallato, oppure l'amministratore ha sostituito una chiave compromessa, come accadde il 24 marzo 2023 quando GitHub sostituì la propria host key RSA esposta per errore) oppure un **attacco MITM attivo** (ad esempio qualcuno su una rete Wi-Fi pubblica risponde al posto del server). Solo dopo aver verificato con l'amministratore che il nuovo fingerprint è legittimo, l'utente rimuove la vecchia riga con `ssh-keygen -R '[host]:port'`.

### 2. Host Certificates firmati da una CA dell'organizzazione

Per evitare che ogni utente debba verificare manualmente ogni server alla prima connessione e ad ogni rotazione delle chiavi, un'organizzazione può istituire una propria **Host CA** (una coppia di chiavi $PR_{\text{CA}}, PU_{\text{CA}}$ custodita dall'amministratore):
- L'amministratore firma con $PR_{\text{CA}}$ la chiave pubblica del server producendo un **certificato host SSH** (`ssh-keygen -s ~/.ssh/host_ca -I server -h -n 192.168.1.254 -V +52w ...`), in un formato molto più semplice e compatto di X.509, privo di catene gerarchiche di CA, che lega la host key ai nomi/IP validi del server e a un periodo di validità (es. 52 settimane).
- Nei client degli utenti basta inserire una sola volta in `known_hosts` la chiave pubblica della CA preceduta dal marcatore **`@cert-authority`** (`@cert-authority [192.168.1.254]:2222 ssh-ed25519 AAAA...`). Da quel momento il client accetta automaticamente, senza porre domande, qualsiasi server che presenti un certificato valido firmato da quella CA.

---

## 4. Lo User Authentication Protocol: Chiavi pubbliche, Agent e Jump Host

Una volta stabilito il canale cifrato (`NEWKEYS`), il client richiede il servizio `ssh-userauth` per autenticare l'utente. Il protocollo prevede quattro metodi principali (e il server può anche richiederne due in sequenza per la MFA, es. `publickey,keyboard-interactive`):

| Metodo | Cosa dimostra il client | Come avviene la verifica |
|---|---|---|
| **`password`** | Conoscenza della password dell'utente | Invia la password all'interno del tunnel cifrato dal livello di trasporto (resta però vulnerabile a tentativi di brute-force/guessing verso il server) |
| **`publickey`** | Possesso della chiave privata utente $PR_C$ | Il client firma con $PR_C$ l'identificatore di sessione $H$; nessun segreto riutilizzabile viaggia mai sulla rete |
| **`keyboard-interactive`** | Risposte a uno o più prompt dinamici del server | Usato per codici OTP a tempo (TOTP) o sfide multi-fattore |
| **`hostbased`** | Identità della macchina client stessa | Il client firma la richiesta con la propria host key di macchina |

### Funzionamento dell'autenticazione a chiave pubblica (`publickey`)

1. **Setup iniziale (una tantum)**: l'utente genera sul proprio laptop una coppia di chiavi asimmetriche ($PR_C, PU_C$) con `ssh-keygen -t ed25519`. La chiave privata (`~/.ssh/id_ed25519`, permessi `0600` leggibili solo dal proprietario) viene cifrata su disco con una *passphrase* e **non lascia mai il client**; la chiave pubblica (`~/.ssh/id_ed25519.pub`) viene copiata una sola volta nel file **`~/.ssh/authorized_keys`** dell'account sul server (tramite l'amministratore o `ssh-copy-id`).
2. **Offerta della chiave**: al login, il client offre anzitutto l'identificativo della propria chiave pubblica $PU_C$ per verificare se è presente in `~/.ssh/authorized_keys` sul server (evitando di chiedere inutilmente la passphrase all'utente per una chiave non autorizzata).
3. **Firma del Session Identifier $H$ (Challenge-Response)**: se il server conferma che $PU_C$ è autorizzata, il client decifra in memoria $PR_C$ (chiedendo la passphrase all'utente) e **firma con $PR_C$ l'exchange hash $H$ della connessione corrente insieme ai dati della richiesta di autenticazione** (`User Auth Request`). Il server verifica la firma usando $PU_C$. Poiché l'identificatore di sessione $H$ dipende dai valori effimeri del key exchange ed è **diverso in ogni connessione**, $H$ funge da *challenge* crittografico: una firma catturata non può mai essere riutilizzata in un'altra connessione (*anti-replay*), anche se un server malevolo provasse a re-inviarla.

### SSH Agent (`ssh-agent`), Agent Forwarding (`ssh -A`) e Jump Host (`ssh -J`)

Per evitare sia il fastidio di dover digitare la passphrase ad ogni connessione sia il rischio di salvare la chiave privata in chiaro su disco senza passphrase, si utilizza **`ssh-agent`**: un processo in background sul client che mantiene la chiave privata $PR_C$ decifrata in RAM dopo che l'utente ha inserito la passphrase una sola volta con `ssh-add`. Ad ogni login successivo, il comando `ssh` chiede all'agent locale (attraverso un socket UNIX `$SSH_AUTH_SOCK`) di firmare $H$: la chiave privata non esce mai dall'agent e l'utente non deve più digitare nulla.

Quando dall'host intermedio $S_1$ ci si deve collegare a un secondo server interno $S_2$, esistono due tecniche con proprietà di sicurezza opposte:
- **Agent Forwarding (`ssh -A`) — PERICOLOSO se il server intermedio è compromesso**: l'opzione `-A` inoltra sul server $S_1$ un socket collegato all'`ssh-agent` in esecuzione sul laptop dell'utente, così i comandi lanciati su $S_1$ possono chiedere all'agent del laptop di firmare l'accesso verso $S_2$. Tuttavia, **qualsiasi attaccante o insider con privilegi di `root` sul server intermedio $S_1$ può collegarsi a quel socket locale** (`/home/user/.ssh/agent/...`) finché la sessione SSH è aperta e usare l'agent della vittima per autenticarsi a suo nome su qualunque altro host!
- **Jump Host (`ssh -J`) — SOLUZIONE SICURA**: con `ssh -J S1 S2`, il client stabilisce una connessione SSH verso $S_1$ e chiede di aprire un canale TCP trasparente (*port forwarding*) verso la porta 22 di $S_2$, dentro il quale il laptop esegue un **secondo handshake SSH end-to-end direttamente con $S_2$**. Il server intermedio $S_1$ vede transitare solo pacchetti SSH cifrati e non ha mai accesso al socket dell'`ssh-agent` del laptop.

---

## 5. Il Connection Protocol: Canali, Port Forwarding (`-L`, `-R`) e Firewall

Il protocollo di connessione suddivide il tunnel SSH cifrato in **canali logici** numerati (`Channel Open`, `Channel Request`, `Channel Data` regolato da una finestra di controllo di flusso per ciascun canale, `EOF`, `Close`). Oltre ai canali di tipo `session` (che eseguono una shell interattiva, un comando `exec` o un sottosistema come `sftp`), SSH supporta due forme fondamentali di **Port Forwarding (tunneling TCP)**:

1. **Local Port Forwarding (`ssh -L <porta_locale>:<host_dest>:<porta_dest> <server_ssh>`)**:
   - **Problema risolto**: un servizio (ad esempio un web server in ascolto solo su `127.0.0.1:8000` sul server remoto, oppure su un host interno alla LAN del server) non è raggiungibile direttamente dal laptop esterno.
   - **Meccanismo**: con `ssh -N -L 8080:localhost:8000 user@server`, il client `ssh` sul laptop si mette in ascolto sulla porta locale `127.0.0.1:8080`. Ogni volta che un'applicazione sul laptop (es. `curl http://localhost:8080/`) apre una connessione TCP verso la porta `8080`, il client `ssh` apre un canale `direct-tcpip` dentro la connessione SSH cifrata e chiede a `sshd` sul server di collegarsi a `localhost:8000`. Sulla rete esterna transita esclusivamente traffico SSH cifrato sulla porta 22.
2. **Remote Port Forwarding (`ssh -R <porta_remota>:<host_dest>:<porta_dest> <server_ssh>`)**:
   - **Problema risolto**: il laptop si trova dietro un NAT o un firewall e il server remoto deve raggiungere un servizio in esecuzione sul laptop (es. un web server locale su `127.0.0.1:8081`).
   - **Meccanismo**: con `ssh -R 9090:localhost:8081 user@server`, il laptop apre la connessione SSH verso il server e chiede a `sshd` sul server di mettersi in ascolto sulla porta `9090` del server stesso (di default vincolata solo al loopback `127.0.0.1:9090` del server, a meno che l'opzione `GatewayPorts` di `sshd` non consenta l'ascolto su tutte le interfacce). Ogni connessione ricevuta dal server sulla porta `9090` viene inoltrata all'indietro lungo il tunnel SSH tramite un canale `forwarded-tcpip` fino a `localhost:8081` sul laptop.

**Implicazioni di sicurezza per i firewall**: un firewall aziendale che consente l'ingresso o l'uscita di connessioni SSH sulla porta 22 consente automaticamente anche tutti i tunnel TCP incapsulati dentro SSH. Un insider esterno con un account sul server SSH può usare `-L` per raggiungere qualsiasi server della rete interna aziendale; viceversa, un PC interno può usare `ssh -R` verso un server esterno per aprire una backdoor d'ingresso dall'esterno attraverso il firewall. L'amministratore può limitare il tunneling in `sshd_config` o per singola chiave in `authorized_keys` (`AllowTcpForwarding no`, `PermitOpen`, `restrict`), tenendo presente che un utente dotato di accesso shell completo può comunque eseguire un proprio forwarder a livello applicativo.

---

## 6. Attacco Terrapin (CVE-2023-48795), Strict KEX e Hardening `sshd_config`

### L'attacco Terrapin (2023) e la contromisura Strict Key Exchange

Nel protocollo SSH-2 standard, client e server numerano progressivamente i pacchetti inviati e ricevuti ($0, 1, 2, 3, \dots$) a partire dall'inizio della connessione (includendo i pacchetti in chiaro del key exchange), e questi numeri di sequenza non vengono mai azzerati a `NEWKEYS` e vengono usati nel calcolo dei tag MAC/Poly1305 dopo `NEWKEYS`.

L'attacco **Terrapin (CVE-2023-48795, Bäumer et al., USENIX Security 2024)** sfrutta questa continuità dei contatori per **eliminare silenziosamente il primo pacchetto cifrato** dopo `NEWKEYS` (tipicamente il messaggio **`EXT_INFO`**, con cui il server negozia estensioni di sicurezza come gli algoritmi di firma supportati) senza far fallire il controllo di integrità crittografico:
1. Il server invia in chiaro `KEXINIT` (seq $0$), `Reply` (seq $1$), `NEWKEYS` (seq $2$), e poi invia cifrati `EXT_INFO` (seq $3$) e `Accept` (seq $4$).
2. Durante la fase **in chiaro** (prima di `NEWKEYS`), l'attaccante MITM **inietta un pacchetto `SSH_MSG_IGNORE` fittizio** verso il client. Poiché `IGNORE` non fa parte dei messaggi inclusi nell'exchange hash $H$, la verifica della firma del key exchange riesce ugualmente, ma il contatore dei pacchetti ricevuti dal client **avanza di 1 unità in più** rispetto a quello del server (`KEXINIT`=0, `IGNORE`=1, `Reply`=2, `NEWKEYS`=3).
3. Subito dopo `NEWKEYS`, l'attaccante **rimuove dalla rete il pacchetto cifrato `EXT_INFO`** (che il server aveva autenticato con seq $3$). In questo modo i contatori di client e server **si riallineano esattamente a $4$**: quando arriva il pacchetto cifrato `Accept` (autenticato dal server con seq $4$), il client lo verifica con il proprio contatore $4$, il tag Poly1305 risulta valido e la rimozione di `EXT_INFO` non viene rilevata (*prefix truncation attack*).

La contromisura, introdotta in OpenSSH 9.6, è lo **Strict Key Exchange (`kex-strict-c-v00` / `kex-strict-s-v00`)**, annunciato da entrambi i lati nei rispettivi `KEXINIT`:
1. durante il key exchange qualsiasi pacchetto non strettamente previsto dallo scambio (come un `IGNORE` iniettato) provoca la **chiusura immediata della connessione**;
2. **entrambi i lati azzerano i contatori dei sequence number a $0$ al momento dell'invio/ricezione di `NEWKEYS`**, rendendo impossibile compensare la rimozione di un pacchetto cifrato con l'iniezione di un pacchetto in chiaro prima di `NEWKEYS`.

### Configurazione raccomandata del server (`sshd_config`)

| Opzione `sshd_config` | Default | Impostazione raccomandata ed effetto di sicurezza |
|---|---|---|
| **`PasswordAuthentication`** | `yes` | **`no`** — accetta solo chiavi crittografiche; elimina alla radice gli attacchi di password guessing / brute-force |
| **`PermitRootLogin`** | `prohibit-password` | **`no`** — impedisce il login diretto come `root`; gli amministratori accedono con il proprio account nominale per garantire la tracciabilità (*auditability*) |
| **`AuthenticationMethods`** | *qualsiasi singolo metodo* | **`publickey,keyboard-interactive`** — impone l'autenticazione a due fattori (possesso della chiave privata + codice OTP) |
| **`AllowTcpForwarding`** | `yes` | **`no`** (dove i tunnel non servono) — disabilita il port forwarding `-L` e `-R` |
| **`PerSourcePenalties`** | `on` (da OpenSSH 9.8) | **`on`** — blocca temporaneamente gli indirizzi IP sorgente che accumulano fallimenti di autenticazione o crash |

Il comando `sshd -T` stampa la configurazione effettiva completa del server, inclusi i valori di default.

---

## Esercizi svolti collegati

I principi crittografici (Diffie-Hellman, firma digitale, AEAD, challenge-response) su cui poggia SSH sono collegati a:
- [06 – Fondamenti crittografici](06-fondamenti-crittografici.md) e [07 – Autenticazione degli utenti](07-autenticazione-utenti.md) per la teoria;
- [17 – Esercizi numerici tipo esame](17-esercizi-numerici-esame.md) (Esercizi 18–20 su RSA, Diffie-Hellman e handshake crittografici).

---

## Cose da saper fare all'esame

- Confrontare la posizione e i compiti di **SSH** rispetto a **TLS** nello stack TCP/IP, descrivendo il ruolo dei tre protocolli interni di SSH (**Transport**, **User Authentication**, **Connection**).
- Tracciare l'handshake del **Transport Layer Protocol** di SSH: cosa viaggia in chiaro (`version strings`, `KEXINIT`), come viene scelto ciascun algoritmo dalle liste di preferenza, cosa contiene l'exchange hash $H$, come il server autentica il Diffie-Hellman firmando $H$ con $PR_S$ e cosa cambia dopo `NEWKEYS`.
- Descrivere la struttura di un **pacchetto binario SSH** (`length`, `padding_length`, `payload`, `random padding`) e spiegare come `ChaCha20-Poly1305` protegge i confini dei pacchetti e rileva cancellazioni o replay tramite il sequence number implicito.
- Confrontare **TOFU (`known_hosts`)** e **Host Certificates (`@cert-authority`)** per l'autenticazione del server, e spiegare le due possibili cause dell'errore `REMOTE HOST IDENTIFICATION HAS CHANGED`.
- Spiegare passo passo l'autenticazione utente **`publickey`** (`authorized_keys`, perché il client firma il session identifier $H$ con $PR_C$ e perché questo previene gli attacchi di replay), il ruolo di `ssh-agent` e perché l'**Agent Forwarding (`ssh -A`)** è vulnerabile a un utente root malevolo sul server intermedio mentre un **Jump Host (`ssh -J`)** è sicuro.
- Scrivere e spiegare i comandi e i flussi di **Local Port Forwarding (`ssh -L`)** e **Remote Port Forwarding (`ssh -R`)**, indicando quale lato si mette in ascolto su quale porta e quali rischi comportano per un firewall aziendale.
- Spiegare il funzionamento dell'attacco **Terrapin (CVE-2023-48795)** (iniezione di `IGNORE` in chiaro + rimozione di `EXT_INFO` cifrato per riallineare i sequence number) e le due regole dello **Strict Key Exchange** (`kex-strict`) che lo neutralizzano.

---

## Dubbi

- Nessun punto ambiguo: il testo completo e i comandi di esempio (`ssh -v`, `tshark`, `ssh-keygen`) delle 107 pagine di `07_ssh.pdf` sono interamente leggibili e integrati qui sopra.

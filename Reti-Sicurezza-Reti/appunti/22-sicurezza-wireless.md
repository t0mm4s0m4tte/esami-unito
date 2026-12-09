# Sicurezza delle Reti Wireless (Sicurezza 08 — Drago, Castagno)

Fonte: `_moodle-raw/26-27-nuovi/Reti-Sicurezza-Reti/08_wireless-handout.pdf`.

## 1. Wi-Fi (802.11) su mezzo condiviso
- Il segnale radio raggiunge ogni dispositivo nel raggio: su una rete aperta un attaccante può intercettare frame, iniettarne di propri o impersonare l'Access Point (AP).
- Evoluzione: **WEP** (rotto) → **WPA** (2003) → **WPA2** (2004) → **WPA3** (2018). WPA2 e WPA3 cifrano e autenticano i frame tra client (mobile) e AP.
- **Fasi di accesso a una rete protetta**:
  1. *Discovery*: l'AP annuncia le opzioni di sicurezza (Beacon in chiaro); il client sceglie.
  2. *Authentication*: client e authentication server verificano le credenziali e derivano una **master key**.
  3. *Key distribution*: il server invia la master key all'AP.
  4. *Encryption*: client e AP derivano una **session key** e cifrano i frame dati (`Protected` flag).

## 2. WPA2-Personal e 4-Way Handshake
- **PSK / PMK**: nelle reti domestiche non c'è authentication server. AP e dispositivi calcolano la stessa `PSK = PMK` da passphrase + SSID tramite **PBKDF2** (funzione lenta). Limite: chiave condivisa da tutti, nessuna identità per utente né revoca singola.
- **4-Way Handshake (EAPOL)**:
  1. AP → Mobile: `ANonce` (nonce casuale dell'authenticator).
  2. Mobile deriva `PTK` (Pairwise Transient Key) da `PMK`, `ANonce`, `SNonce` e indirizzi MAC; invia `SNonce, MIC` (prova di possesso della `PMK`).
  3. AP deriva `PTK`, verifica il `MIC` e invia `MIC` (prova che anche l'AP possiede la `PMK`).
  4. Mobile conferma con `MIC`; entrambi installano la `PTK` e cifrano i dati.
- **Attacco a dizionario offline su WPA2-Personal**:
  - L'attaccante invia un frame **Deauthentication** falsificato; il client ripete il 4-way handshake.
  - `ANonce`, `SNonce` e `MIC` viaggiano in chiaro: l'attaccante li registra e testa passphrase offline calcolando `PMK → PTK → MIC` fino a trovare il match.

## 3. WPA3-Personal
- **SAE (Simultaneous Authentication of Equals)**: sostituisce la PSK statica con uno scambio Diffie-Hellman legato alla password.
  - Ogni tentativo di indovinare la password deve essere **online** (un tentativo per scambio).
  - Garantisce **Forward Secrecy**: una fuga futura della passphrase non permette di decifrare traffico registrato in passato.
- **PMF (Protected Management Frames)**: obbligatorio in WPA3; autentica i frame di gestione (es. Deauthentication) con le chiavi di sessione, rendendo inefficaci gli attacchi di deautenticazione falsificata.

## 4. Modalità Enterprise (802.1X), EAP, RADIUS ed eduroam
- **802.1X (port-based access control)**: ogni utente si autentica verso un server centrale; finché il login non riesce, la *controlled port* dell'AP resta chiusa e lascia passare solo il traffico di autenticazione.
- **EAP, EAPOL e RADIUS**:
  - **EAP** gira end-to-end tra mobile e authentication server.
  - Via radio (senza IP): incapsulato in **EAPOL** su frame 802.11.
  - Via cavo: l'AP re-incapsula EAP in **RADIUS** (su UDP/IP) senza leggerlo.
- **Metodi EAP**:
  - **EAP-TLS**: autenticazione mutua con certificati (sia client sia server).
  - **PEAP / EAP-TTLS**: tunnel TLS autenticato dal certificato del server, dentro cui gira la verifica password (es. **MSCHAPv2**, challenge-response sull'hash della password).
- **eduroam e Rogue AP**:
  - Il realm (`@unito.it`) instrada la richiesta RADIUS tramite la federazione nazionale (**GARR** in Italia) fino al RADIUS dell'ateneo di origine.
  - **Attacco Rogue eduroam**: poiché tutti i siti usano lo stesso SSID `eduroam`, se il client disabilita la verifica del certificato CA del server apre il tunnel verso il server dell'attaccante, che cattura il challenge-response MSCHAPv2 per un attacco a dizionario offline.
  - **Difesa**: usare l'installer ufficiale (`geteduroam`) che configura CA e nome del server da verificare.

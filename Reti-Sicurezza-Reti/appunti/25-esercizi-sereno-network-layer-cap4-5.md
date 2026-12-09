# Esercizi Ufficiali Network Layer — Capitoli 4 e 5 (M. Sereno)

Fonte: `_moodle-raw/26-27-nuovi/Reti-Sicurezza-Reti/Esercizi_NetworkLayer_ConSoluzioni.pdf` (149 pagine, 18 esercizi completi) e `Esercizi_NetworkLayer_SenzaSoluzioni.pdf`.

## Mappa dei 18 Esercizi e Formule Chiave d'Esame

### Blocco A — Frammentazione IPv4 (Es. 1–2)
- **Es. 1 (Frammentazione IPv4)**: dato payload $P$, header $H=20\text{ B}$ e MTU, il payload massimo per frammento deve essere multiplo di 8 byte: $D_{\max} = \lfloor (\text{MTU} - 20)/8 \rfloor \cdot 8$. Numero frammenti $N = \lceil P / D_{\max} \rceil$; `Fragment Offset` (13 bit) in unità di 8 byte; flag `MF = 1` per tutti tranne l'ultimo (`MF = 0`).
- **Es. 2 (Frammentazione e riframmentazione IPv4)**: se un frammento $F_i$ attraversa un link con MTU minore, viene suddiviso in sottoframmenti $F_{i,j}$ mantenendo lo stesso `ID`; i `Fragment Offset` si sommano all'offset iniziale di $F_i$; l'ultimo sottoframmento eredita il bit `MF` del frammento padre (`MF = 1` se $F_i$ non era l'ultimo del datagramma originale!).

### Blocco B — Subnetting, VLSM e Aggregazione CIDR (Es. 3–7)
- **Es. 3 (Subnetting fisso da `/16` a `/26`)**: $141.12.0.0/16 \to /26$ genera $2^{10} = 1024$ sottoreti da $2^6 - 2 = 62$ host ciascuna; la sottorete `141.12.168.64/26` ha indice $k = 168 \cdot 4 + 64/64 = 673$ (674ª sottorete).
- **Es. 4 (Subnetting gerarchico)**: `105.0.0.0/8` → `/11` (indice 3: `105.96.0.0/11` / `105.160.0.0/11`) → sottoreti per almeno 512 host richiedono $h = 10$ bit ($2^{10} - 2 = 1022 \ge 512$, prefisso `/22`, netmask `255.255.252.0`).
- **Es. 5 (VLSM — Variable Length Subnet Mask)**: allocare sempre le sottoreti **dalla più grande alla più piccola** rispettando l'allineamento binario ($B_i = 2^{\lceil \log_2(H_i + 2) \rceil}$). Verifica preliminare: $\sum B_i \le 2^{32-p}$ (es. se la somma è 288 indirizzi su una `/24` da 256, serve una `/23`).
- **Es. 6 (Indirizzamento classless e aggregazione CIDR)**: 4 blocchi `/16` contigui (es. `172.168.0.0`–`172.171.255.255`) si aggregano in `172.168.0.0/14` ($2^{18} = 262.144$ indirizzi); se l'intervallo non è allineato, il più piccolo blocco CIDR contenente l'intero intervallo sale a `/13`.
- **Es. 7 (Suddivisione blocchi CIDR e vincoli di allineamento)**: due blocchi `/26` sono aggregabili in un `/25` **solo se** differiscono esclusivamente nel 25° bit (es. `.0/26` + `.64/26` = `.0/25`, mentre `.64/26` + `.128/26` NON sono aggregabili).

### Blocco C — Forwarding Table, Longest Prefix Matching & Inoltro (Es. 8–12)
- **Es. 8 (Forwarding Table e Longest Prefix Matching)**: un indirizzo $D$ fa match con la voce $(P_i, M_i)$ se $D \land M_i = P_i$. In caso di più match, prevale sempre il **prefisso più lungo** (es. `225.128.0.0/9` prevale su `/7`).
- **Es. 9 (Aggregazione CIDR di una tabella di routing)**: si possono aggregare voci adiacenti con lo stesso Next Hop (es. 4 `/24` contigue in una `/22`) e mantenere eccezioni più specifiche (`/24` con Next Hop diverso) sfruttando il Longest Prefix Matching; verifica di equivalenza sull'intero spazio di indirizzamento (es. tabella minima a 4 voci).
- **Es. 10 (Inoltro diretto e indiretto)**: se `(IP_dst AND mask) == (IP_src AND mask)` l'inoltro è **diretto** (stessa LAN, ARP su `IP_dst`), altrimenti **indiretto** verso il default gateway / next hop (ARP sull'IP del router).
- **Es. 11 (Indirizzi IP e MAC hop-by-hop)**: durante il transito attraverso i router, gli **indirizzi IP sorgente/destinazione restano invariati** (salvo NAT), mentre gli **indirizzi MAC sorgente/destinazione cambiano a ogni hop** (link-by-link).
- **Es. 12 (Protocollo ARP tra reti differenti)**: ARP opera solo nel dominio di broadcast della singola LAN (frame Layer 2); richieste ARP non attraversano i router.

### Blocco D — NAT / NAPT / PAT e Proxy HTTP (Es. 13–15)
- **Es. 13 (NAT)**: traduzione IP privato ↔ IP pubblico e porte TCP/UDP; ricalcolo checksum IP e TCP/UDP.
- **Es. 14 (Tabella NAPT per connessioni TCP multiple)**: mapping biunivoco `(IP_privato, porta_privata) ↔ (IP_pubblico, porta_NAT)` per distinguere flussi concorrenti verso lo stesso server.
- **Es. 15 (NAPT/PAT vs Proxy HTTP)**: il NAPT opera a livello 3/4 riscrivendo header IP/TCP; il Proxy HTTP opera a livello 7 terminando la connessione TCP del client e aprendone una nuova verso il server.

### Blocco E — Routing: Dijkstra, Distance Vector e BGP (Es. 16–18)
- **Es. 16 (Dijkstra e tabelle di inoltro)**: costruzione iterativa di $N'$, aggiornamento $D(v) = \min(D(v), D(w) + c(w,v))$ e $p(v)$, derivazione della forwarding table `(Destinazione, Link di uscita)`.
- **Es. 17 (Distance Vector e Bellman-Ford)**: $D_x(y) = \min_v \{ c(x,v) + D_v(y) \}$; convergenza iterativa per scambio di vettori tra vicini e problema del *count-to-infinity* (mitigato da *poisoned reverse*).
- **Es. 18 (BGP e visibilità della topologia)**: eBGP vs iBGP, attributi `AS-PATH` e `NEXT-HOP`, politiche di annuncio (customer/provider/peer — regola *valley-free*) e perché un AS non vede l'intera topologia interna degli altri AS.

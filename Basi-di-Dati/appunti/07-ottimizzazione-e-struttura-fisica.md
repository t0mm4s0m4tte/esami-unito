# 07 - Ottimizzazione delle query e struttura fisica (pagine, indici, B+)

**Fonte:** doc Drive "Basi di Dati - Appunti" (Lezione 05; Lezione 11 §3-7) + slide Lez. 11. Corso B.

## Mappa

1. Perché: costo I/O
2. Ottimizzazione logica (euristiche, 7 passi) e fisica
3. Dizionario dati e fattore di selettività; stima join
4. Pagine, RID, metodi di accesso e costi
5. B+ alberi e data entries; euristiche di progettazione fisica
6. Ottimizzatore fisico e algoritmi di join

- [1. Costo](#1-costo)
- [2. Ottimizzazione](#2-ottimizzazione)
- [3. Statistiche e selettività](#3-statistiche-e-selettività)
- [4. Organizzazione fisica](#4-organizzazione-fisica)
- [5. B+ alberi](#5-b-alberi)
- [6. Ottimizzatore fisico](#6-ottimizzatore-fisico)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## 1. Costo

Tutta l'ottimizzazione parte da un fatto hardware: la RAM risponde in nanosecondi (50-70 ns), il disco o l'SSD in millisecondi (5-20 ms), un fattore di circa **$10^{6}*$*. Il tempo di una query è quindi dominato dal numero di accessi al disco, e l'obiettivo dell'ottimizzatore è **ridurre i trasferimenti di pagina**.

## 2. Ottimizzazione

Una query Q viene prima tradotta in un albero di parsificazione, poi passa per due stadi. L'**ottimizzazione logica** è una trasformazione algebrica indipendente dalle strutture fisiche; l'**ottimizzazione fisica** sceglie gli algoritmi concreti (Nested Loop, Sort-Merge o Hash join) sfruttando indici, statistiche e caratteristiche dell'hardware.

L'idea guida dell'ottimizzazione logica, l'**euristica d'oro**, è ridurre presto il numero di tuple: si spingono le selezioni verso le foglie dell'albero, in modo che i join successivi lavorino su tabelle piccole. Questo è reso possibile dalle equivalenze algebriche viste nel file 02.

**Algoritmo logico in 7 passi**
1. **Decomporre gli AND**: $\sigma_{p_1 \land p_2} \to \sigma_{p_1}(\sigma_{p_2})$.
2. **Spingere le selezioni** verso le foglie.
3. **Spingere le proiezioni** verso le foglie (tuple più strette).
4. **Ricombinare le selezioni** consecutive.
5. **Riconoscere i join**: $\sigma_\Theta (r \times s) \to r \bowtie_\Theta s$ (il prodotto cartesiano è un "incubo").
6. **Ricombinare le proiezioni**.
7. **Varianti associative** dei join: scegliere l'ordine che minimizza i risultati intermedi (join prima con la tabella più piccola/filtrata).

## 3. Statistiche e selettività

Per scegliere fra piani alternativi il DBMS ha bisogno di stimare le dimensioni dei risultati intermedi, e lo fa con le statistiche del **dizionario dati**:
- CARD(r): numero di tuple;
- SIZE(t): ampiezza media di una tupla;
- VAL(A,r): numero di valori distinti di A;
- NPAGE(r) = CARD(r)/fattore di bloccaggio.

Da queste si ricava il **fattore di selettività $f_p^{*}$* di un predicato, cioè la frazione di tuple che lo soddisfa, assumendo una distribuzione uniforme:

| Predicato | f |
|---|---|
| A = v | 1 / VAL(A,r) |
| $A \le v$ | (v − MIN) / (MAX − MIN) |
| $p_1 \land p_2$ | f1 · f2 |
| $\lnot p$ | 1 − $f_p$ |
| $p_1 \lor p_2$ | 1 − (1−f1)(1−f2) |

Per i **join**, con vincolo $FK\to PK$ la cardinalità è quella del lato FK: \|$r \bowtie s$\| = CARD del lato FK (es. CARD(RICOVERI)). Nel caso generale di equi-join A=B: \|$r \bowtie s$\| $\approx$ min(1/VAL(A,r), 1/VAL(B,s)) · CARD(r) · CARD(s). Dopo una selezione, il numero di valori distinti si aggiorna come VAL_nuovo = min{VAL_vecchio, CARD_risultato}.

**Caso di studio** che mostra quanto contino i passi: Pazienti $10^{5}$ tuple, VAL(Residenza)=100 $\to f=1/100$; Ricoveri $10^{5}$, VAL(Inizio)=10 $\to f=1/10$; Medici $10^{2}$, con selezione su chiave $\mathrm{MATR} \to 1$ tupla.
| Piano | Massa tuple | Motivo |
|---|---|---|
| Non ottimizzato (join su tabelle intere) | $10^{10}$ | prodotto $10^{5}$$\times$$10^{5}$ |
| Selezioni spinte (passi 1-6) | $10^{7}$ | $10^{3}$ pazienti $\times$ $10^{4}$ ricoveri |
| + associatività (Medici per primi) | $10^{6}$ | tabella con una sola tupla |

Il miglioramento complessivo è di circa $10.000\times$.

## 4. Organizzazione fisica

La **pagina** (= blocco, 4-8 KB; i blocchi fisici sono 512 B-4 KB) è l'unità di trasferimento fra disco e memoria. Se è troppo piccola si fanno più I/O, se troppo grande si crea inefficienza nel buffer. Ogni pagina contiene un **PID**, un **array degli offset** (in testa), lo stack dei record e un bit di parità. Il gestore del buffer carica le pagine richieste (disco $\to$ cache periferica $\to \mathrm{RAM}$) e restituisce l'indirizzo in memoria.

Il record è indirizzato da un **RID = [PID, i]**, dove i è l'indice nell'array degli offset. Questa indirezione permette di compattare o riordinare i record dentro la pagina senza cambiare l'indirizzo visto dall'esterno: è la base dell'**indipendenza fisica**.

I **metodi di accesso** sono:
- **seriale**: pagine come nel file system, non ordinate;
- **sequenziale**: ordinate su un attributo;
- **tabellare**: con indici;
- **diretto**: hash, $O(1)$.

Con N = numero di pagine, i costi sono: **seriale** ricerca con successo (N+1)/2, insuccesso N; **sequenziale** insuccesso (N+1)/2, perché la ricerca si ferma superato il valore. Per tabelle grandi la soluzione sono gli indici.

## 5. B+ alberi

L'indice più usato è il B+ albero. Rispetto al B-albero le chiavi dei nodi interni sono *copie* (separatori), mentre **tutte le chiavi effettive stanno nelle foglie**, collegate tra loro in modo da permettere scansioni di range; m è il branching factor (max figli). Ciò che sta nella foglia, il **data entry k\***, può essere di tre tipi:
- Tipo 1: ⟨k, tupla⟩ (indice clusterizzato)
- Tipo 2: ⟨k, RID⟩
- Tipo 3: ⟨k, lista di RID⟩ (tipico dei secondari)

L'efficienza è logaritmica: con m=100 e altezza 3 si indicizzano $10^{6}$ chiavi; con riempimento al 70% bastano comunque 3-4 accessi a pagina.

Indicizzare tutto non conviene, perché ogni indice appesantisce INSERT/UPDATE/DELETE ("più indici $\neq$ più velocità"). Le **8 euristiche di progettazione fisica** codificano il buon senso:
1. No indici su tabelle piccole (~10 pagine, già in RAM).
2. No su attributi volatili (es. saldo).
3. Solo se **fs < 20%**, fs = pagine restituite da $\sigma_{k=c}$(T) / pagine totali di T.
4. Evitare chiavi sbilanciate.
5. Max 4-5 indici per relazione corposa.
6. Privilegiare chiavi primarie/esterne (join).
7. Utili per ORDER BY (scansioni ordinate).
8. Conoscere il DBMS specifico.

## 6. Ottimizzatore fisico

Per le selezioni congiuntive $\sigma_{p_1 \land p_2 \land …}$ ci sono due strategie:
- fare l'**intersezione dei RID** restituiti dagli indici disponibili, in RAM;
- usare l'indice **più selettivo** (min f) e verificare gli altri predicati sulle tuple caricate.

Il **join** è l'operatore più oneroso, e non va mai simulato con cicli nidificati nell'applicazione: il DBMS sceglie tra **Nested Loop, Merge Join** (input ordinati) e **Hash Join** in base a buffer e statistiche. `EXPLAIN` mostra il piano scelto.

## Esercizi svolti collegati

Sei esercizi (cinque appelli più la simulazione) applicano il §2 e il §3 e sono tutti nel [file 09 §6](09-esercizi-ed-esami-svolti.md#6-ottimizzazione-logica-e-conteggio-delle-tuple-mosse), con la tabella dei costi prima e dopo l'ottimizzazione. Usano la spinta delle selezioni verso le foglie (passi 1-2), la selettività di uguaglianze, intervalli, negazioni e OR (la tabella di $f_p$) e la regola "join lungo chiave esterna = cardinalità del lato FK". Il tema 2025-09-10 aggiunge la selettività di un intervallo `Quantità ≥ 6`, che nella tabella del §3 è scritta solo per `A ≤ v`: con la stessa logica vale (MAX − c)/(MAX − MIN). L'organizzazione fisica, i B+ e l'ottimizzatore fisico (§4-§6) compaiono nello scritto solo come domande teoriche (B-tree contro B+-tree, 2026-06-11, vedi [§8](09-esercizi-ed-esami-svolti.md#8-domande-teoriche-a-risposta-aperta)) e non hanno esercizi numerici.

## Cose da saper fare all'esame
- Applicare i 7 passi a un albero di parsificazione e disegnare l'albero ottimizzato.
- Calcolare **$f_p^{*}$* di predicati composti, stimare la cardinalità di selezioni e join, confrontare due piani (ordine di grandezza della massa di tuple).
- Spiegare RID/array degli offset e l'indipendenza fisica.
- Costi di accesso seriale/sequenziale; quando conviene un indice (fs<20%); tipi di data entry; perché B+ e non B.
- Scegliere indici motivando con le 8 euristiche; selezione multipla via RID-intersezione vs indice più selettivo.

## Dubbi
- Confermato sulle slide: gli esponenti del caso di studio sono $10^{10}$ (primo join $10^5 \cdot 10^5$), $10^7$ (secondo join $10^5 \cdot 10^2$) e $10^6$ (selezione dopo il secondo join), con ordine di grandezza $10^{10}$ prima dell'ottimizzazione (fonte: Moodle, `bdb_ottimizzazione.pdf`, pp. 62–69).
- Confermato sulle slide: la formula del NOT è $1 - f_p$ (il `1 - f_{p2}` nelle note era un refuso; fonte: Moodle, `bdb_ottimizzazione.pdf`, p. 53).
- Confermata sulle slide anche la stima di equi-join generico: $\min\{1/\mathrm{VAL}(A_i,r), 1/\mathrm{VAL}(B_j,s)\} \cdot \mathrm{CARD}(r) \cdot \mathrm{CARD}(s)$ (fonte: Moodle, `bdb_ottimizzazione.pdf`, p. 59).


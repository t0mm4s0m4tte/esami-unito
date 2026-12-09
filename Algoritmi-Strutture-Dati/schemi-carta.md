# Schemi da Carta — Algoritmi e Strutture Dati

**Legenda simboli per carta:** `→` implica / passo successivo | `↔` scambio / relazione | `⚡` punto chiave d'esame | `⚠️` trappola / errore comune | `≠` differenza critica

## Indice dei Capitoli

1. [01 — Fondamenti, Correttezza, Iterazione e Ordinamenti Elementari](#01-fondamenti-correttezza-iterazione-e-ordinamenti-elementari) — Specifiche, induzione, invarianti di ciclo, terminazione, ricerca e Insertion/Selection sort.
2. [02 — Complessità Asintotica, Ricorrenze, Divide et Impera e Ricorsione](#02-complessita-asintotica-ricorrenze-divide-et-impera-e-ricorsione) — Notazioni $O/\Omega/\Theta/o$, Merge/Quick sort, Master theorem `[INT]` e forme di ricorsione.
3. [03 — Confini Inferiori, Esponenziale Veloce e Programmazione Dinamica](#03-confini-inferiori-esponenziale-veloce-e-programmazione-dinamica) — Lower bound $\Omega(n \log n)$ con alberi di decisione, fastExp, Fibonacci e LCS.
4. [04 — Array Statici/Dinamici, Liste, Pile e Code](#04-array-staticidinamici-liste-pile-e-code) — Raddoppio ammortizzato, liste ricorsive/iterative, mergesort su liste, LIFO/FIFO.
5. [05 — Tabelle Hash](#05-tabelle-hash) — Funzioni hash, concatenamento, indirizzamento aperto e costo medio $O(1)$.
6. [06 — Alberi e BST](#06-alberi-e-bst) — Alberi binari, visite, proprietà BST, ricerca, inserimento, successore e cancellazione.
7. [07 — Alberi Rosso-Neri](#07-alberi-rosso-neri) — Proprietà RB, altezza $O(\log n)$, rotazioni e ribilanciamento in inserimento.
8. [08 — Code di Priorità e Heap](#08-code-di-priorita-heap) — Heap binario su array, Heapify, Build-Heap $O(n)$, Heapsort e code di priorità.
9. [09 — Grafi, Visite e Ordinamento Topologico](#09-grafi-visite-e-ordinamento-topologico) — Rappresentazioni, BFS (cammini minimi), DFS (classificazione archi, cicli) e topological sort.
10. [10 — Algoritmi Greedy, MST e Dijkstra](#10-algoritmi-greedy-mst-e-dijkstra) — Scelta greedy, taglio sicuro, Kruskal, Prim e cammini minimi di Dijkstra.
11. [11 — Laboratorio](#11-laboratorio) — Aspetti pratici, implementativi e sperimentali di laboratorio del corso.
12. [12 — Esercizi Svolti (Ricettario Operativo d'Esame)](#12-esercizi-svolti-ricettario-operativo-desame) — Procedure rapide d'esame per invarianti, asintotica, ricorrenze, liste, alberi e grafi.

---

## [01] Fondamenti, Correttezza, Iterazione e Ordinamenti Elementari

> **🎯 Idea Centrale:** Definire formalmente algoritmi e specifiche per dimostrare correttezza e terminazione (induzione/invarianti) e progettare cicli, ricerche e ordinamenti elementari.

### 1. 🧭 Mappa & Flusso Logico
- **Algoritmo**: metodo meccanico **finito**, **deterministico**, **non ambiguo**, **generale**
  - Problema **insolubile** ≠ **intrattabile**: Halting problem (diagonale) ≠ Hanoi ($2^n-1$) / NP-completi
- **Correttezza totale** = Correttezza parziale (`Pre → Post` se termina) + **Terminazione**
  - Ricorsivi → **Induzione completa**: Base → IH sui sottoproblemi → Passo
  - Iterativi → **Invariante di ciclo**: Inizializzazione → Mantenimento → $\text{Inv} \land \lnot\text{Guardia} \Rightarrow \text{Post}$
  - Terminazione → misura decrescente strettamente in **ordine ben fondato** (o lessicografico su tuple)
- **Progetto invariant-first** ⚡: Cosa accumulare → Invariante → Corpo → Guardia → Inizializzazione
  - Accumulatori (stato che dipende dal passo prima) ≠ variabili temporanee (ricalcolate da zero)
- **Algoritmi chiave**:
  - Euclide: $\text{MCD}(a,b)=\text{MCD}(b, a\bmod b)$ → $O(\log m)$ vs fattorizzazione $O(\sqrt{m})$
  - Kadane (somma massima): forza bruta $O(n^3)$ → $O(n^2)$ → DP lineare $O(n)$
  - Moltiplicazione alla russa: $a$ dimezza, $b$ raddoppia, $a$ dispari accumula $b$ in $z$ → $O(\log n)$
  - Ricerca: Lineare $O(n)$ (nessun ordine) vs Binaria $O(\log n)$ (vettore ordinato)
  - Ordinamenti elementari: Selection (prefisso definitivo) vs Insertion (prefisso ordinato locale)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto / Algoritmo | Formula / Invariante | Costo / Note |
|---|---|---|
| Euclide | $\text{MCD}(a,b)=\text{MCD}(b, a\bmod b)$ | $O(\log m)$ |
| Kadane | `maxSegLoc = max(A[i], maxSegLoc+A[i])` | $O(n)$ ottimo |
| Div (pre/post) | $a=bq+r \land 0\le r<b$ | Inv iterativo: $a=bq+r \land r\ge 0$ |
| MoltRussa | $n\cdot m = z + a\cdot b$ | $O(\log n)$ iterazioni |
| BinSearch | $x\notin A[0..i-1] \land x\notin A[j+1..n-1]$ | $O(\log n)$; misura $j-i+1$ |
| Selection Sort | $T_{sel}(n)=\frac{n^2}{2}+\frac{7n}{2}-3$ | Confr. $O(n^2)$ sempre; scambi $n-1$ ⚡ |
| Insertion Sort | $T_{ins}(n)=an^2+bn+c$ (peggiore) | Confr. $O(n)$ meglio / $O(n^2)$ peggio; scambi $0..O(n^2)$ |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** input quasi ordinato → **USA** Insertion Sort ($O(n)$ confronti).
- **SE** scritture in memoria costose (Flash/EEPROM) → **USA** Selection Sort ($n-1$ scambi sempre).
- **SE** molte ricerche su array statico → **USA** Ordina + BinSearch ($O(\log n)$ ammortizza l'ordinamento).
- **Invariante ≠ Guardia**: la guardia diventa falsa all'uscita, l'invariante resta sempre vero.
- **Correttezza parziale ≠ Totale**: la parziale ignora i cicli infiniti; la totale richiede terminazione.

### 4. 💡 Micro-Esempio Ancora
- **Kadane** su $A=[2,3,-8,7,-1,2,3]$: `maxSegLoc` evolve in `2, 5, -3, 7, 6, 8, 11` → max = **11**.
- **MoltRussa**: `while(a>0){ if(a%2==1) z+=b; a/=2; b+=b; }` → all'uscita $a=0 \Rightarrow z=nm$.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Scrivere l'invariante come un'azione ("$r$ diminuisce di $b$") invece di una proprietà di stato.
- ⚠️ Dimenticare che l'invariante deve essere abbastanza forte da implicare la post-condizione con $\lnot\text{Guardia}$.
- ⚠️ Confondere la terminazione di Collatz (non dimostrata) con misure ben fondate (es. tuple lessicografiche).
- ⚠️ Timsort bug (KeY): `mergeCollapse` su 3 run invece di 4 violava l'invariante di pila (soglia esatta non verificata).

### 6. 🔗 Collegamenti
- **Prerequisiti:** Logica di base, induzione matematica. | **Si collega a:** [02] Complessità e ricorsione, [03] Confini inferiori e DP (Kadane), [12] §1 Invarianti e §3 Ordinamento quadratico.

---

## [02] Complessità Asintotica, Ricorrenze, Divide et Impera e Ricorsione

> **🎯 Idea Centrale:** Classificare il costo asintotico degli algoritmi ($O, \Omega, \Theta, o$), risolvere ricorrenze divide et impera e trasformare ricorsioni in iterazioni efficienti.

### 1. 🧭 Mappa & Flusso Logico
- **Misure di costo**: operazioni elementari $T(n)$ → caso migliore, **peggiore** (garanzia ⚡), medio
- **Notazioni asintotiche**: $O$ (sup, pre-ordine), $\Omega$ (inf, duale di $O$), $\Theta$ (stretto, equivalenza), $o$ (strettamente inf)
  - Regole pseudocodice: sequenza $\max$, selezione $\max$ rami, `for` moltiplica, `while` → conta movimenti totali (es. `PARTITION` $\Theta(n)$ ⚡)
- **Algoritmo ottimo**: $O$ dell'algoritmo coincide con $\Omega$ del problema (es. Somma17 in $O(n)$)
- **Divide et impera**: Dividi → Risolvi ricorsivamente → Combina ⇒ $T(n)=D(n)+C(n)+\sum T(n_i)$
  - Merge Sort: lavoro nella combinazione (`MERGE`), $\Theta(n\log n)$ sempre, spazio $O(n)$
  - Quick Sort: lavoro nella divisione (`PARTITION`), in-place, $O(n\log n)$ medio, $\Theta(n^2)$ peggiore
- **Master Theorem `[INT]`**: confronta $f(n)$ con $n^{\log_b a}$ (foglie) → Caso 1 (foglie) / Caso 2 (pari) / Caso 3 (radice + regolarità)
- **Ricorsione** (equivalente a iterazione + pila esplicita):
  - Lineare ($O(n)$ stack) → **Di coda** (accumulatore, $O(1)$ spazio) → **Ciclo**
  - Ad albero: sottoproblemi sovrapposti → costo esponenziale (es. Fib $O(\varphi^n)$)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto | Formula / Definizione | Note / Esito |
|---|---|---|
| $O / \Omega / \Theta$ | $f \le c g$ / $c g \le f$ / $c_1 g \le f \le c_2 g$ ($\forall n>n_0$) | $\Theta = O \cap \Omega$; $\lim f/g = 0 \iff o(g)$ |
| Gerarchia | $1 < \log n < n^{1/2} < n < n\log n < n^2 < n^p < 2^n$ | $\log_2(n!) \in \Theta(n \log n)$ ⚡ |
| Merge Sort | $T(n) = 2T(\lfloor n/2 \rfloor) + n$ | $\Theta(n \log n)$ sempre; spazio $O(n)$ |
| Quick Sort | Peggio: $T(n)=T(n-1)+n-1$ | $\Theta(n^2)$ peggio; $O(n\log n)$ medio; spazio $O(\log n)..O(n)$ |
| Master Th. `[INT]` | $T(n)=aT(n/b)+f(n)$ ($a\ge 1, b>1$) | Confronta $f(n)$ con $n^{\log_b a}$ |
| Master Caso 1 `[INT]` | $f(n)=O(n^{\log_b a - \varepsilon})$ | $\Theta(n^{\log_b a})$ |
| Master Caso 2 `[INT]` | $f(n)=\Theta(n^{\log_b a}\log^k n)$ | $\Theta(n^{\log_b a}\log^{k+1} n)$ |
| Master Caso 3 `[INT]` | $f(n)=\Omega(n^{\log_b a + \varepsilon}) \land af(n/b)\le cf(n)$ | $\Theta(f(n))$ ($c<1$) |
| Fibonacci / Hanoi | Fib: $O(\varphi^n)$ ($\varphi\approx 1.618$); Hanoi: $2^n-1$ | Fib iterativo: $O(n)$ tempo, $O(1)$ spazio |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** serve garanzia $O(n \log n)$ nel caso peggiore → **USA** Merge Sort (paga $O(n)$ memoria).
- **SE** serve velocità pratica e in-place → **USA** Quick Sort (attenzione a input già ordinati).
- **SE** ricorsione ha $T(n-1)$ o gap logaritmico ($n/\log n$) → **NON USA** Master Theorem `[INT]`; usa albero/sostituzione.
- **Ricorsione lineare ≠ Di coda**: nella lineare restano operazioni pendenti al ritorno (stack $O(n)$); in coda no (spazio $O(1)$).

### 4. 💡 Micro-Esempio Ancora
- **PARTITION**: 3 `while` apparentemente annidati, ma $i$ solo cresce e $j$ solo decresce → $\le n$ passi totali ⇒ $\Theta(n)$.
- **Fattoriale di coda**: `helper(prod*(c+1), c+1, n)` con inv. `prod = c!` → identico al `while(c!=n)`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Stimare $O(n^2)$ su cicli `while` annidati tipo `PARTITION` invece di contare i movimenti totali degli indici.
- ⚠️ Applicare il Master Theorem `[INT]` senza verificare la condizione di regolarità nel Caso 3 o su $T(n-1)$.
- ✅ **Teorema Master** (forma polinomiale $T(n)=aT(n/b)+cn^\beta$, $\alpha=\log_b a$, applicato a Ricerca binaria e Merge Sort) è **presente nelle slide ufficiali** (fonte: Moodle, `05_-_Relazioni_di_ricorrenza.pdf`, pp. 44–46); Karatsuba ($n^{1.585}$) e Strassen ($n^{2.807}$) non compaiono invece nelle slide del corso.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [01] Induzione e invarianti. | **Si collega a:** [03] Confini inferiori e DP, [04] Mergesort su liste, [12] §2 Asintotica, §4 Ricorrenze, §5 Analisi.

---

## [03] Confini Inferiori, Esponenziale Veloce e Programmazione Dinamica

> **🎯 Idea Centrale:** Dimostrare limiti inferiori intrinseci dei problemi (alberi di decisione) e abbattere costi esponenziali sfruttando dimezzamento o programmazione dinamica.

### 1. 🧭 Mappa & Flusso Logico
- **Confini**: Upper bound ($O$ di un algoritmo) vs Lower bound ($\Omega$ di *ogni* algoritmo) → **Gap** = distanza
  - **Ottimalità**: algoritmo $O(f)$ su problema $\Omega(f)$ (es. Somma17 in $O(n)$ con vettore caratteristico `C[0..17]`)
- **Lower bound ordinamento per confronti** ⚡:
  - Albero di decisione: nodi = confronti, foglie $\ge n!$ permutazioni → altezza $h \ge \log_2(n!) = \Omega(n\log n)$
  - **Counting sort** ($O(n+k)$): non viola il limite perché usa valori come indici (niente confronti)
- **Eliminazione cicli / chiamate ridondanti**:
  - Jack $O(n^2)$ → Fast-Jack $O(n)$ (un solo ciclo con contatore corrente $p$ e max $m$)
  - `slowExp`: 2 chiamate identiche $T(n)=2T(n/2)+1 \Rightarrow O(n)$ → `fastExp`: 1 chiamata $T(n)=T(n/2)+1 \Rightarrow O(\log n)$
- **Programmazione Dinamica (DP)** ⚡: serve con **sottostruttura ottimale** + **sottoproblemi ripetuti**
  - 4 fasi: Struttura ottima → Ricorrenza → **Memoization** (top-down) → **Bottom-up** (tabella iterativa)
  - Fibonacci: $\Theta(\Phi^n)$ → Memo/Bottom-up $\Theta(n)$ → Iterativo $O(1)$ spazio
  - **LCS**: prefissi $(m+1)(n+1)$ → tabella $c[i,j]$ + frecce $b[i,j]$ (`↖`, `↑`, `←`) → $\Theta(mn)$

### 2. 📐 Formule, Complessità & Parametri Chiave
| Problema / Tecnica | Formula / Ricorrenza / Invariante | Costo |
|---|---|---|
| Ordinamento (confronti) | $h \ge \log_2(n!) \in \Omega(n\log n)$ | Merge/Heapsort ottimi |
| Counting Sort | Valori interi in $[0, k]$ | $O(n+k)$ (non lineare se $k \gg n$) |
| `slowExp` vs `fastExp` | $2T(n/2)+1$ vs $T(n/2)+1$ | $2n-1=O(n)$ vs $O(\log n)$ |
| `fastExp` iterativo | Inv: $x^n = y^k \cdot z$ ⚡ | $O(\log n)$ (se $k$ dispari $z\cdot=y$; $y=y^2, k=\lfloor k/2\rfloor$) |
| LCS ($c[i,j]$) | $0$ ($i=0 \lor j=0$); $c[i-1,j-1]+1$ ($x_i=y_j$); $\max(c[i,j-1], c[i-1,j])$ | $\Theta(mn)$ tempo |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** sottoproblemi indipendenti → **USA** Divide et Impera.
- **SE** sottoproblemi sovrapposti + sottostruttura ottimale → **USA** Programmazione Dinamica.
- **SE** chiavi intere in range piccolo $k = O(n)$ → **USA** Counting Sort ($O(n+k)$); altrimenti Merge/Heap ($O(n\log n)$).
- **Memoization ≠ Bottom-up**: Memo è top-down ricorsiva (calcola solo i necessari); Bottom-up è iterativa (riempie la tabella dai casi base).

### 4. 💡 Micro-Esempio Ancora
- **Fast-Jack** (max dispari consecutivi): `if V[i]%2==1 then p++ else m=max(m,p); p=0; return max(m,p)`.
- **LCS**: `if x_i==y_j: c[i,j]=c[i-1,j-1]+1; b[i,j]=↖` else prendi max tra `↑` (`i-1,j`) e `←` (`i,j-1`).

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Dimenticare `return max(m, p)` alla fine di Fast-Jack (perde l'ultima sequenza se termina con dispari).
- ⚠️ Credere che `slowExp` sia $O(\log n)$ solo perché dimezza $n$: fare 2 chiamate identiche lo riporta a $O(n)$.
- ⚠️ Dire che Counting Sort contraddice $\Omega(n\log n)$: il lower bound vale *solo* per ordinamenti basati su confronti.
- ✅ Confermato: nelle slide ufficiali l'algoritmo si ferma a `LCS-Bottom-Up(X, Y)` (matrici $c$ e $b$, $\Theta(mn)$); né `PRINT-LCS` né l'ottimizzazione di spazio sono trattati (fonte: Moodle, `07_-_Programmazione_dinamica.pdf`, pp. 27–29).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [01] Invarianti, [02] Ricorrenze e Master Theorem. | **Si collega a:** [06] Lower bound costruzione BST, [12] §1 fastExp, §5 Jack, §9 Albero di decisione.

---

## [04] Array Statici/Dinamici, Liste, Pile e Code

> **🎯 Idea Centrale:** Realizzare insiemi dinamici, pile (LIFO) e code (FIFO) scegliendo tra accesso diretto (array) e flessibilità strutturale (liste), con analisi ammortizzata del ridimensionamento.

### 1. 🧭 Mappa & Flusso Logico
- **Array**: accesso diretto $O(1)$, capacità fissa $M$
  - Non ordinato: `insert` $O(1)$, `search`/`delete` $O(N)$ | Ordinato: `search` $O(\log N)$, `insert`/`delete` $O(N)$
  - **Array ridimensionabile** ⚡: raddoppio ($M \to 2M$) → $m$ insert costano $<3m \Rightarrow O(1)$ **ammortizzato** (aggregazione)
  - Contrazione: dimezza a **$1/4$** di $M$ (non $1/2$, evita oscillazioni continue insert/delete)
- **Liste semplici** (`info`, `next`): primitive $O(1)$ → `cons(x,L)`, `head(L)`, `tail(L)`
  - Operazioni: lunghezza (rec / tail-rec / iter), `insert(i)` $O(i)$, `delete` dopo nodo $P$ $O(1)$, `clone` (dummy header), `reverse`
  - Liste ordinate: terminazione anticipata su `inord`/`insert`/`delete`; `union` $O(n+m)$
  - **Mergesort su liste**: `split` (lento/veloce $O(n)$) → ricorsione → `merge` in-place $O(n)$ ⇒ $O(n\log n)$
- **Pila (LIFO)**: `Push`, `Pop`, `Empty`, `Top` — errori: **underflow** (vuota) / **overflow** (piena)
- **Coda (FIFO)**: `Enqueue` (rear), `Dequeue` (front), `Empty`
  - Su array → **array circolare** con `(i+1) mod dim` (capacità max `dim - 1`)
  - Su lista → puntatori `front` **e** `rear` (tutto $O(1)$, senza `rear` Enqueue è $O(n)$)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Struttura / Operazione | Formula / Meccanismo | Costo Tempo / Spazio |
|---|---|---|
| Array raddoppio | Copia solo se $i-1 = 2^k$; totale $<3m$ | $O(1)$ ammortizzato (vs $+1 \Rightarrow O(m)$) |
| Array contrazione | Dimezza quando $N = M/4$ | Evita thrashing a $M/2$ ⚡ |
| `REVERSE-ITER` / `TAIL-REC` | 3 puntatori (`T, L, M`) / accumulatore `M` | $O(n)$ tempo, $O(1)$ spazio |
| `SLOW-REVERSE` | `APPEND(SLOW-REVERSE(TAIL), testa)` | $O(n^2)$ (APPEND costa $O(n)$) ⚠️ |
| Mergesort su liste | $T(n)=2T(n/2)+O(n)$ (split lento/veloce) | $O(n\log n)$, merge in-place |
| Coda circolare (array) | `Succ(i) = (i+1) mod dim` | $O(1)$ tutto; max $\text{dim}-1$ elementi ⚡ |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** dimensione massima nota e serve poca memoria/accesso diretto → **USA** Array.
- **SE** dimensione imprevedibile e frequenti insert/delete locali → **USA** Lista.
- **SE** implementi una coda su array → **USA** Array circolare (evita `Dequeue` $O(n)$).
- **Analisi ammortizzata ≠ Caso medio**: ammortizzata garantisce il caso peggiore di una *sequenza*, senza probabilità.

### 4. 💡 Micro-Esempio Ancora
- **Reverse ricorsivo**: `R <- REVERSE-REC(Tail(L)); L.next.next <- L; L.next <- nil; return R` (`L.next<-nil` evita cicli).
- **Insert in lista ordinata**: `if IsEmpty(L) or x<Head(L) return CONS(x,L) elif x==Head(L) return L else L.next<-INSERT(x,Tail(L)); return L`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Dimenticare `L.next <- nil` in `REVERSE-REC` → crea un ciclo infinito tra i primi due nodi.
- ⚠️ Contrarre l'array dinamico a $1/2$ invece di $1/4$ → sequenze alternate insert/delete costano $O(N)$ ogni volta.
- ⚠️ Dimenticare il puntatore `rear` nella coda su lista → `Enqueue` degrada da $O(1)$ a $O(n)$.
- ⚠️ Nella coda circolare, riempire tutte le `dim` celle rende indistinguibile coda piena da coda vuota.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [02] Ricorrenze e ricorsione di coda. | **Si collega a:** [05] Liste di trabocco (hash), [09] Code (BFS) e pile (DFS), [12] §6 Liste.

---

## [05] Tabelle Hash

> **🎯 Idea Centrale:** Realizzare dizionari (`Insert`, `Search`, `Delete`) in tempo medio $O(1)$ e spazio $O(m \ll |U|)$ mappando le chiavi con una funzione hash e gestendo le collisioni.

### 1. 🧭 Mappa & Flusso Logico
- **Dizionario**: indirizzamento diretto ($O(1)$ tutto, ma spazio $\Theta(|U|)$) → **Hashing** ($h: U \to \{0..m-1\}$, spazio $O(m)$)
  - **Collisioni** inevitabili ($k_1 \neq k_2, h(k_1)=h(k_2)$) → serve **uniformità semplice** (celle equiprobabili)
  - Costruzione di $h$: **Divisione** ($k \bmod m$, $m$ primo $\neq 2^p$) vs **Moltiplicazione** ($\lfloor m(kA \bmod 1)\rfloor$, $A=(\sqrt{5}-1)/2$)
- **Strategia 1 — Concatenamento (liste di trabocco)**:
  - `T[i]` punta a lista delle chiavi con hash $i$ → fattore di carico $\alpha = n/m$ (lunghezza media)
  - Caso medio: $\Theta(1+\alpha)$ (se $m=\Theta(n) \Rightarrow \alpha=\Theta(1) \Rightarrow O(1)$ ⚡); caso peggiore: $\Theta(n)$
- **Strategia 2 — Indirizzamento aperto** ($\alpha \le 1$, niente puntatori):
  - Sequenza di ispezione $h(k,i)$ ($i=0..m-1$) deve essere una **permutazione** di $\{0..m-1\}$
  - **Lineare** (addensamento primario) → **Quadratica** (addensamento secondario) → **Doppio hashing** (elimina entrambi ⚡)
  - Cancellazione delicata: non svuotare la cella (spezza la sequenza), marcare come `deleted`

### 2. 📐 Formule, Complessità & Parametri Chiave
| Metodo / Analisi | Formula | Costo / Note |
|---|---|---|
| Divisione / Moltiplicazione | $k \bmod m$ / $\lfloor m(kA \bmod 1)\rfloor$ | $m$ primo ($\neq 2^p$) / $A = (\sqrt{5}-1)/2$ |
| Concatenamento (fallita / riuscita) | $\Theta(1+\alpha)$ / $1 + \frac{\alpha}{2} - \frac{\alpha}{2n}$ | $\alpha = n/m$; peggiore $\Theta(n)$ |
| Aperto — Lineare | $h(k,i) = (h'(k) + i) \bmod m$ | Addensamento primario |
| Aperto — Quadratica | $h(k,i) = (h'(k) + c_1 i + c_2 i^2) \bmod m$ | Addensamento secondario |
| Aperto — Doppio hashing | $h(k,i) = (h_1(k) + i \cdot h_2(k)) \bmod m$ | Migliore; evita entrambi gli addensamenti |
| Aperto — Ispezioni attese | Fallita: $\le \frac{1}{1-\alpha}$ | Riuscita: $\le \frac{1}{\alpha}\ln\frac{1}{1-\alpha}$ ⚡ |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** universo $|U|$ è piccolo → **USA** Indirizzamento diretto ($O(1)$ garantito).
- **SE** molte cancellazioni o $\alpha$ può superare 1 → **USA** Concatenamento (tieni $\alpha \approx 1$).
- **SE** vuoi evitare puntatori e migliorare cache → **USA** Indirizzamento aperto con doppio hashing e **$\alpha \le 0.8$**.
- **Addensamento primario ≠ Secondario**: primario = blocchi contigui che si fondono (lineare); secondario = chiavi con stesso hash iniziale seguono lo stesso percorso (quadratica).

### 4. 💡 Micro-Esempio Ancora
- **Ispezioni (aperto)**: con $\alpha=0.5 \to$ fallita $\le 2$, riuscita $<1.387$; con $\alpha=0.9 \to$ fallita $\le 10$, riuscita $<2.559$.
- **Divisione cattiva**: $m=200$, chiavi `...123, ...323, ...723` → tutte nella stessa cella ⇒ $\Theta(n)$.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Scegliere $m=2^p$ nel metodo della divisione (usa solo i $p$ bit meno significativi della chiave).
- ⚠️ Cancellare mettendo `nil` nell'indirizzamento aperto → interrompe le ricerche successive; usare `deleted` (`[ASSUNZIONE: da verificare]` riuso delle celle `deleted` in inserimento).
- ⚠️ Scegliere $c_1, c_2$ nella quadratica tali che $h(k,i)$ non sia una permutazione → inserimento fallisce a tabella quasi vuota.
- ✅ Esercizi svolti ufficiali su liste e tabelle hash presenti su Moodle in `Esercizi_ASD_ListeHash.pdf` (fonte: Moodle, `Esercizi_ASD_ListeHash.pdf`, pp. 1–7).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [04] Array e liste semplici. | **Si collega a:** [11] Lab 05 (libreria hash), [12] §7 Tabelle hash.

---

## [06] Alberi e BST

> **🎯 Idea Centrale:** Rappresentare gerarchie (alberi) e insiemi ordinati dinamici (BST) supportando ricerca, minimo, successore, inserimento e cancellazione in tempo proporzionale all'altezza $O(h)$.

### 1. 🧭 Mappa & Flusso Logico
- **Albero**: grafo connesso e aciclico (foresta = insieme di alberi) → **altezza $h$** = livello massimo (radice = livello 0)
  - Binario posizionale: `ConsTree(a, l, r)` (`key, left, right`) | k-ario: rappresentazione **child-sibling** (diventa binario)
- **Visite** ($O(n)$, $2n$ operazioni su struttura):
  - **DFS** (ricorsiva o con **pila**): scende in profondità (con pila, inserisci figli in ordine inverso per sx→dx)
  - **BFS** (con **coda**): procede per livelli — unica differenza con DFS iterativa: **pila ≠ coda** ⚡
- **BST (Albero Binario di Ricerca)**: per ogni nodo, sottoalbero sx $<$ `key` $<$ sottoalbero dx (campi `key, left, right, parent`)
  - `Search` / `Min` (sempre sx) / `Max` (sempre dx) / `Insert` (sempre come **foglia**) → tutti $O(h)$
  - `Tree-Succ(N)` ⚡: se `N.right ≠ nil` → `Tree-Min(N.right)`; altrimenti risali `parent` fino al primo **avo sinistro**
  - `Tree-Delete(Z)` ⚡: Caso 1 (foglia: azzera padre) | Caso 2 (1 figlio: figlio sale) | Caso 3 (2 figli: copia `Tree-Succ(Z)` e cancella successore)
  - Visite BST: **In-order** → chiavi ordinate (costruita all'indietro in $O(n)$) | **Pre-order** → serializza albero isomorfo

### 2. 📐 Formule, Complessità & Parametri Chiave
| Operazione / Concetto | Meccanismo / Proprietà | Costo |
|---|---|---|
| DFS / BFS su albero | Pila (DFS) / Coda (BFS) | $O(n)$ tempo |
| Operazioni BST | `Search`, `Min/Max`, `Succ`, `Insert`, `Delete` | $O(h)$ (bilanciato $O(\log n)$, degenere $O(n)$) ⚡ |
| `Tree-Inorder` ingenua vs corretta | `Append` ($O(n^2)$ su degenere sx) vs `Cons` all'indietro | $O(n^2)$ vs $O(n)$ ⚡ |
| Pre-order BST | Reinserimento in albero vuoto | Ricostruisce albero **isomorfo** |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** devi visitare un albero per livelli → **USA** BFS (coda); **SE** in profondità → **USA** DFS (ricorsione/pila).
- **SE** devi rappresentare un albero k-ario → **USA** `child-sibling` (un solo tipo di nodo).
- **SE** inserisci chiavi già ordinate in un BST → ottieni albero **degenere** ($h=n-1$, costo $O(n)$) → **USA** Albero Rosso-Nero ([07]).
- **Cancellazione 2 figli (copia vs fusione)**: il pseudocodice usa la **copia** del successore (ricade subito nei casi 1 o 2).

### 4. 💡 Micro-Esempio Ancora
- **Tree-Succ(N)**: `if N.right != nil return Tree-Min(N.right); else { P=N.parent; while P!=nil and N==P.right { N=P; P=P.parent } return P }`.
- **Tree-Inorder(T,L)** ($O(n)$): `if T==nil return L; L=Tree-Inorder(T.right, L); return Tree-Inorder(T.left, Cons(T.key, L))`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ `Rec-Tree-Insert` standard **non imposta `N.parent`**: serve la variante `Rec-Tree-Insert-Aux` (o versione iterativa).
- ⚠️ Nel caso 3 della `Delete`, il successore **non ha mai figlio sinistro** (è il minimo del sottoalbero destro), quindi la ricorsione termina in 1 passo.
- ⚠️ Usare `Append` nell'in-order porta il costo a $O(n^2)$ su alberi degeneri a sinistra.
- ✅ Definizione induttiva di `Tree(A)`: $a\in A, T_1,\dots,T_k\in\text{Tree}(A)\ (k\ge 0) \Rightarrow \{a,T_1,\dots,T_k\}\in\text{Tree}(A)$; per alberi binari posizionali $BT(A)$: $\emptyset\in BT(A)$ e $\text{ConsTree}(a,l,r)\in BT(A)$ (fonte: Moodle, `12_-_Alberi.pdf`, pp. 6, 17). Esercizi ufficiali sugli alberi in `Esercizi_ASD.pdf`.

### 6. 🔗 Collegamenti
- **Prerequisiti:** [04] Liste, pile e code. | **Si collega a:** [07] Alberi Rosso-Neri, [09] DFS/BFS su grafi, [12] §8 Alberi e §9 Alberi e ordinamento.

---

## [07] Alberi Rosso-Neri

> **🎯 Idea Centrale:** Aggiungere un bit di colore ai BST e 3 proprietà strutturali per garantire altezza $h \le 2\log_2(n+1)$ e tutte le operazioni in $O(\log n)$ nel caso peggiore.

### 1. 🧭 Mappa & Flusso Logico
- **3 Proprietà R-N** ⚡:
  1. **Nero**: radice e foglie sentinella `NIL` sono nere
  2. **Rosso**: nodo rosso ha entrambi i figli neri (mai due rossi consecutivi)
  3. **Cammino**: ogni cammino da `x` a foglie discendenti ha uguale **altezza nera** `bh(x)` (escluso `x`)
- **Altezza logaritmica** ⚡: Lemma (a) $n_x \ge 2^{bh(x)}-1$ (induzione) + Lemma (b) $bh(T) \ge h/2$ ⇒ $h \le 2\log_2(n+1)$
- **Rotazioni** (`Left-Rotate`, `Right-Rotate`): $O(1)$, preservano proprietà BST e in-order
- **Inserimento**: inserisci come foglia **rossa** (non altera `bh`, viola al più regola del rosso) → guarda **zio `u`** (con padre `p` figlio sx):
  - **Caso 1** (`u` rosso): `p, u` → neri, nonno `g` → rosso, problema sale a `g`
  - **Caso 2** (`u` nero, `x` figlio sx): `p` → nero, `g` → rosso, `Right-Rotate(g)` → fine
  - **Caso 3** (`u` nero, `x` figlio dx): `Left-Rotate(p)` → riconduce a Caso 2
- **Cancellazione** (elimina `u` con $\le 1$ figlio vero `v`):
  - **Caso 1** (`u` rosso): fine | **Caso 2** (`u` nero, `v` rosso): `v` → nero, fine
  - **Caso 3** (`u, v` neri → deficit nero `V+`, guarda **fratello `s`** con `v` sx):
    - **3.1** (`s` rosso): `p` rosso, `s` nero, `Left-Rotate(p)` → passa a 3.2/3.3/3.4
    - **3.2** (`s` nero, 2 figli neri): `s` rosso, deficit sale a `p`
    - **3.3** (`s` nero, figlio interno sx rosso, dx nero): `s` rosso, sx nero, `Right-Rotate(s)` → passa a 3.4
    - **3.4** (`s` nero, figlio esterno dx rosso): `s` prende colore di `p`, `p` e dx neri, `Left-Rotate(p)` → fine

### 2. 📐 Formule, Complessità & Parametri Chiave
| Proprietà / Operazione | Formula / Bound | Costo / Rotazioni |
|---|---|---|
| Nodi interni in $T_x$ | $\ge 2^{bh(x)} - 1$ (passo: $bh(y_i) \ge bh(x)-1$) | Induzione su altezza $k$ |
| Altezza albero R-N | $bh(T) \le h \le 2\cdot bh(T) \le 2\log_2(n+1)$ ⚡ | Tutte le op. $O(\log n)$ |
| `Left/Right-Rotate` | Aggiorna 3 coppie di puntatori | $O(1)$ |
| Max rotazioni (Insert / Delete) | Insert: $\le 2$ / Delete: $\le 3$ | Fix-up $O(\log n)$ (solo Caso 1 / 3.2 risalgono) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** inserisci in R-N → **USA** sempre colore **rosso** (se inserissi nero violeresti sempre `bh`).
- **SE** in inserimento `u` è rosso → solo ricolorazione (risale); **SE** `u` è nero → 1 o 2 rotazioni e **termina**.
- **SE** in cancellazione `u` è rosso → nessuna riparazione; **SE** `u` è nero → ripara il deficit di altezza nera.
- **BST semplice ≠ R-N**: BST può degenerare a $O(n)$; R-N garantisce $O(\log n)$ pagando 1 bit/nodo e fix-up locale.

### 4. 💡 Micro-Esempio Ancora
- **Left-Rotate(T,x)**: `y=x.right; x.right=y.left; (aggiorna parent di y.left); y.parent=x.parent; (aggiorna figlio di x.parent); y.left=x; x.parent=y`.
- **Dimostrazione $h$**: $n \ge 2^{bh}-1 \land bh \ge h/2 \Rightarrow n+1 \ge 2^{h/2} \Rightarrow h \le 2\log_2(n+1)$.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Includere il nodo `x` nel calcolo di `bh(x)`: **escluso `x`**, incluse le foglie `NIL` nere!
- ⚠️ Dimenticare di ricolorare la radice di nero alla fine del Caso 1 di inserimento.
- ⚠️ Confondere i casi simmetrici (quando `p` è figlio destro in inserimento o `v` è figlio destro in cancellazione: scambia left↔right).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [06] BST (ricerca, inserimento, cancellazione per copia). | **Si collega a:** [12] §8 Alberi (`AntenatoComune` $O(\log n)$).

---

## [08] Code di Priorità e Heap

> **🎯 Idea Centrale:** Implementare code di priorità e l'algoritmo di ordinamento ottimo in-place `Heapsort` tramite un albero binario quasi completo memorizzato in un array senza puntatori.

### 1. 🧭 Mappa & Flusso Logico
- **Heap (Max-Heap)**:
  - Proprietà **strutturale**: albero binario completo tranne al più l'ultimo livello (riempito da sx) → altezza $O(\log n)$
  - Proprietà di **ordinamento**: `key(padre) >= key(figli)` (Min-Heap con `<=`) — ordine più debole del BST (no vincolo tra fratelli)
- **Rappresentazione su array `H[1..n]`** ⚡:
  - Radice `H[1]`, `Parent(i) = ⌊i/2⌋`, `Left(i) = 2i`, `Right(i) = 2i+1`
  - **Foglie**: `H[⌊n/2⌋+1 .. n]` (perché $2i > n \iff i > \lfloor n/2 \rfloor$)
- **Operazioni coda di priorità**:
  - `Maximum`: legge `H[1]` → $O(1)$
  - `Insert(x)`: mette in `H[++HeapSize]` → **risale** scambiando col padre → $O(\log n)$
  - `ExtractMaximum`: sposta `H[HeapSize--]` in `H[1]` → `Heapify(H, 1)` (**scende** verso figlio maggiore) → $O(\log n)$
- **BuildHeap**: chiama `Heapify(V, i)` per `i` da `⌊n/2⌋` a `1` (bottom-up) → **$O(n)$** ⚡ (non $O(n\log n)$)
- **Heapsort**: `BuildHeap(V)` → ciclo `n..2`: scambia `V[1] ↔ V[i]`, `HeapSize--`, `Heapify(V, 1)` → $O(n\log n)$ ottimo e in-place

### 2. 📐 Formule, Complessità & Parametri Chiave
| Operazione | Formula / Indici | Costo |
|---|---|---|
| Indici array `H[1..n]` | `Parent=⌊i/2⌋`, `Left=2i`, `Right=2i+1` | $O(1)$; foglie da $\lfloor n/2\rfloor+1$ |
| `Maximum` | `return H[1]` | $O(1)$ |
| `Insert` / `ExtractMax` / `Heapify` | Risalita / discesa radice-foglia | $O(\log n)$ |
| `BuildHeap` | $\sum_h \frac{n}{2^h} \cdot O(h) = O(n)$ ⚡ | Lineare $O(n)$ (stima grezza $O(n\log n)$) |
| `Heapsort` | $O(n) + \sum_{k=2}^n O(\log k) = O(\log(n!))$ | $O(n\log n)$ sempre, in-place, ottimo |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** serve accesso frequente al massimo/minimo dinamico → **USA** Heap (coda di priorità).
- **SE** serve ordinamento $O(n\log n)$ garantito **e** in-place → **USA** Heapsort (Merge usa $O(n)$ spazio; Quick rischia $O(n^2)$).
- **Heap ≠ BST**: in un Heap non c'è ordine tra sottoalbero sx e dx (cercare una chiave arbitraria costa $O(n)$).

### 4. 💡 Micro-Esempio Ancora
- **Heapify(H, i)**: `largest = argmax{H[i], H[Left(i)], H[Right(i)]}; if largest != i { swap(H[i], H[largest]); Heapify(H, largest) }`.
- **Invariante Heapsort**: `V[1..i]` è un Max-Heap, `V[i+1..n]` è ordinato e ogni elemento di `V[1..i]` $\le$ ogni elemento di `V[i+1..n]`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Dire che `BuildHeap` costa $O(n\log n)$: quella è solo la stima grezza; il costo stretto è **$O(n)$**.
- ⚠️ Partire da `n` invece che da `⌊n/2⌋` in `BuildHeap` (o scorrere da `1` a `⌊n/2⌋` invece di `downto 1`, violando la pre-condizione di `Heapify`).
- ⚠️ Dimenticare `HeapSize--` prima di `Heapify(V, 1)` in `Heapsort` → rimetterebbe il massimo appena spostato dentro l'heap!

### 6. 🔗 Collegamenti
- **Prerequisiti:** [03] Lower bound $\Omega(n\log n)$, [04] Array. | **Si collega a:** [10] Prim e Dijkstra (code di priorità), [11] Lab 07 (heap ternario), [12] §9 Alberi e ordinamento.

---

## [09] Grafi, Visite e Ordinamento Topologico

> **🎯 Idea Centrale:** Rappresentare grafi (matrice/liste), visitarli con BFS (cammini minimi non pesati) e DFS temporizzata (cicli, parentesi, ordinamento topologico e componenti fortemente connesse).

### 1. 🧭 Mappa & Flusso Logico
- **Grafo** $G=(V,E)$: orientato (coppie ordinate, cappi ammessi) vs non orientato (insiemi $\{u,v\}$, no cappi)
  - Rappresentazioni: **Matrice** $\Theta(\lvert V \rvert^2)$ (arco in $O(1)$) vs **Liste di adiacenza** $\Theta(\lvert V \rvert + \lvert E \rvert)$ (grafi sparsi)
- **Visite** ($O(|V|+|E|)$, colori bianco/grigio/nero):
  - **BFS** (coda FIFO): visita per livelli $L_0, L_1, \dots$ → trova cammini minimi $\delta(s,v)$ in numero di archi
  - **DFS temporizzata** (pila/ricorsione): registra scoperta `u.d` (grigio) e fine `u.f` (nero) → foresta DFS
- **Proprietà DFS** ⚡:
  - **Teorema delle parentesi**: intervalli $[u.d, u.f]$ e $[v.d, v.f]$ sono disgiunti oppure uno contenuto nell'altro
  - **Teorema cammino bianco**: $v$ discendente di $u \iff$ al tempo $u.d$ esiste cammino tutto bianco $u \leadsto v$
  - **Classificazione archi $(u,v)$**: albero ($v$ bianco), **all'indietro** ($v$ grigio $\iff$ **ciclo** ⚡), in avanti ($v$ nero disc.), trasversale ($v$ nero altrove)
- **Ordinamento Topologico** (solo su **DAG**): DFS → inserisci `u` **in testa** a `L` quando finisce (`u.f` decrescente) ⇒ $\Theta(\lvert V \rvert + \lvert E \rvert)$
- **Componenti Fortemente Connesse (Kosaraju)** ⚡: DFS($G$) per `f` → calcola $G^T$ → DFS($G^T$) in ordine **decrescente di `f`** → ogni albero è una cfc ($\Theta(\lvert V \rvert + \lvert E \rvert)$)

### 2. 📐 Formule, Complessità & Parametri Chiave
| Concetto / Algoritmo | Condizione / Formula | Costo |
|---|---|---|
| Matrice vs Liste | Spazio $\Theta(\lvert V \rvert^2)$ vs $\Theta(\lvert V \rvert + \lvert E \rvert)$ | Arco: $O(1)$ vs $O(\deg(u))$ |
| Arco d'albero / in avanti | $u.d < v.d < v.f < u.f$ | $v$ bianco (albero) / $v$ nero (avanti) |
| Arco all'indietro (ciclo) | $v.d \le u.d < u.f \le v.f$ | $v$ grigio ⚡ |
| Arco trasversale | $v.d < v.f < u.d < u.f$ | $v$ nero (non discendente) |
| Topological Sort / Kosaraju | $\forall (u,v) \in E: v.f < u.f$ (DAG) | $\Theta(\lvert V \rvert + \lvert E \rvert)$ entrambi |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** grafo denso o servono test `(u,v) ∈ E` in $O(1)$ → **USA** Matrice di adiacenza.
- **SE** grafo sparso o devi scorrere i vicini → **USA** Liste di adiacenza.
- **SE** cerchi cammini minimi su grafo **non pesato** → **USA** BFS.
- **SE** cerchi cicli, ordinamento topologico o cfc → **USA** DFS temporizzata.

### 4. 💡 Micro-Esempio Ancora
- **DFS(G,u)**: `u.color=grigio; u.d=++time; for v in Adj[u] if bianco { v.π=u; DFS(G,v) } u.color=nero; u.f=++time`.
- **Correttezza Top-Sort**: per ogni $(u,v)$, se non è back edge (impossibile in DAG), vale $v.f < u.f$ → `u` inserito in testa dopo `v`, quindi precede `v`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Confondere archi in avanti e trasversali: entrambi puntano a un vertice **nero**, ma solo l'arco in avanti va a un discendente ($u.d < v.d$).
- ⚠️ In Kosaraju, dimenticare di visitare $G^T$ in ordine **decrescente** dei tempi di fine `f` calcolati su $G$.
- ✅ **Componenti Fortemente Connesse (SCC)** nei grafi orientati: algoritmo naive $O(|V|^2+|V||E|)$ via $D(u)\cap A(u)$ su $G$ e $G^T$, e algoritmo di Kosaraju-Sharir in $\Theta(\lvert V \rvert + \lvert E \rvert)$ (`DFS(G)` poi `DFS(G^T)` in ordine decrescente di `u.f`; "Right visit theorem") (fonte: Moodle, `17_-_Topological_sort_and_connected_components.pdf`, pp. 23–40).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [04] Pile e code, [06] Visite su alberi. | **Si collega a:** [10] MST e Dijkstra, [11] Lab 09 (grafi sparsi), [12] §10 Grafi.

---

## [10] Algoritmi Greedy, MST e Dijkstra

> **🎯 Idea Centrale:** Risolvere problemi di ottimizzazione su grafi pesati con scelte localmente ottime: alberi di copertura minimi (Kruskal, Prim via teorema del taglio) e cammini minimi da sorgente singola (Dijkstra con pesi $\ge 0$).

### 1. 🧭 Mappa & Flusso Logico
- **Greedy**: scelta localmente ottima + sottostruttura ottima (non sempre ottimo: es. resto con monete `50,11,10,1` per `20c` `[ASSUNZIONE: da verificare]`)
- **MST (Albero di Copertura Minimo)** su grafo non orientato pesato:
  - **Teorema del taglio** ⚡: dato un taglio $(S, V\setminus S)$ che rispetta $A$, ogni **arco leggero** che lo attraversa è **sicuro** per $A$
  - **Kruskal** (archi): ordina archi per peso → aggiungi `(u,w)` se `Find(u) ≠ Find(w)` → `Union(u,w)` (Union-Find con rango + path compression)
  - **Prim** (vertici): cresci 1 albero con min-heap (`v.key` = arco minimo verso l'albero) → `Extract-Min` + `Decrease-Key`
- **Cammini minimi da sorgente $s$** (grafo orientato, senza cicli negativi):
  - Proprietà: **sottocammini ottimi**, **disuguaglianza triangolare** $\delta(u,v)\le \delta(u,z)+\delta(z,v)$, **Bellman** $\delta(s,v)\le \delta(s,u)+w(u,v)$
  - **Relax(u,v,w)**: se `v.d > u.d + w(u,v)` aggiorna `v.d` e `v.π` (vale sempre $v.d \ge \delta(s,v)$; **lemma di convergenza**)
  - **Dijkstra** ⚡ (richiede **$w \ge 0$**): min-heap `Q` su `v.d` → estrai minimo `u`, fissa in `S`, rilassa `Adj[u]` + `Decrease-Key`

### 2. 📐 Formule, Complessità & Parametri Chiave
| Algoritmo | Struttura Dati / Invariante | Costo |
|---|---|---|
| Kruskal | Ordinamento archi + Union-Find (rango + path compr.) | $O(m \log n)$ |
| Prim | Min-heap binario (`Extract-Min` + `Decrease-Key`) | $O(m \log n)$ |
| Dijkstra ($w \ge 0$) | Inv: $\forall v \in S.\; v.d = \delta(s,v)$ ⚡ | $O((V+E)\log V) = O(E\log V)$ con heap |
| Bellman-Ford ($w \in \mathbb{R}$) | Rilassa tutti gli archi; rileva cicli negativi | $O(\lvert V \rvert \cdot \lvert E \rvert)$ |
| Pape-D'Esopo | Quasi lineare su grafi planari/stradali | Super-polinomiale caso peggiore |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** devi trovare un MST → **USA** Kruskal (visione globale su archi + Union-Find) o Prim (visione locale su frontiera + min-heap), entrambi $O(m\log n)$.
- **SE** cammini minimi con pesi $w \ge 0$ → **USA** Dijkstra ($O(E\log V)$ con heap; $\Theta(V^2)$ con array su grafi densi).
- **SE** ci sono **pesi negativi** (senza cicli negativi) → **NON USA** Dijkstra; **USA** Bellman-Ford ($O(VE)$).

### 4. 💡 Micro-Esempio Ancora
- **Controesempio Dijkstra con peso negativo** ⚡: archi `(s,u)=3`, `(s,v)=5`, `(v,u)=-4` → Dijkstra estrae `u` con `3` e lo fissa in `S`, mancando il cammino `s→v→u` di peso `1`.
- **Relax(u,v,w)**: `if v.d > u.d + w(u,v) then { v.d = u.d + w(u,v); v.π = u }`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ Nella dimostrazione di Dijkstra, dimenticare dove serve $w \ge 0$: serve per garantire $\delta(s,y) \le \delta(s,u)$ lungo il cammino $s \leadsto x \to y \leadsto u$.
- ⚠️ Pensare che l'MST sia unico: se esistono archi di ugual peso possono esserci più MST distinti.
- ✅ Topologia del grafo d'esempio di Dijkstra (5 vertici $\{s,u,y,x,z\}$): archi $(s,u)=10,(s,y)=5,(u,y)=2,(y,u)=3,(u,x)=1,(y,x)=9,(y,z)=2,(x,z)=4,(z,x)=6,(z,s)=7$; estrazioni $s(0), y(5), z(7), u(8), x(9)$ (fonte: Moodle, `19_-_Dijkstra_minimum_cost_path.pdf`, p. 14).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [08] Heap e code di priorità, [09] Grafi. | **Si collega a:** [11] Lab 06/07 (Union-Find e Kruskal), [12] §10 Grafi.

---

## [11] Laboratorio

> **🎯 Idea Centrale:** Padroneggiare strumenti di sviluppo C (Git, TDD/Unity, Makefile, Doxygen, GCC Sanitizers, `gdb`/Valgrind) e progettare librerie generiche (`void*`) rispettando vincoli stringenti di complessità.

### 1. 🧭 Mappa & Flusso Logico
- **Strumenti & Workflow**:
  - **Git**: `pull` → modifica → `add` (staging) → `commit` → `push` (`branch`, `checkout`, `merge`, `.gitignore`)
  - **TDD (Unity)**: ciclo **Rosso** (test fallisce) → **Verde** (codice minimo) → **Refactor**; test automatici, focalizzati, indipendenti
  - **Makefile**: variabili `$(CC)`, `$(CFLAGS)`, target `all`/`clean`, regole `$<` (primo prereq), `$^` (tutti), `$@` (target)
  - **Doxygen**: commenti `/** ... */` con `@brief/@param/@return` **solo negli header `.h`**
  - **Debug C**: `-Wall -Wextra -Wpedantic -g -O0 -fsanitize=address,undefined` (ASan/UBSan); `gdb`; `valgrind` (mutualmente esclusivo con ASan ⚠️)
- **Progetti C generici (`void*` + puntatori a funzione)**:
  - **ex1 — HybridSort**: QuickSort (Lomuto) per $n \ge k$, SelectionSort per $n < k$ ($k$ sperimentale); `records.bin` (20M record da 36B)
  - **ex2 — Hash Table**: concatenamento generico (`put/get/remove` in $O(1)$ medio); `iliade.txt`
  - **ex3 (2026/27) — Union-Find-Set**: foresta con **Union by Rank** + **Path Compression** ⇒ $O(m \cdot \alpha(n))$ (usa `HashTable` ex2 per `elem → Node*`)
  - **ex3 (storico 2025/26) — Priority Queue**: max-heap ternario + **hash ausiliaria** per `contains`/`remove` sub-lineari
  - **ex4/ex5 — Grafi sparsi & Kruskal**: liste di adiacenza indicizzate da `HashTable` (ex2) + BFS / Kruskal (usa `hybridsort` ex1 + `UFS` ex3) su `italian_dist_graph.csv`

### 2. 📐 Formule, Complessità & Parametri Chiave
| Progetto / Strumento | Requisito / Complessità | Note Critiche |
|---|---|---|
| Union-Find (Tarjan) | $O(m \cdot \alpha(n))$, con $\alpha(n) \le 4$ | Quasi-costante $O(1)$ ammortizzato ⚡ |
| Hash Table (`ex2`) | `put`, `get`, `remove` in $O(1)$ medio | Altrimenti consegna invalida |
| Grafi sparsi (`ex4`) | `add/contains_node`, `num_neighbours` $O(1)$ | `remove_node`, `get_nodes`, `num/get_edges` $O(N)$ |
| `main_ex5` (Italia) | 18640 nodi, 48055 archi → foresta 18637 archi | 3 componenti connesse; peso `89939.913 km`; 0 leak |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)
- **SE** devi debuggare memory leak o buffer overflow → **USA** `-fsanitize=address,undefined` **OPPURE** `valgrind` (mai insieme).
- **SE** la partizione di HybridSort ha $n < k$ → **USA** SelectionSort (meno overhead ricorsivo); se $n \ge k$ → QuickSort.
- **SE** un'API riceve `const void* elem` generici in Union-Find o Heap → **USA** una `HashTable` ausiliaria per mappare `elem → nodo/indice` in $O(1)$.

### 4. 💡 Micro-Esempio Ancora
- **Aritmetica `void*` corretta**: `(char *)base + i * elem_size` (mai `base + i`!).
- **Path Compression (`find_set`)**: `if (x->parent != x) x->parent = find_set(x->parent); return x->parent;`.

### 5. ⚠️ Trappole d'Esame & Errori da Evitare
- ⚠️ 4 bug classici in `sorter.c`: aritmetica su `void*`, off-by-one `i <= n_elem`, underflow di `size_t` (controllare `j > 0` *prima* di `j - 1`), `swap` parziale invece di tutti gli `elem_size` byte.
- ⚠️ Lanciare `valgrind` su un binario compilato con `-fsanitize=address` (incompatibili).
- ⚠️ Nei test di Kruskal con pesi uguali, imporre archi specifici invece di verificare che il peso totale sia minimo e sia una foresta aciclica.
- ✅ Modalità d'esame: scritto di teoria (2/3 del voto, Moodle Esami) + **orale di laboratorio** (1/3 del voto: discussione orale del progetto in C in gruppo, accessibile dopo lo scritto) (fonte: Moodle, `00_-_Introduzione-2026-27.pdf`, p. 25).

### 6. 🔗 Collegamenti
- **Prerequisiti:** [02] QuickSort, [05] Hash, [08] Heap, [09] Grafi, [10] Kruskal e Union-Find. | **Si collega a:** Tutti i capitoli implementativi del corso.

---

## [12] Esercizi Svolti (Ricettario Operativo d'Esame)

> **🎯 Idea Centrale:** Ricettario operativo rapido per riconoscere le 10 tipologie d'esame dell'eserciziario ufficiale e applicare la procedura risolutiva evitando gli errori ricorrenti.

### Ricettario Operativo d'Esame

1. **Correttezza e Invarianti (`Square`, `fastExp`, `Bubble-Sort`, `Horner`)**
   - **Procedura**: (1) Scrivi l'invariante come stato "ciò che ho già calcolato" (es. `Square`: $y=x^2 \land x\le z$; `Horner`: $y=\sum_{k=0}^{n-(i+1)} a_{k+i+1}x^k$). (2) Verifica **Init** (prima del ciclo). (3) Verifica **Mantenimento** (corpo preserva Inv). (4) Verifica **Uscita** ($\text{Inv} \land \lnot\text{Guardia} \Rightarrow \text{Post}$).
   - **Verifica & Trappola**: ⚠️ `Bubble-Sort` richiede **due** invarianti annidati (interno: $A[j]=\min A[j..n]$; esterno: $A[1..i-1]$ ordinato e $\le$ del resto).

2. **Crescita Asintotica ($O, \Omega, \Theta, o$)**
   - **Procedura**: (1) Per $f \in O(g)$ esibisci $c, n_0$ (es. $3n-2 < 3n \Rightarrow c=3$). (2) Per $o(g)$ o $\Theta(g)$ calcola $\lim f/g$ (usa de l'Hôpital per $\log n / n \to 0$). (3) Per falsificare un'implicazione cerca controesempi semplici ($n, 2n, n^2$).
   - **Verifica & Trappola**: ⚠️ $2^{n+1} = 2\cdot 2^n \in O(2^n)$, ma $2^{2n} = 4^n \notin O(2^n)$. Implicazione falsa: $f_1\in O(g_1) \lor f_2\in O(g_2) \implies f_1+f_2 \in O(g_1+g_2)$ (con $\lor$ è falsa, controesempio $f_1=g_1=g_2=n, f_2=n^2$; fonte: Moodle, `Esercizi_ASD.pdf`, p. 10).

3. **Ordinamento Quadratico (Confronti $C$ e Spostamenti $S$)**
   - **Procedura**: (1) Insertion: migliore = ordinato ($C=n-1$, $S=2(n-1)$); peggiore = inverso ($C=n(n+1)/2-1$ — il PDF riporta $n(n+1)/2$ per un refuso su $\sum_{j=1}^{n-1} 1$, fonte: Moodle, `Esercizi_ASD.pdf`, p. 13; $S=(n-1)(n+4)/2$). (2) Selection: sempre $C=n(n-1)/2$ e $S=3(n-1)$ (l'assegnamento `k <- j` non conta come $C$ né $S$).
   - **Verifica & Trappola**: ⚠️ Non confondere gli scambi ($n-1$) con gli spostamenti ($3(n-1)$ per swap a 3 assegnamenti).

4. **Relazioni di Ricorrenza (Srotolamento & Cambio Variabile)**
   - **Procedura**: (1) Se l'esercizio non chiede Master Theorem, **srotola** fino al caso base e somma la serie geometrica (es. $T(n/2)+n \Rightarrow \Theta(n)$). (2) Per $T(\sqrt{n})+1$: poni $n=2^m \Rightarrow S(m)=S(m/2)+1 \Rightarrow O(\log\log n)$. (3) Per $2T(\lfloor n/2\rfloor+17)+n$: cambio $f(n)=2n+34 \Rightarrow O(n\log n)$.
   - **Verifica & Trappola**: ⚠️ Su $T(n,k)=k\cdot T(n,k-1)$ (permutazioni $\Rightarrow O(n\cdot n!)$) il Master Theorem **non** si applica ($k$ non è costante).

5. **Analisi di Algoritmi & Miglioramento (`Jack`, `Moo`, `Sam`, `Bart/Homer/Marge`)**
   - **Procedura**: (1) Leggi il codice su un piccolo input per capire cosa calcola (`Moo` = $|\max-\min|$; `Sam` = mediana). (2) Scrivi la ricorrenza o somma dei cicli. (3) Abbatti il costo eliminando ricalcoli (`Moo` $O(n^2) \to$ `Goo` $\Theta(n)$ in 1 passata; `Sam` $O(n^2) \to$ ordina + centro $O(n\log n)$).
   - **Verifica & Trappola**: ⚠️ `Bart` somma $\sum \log i = \log(n!) = \Theta(n\log n)$.

6. **Liste (`Rank`, `Reverse`, `OddEven`, Insiemi Ordinati)**
   - **Procedura**: (1) Per accumulare da fondo a testa (`Rank`, `Goo`), ricorri prima su `Tail(L)` e poi usa `Head` del risultato ($O(n)$). (2) Per partizionare in 1 passata (`OddEven`), restituisci una **tripla** `(Odd, Last, Even)` per concatenare in $O(1)$. (3) Per insiemi ordinati (`Union/Inter/Diff`), usa schema **merge** confrontando `Head(A)` e `Head(B)`.
   - **Verifica & Trappola**: ⚠️ In `OddEven` gestisci il caso `Odd = Last = nil` (nessun dispari).

7. **Tabelle Hash (Simulazione Indirizzamento Aperto)**
   - **Procedura**: (1) Calcola $h(k,0)$; se occupata incrementa $i=1,2,\dots$ nella formula data (es. $(k\bmod 11 + 2i + i^2)\bmod 11$). (2) Scrivi la tabella finale cella per cella.
   - **Verifica & Trappola**: ⚠️ Con $h(k,i)=(k\bmod 12 + 6i)\bmod 12$ si visitano solo 2 celle → inserimento fallisce a tabella quasi vuota (non è una permutazione!).

8. **Alberi & BST (`DFS-Complete`, `IsBinSearch`, `PrintInt`, `AntenatoComune`)**
   - **Procedura**: (1) Evita doppie visite ($O(n^2)$) facendo restituire **coppie o triple** alla ricorsione: `DFS-Complete` → `(bool, altezza)`; `IsBinSearch` → `(bool, min, max)`. (2) Su BST, pota i rami inutili (`PrintInt` entra a sx solo se $a < T.key$, a dx solo se $b > T.key$).
   - **Verifica & Trappola**: ⚠️ In `IsBinSearch` non basta controllare solo i figli diretti: serve `max(sx) < key < min(dx)`!

9. **Heap & Lower Bound BST**
   - **Procedura**: (1) Estrazione min da Min-Heap: sposta ultimo elemento in `H[1]`, poi scambia con il **figlio minore** finché $\le$ figli. (2) Lower bound costruzione BST: per assurdo `BuildTree` in $o(n\log n)$ + visita `in-order` $O(n)$ ordinerebbe per confronti in $o(n\log n)$ — impossibile!
   - **Verifica & Trappola**: Albero di decisione a 4 elementi ($a>b$, metà albero, 12 foglie): radice `a:b` $\xrightarrow{a>b}$ `b:c`, poi estensione dell'albero a 3 elementi inserendo $d$ (`b:d`, `a:d`, `c:d`), altezza 6, non unico (fonte: Moodle, `Esercizi_ASD.pdf`, p. 38).

10. **Grafi (BFS, Dijkstra, Bipartito, Aciclicità)**
    - **Procedura**: (1) **BFS**: traccia coda e albero passo passo. (2) **Bipartito**: BFS a 2 colori su ogni componente connessa; conflitto stesso colore ⇒ non bipartito ($O(V+E)$). (3) **Aciclicità**: DFS ritorna `false` appena trova un arco verso un vertice **grigio** ($O(V+E)$). (4) **Dijkstra**: traccia ordine di estrazione e aggiornamenti di `d` e `π`.
    - **Verifica & Trappola**: ⚠️ Nel test di bipartizione, ricordati di ripetere la BFS su **tutte** le componenti connesse (se il grafo è sconnesso).

### 🔗 Collegamenti
- **Prerequisiti:** Tutti i capitoli [01]–[10]. | **Si collega a:** Preparazione diretta prova scritta e orale.


# Schemi da Carta — Algoritmi e Strutture Dati (ASD)

**Formato:** 1 capitolo = 1 scheda A4 da ricopiare su carta.
**Simboli:** `──▶` flusso / conseguenza | `≠` differenza critica | `⚡` punto chiave d'esame

## Indice

1. [01 — Fondamenti, Correttezza e Ordinamenti Elementari](#01-fondamenti-correttezza-e-ordinamenti-elementari)
2. [02 — Complessità Asintotica, Ricorrenze e Divide et Impera](#02-complessita-asintotica-ricorrenze-e-divide-et-impera)
3. [03 — Confini Inferiori, Esponenziale Veloce e Programmazione Dinamica](#03-confini-inferiori-esponenziale-veloce-e-programmazione-dinamica)
4. [04 — Array Dinamici, Liste, Pile e Code](#04-array-dinamici-liste-pile-e-code)
5. [05 — Tabelle Hash](#05-tabelle-hash)
6. [06 — Alberi e BST](#06-alberi-e-bst)
7. [07 — Alberi Rosso-Neri](#07-alberi-rosso-neri)
8. [08 — Code di Priorità e Heap](#08-code-di-priorita-e-heap)
9. [09 — Grafi, Visite, Topological Sort e Kosaraju](#09-grafi-visite-topological-sort-e-kosaraju)
10. [10 — Algoritmi Greedy, MST e Dijkstra](#10-algoritmi-greedy-mst-e-dijkstra)
11. [11 — Laboratorio C](#11-laboratorio-c)
12. [12 — Ricettario Operativo d'Esame (10 Tipologie)](#12-ricettario-operativo-desame-10-tipologie)

---

## 01 — Fondamenti, Correttezza e Ordinamenti Elementari

> **Tesi:** Dimostrare correttezza totale (parziale + terminazione) tramite induzione o invarianti di ciclo, e scegliere tra ricerca/ordinamenti elementari.

### 1. Mappa visiva

```text
CORRETTEZZA TOTALE = Correttezza Parziale (Pre ──▶ Post se termina) + Terminazione
├── Ricorsivi : Induzione completa (Base ──▶ IH sottoproblemi ──▶ Passo)
├── Iterativi : Invariante di ciclo (Init ──▶ Mantenimento ──▶ Inv ∧ ¬Guardia ⇒ Post)
└── Terminaz. : Misura strettamente decrescente in ordine ben fondato (o tuple lessicografiche)

PROGETTO INVARIANT-FIRST ⚡
└── Cosa accumulare ──▶ Invariante ──▶ Corpo ──▶ Guardia ──▶ Inizializzazione
```

### 2. Algoritmi & Formule chiave

| Algoritmo | Invariante / Formula | Costo & Uso |
|---|---|---|
| **Euclide** | $\text{MCD}(a,b) = \text{MCD}(b, a \bmod b)$ | $O(\log m)$ |
| **Kadane** | `maxSegLoc = max(A[i], maxSegLoc + A[i])` | $O(n)$ (somma sottoarray max) |
| **Molt. Russa** | $n \cdot m = z + a \cdot b$ ($a$ dimezza, $b$ raddoppia) | $O(\log n)$ |
| **BinSearch** | $x \notin A[0..i-1] \land x \notin A[j+1..n-1]$ | $O(\log n)$, misura $j-i+1$ |
| **Selection Sort** | Prefisso definitivo | Confr. $O(n^2)$ sempre; **scambi $n-1$** ⚡ |
| **Insertion Sort** | Prefisso ordinato locale | Meglio **$O(n)$** (quasi ordinato); peggio $O(n^2)$ |

### 3. Trappole d'esame

- **Invariante ≠ Guardia:** la guardia diventa falsa all'uscita; l'invariante resta sempre vero (e descrive uno *stato*, non un'azione).
- **Insolubile ≠ Intrattabile:** Halting problem (insolubile) ≠ Hanoi $2^n-1$ / NP-completi (intrattabili).
- **Scambi costosi (Flash/EEPROM):** usa Selection Sort ($n-1$ scambi); **array quasi ordinato:** usa Insertion Sort ($O(n)$).

---

## 02 — Complessità Asintotica, Ricorrenze e Divide et Impera

> **Tesi:** Classificare la crescita asintotica ($O, \Omega, \Theta, o$), risolvere ricorrenze divide et impera e trasformare ricorsioni in iterazioni $O(1)$ spazio.

### 1. Mappa visiva

```text
NOTAZIONI ASINTOTICHE
└── Gerarchia : 1 < log n < √n < n < n log n < n² < nᵖ < 2ⁿ   (log₂(n!) ∈ Θ(n log n) ⚡)
└── Relazioni : O (≤) · Ω (≥) · Θ = O ∩ Ω · o (lim f/g = 0)

DIVIDE ET IMPERA: T(n) = a·T(n/b) + f(n)
├── Merge Sort : lavoro in MERGE · Θ(n log n) sempre · spazio O(n)
└── Quick Sort : lavoro in PARTITION (Θ(n)) · in-place · O(n log n) medio · Θ(n²) peggio

RICORSIONE ──▶ ITERAZIONE
└── Lineare (stack O(n)) ──▶ Di coda (accumulatore, O(1)) ──▶ Ciclo while
```

### 2. Master Theorem & Ricorrenze chiave

| Caso / Algoritmo | Condizione | Risultato |
|---|---|---|
| **Master Caso 1** | $f(n) = O(n^{\log_b a - \varepsilon})$ (vincono foglie) | $\Theta(n^{\log_b a})$ |
| **Master Caso 2** | $f(n) = \Theta(n^{\log_b a}\log^k n)$ (pari) | $\Theta(n^{\log_b a}\log^{k+1} n)$ |
| **Master Caso 3** | $f(n) = \Omega(n^{\log_b a + \varepsilon}) \land af(n/b) \le cf(n)$ | $\Theta(f(n))$ ($c<1$) |
| **Fibonacci** | $T(n) = T(n-1) + T(n-2) + 1$ | $O(\varphi^n)$ rec → $O(n)$ iterativo |

### 3. Trappole d'esame

- **Cicli `while` annidati (`PARTITION`):** conta i movimenti totali degli indici ($i$ cresce, $j$ decresce $\le n$ passi → $\Theta(n)$, NON $O(n^2)$).
- **Master Theorem:** non si applica a $T(n-1)$ né se manca il gap polinomiale $\varepsilon$ (es. $n/\log n$); nel Caso 3 verifica sempre la regolarità.

---

## 03 — Confini Inferiori, Esponenziale Veloce e Programmazione Dinamica

> **Tesi:** Dimostrare lower bound con alberi di decisione e abbattere costi esponenziali con dimezzamento (`fastExp`) o Programmazione Dinamica (DP).

### 1. Mappa visiva

```text
LOWER BOUND ORDINAMENTO PER CONFRONTI ⚡
└── Albero decisione: foglie ≥ n! permutazioni ──▶ altezza h ≥ log₂(n!) = Ω(n log n)
    └── Counting Sort O(n+k) non lo viola: usa chiavi come indici, nessun confronto

PROGRAMMAZIONE DINAMICA (Sottostruttura ottimale + Sottoproblemi sovrapposti) ⚡
├── Top-down  (Memoization) : ricorsivo + cache, calcola solo i sottoproblemi necessari
└── Bottom-up (Tabella)     : iterativo dai casi base (es. LCS: matrice c[i,j] + frecce b[i,j])
```

### 2. Formule chiave

| Problema | Ricorrenza / Invariante | Costo |
|---|---|---|
| **`slowExp` vs `fastExp`** | $2T(n/2)+1$ vs $T(n/2)+1$ | $O(n)$ vs $O(\log n)$ |
| **`fastExp` iterativo** | Inv: $x^n = y^k \cdot z$ ⚡ | $O(\log n)$ |
| **LCS ($c[i,j]$)** | $0$ se $i=0\lor j=0$; $c[i-1,j-1]+1$ se $x_i=y_j$; $\max(c[i-1,j], c[i,j-1])$ | $\Theta(mn)$ |

### 3. Trappole d'esame

- **`slowExp`:** fare 2 chiamate identiche a `exp(x, n/2)` lo riporta a $O(n)$, non $O(\log n)$.
- **Divide et Impera ≠ DP:** Divide et Impera = sottoproblemi indipendenti; DP = sottoproblemi ripetuti.
- **Fast-Jack:** non dimenticare `return max(m, p)` fuori dal ciclo (se l'array termina con una sequenza valida).

---

## 04 — Array Dinamici, Liste, Pile e Code

> **Tesi:** Scegliere tra accesso diretto (array + analisi ammortizzata) e flessibilità strutturale (liste), realizzando pile (LIFO) e code (FIFO) in $O(1)$.

### 1. Mappa visiva

```text
ARRAY DINAMICO (Analisi ammortizzata ≠ caso medio) ⚡
├── Espansione  : raddoppia M ──▶ 2M  ⇒ m insert costano < 3m ⇒ O(1) ammortizzato
└── Contrazione : dimezza quando N = M/4 (MAI a M/2: evita thrashing insert/delete!)

STRUTTURE LINEARI
├── Liste     : cons/head/tail O(1) · Mergesort su liste (split lento/veloce + merge in-place) = O(n log n)
├── Pila LIFO : Push / Pop / Top O(1) · errori: underflow / overflow
└── Coda FIFO : Array circolare (i+1) mod dim (max dim-1 elem) | Lista con front + rear (tutto O(1))
```

### 2. Trappole d'esame

- **`REVERSE-REC`:** dimenticare `L.next <- nil` crea un ciclo infinito tra i primi due nodi.
- **`SLOW-REVERSE`:** usare `APPEND` in ricorsione costa $O(n^2)$; con accumulatore o 3 puntatori è $O(n)$.
- **Coda su lista senza `rear`:** `Enqueue` degrada da $O(1)$ a $O(n)$.
- **Coda circolare:** riempire tutte le `dim` celle rende indistinguibile coda piena e coda vuota.

---

## 05 — Tabelle Hash

> **Tesi:** Implementare dizionari (`Insert`, `Search`, `Delete`) in $O(1)$ medio e spazio $O(m \ll |U|)$ gestendo le collisioni.

### 1. Mappa visiva

```text
FUNZIONE HASH h: U ──▶ {0..m-1} (uniformità semplice)
├── Divisione       : k mod m  (m primo, MAI 2ᵖ!)
└── Moltiplicazione : ⌊m(kA mod 1)⌋  (A = (√5 - 1) / 2)

GESTIONE COLLISIONI (fattore di carico α = n/m)
├── Concatenamento (liste di trabocco) : medio Θ(1+α) (O(1) se m=Θ(n)), peggio Θ(n)
└── Indirizzamento aperto (α ≤ 1)      : ispezione h(k,i) deve essere permutazione di {0..m-1}
    ├── Lineare    : (h'(k) + i) mod m                ──▶ addensamento primario
    ├── Quadratica : (h'(k) + c₁i + c₂i²) mod m       ──▶ addensamento secondario
    └── Doppio hash: (h₁(k) + i·h₂(k)) mod m          ──▶ elimina entrambi ⚡
```

### 2. Costi attesi (Indirizzamento aperto)

- **Ricerca fallita:** $\le \frac{1}{1-\alpha}$ (con $\alpha=0.5 \to \le 2$; con $\alpha=0.9 \to \le 10$).
- **Ricerca riuscita:** $\le \frac{1}{\alpha}\ln\frac{1}{1-\alpha}$.

### 3. Trappole d'esame

- **Cancellazione in indirizzamento aperto:** mai mettere `nil` (spezza la sequenza di ispezione) → marca la cella come `deleted`.
- **$m = 2^p$ nella divisione:** usa solo i $p$ bit meno significativi della chiave → collisioni massive.
- **Scelta:** molte cancellazioni o $\alpha > 1$ → concatenamento; poca memoria / cache → aperto con doppio hashing e $\alpha \le 0.8$.

---

## 06 — Alberi e BST

> **Tesi:** Visitare alberi in $O(n)$ (DFS/BFS) e mantenere insiemi ordinati dinamici con BST in tempo proporzionale all'altezza $O(h)$.

### 1. Mappa visiva

```text
VISITE ALBERO O(n)
├── DFS : ricorsiva o Pila (profondità)
└── BFS : Coda (per livelli — unica differenza con DFS iterativa: Pila ≠ Coda ⚡)

BST (sottoalbero sx < key < sottoalbero dx) — tutte le op. in O(h)
├── Search / Min (sempre sx) / Max (sempre dx) / Insert (sempre foglia)
├── Tree-Succ(N) ⚡   : se N.right ≠ nil ──▶ Tree-Min(N.right); else risali al primo avo sinistro
├── Tree-Delete(Z) ⚡ : 1. Foglia (azzera) · 2. 1 figlio (sale) · 3. 2 figli (copia Tree-Succ(Z) e cancella succ)
└── Visite BST        : In-order ──▶ chiavi ordinate O(n) (con Cons all'indietro!) · Pre-order ──▶ serializza
```

### 2. Trappole d'esame

- **`Tree-Inorder` con `Append`:** degrada a $O(n^2)$ su alberi degeneri a sinistra; costruisci la lista all'indietro con `Cons` ($O(n)$).
- **Caso 3 `Delete`:** il successore non ha mai figlio sinistro, quindi la sua cancellazione ricade subito nei casi 1 o 2.
- **Chiavi già ordinate in BST:** albero degenere ($h = n-1$, costo $O(n)$) → servono alberi bilanciati (R-N).

---

## 07 — Alberi Rosso-Neri

> **Tesi:** Aggiungere 1 bit di colore e 3 proprietà ai BST per garantire $h \le 2\log_2(n+1)$ e tutte le operazioni in $O(\log n)$ nel caso peggiore.

### 1. Mappa visiva

```text
3 PROPRIETÀ R-N ⚡
├── 1. Nero    : radice e foglie NIL sono nere
├── 2. Rosso   : nodo rosso ha entrambi i figli neri (mai 2 rossi consecutivi)
└── 3. Cammino : stessa altezza nera bh(x) su ogni cammino da x a NIL (escluso x!)

ALTEZZA: n_x ≥ 2^(bh(x)) - 1  ∧  bh(T) ≥ h/2  ══▶  h ≤ 2 log₂(n + 1) ⚡

INSERIMENTO (foglia ROSSA; guarda zio u, con padre p figlio sx)
├── Caso 1 (u rosso)          : p,u ──▶ neri · nonno g ──▶ rosso · risali a g
├── Caso 2 (u nero, x sx)     : p ──▶ nero · g ──▶ rosso · Right-Rotate(g) ──▶ FINE (≤ 2 rotaz.)
└── Caso 3 (u nero, x dx)     : Left-Rotate(p) ──▶ riconduce a Caso 2

CANCELLAZIONE (u eliminato, figlio v; se u,v neri ──▶ deficit nero, guarda fratello s)
├── 3.1 (s rosso)                 : p rosso, s nero, Left-Rotate(p) ──▶ 3.2/3.3/3.4
├── 3.2 (s nero, 2 figli neri)    : s rosso, deficit sale a p
├── 3.3 (s nero, interno sx rosso): s rosso, sx nero, Right-Rotate(s) ──▶ 3.4
└── 3.4 (s nero, esterno dx rosso): s=col(p), p e dx neri, Left-Rotate(p) ──▶ FINE (≤ 3 rotaz.)
```

### 2. Trappole d'esame

- **`bh(x)`:** **esclude `x`** e **include le foglie `NIL` nere**.
- **Radice nera:** dopo il Caso 1 di inserimento, ricordati di forzare la radice a nero.
- **Casi simmetrici:** se `p` (o `v`) è figlio destro, scambia `left ↔ right` in tutte le rotazioni.

---

## 08 — Code di Priorità e Heap

> **Tesi:** Albero binario quasi completo memorizzato in array `H[1..n]` senza puntatori: implementa code di priorità e `Heapsort` ($O(n\log n)$ in-place).

### 1. Mappa visiva

```text
MAX-HEAP SU ARRAY H[1..n] (key(padre) ≥ key(figli)) ⚡
├── Indici : Radice H[1] · Parent(i)=⌊i/2⌋ · Left(i)=2i · Right(i)=2i+1
└── Foglie : H[⌊n/2⌋+1 .. n]

OPERAZIONI
├── Maximum      : H[1] ──▶ O(1)
├── Insert(x)    : metti in H[++size] ──▶ risali verso padre ──▶ O(log n)
├── ExtractMax   : sposta H[size--] in H[1] ──▶ Heapify(H, 1) (scende) ──▶ O(log n)
├── BuildHeap ⚡ : Heapify(V, i) per i = ⌊n/2⌋ downto 1 ──▶ O(n) (NON O(n log n)!)
└── Heapsort     : BuildHeap ──▶ ciclo n..2: swap(V[1],V[i]), size--, Heapify(V,1) ──▶ O(n log n) in-place
```

### 2. Trappole d'esame

- **`BuildHeap` è $O(n)$:** $\sum_h \frac{n}{2^h} O(h) = O(n)$; dire $O(n\log n)$ è solo la stima grezza.
- **Ordine `BuildHeap`:** scorrere `⌊n/2⌋ downto 1` (dal basso verso l'alto), mai `1..⌊n/2⌋`.
- **`Heapsort`:** decrementa `HeapSize--` **prima** di chiamare `Heapify(V, 1)`, altrimenti rimetti il max nell'heap.
- **Heap ≠ BST:** cercare una chiave arbitraria in un Heap costa $O(n)$.

---

## 09 — Grafi, Visite, Topological Sort e Kosaraju

> **Tesi:** BFS trova cammini minimi non pesati; DFS temporizzata classifica archi, rileva cicli, ordina DAG e trova componenti fortemente connesse.

### 1. Mappa visiva

```text
RAPPRESENTAZIONI G=(V,E)
├── Matrice adiacenza : spazio Θ(|V|²) · test arco O(1) (grafi densi)
└── Liste adiacenza   : spazio Θ(|V|+|E|) · scorri vicini O(deg) (grafi sparsi)

VISITE Θ(|V|+|E|) — colori: bianco (non visto), grigio (in corso), nero (finito)
├── BFS (Coda) : per livelli ──▶ cammini minimi non pesati δ(s,v)
└── DFS (Pila) : tempi scoperta u.d (grigio) e fine u.f (nero) ──▶ Teorema parentesi + Cammino bianco
    ├── Archi (u,v) : Albero (v bianco) · Indietro (v grigio ⇔ CICLO ⚡) · Avanti (v nero disc.) · Trasv. (v nero altro)
    ├── Top-Sort    : solo su DAG · inserisci u IN TESTA a L quando finisce (u.f decrescente)
    └── Kosaraju ⚡ : DFS(G) per f ──▶ calcola Gᵀ ──▶ DFS(Gᵀ) in ordine DECRESCENTE di f ──▶ alberi = SCC
```

### 2. Trappole d'esame

- **Avanti ≠ Trasversale:** entrambi puntano a un nodo **nero**, ma solo l'arco in avanti va a un discendente ($u.d < v.d$).
- **Kosaraju:** la seconda DFS su $G^T$ va fatta in ordine **decrescente** dei tempi di fine `f` di $G$.

---

## 10 — Algoritmi Greedy, MST e Dijkstra

> **Tesi:** Risolvere MST (Kruskal, Prim via teorema del taglio) e cammini minimi da sorgente singola (Dijkstra con pesi $w \ge 0$).

### 1. Mappa visiva

```text
MST (Albero di Copertura Minimo — Teorema del taglio: arco leggero che attraversa taglio è sicuro ⚡)
├── Kruskal : ordina archi ──▶ aggiungi (u,v) se Find(u) ≠ Find(v) ──▶ Union(u,v)  [O(m log n)]
└── Prim    : cresci 1 albero con min-heap su arco minimo verso l'albero            [O(m log n)]

CAMMINI MINIMI DA SORGENTE s (Relax: se v.d > u.d + w(u,v) aggiorna v.d e v.π)
├── Dijkstra (w ≥ 0 ⚡) : min-heap su v.d ──▶ estrai u, fissa in S, rilassa Adj[u] [O(E log V)]
└── Bellman-Ford (w ∈ ℝ): rilassa tutti gli archi |V|-1 volte; rileva cicli neg.   [O(V · E)]
```

### 2. Trappole d'esame

- **Dijkstra con pesi negativi fallisce:** controesempio `(s,u)=3, (s,v)=5, (v,u)=-4` → fissa `u=3` mancando `s→v→u=1`.
- **Unicità MST:** se ci sono archi di ugual peso, possono esistere più MST distinti.

---

## 11 — Laboratorio C

> **Tesi:** Strumenti C (Git, TDD/Unity, Makefile, Doxygen, Sanitizers/Valgrind) e librerie generiche `void*` con vincoli di complessità stretti.

### 1. Mappa visiva

```text
WORKFLOW & DEBUG C
├── TDD (Unity) : Rosso (test fallisce) ──▶ Verde (codice minimo) ──▶ Refactor
├── Makefile    : $< (1° prereq) · $^ (tutti) · $@ (target) | Doxygen: solo in .h
└── Debug       : -Wall -Wextra -Wpedantic -g -O0 -fsanitize=address,undefined  ≠  valgrind (MAI insieme!)

PROGETTI GENERICI (void* + puntatori a funzione)
├── ex1 HybridSort  : QuickSort (n ≥ k) + SelectionSort (n < k)
├── ex2 HashTable   : concatenamento generico (put/get/remove O(1) medio)
├── ex3 Union-Find  : Union by Rank + Path Compression ──▶ O(m·α(n)) + HashTable per elem→Node*
└── ex4/5 Grafi/MST : liste adiacenza via HashTable + BFS / Kruskal
```

### 2. Trappole d'esame

- **Aritmetica `void*`:** usa sempre `(char *)base + i * elem_size`, mai `base + i`.
- **4 bug classici in C:** aritmetica `void*`, off-by-one `i <= n`, underflow `size_t` (controlla `j > 0` prima di `j - 1`), `swap` parziale invece di `elem_size` byte.
- **ASan vs Valgrind:** mai lanciare `valgrind` su un binario compilato con `-fsanitize=address`.

---

## 12 — Ricettario Operativo d'Esame (10 Tipologie)

> **Uso:** Procedura rapida + trappola per le 10 tipologie dell'eserciziario ufficiale.

| # | Tipologia | Procedura secca | Trappola |
|---|---|---|---|
| **1** | **Invarianti** (`Square`, `Horner`, `Bubble`) | Stato calcolato → Init → Mantenimento → $\text{Inv}\land\lnot G \Rightarrow \text{Post}$ | `Bubble-Sort` ha **2** invarianti annidati |
| **2** | **Asintotica** ($O, \Omega, \Theta, o$) | Esibisci $c, n_0$ oppure $\lim f/g$ (de l'Hôpital); cerca controesempi | $2^{n+1} \in O(2^n)$, ma $2^{2n} = 4^n \notin O(2^n)$ |
| **3** | **Ordinamenti quadratici** ($C, S$) | Insertion: meglio $C=n-1$, peggio $n(n+1)/2-1$; Selection: $C=n(n-1)/2, S=3(n-1)$ | Scambi ($n-1$) ≠ spostamenti ($3(n-1)$) |
| **4** | **Ricorrenze** | Srotola fino al caso base; per $T(\sqrt{n})+1$ poni $n=2^m \Rightarrow O(\log\log n)$ | Su $T(n,k)=k\cdot T(n,k-1)$ Master non vale |
| **5** | **Analisi & Miglioramento** | Traccia su input piccolo → trova cosa calcola → elimina cicli ridondanti | `Bart`: $\sum \log i = \Theta(n\log n)$ |
| **6** | **Liste** (`Rank`, `OddEven`, `Union`) | Fondo→testa: ricorri prima su `Tail`; `OddEven` restituisce tripla `(Odd, Last, Even)` | Gestisci `Odd = nil` in `OddEven` |
| **7** | **Simulazione Hash** | Calcola $h(k,0)$, se occupata incrementa $i=1,2,\dots$ | Se $h(k,i)$ non è permutazione, fallisce a tabella vuota |
| **8** | **Alberi & BST** (`IsBinSearch`) | Restituisci coppie/triple (`(bool, min, max)`) per evitare $O(n^2)$ | Non basta controllare i figli diretti: `max(sx) < key < min(dx)` |
| **9** | **Heap & Lower Bound BST** | Lower bound: `BuildTree` $o(n\log n)$ + `in-order` $O(n)$ violerebbe $\Omega(n\log n)$ | Estrazione min: scambia sempre col **figlio minore** |
| **10** | **Grafi** (BFS, Bipartito, Cicli, Dijkstra) | Bipartito = BFS 2 colori; Aciclicità = DFS senza archi verso **grigi** | Ripeti BFS su **tutte** le componenti connesse |


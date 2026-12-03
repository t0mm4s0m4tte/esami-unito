# Pacchetto di Allenamento 04 — Simulazione Completa d'Esame (33 Punti)

**Regole di esecuzione**:
- **Tempo massimo**: 90 minuti con timer attivo.
- **Modalità**: carta e penna per tutto il codice C e le dimostrazioni. Zero consultazione degli appunti durante lo svolgimento.
- **Fonti integrate**: Eserciziario Moodle ASD-B A.A. 2026/27, dispense *Alberi completi e semicompleti*, slide *15 - Code di priorità e Heap*, *Union-Find*.

---

## Parte A — Tracce d'Esame (Svolgere prima di guardare la Parte B)

### Esercizio 1 — Asintotica e Confronto di Funzioni (4 punti, ~10 min)
Stabilire se ciascuna delle seguenti affermazioni è **VERA** o **FALSA**, giustificando la risposta tramite la definizione formale ($(c, n_0)$) oppure tramite il calcolo del limite del rapporto $\lim_{n \to \infty} \frac{f(n)}{g(n)}$:

1. $f_1(n) = 4^{n-1} + 3^{n+2} \in \Theta(4^n)$
2. $f_2(n) = \frac{2n^3 + 5n^2 \log_2 n}{n + 4} \in O(n^2)$
3. $f_3(n) = \log_2(n!) + n^2 \in \Theta(n \log n)$
4. $f_4(n) = 2^{\log_2(n^3)} \in \Theta(n^3)$

---

### Esercizio 2 — Equazioni di Ricorrenza e Alberi Binari Completi/Semicompleti (4 punti, ~15 min)
1. **(2 pt)** Risolvere con il metodo di svolgimento (*unfolding*) o dell'albero di ricorsione la seguente equazione di ricorrenza (assumendo $n = 2^k$):
   $$T(1) = d, \qquad T(n) = 2\,T(n/2) + c\,n \log_2 n$$
   Determinare l'ordine di grandezza asintotico esatto $\Theta(\cdot)$ e verificare perché il Teorema Master nella forma base a 3 casi richiede attenzione sul gap polinomiale.
2. **(2 pt)** Sia $T$ un **albero binario semicompleto** (*nearly complete binary tree*, come un Heap binario) con $n$ nodi e altezza $h = \lfloor \log_2 n \rfloor$:
   - Dimostrare che in un albero binario completo di altezza $h$ il numero totale di nodi è $2^{h+1} - 1$ e il numero di foglie è $2^h$.
   - Dimostrare che in un heap di $n$ elementi memorizzato in un array `H[0..n-1]` (indicizzazione 0-based: $left(i) = 2i+1$, $right(i) = 2i+2$), le foglie occupano esattamente le posizioni da $\lfloor n/2 \rfloor$ a $n - 1$.

---

### Esercizio 3 — CodeRunner C: Alberi $k$-ari in rappresentazione Figlio-Fratello (5 punti, ~15 min)
Un albero $k$-ario di interi è rappresentato in C mediante puntatori **primo figlio / fratello successivo** (*first-child / next-sibling*):

```c
typedef struct kTreeVertex {
    int key;
    struct kTreeVertex* child;
    struct kTreeVertex* sibling;
} kTreeVertex;
typedef kTreeVertex* kTree;
```

Scrivere in C la funzione:
```c
int countNodesAtLevel(kTree t, int k);
```
che restituisce il **numero di nodi che si trovano esattamente a profondità (livello) `k`** nell'albero `t` (dove la radice è a livello `0`; se `t == NULL` o `k < 0`, restituisce `0`).
- **Vincolo**: non usare strutture dati ausiliarie (niente code allocate con `malloc`); sfruttare la ricorsione su `child` (che scende di livello: `k - 1`) e `sibling` (che rimane allo stesso livello: `k`!). Indicare la complessità temporale e spaziale nel caso peggiore.

---

### Esercizio 4 — CodeRunner C: Coda di Priorità / Heap (`increaseKey` + `insertHeap`) (4 punti, ~15 min)
Un **Max-Heap** è rappresentato in un array `int H[]` con indice 0-based (`parent(i) = (i - 1) / 2` per $i > 0$), dimensione logica corrente `*hd` e capacità massima `cap`.
Scrivere in C le due funzioni:
```c
int heapIncreaseKey(int H[], int i, int newKey, int hd);
int maxHeapInsert(int H[], int key, int *hd, int cap);
```
- `heapIncreaseKey` aggiorna `H[i] = newKey` (solo se `0 <= i < hd` e `newKey >= H[i]`, altrimenti ritorna `0`), risale verso la radice scambiando col padre finché necessario, e ritorna `1`.
- `maxHeapInsert` inserisce `key` nel Max-Heap (se `*hd < cap`) richiamando `heapIncreaseKey` e incrementando `*hd`, e ritorna `1` (`0` se pieno).

---

### Esercizio 5 — CodeRunner C: Liste Concatenate In-Place (`partitionByPivot`) (4 punti, ~15 min)
Data la definizione standard di lista concatenata semplice:
```c
typedef struct node {
    int info;
    struct node *next;
} node;
typedef node* list;
```
Scrivere in C una funzione **distruttiva (in-place, zero `malloc`)**:
```c
list partitionByPivot(list l, int x);
```
che riordina i nodi della lista `l` in modo che **tutti i nodi con `info < x` precedano tutti i nodi con `info >= x`**, preservando l'ordine relativo originale all'interno di ciascuno dei due gruppi (stabilità), in tempo $\Theta(n)$ e spazio ausiliario $O(1)$.

---

### Esercizio 6 — Analisi di Algoritmo e Ottimizzazione (`Gai`) (6 punti, ~10 min)
Si consideri il seguente algoritmo in pseudocodice che opera su un array $A[0..n-1]$ di interi positivi ($n \ge 1$):

```text
Algoritmo Gai(A, n)
    m <- 0
    for i <- 0 to n - 1 do
        for j <- i to n - 1 do
            s <- 0
            for k <- i to j do
                s <- s + A[k]
            if s % 2 == 0 and (j - i + 1) > m then
                m <- j - i + 1
    return m
```

1. **(2 pt)** Spiegare in una frase precisa **cosa calcola** l'algoritmo `Gai(A, n)` (il risultato matematico, non la traduzione riga per riga).
2. **(2 pt)** Determinare la complessità temporale esatta $\Theta(\cdot)$ di `Gai(A, n)` in funzione di $n$, giustificando la sommatoria.
3. **(2 pt)** Progettare un algoritmo asintoticamente **ottimo in tempo $\Theta(n)$ e spazio $O(1)$** che risolva lo stesso problema (suggerimento: usare la parità delle somme prefisse!).

---

### Esercizio 7 — Grafi, Componenti Connesse e Union-Find (6 punti, ~10 min)
Sia $G = (V, E)$ un grafo non orientato con $\lvert V \rvert = 7$ vertici $\{1, 2, 3, 4, 5, 6, 7\}$ e insieme di archi ordinati per peso crescente:
$$E = [ (1,2,1),\ (3,4,2),\ (5,6,2),\ (2,3,3),\ (1,3,4),\ (4,5,5),\ (6,7,6),\ (2,6,7) ]$$
1. **(3 pt)** Simulare passo-passo l'algoritmo di **Kruskal** utilizzando una struttura **Union-Find** con *unione per rango* (`rank`) e *compressione dei cammini* (`path compression`). Per ogni arco, indicare: `FIND-SET(u)`, `FIND-SET(v)`, se l'arco viene accettato o scartato (perché forma un ciclo), e lo stato dei vettori `parent[]` e `rank[]`.
2. **(3 pt)** Spiegare perché, nell'implementazione C di laboratorio dell'Esercizio 3 (`UnionFindSet` generica su `const void *elem`), è indispensabile affiancare alla foresta di nodi una `HashTable` (`ex2`), e qual è il costo ammortizzato di $m$ operazioni su $n$ elementi.

---
---

## Parte B — Soluzioni Complete, Griglia Punti e Autovalutazione

### Soluzione Esercizio 1 (4 punti: 1 pt per risposta + giustificazione corretta)
1. **VERA**:
   $$\lim_{n \to \infty} \frac{4^{n-1} + 3^{n+2}}{4^n} = \lim_{n \to \infty} \left(\frac{1}{4} + 9 \cdot \left(\frac{3}{4}\right)^n\right) = \frac{1}{4} \in (0, +\infty)$$
   Poiché il limite è una costante strettamente positiva ($1/4$), vale $f_1(n) \in \Theta(4^n)$.
2. **VERA**:
   $$\frac{2n^3 + 5n^2 \log_2 n}{n + 4} \le \frac{2n^3 + 5n^3}{n} = 7n^2 \quad \forall n \ge 1$$
   Più precisamente, il termine dominante al numeratore è $2n^3$ e al denominatore è $n$, quindi $\lim_{n \to \infty} \frac{f_2(n)}{n^2} = 2 \in (0, +\infty)$, da cui $f_2(n) \in \Theta(n^2) \subseteq O(n^2)$.
3. **FALSA**:
   Per l'approssimazione di Stirling, $\log_2(n!) \in \Theta(n \log n)$, ma nella somma $f_3(n) = \log_2(n!) + n^2$ il termine dominante è $n^2$. Infatti:
   $$\lim_{n \to \infty} \frac{\log_2(n!) + n^2}{n \log_2 n} = 1 + \lim_{n \to \infty} \frac{n}{\log_2 n} = +\infty$$
   Quindi $f_3(n) \in \Theta(n^2) \notin \Theta(n \log n)$.
4. **VERA**:
   Per definizione di logaritmo, $2^{\log_2(n^3)} = n^3$ per ogni $n \ge 1$, dunque appartiene banalmente a $\Theta(n^3)$ con $c_1 = c_2 = 1, n_0 = 1$.

---

### Soluzione Esercizio 2 (4 punti)
1. **Svolgimento della ricorrenza (2 pt)**:
   Ad ogni livello $i$ dell'albero di ricorsione ($0 \le i \le \log_2 n - 1$) abbiamo $2^i$ sottoproblemi di taglia $n / 2^i$. Il costo totale del livello $i$ è:
   $$2^i \cdot c \frac{n}{2^i} \log_2\left(\frac{n}{2^i}\right) = c\,n (\log_2 n - i)$$
   Sommando su tutti i $k = \log_2 n$ livelli + il livello delle foglie ($2^k T(1) = d\,n$):
   $$T(n) = d\,n + c\,n \sum_{i=0}^{k-1} (k - i) = d\,n + c\,n \sum_{j=1}^{k} j = d\,n + c\,n \frac{k(k+1)}{2} = \Theta(n \log^2 n)$$
   *Nota sul Master Theorem*: $n^{\log_b a} = n^{\log_2 2} = n^1$, mentre $f(n) = c\,n \log_2 n$ è asintoticamente più grande di $n^1$, ma **non polinomialmente più grande** ($f(n)/n = \log_2 n \notin \Omega(n^\epsilon)$ per alcun $\epsilon > 0$). Pertanto il Caso 3 standard del Master Theorem non si applica (rientra nell'estensione polilogaritmica del Caso 2: $\Theta(n^{\log_b a} \log^{k+1} n) = \Theta(n \log^2 n)$).
2. **Alberi binari completi e posizioni delle foglie nell'Heap (2 pt)**:
   - In un albero binario completo di altezza $h$, il livello $i$ contiene $2^i$ nodi ($0 \le i \le h$). Le foglie sono tutte al livello $h$, quindi sono $2^h$; il totale dei nodi è $\sum_{i=0}^h 2^i = 2^{h+1} - 1$.
   - Nell'array 0-based `H[0..n-1]`, un nodo di indice $i$ è una foglia se e solo se **non ha figlio sinistro**, cioè se:
     $$\text{left}(i) = 2i + 1 \ge n \iff 2i \ge n - 1 \iff i \ge \lfloor n/2 \rfloor$$
     Dunque tutti e soli gli indici $i \in \{\lfloor n/2 \rfloor, \dots, n - 1\}$ sono foglie (e `buildMaxHeap` parte infatti da $\lfloor n/2 \rfloor - 1$ scendendo fino a $0$).

---

### Soluzione Esercizio 3 (5 punti)
```c
int countNodesAtLevel(kTree t, int k) {
    if (t == NULL || k < 0) {
        return 0;
    }
    int count_here = (k == 0) ? 1 : countNodesAtLevel(t->child, k - 1);
    return count_here + countNodesAtLevel(t->sibling, k);
}
```
- **Spiegazione**:
  - Passando a `t->child` si scende di un livello nell'albero $k$-ario originale, quindi la distanza dal livello cercato diventa `k - 1` (e se `k == 0`, `t` stesso è al livello cercato e non serve scendere nei suoi figli!).
  - Passando a `t->sibling` si rimane **allo stesso livello** di `t` (i fratelli condividono lo stesso padre e la stessa profondità), quindi il parametro resta `k`.
- **Complessità**: Tempo $O(n)$ nel caso peggiore (visita al più i nodi fino al livello $k$); Spazio $O(h + d)$ sullo stack di ricorsione (o $O(n)$ nel caso degenere).

---

### Soluzione Esercizio 4 (4 punti)
```c
int heapIncreaseKey(int H[], int i, int newKey, int hd) {
    if (i < 0 || i >= hd || newKey < H[i]) {
        return 0;
    }
    H[i] = newKey;
    while (i > 0) {
        int p = (i - 1) / 2;
        if (H[p] >= H[i]) {
            break;
        }
        int tmp = H[p];
        H[p] = H[i];
        H[i] = tmp;
        i = p;
    }
    return 1;
}

int maxHeapInsert(int H[], int key, int *hd, int cap) {
    if (hd == NULL || *hd >= cap) {
        return 0;
    }
    int i = *hd;
    *hd = i + 1;
    H[i] = key; /* oppure INT_MIN prima di heapIncreaseKey */
    return heapIncreaseKey(H, i, key, *hd);
}
```
- **Complessità**: $O(\log n)$ nel caso peggiore (altezza dell'heap $\lfloor \log_2 n \rfloor$), spazio $O(1)$.

---

### Soluzione Esercizio 5 (4 punti)
```c
list partitionByPivot(list l, int x) {
    list less_head = NULL, less_tail = NULL;
    list geq_head = NULL, geq_tail = NULL;

    while (l != NULL) {
        list next = l->next;
        l->next = NULL;
        if (l->info < x) {
            if (less_head == NULL) {
                less_head = less_tail = l;
            } else {
                less_tail->next = l;
                less_tail = l;
            }
        } else {
            if (geq_head == NULL) {
                geq_head = geq_tail = l;
            } else {
                geq_tail->next = l;
                geq_tail = l;
            }
        }
        l = next;
    }

    if (less_head == NULL) {
        return geq_head;
    }
    less_tail->next = geq_head;
    return less_head;
}
```
- **Punti critici da verificare sul foglio**:
  1. Salvare `list next = l->next;` e azzerare `l->next = NULL;` (oppure azzerare `geq_tail->next = NULL;` a fine ciclo) per **evitare cicli infiniti** in coda!
  2. Gestire il caso `less_head == NULL` (tutti gli elementi sono $\ge x$).

---

### Soluzione Esercizio 6 (6 punti)
1. **Cosa calcola (2 pt)**: `Gai(A, n)` restituisce la **lunghezza massima di un sottoarray contiguo** $A[i..j]$ la cui **somma degli elementi è pari** (oppure $0$ se non esiste alcun sottoarray con somma pari).
2. **Complessità di `Gai` (2 pt)**:
   I tre cicli annidati eseguono $\sum_{i=0}^{n-1} \sum_{j=i}^{n-1} (j - i + 1) = \frac{n(n+1)(n+2)}{6}$ iterazioni in ogni caso (non c'è uscita anticipata). Pertanto il tempo è **$\Theta(n^3)$** in tutti i casi.
3. **Algoritmo ottimo $\Theta(n)$ tempo e $O(1)$ spazio (2 pt)**:
   - **Osservazione chiave**: La somma di un sottoarray $A[i..j]$ è pari se e solo se la somma prefissa $P_j = \sum_{k=0}^j A[k]$ e la somma prefissa $P_{i-1} = \sum_{k=0}^{i-1} A[k]$ (con $P_{-1} = 0$) hanno **la stessa parità** (entrambe pari o entrambe dispari).
   - Se la somma totale $\sum_{k=0}^{n-1} A[k]$ è già pari, la risposta è $n$. Altrimenti (somma totale dispari), basta togliere il prefisso più corto fino al **primo elemento dispari** (indice $f$) oppure il suffisso più corto a partire dall'**ultimo elemento dispari** (indice $l$), ottenendo $\max(n - 1 - f, l)$:
     ```text
     Algoritmo FastGai(A, n)
         sum <- 0
         first_odd <- -1
         last_odd <- -1
         for i <- 0 to n - 1 do
             sum <- sum + A[i]
             if A[i] % 2 != 0 then
                 if first_odd == -1 then
                     first_odd <- i
                 last_odd <- i
         if sum % 2 == 0 then
             return n
         return max(n - 1 - first_odd, last_odd)
     ```
   - Complessità: una sola passata $\implies$ **$\Theta(n)$ tempo** e **$O(1)$ spazio**.

---

### Soluzione Esercizio 7 (6 punti)
1. **Esecuzione Kruskal + Union-Find (3 pt)**:
   - Inizialmente: `parent = [1, 2, 3, 4, 5, 6, 7]`, `rank = [0, 0, 0, 0, 0, 0, 0]`.
   - `(1,2, w=1)`: `find(1)=1`, `find(2)=2` $\neq \implies$ **ACCETTATO**. `union(1,2)`: `parent[2]=1, rank[1]=1`.
   - `(3,4, w=2)`: `find(3)=3`, `find(4)=4` $\neq \implies$ **ACCETTATO**. `union(3,4)`: `parent[4]=3, rank[3]=1`.
   - `(5,6, w=2)`: `find(5)=5`, `find(6)=6` $\neq \implies$ **ACCETTATO**. `union(5,6)`: `parent[6]=5, rank[5]=1`.
   - `(2,3, w=3)`: `find(2)=1` (`rank=1`), `find(3)=3` (`rank=1`) $\neq \implies$ **ACCETTATO**. `union(1,3)`: stesso rango $\to$ `parent[3]=1, rank[1]=2`.
   - `(1,3, w=4)`: `find(1)=1`, `find(3)=1` $== \implies$ **SCARTATO** (ciclo $1-2-3-1$).
   - `(4,5, w=5)`: `find(4)` risale $4 \to 3 \to 1$ e per **path compression** imposta `parent[4]=1`! `find(5)=5` (`rank=1`). Poiché `rank[1]=2 > rank[5]=1`, **ACCETTATO** e `parent[5]=1` (`rank[1]` resta `2`).
   - `(6,7, w=6)`: `find(6)` risale $6 \to 5 \to 1$ e per **path compression** imposta `parent[6]=1`! `find(7)=7` (`rank=0`). **ACCETTATO** e `parent[7]=1` (`rank[1]=2 > rank[7]=0`).
   - `(2,6, w=7)`: `find(2)=1`, `find(6)=1` $== \implies$ **SCARTATO** (MST già completo con $n-1 = 6$ archi, peso totale $1+2+2+3+5+6 = 19$).
2. **Ruolo della `HashTable` in `ex3` e complessità (3 pt)**:
   - L'API C `ufs_find_set(ufs, elem)` e `ufs_union(ufs, elem1, elem2)` riceve puntatori `const void *elem` ai dati del cliente, non puntatori ai nodi dell'albero della foresta. Senza una `HashTable` che mappa `elem -> Node*` in tempo $O(1)$ medio, cercare il nodo corrispondente a `elem` in una lista o array costerebbe $O(n)$, distruggendo la complessità quasi-costante $\alpha(n)$ delle operazioni Union-Find!
   - Con `HashTable` ($O(1)$ medio) + *Union by Rank* + *Path Compression*, una sequenza di $m$ operazioni su $n$ elementi ha costo totale **$O(m \cdot \alpha(n))$** (tempo medio/ammortizzato quasi-costante per operazione).

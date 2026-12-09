# 11 - Laboratorio (Git, testing/Makefile, Doxygen/debug, HybridSort, Hash, Union-Find-Set / Priority Queue, Grafi)

Fonte: doc Drive "Appunti" (sezione Laboratorio: Lab 01, 02, 03.1, 03.2, 05, 07, 09) + slide Moodle A.A. 2026/27 (`debugging.pdf`, `sorter.zip`, `union-find-handout.pdf`, `esercizio_3.pdf`). Dati utili per domande sul lab/orale e per ricordare le specifiche dei progetti.

## Mappa

Lab 01 Git/GitLab; Lab 02 Unit testing (TDD, Unity) e Makefile; Lab 03.1 Doxygen, compilazione con Sanitizers e debugging (`gdb`/Valgrind); Lab 03.2 HybridSort (ex1); Lab 05 libreria Hash Table (ex2); Lab 06/07 Esercizio 3 (A.A. 2026/27: libreria Union-Find-Set con compressione dei cammini e unione per rango; A.A. 2025/26: Priority Queue con heap ternario); Lab 09 libreria Grafi con BFS (ex4).

- [Lab 01 - Git](#lab-01---git)
- [Lab 02 - Unit testing e Makefile](#lab-02---unit-testing-e-makefile)
- [Lab 03.1 - Doxygen, Sanitizers e Debugging](#lab-031---doxygen-sanitizers-e-debugging)
- [Lab 03.2 - HybridSort](#lab-032---hybridsort)
- [Lab 05 - Hash table (ex2)](#lab-05---hash-table-ex2)
- [Lab 06 (A.A. 2026/27) - Union-Find-Set (ex3)](#lab-06-aa-202627---union-find-set-ex3)
- [Lab 07 (A.A. 2025/26) - Priority queue con heap ternario (ex3 storico)](#lab-07-aa-202526---priority-queue-con-heap-ternario-ex3-storico)
- [Lab 09 - Grafi sparsi (ex4)](#lab-09---grafi-sparsi-ex4)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## Lab 01 - Git

Git organizza il lavoro in tre aree: la working directory, la staging area (dove si porta ciò che si vuole salvare con `git add`) e il repository (dove si registra con `git commit -m "..."`). Un file può essere untracked oppure tracked, e in quest'ultimo caso unmodified, modified o staged. Il ciclo di lavoro è:
1. `git pull`, sempre prima di cominciare, per partire dall'ultima versione remota;
2. modifica;
3. `git add`;
4. `git commit`;
5. `git push`.

I comandi principali sono `git clone <url>`, `git status`, `git add f`, `git commit -m`, `git log`, `git pull` e `git push`. Per i branch: `git branch <n>` crea, `git checkout <n>` passa al branch, `git merge <n>` (da main) fonde il branch. Il file `.gitignore` (per esempio `out/*.a`, `*.txt`) va committato.

## Lab 02 - Unit testing e Makefile

I test di unità devono essere **automatici, focalizzati e indipendenti**. Si procede bottom-up, testando prima le unità usate dalle altre; non si usano globali non costanti condivise tra test, e per verificare più unità insieme si scrivono integration test. Il **TDD** impone un ciclo in tre fasi:
1. **Rosso**: scrivere un test che fallisce;
2. **Verde**: scrivere il codice minimo che lo fa passare;
3. **Refactor**.

La regola è che non si scrive codice senza un test che lo richiede.

In C si usa **Unity**: ci sono `setUp()` e `tearDown()`, le funzioni `test_*`, un `main` con `UNITY_BEGIN()`, `RUN_TEST(f)` e `UNITY_END()`, e le macro `TEST_ASSERT_*(atteso, ottenuto)`. Il caso di studio è SortedArray: create, is_empty, size, add (mantiene l'ordine con una funzione di confronto fornita dall'utente), get(i), free; si estende con il ridimensionamento a raddoppio.

Il **Makefile** automatizza la compilazione. Ha variabili (CC, CFLAGS, SRC_DIR, BUILD_DIR, usate con `$(VAR)`), target (`all` è il predefinito, poi `clean`) e regole: la compilazione è `$(BUILD_DIR)/%.o: $(SRC_DIR)/%.c` con `$(CC) $(CFLAGS) -c $< -o $@`, mentre il linking usa `$^` (tutti i prerequisiti) e `$@` (il target). Il flusso tipico è `make clean`, `make`, `./bin/tests`.

## Lab 03.1 - Doxygen, Sanitizers e Debugging

Doxygen genera la documentazione dai commenti: si crea la configurazione con `doxygen -g Doxyfile` e la si esegue con `doxygen Doxyfile`. Le impostazioni usate sono INPUT ./src ./include, FILE_PATTERNS *.h *.c, RECURSIVE YES, EXCLUDE ./test, OUTPUT_DIRECTORY ./docs, GENERATE_HTML YES, GENERATE_LATEX NO, EXTRACT_ALL YES, EXTRACT_STATIC NO. I commenti validi sono `/** ... */`, `/*! ... */`, `/**< ... */` (per il membro che precede), `///` e `//!`, con i tag `@brief`, `@param nome` e `@return`; i commenti Doxygen si scrivono solo negli **header (.h)**.

### Compilazione difensiva, Sanitizers e strumenti di Debug (`debugging.pdf`, A.A. 2026/27)

Le slide di Audrito/Drago sulla compilazione e il debugging in C introducono:
1. **Fasi di build**: Precompilazione (espansione macro `#include`/`#define`) $\to$ Compilazione (`.c` $\to$ `.o`, verifica tipi e sintassi) $\to$ Linking (unione `.o` e librerie in eseguibile).
2. **Flag GCC fondamentali per il debug**:
   - `-Wall -Wextra -Wpedantic`: attivano tutti i warning standard e pedanti (variabili non inizializzate, conversioni implicite, confronti signed/unsigned);
   - `-g -O0`: includono i simboli di debug DWARF e disabilitano le ottimizzazioni del compilatore (così l'esecuzione in `gdb` segue esattamente le righe del sorgente);
   - `-fsanitize=address,undefined` (**ASan + UBSan**): strumentano il binario per intercettare a runtime out-of-bounds su heap/stack/globali, use-after-free, double-free, memory leak e undefined behavior (overflow interi signed, dereferenziazione `NULL`, shift invalidi).
3. **Esercitazione `sorter.zip` (4 bug nell'Insertion Sort generico)**:
   - Nel file `src/sorter.c` fornito su Moodle (`insertion_sort(void *base, size_t n_elem, size_t elem_size, CompareFunc compare)` con `swap`), l'ispezione con warning, ASan e debugger evidenzia i bug classici:
     1. **Aritmetica su `void*` errata**: in C standard `base + i` non scala per `elem_size` (o è illegale con `-Wpedantic`); bisogna castare a `(char *)base + i * elem_size` (o `(uint8_t *)`).
     2. **Off-by-one nei limiti del ciclo esterno**: `for (size_t i = 1; i <= n_elem; ++i)` accede fuori dall'array all'indice `n_elem` (intercettato da AddressSanitizer come *heap/stack-buffer-overflow*); la condizione corretta è `i < n_elem` (e se `n_elem == 0` bisogna evitare underflow di `size_t`).
     3. **Underflow su indice `size_t` / ordine del ciclo interno**: se `j` parte da `i` e scende, il controllo `j > 0` va posto **prima** dell'accesso a `j - 1`, e lo scambio avviene tra `j` e `j - 1` finché `compare(elem(j), elem(j-1)) < 0`.
     4. **Swap byte-per-byte di dimensione `elem_size`**: `swap(void *a, void *b, size_t size)` non può copiare un singolo `char` o un `void*` fisso, ma deve scambiare tutti i `size` byte (con un ciclo su `unsigned char` o un buffer temporaneo con `memcpy`).
4. **Comandi `gdb` e `Valgrind`**:
   - `gdb ./bin/main`: `break <funzione|file:riga>`, `run <args>`, `next` (Step Over), `step` (Step Into), `finish` (Step Out), `print <expr>`, `backtrace` (`bt`), `info locals`.
   - `valgrind --leak-check=full --track-origins=yes ./bin/main`: individua letture/scritture invalide e blocchi allocati con `malloc` non liberati con `free` (nota: Valgrind si usa **senza** `-fsanitize=address`, perché sono mutualmente esclusivi).

## Lab 03.2 - HybridSort

L'idea di HybridSort è combinare due ordinamenti sfruttando il punto debole di ciascuno. Il **QuickSort** è veloce in media ($O(n \log n)$) ma ha overhead ricorsivo e rischia $O(n^2)$ con un pivot sfortunato; il **SelectionSort** è sempre $O(n^2)$ ma ha overhead minimo e quindi conviene su array piccoli. Così, se la partizione ha dimensione $n \ge k$ si usa QuickSort, se $n \lt  k$ SelectionSort. La soglia **k va determinata sperimentalmente**, perché dipende da CPU, cache, compilatore e dati: se è troppo bassa il beneficio è nullo, se è troppo alta si tende a $O(n^2)$.

Il QuickSort usa la PARTITION di Lomuto: `x=A[r]; i=p-1; for j=p..r-1 if A[j]<=x {i++; swap A[i],A[j]}; swap A[i+1],A[r]; return i+1`. QUICKSORT(A,p,r) è: if p<r: q=PARTITION; QUICKSORT(A,p,q-1); QUICKSORT(A,q+1,r). Costo medio $O(n \log n)$, peggiore $O(n^2)$. Le ottimizzazioni possibili sono il pivot casuale o la mediana di tre e il partizionamento a tre vie (per i duplicati).

La firma richiesta è `void hybridsort(void *base, size_t nitems, size_t size, size_t k, int (*compar)(const void*, const void*))`. Il caso d'uso è il file `records.bin`, con **20 milioni di record da 36 byte** (id u64 ai byte 0-7, field1 float ai byte 8-11, field2 i64 ai byte 12-19, field3 stringa di 16 caratteri ai byte 20-35), da ordinare con `sort_records(infile, outfile, field, k)`. I test devono coprire le funzioni ausiliarie, tutti i tipi (void*), array vuoti e piccoli, vari valori di k e i casi limite (ordinati, inversi, duplicati).

## Lab 05 - Hash table (ex2)

Si implementa una tavola hash generica (void*) con **concatenamento**. L'API (hash_table.h) ha 8 funzioni:
- `hash_table_create(f1 confronto: 0 se diversi, !=0 se uguali; f2 hash)`
- `put` (aggiorna se la chiave è presente)
- `get` (NULL se assente)
- `contains_key`
- `remove` (nessun effetto se assente)
- `size`
- `keyset` (array allocato, ordine arbitrario, il chiamante lo dealloca)
- `free` (non libera chiavi né valori)

L'applicazione è `main_ex2 <input_file> <min_length>`, che trova la parola (solo alfabetica, case-insensitive) più frequente in `iliade.txt` con lunghezza minima data. L'uso di un LLM è obbligatorio da documentare, e **put/get/remove devono essere** $O(1)$ in media, altrimenti la consegna è invalida. La consegna richiede la cartella `ex2`, con `make all` che produce `ex2/bin/main_ex2` e `test_ex2` (test senza parametri, exit code 0 = OK); Unity è incluso; non vanno committati iliade.txt, zip e binari.

## Lab 06 (A.A. 2026/27) - Union-Find-Set (ex3)

Fonte: `union-find-handout.pdf` (Drago) ed `esercizio_3.pdf` (Polato, Lab 6 A.A. 2026/27). Nell'A.A. 2026/27 l'**Esercizio 3 (`ex3`)** del laboratorio richiede l'implementazione di una libreria generica **Union-Find-Set (Disjoint-Set Forest)** con le due euristiche ottimali e una suite completa di unit test con Unity.

### 1. Struttura dati ed Euristiche (`union-find-handout.pdf`)
Una struttura **Union-Find** mantiene una collezione di insiemi dinamici disgiunti $\mathcal{S} = \{S_1, S_2, \dots, S_k\}$, ciascuno identificato da un **rappresentante** (la radice dell'albero nella foresta di insiemi disgiunti). Ogni nodo $x$ mantiene il puntatore al padre `x.parent` (con `x.parent == x` se $x$ è radice) e il rango `x.rank` (limite superiore all'altezza del sottoalbero di $x$):

1. **`MAKE-SET(x)`**: crea un nuovo insieme singoletto $\{x\}$ con `x.parent = x` e `x.rank = 0` — costo $O(1)$.
2. **`FIND-SET(x)` con Compressione dei Cammini (*Path Compression*)**:
   - Risale fino alla radice e aggancia **direttamente alla radice** tutti i nodi attraversati lungo il cammino:
     ```c
     if (x->parent != x)
         x->parent = find_set(x->parent);
     return x->parent;
     ```
   - Non modifica i ranghi (`rank`).
3. **`UNION(x, y)` con Unione per Rango (*Union by Rank*)**:
   - Trova le radici $r_x = \text{FIND-SET}(x)$ e $r_y = \text{FIND-SET}(y)$. Se $r_x == r_y$, sono già nello stesso insieme.
   - Altrimenti collega la radice con **rango minore** come figlia della radice con **rango maggiore**:
     - se `r_x.rank > r_y.rank`: `r_y.parent = r_x`;
     - se `r_x.rank < r_y.rank`: `r_x.parent = r_y`;
     - se `r_x.rank == r_y.rank`: `r_y.parent = r_x` e incrementa `r_x.rank++`.
4. **Complessità ammortizzata (Teorema di Tarjan)**: combinando *Union by Rank* e *Path Compression*, una sequenza di $m$ operazioni (`MAKE-SET`, `FIND-SET`, `UNION`) su $n$ elementi richiede tempo totale:
   $$O(m \cdot \alpha(n))$$
   dove $\alpha(n)$ è l'inversa della funzione di Ackermann ($\alpha(n) \le 4$ per qualunque $n$ fisicamente rappresentabile, quindi **quasi-costante $O(1)$ ammortizzato** per operazione).

### 2. Specifica API C di `ex3` (`esercizio_3.pdf`)
- **Indirizzamento tramite `HashTable` (`ex2`)**: poiché l'API riceve puntatori generici `const void *elem` (valori utente) e non puntatori diretti ai nodi dell'albero, la struttura `UnionFindSet` deve usare internamente la **`HashTable` dell'Esercizio 2** per mappare ogni valore `elem` al corrispondente nodo interno `Node*` (`elem`, `parent`, `rank`) in tempo $O(1)$ medio!
- **Funzioni richieste nell'header `union_find_set.h`**:
  - `UnionFindSet *ufs_create(int (*f1)(const void *, const void *), unsigned long (*f2)(const void *))`: crea una struttura vuota (ritorna `NULL` se `f1 == NULL` o `f2 == NULL`);
  - `int ufs_make_set(UnionFindSet *ufs, const void *elem)`: crea l'insieme $\{elem\}$; se `elem` è già presente non modifica la struttura (ritorna codice d'esito/errore secondo specifica header);
  - `const void *ufs_find_set(UnionFindSet *ufs, const void *elem)`: restituisce il puntatore all'elemento rappresentante dell'insieme che contiene `elem` (applicando *path compression*), oppure `NULL` se `ufs == NULL`, `elem == NULL` o `elem` non appartiene a nessun insieme;
  - `int ufs_union(UnionFindSet *ufs, const void *elem1, const void *elem2)`: fonde gli insiemi contenenti `elem1` ed `elem2` tramite *union by rank*;
  - `void ufs_free(UnionFindSet *ufs)`: libera la memoria allocata dalla struttura e dai nodi interni (senza liberare gli elementi passati dall'utente).
- **Valutazione automatica della Test Suite (`test_ex3`)**:
  - La correzione automatica esegue il binario `test_ex3` dello studente contro **13 implementazioni** del docente: **9 difettose** (che violano casi limite su `NULL`, duplicati in `make_set`, elementi inesistenti in `find_set`/`union`, o complessità non quasi-costante) e **4 corrette**.
  - `test_ex3` deve terminare con exit code `!= 0` su tutte le 9 implementazioni difettose e `0` su tutte le 4 implementazioni corrette, entro il timeout (test di performance obbligatorio su $N \ge 10^5$ operazioni per bocciare implementazioni $O(n)$ prive di hash table o path compression!).

## Lab 07 (A.A. 2025/26) - Priority queue con heap ternario (ex3 storico)

La coda di priorità è un **max-heap ternario**: ogni nodo ha fino a 3 figli (left, mid, right) con $\text{node}(i) \ge$ figli. Tutte le operazioni devono essere **sub-lineari**, anche `contains` e `remove`; per questo serve una **hash table ausiliaria** che mappa ogni elemento alla sua posizione nell'array, altrimenti trovare un elemento costerebbe $O(n)$. Esempio con inserimenti A2,B3,C5,D1,E2,F3,G4,H5: la radice è C(5) con figli H(5), G(4), B(3).

L'API (priority_queue.h) comprende `create(f1 confronto, f2 hash)`, `push`, `contains`, `top`, `pop`, `remove`, `size` e `free`. L'applicazione è una simulazione di uno scheduler **non preemptive** con priorità, che legge `tasks.csv` (ID, Start, Length, Priority; già ordinato per Start; priorità maggiore = più urgente). A ogni istante t la simulazione:
1. accoda i task con $\text{Start}\le t$;
2. se l'esecutore è libero estrae il massimo e fa t += Length;
3. se è libero e la coda è vuota passa a t+1.

Si termina quando tutti i task sono processati. Gli eseguibili sono `main_ex3 <in> <out>` e `test_ex3`, nella cartella `ex3`.

## Lab 09 - Grafi sparsi (ex4)

I grafi sparsi si rappresentano con **liste di adiacenza indicizzate da una tavola hash** (riuso di ex2), con spazio $O(\vert V\vert +\vert E\vert )$. `struct graph` contiene la hash, i flag labelled e directed; `struct edge` contiene source, dest e label. L'API in graph.h ha complessità richieste precise:
- create/free
- `is_directed`, `is_labelled`, `num_nodes`: $O(1)$
- `num_edges`: $O(n)$
- `add_node`, `contains_node`: $O(1)$
- `remove_node`, `get_nodes`: $O(n)$
- `add_edge`, `contains_edge`, `remove_edge`, `get_label`: $O(1)$
- `get_edges`: $O(n)$
- `num_neighbours`, `get_neighbours`: $O(1)$, assumendo un grafo molto sparso con grado circa costante

La funzione `void** breadth_first_visit(Graph gr, void* start, compare, hash)` restituisce un array di nodi in ordine BFS, o NULL se start è assente. L'applicazione è `main_ex4 <input_file> <city> <output_file>` su `italian_dist_graph.csv` (place1, place2, distanza in metri; archi non diretti), nella cartella `ex4` con target `test_ex4`.

## Cose da saper fare all'esame
- Scritto/orale: l'esame si svolge in due fasi — scritto di teoria (2/3 del voto, piattaforma Moodle Esami) e **orale di laboratorio** (1/3 del voto: discussione orale del progetto in C svolto in gruppo, accessibile dopo il superamento dello scritto; fonte: Moodle, `00_-_Introduzione-2026-27.pdf`, p. 25). All'orale di laboratorio sono quindi centrali TDD, unit test, Makefile, uso di `void*`/puntatori a funzione, complessità richieste per le API (hash $O(1)$ medio, heap $O(\log n)$), soglia $k$ di HybridSort e hash ausiliaria per `remove`/`contains` nell'heap.

## Dubbi
- Il testo completo degli esercizi è su GitLab (il doc dichiara le slide "parziali"); non verificabile qui.


---

## Lab 7 — Esercizio 4: Grafi sparsi (`graph.h`) e Algoritmo di Kruskal (`kruskal.h`) (Turno 3, Drago)

### 1. Libreria Grafi Sparsi (`ex4/bin/test_graph_ex4`)
- **Rappresentazione**: liste di adiacenza indicizzate tramite la **tabella hash dell'Esercizio 2** (i nodi sono puntatori `void *` generici, non indici `0..|V|-1`). Ogni entry mantiene anche il contatore dei vicini per garantire `graph_num_neighbours` in $O(1)$.
- **Grafi orientati/non orientati ed etichettati/non etichettati**:
  - Un arco non orientato $(a,b)$ è memorizzato come due archi diretti $(a,b)$ e $(b,a)$ con la stessa etichetta, ma **contato e restituito una sola volta** in `graph_num_edges` / `graph_get_edges`.
  - Grafo non etichettato: ogni `label` è `NULL`; grafo etichettato: nessuna `label` è `NULL`.
- **Complessità richieste (vincolanti per validità consegna)**:
  - $O(1)$ puro: `graph_create`, `graph_is_directed`, `graph_is_labelled`, `graph_add_node`, `graph_contains_node`, `graph_num_nodes`, `graph_num_neighbours`.
  - $O(1)$ ammortizzato/atteso (grafo sparso + hash table efficiente): `graph_add_edge`, `graph_contains_edge`, `graph_remove_edge`, `graph_get_label`, `graph_get_neighbours`.
  - $O(N)$: `graph_remove_node`, `graph_get_nodes`, `graph_num_edges`, `graph_get_edges`.
- **Unit test (domanda dedicata)**: file unico con `main` (solo `graph.h` + opzionale Unity), exit code $\ne 0$ se un test fallisce; ordine degli array non vincolato; arco non orientato può tornare come $(a,b)$ o $(b,a)$; valutazione su **12 difetti** (0 se fallisce su implementazione corretta).

### 2. Algoritmo di Kruskal (`ex4/bin/test_kruskal_ex4`)
- **Interfaccia**: `Graph kruskal(const Graph gr, int (*compare)(const void *, const void *), unsigned long (*hash)(const void *));`
- **Comportamento**: input `gr` grafo non orientato pesato (etichette `double *`), non necessariamente connesso; restituisce una **nuova `Graph`** (minima foresta ricoprente con $|V| - C$ archi per $C$ componenti connesse), senza modificare `gr`.
- **Dipendenze**: ordina gli archi per peso crescente con **hybridsort (Esercizio 1)** e rileva cicli con **Union-Find-Set (Esercizio 3)** (`find_set(u) != find_set(v)`).
- **Unit test**: file unico con `graph.h`, `kruskal.h` (opzionale Unity); con pesi uguali **ogni** minima foresta ricoprente è valida (non imporre archi specifici); valutazione su **8 difetti**.

---

## Esercizio 5: Minima Foresta Ricoprente tra Località Italiane (`main_ex5`)
- **Dataset**: `italian_dist_graph.csv`, righe `place1,place2,distanza_metri` (nomi con spazi, possibili duplicati invertiti da trattare come unico arco non orientato).
- **Output atteso di riferimento**:
  - `graph: 18640 nodes, 48055 edges`
  - `forest: 18637 edges, weight 89939.913 km` (3 componenti connesse: $18640 - 18637 = 3$).
- **Gestione memoria**: `valgrind ./bin/main_ex5 italian_dist_graph.csv` deve chiudere con **0 leak** (`All heap blocks were freed`), liberando grafo, foresta, nomi delle località e puntatori `double *` delle etichette.

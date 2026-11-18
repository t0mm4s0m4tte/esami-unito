# Pacchetto Allenamento ASD - Sessione 03 `[STIMA]`
## Focus: Alberi Binari, BST, Alberi k-ari (Child/Sibling), Heap e Grafi

> **Istruzioni Operative d'Esame**:
> - Esegui l'intero pacchetto **a mano su carta o editor di testo neutro** senza visualizzare le soluzioni in calce.
> - Tempo totale consigliato: **90 minuti** (33 punti nominali).
> - Al termine confronta il tuo svolgimento con le soluzioni guidate e registra eventuali errori in `errori.md`.

---

## Blocco 1: Alberi n-ari (Child-Sibling) in C (Punti: 6)

Teoria: [06 - Alberi e BST](../appunti/06-alberi-e-bst.md).

Gli alberi con grado arbitrario sono rappresentati con la struttura canonica *primo figlio / fratello destro*:
```c
typedef struct kNode {
    int info;
    struct kNode* child;   // puntatore al primo figlio
    struct kNode* sibling; // puntatore al fratello destro
} KNode;

typedef KNode* kTree;
```

### Esercizio 1.1 — Grado Massimo di un Albero n-ario (3 punti)
Scrivere una funzione C `int maxDegree(kTree root)` che, data la radice di un albero n-ario `root`, calcoli e restituisca il massimo numero di figli (grado massimo) posseduto da un singolo nodo all'interno dell'albero. Se l'albero è vuoto la funzione deve restituire 0. Complessità richiesta: $\mathcal{O}(n)$ dove $n$ è il numero totale di nodi.

### Esercizio 1.2 — Conteggio Nodi a Livello $K$ (3 punti)
Scrivere una funzione C `int countNodesAtLevel(kTree root, int k)` che calcoli quanti nodi si trovano esattamente alla profondità $k$ dell'albero (la radice si trova al livello $k = 0$). Se non vi sono nodi al livello $k$ o $k < 0$, restituire 0. Complessità: $\mathcal{O}(n)$.

---

## Blocco 2: Alberi Binari di Ricerca (BST) in C (Punti: 6)

Teoria: [06 - Alberi e BST](../appunti/06-alberi-e-bst.md#alberi-binari-di-ricerca-bst).

Definizione standard di nodo BST:
```c
typedef struct bstNode {
    int key;
    struct bstNode* left;
    struct bstNode* right;
} BSTNode;

typedef BSTNode* BST;
```

### Esercizio 2.1 — Verifica Proprietà BST (3 punti)
Scrivere una funzione C `int isBST(BST root)` che restituisca 1 se l'albero binario soddisfa rigorosamente la proprietà di ordinamento BST per ogni nodo (tutte le chiavi nel sottoalbero sinistro sono strettamente minori della radice, e tutte quelle nel sottoalbero destro sono strettamente maggiori), oppure 0 altrimenti. L'algoritmo deve operare in tempo $\mathcal{O}(n)$ evitando l'errore classico di verificare solo i figli immediati.

### Esercizio 2.2 — Calcolo del Successore In-Order senza Puntatore al Padre (3 punti)
Scrivere una funzione C `BST findSuccessor(BST root, int targetKey)` che trovi e restituisca il puntatore al nodo che contiene il successore in-order della chiave `targetKey` all'interno del BST `root`. Se la chiave non ha successore (o non è presente), restituire `NULL`. La funzione deve operare in tempo $\mathcal{O}(h)$ dove $h$ è l'altezza dell'albero.

---

## Blocco 3: Heap Binari su Array (Punti: 7)

Teoria: [08 - Code di priorità e heap](../appunti/08-code-di-priorita-heap.md).

Uno heap binario massimo è memorizzato in un vettore C con array posizionale a base 1 (o base 0).
Definizione con base 0: per l'indice $i$:
$$\text{parent}(i) = \lfloor (i - 1) / 2 \rfloor, \quad \text{left}(i) = 2i + 1, \quad \text{right}(i) = 2i + 2$$

```c
typedef struct {
    int* data;
    int size;
    int capacity;
} MaxHeap;
```

### Esercizio 3.1 — `maxHeapify` Ricorsiva e Iterativa (4 punti)
1. Scrivere in C la funzione `void maxHeapify(MaxHeap* h, int i)` che ripristini la proprietà di max-heap a partire dall'indice $i$ assumendo che i sottoalberi sinistro e destro siano già validi max-heap.
2. Dimostrare perché il costo di `maxHeapify` è $\mathcal{O}(\log n)$ nel caso peggiore.

### Esercizio 3.2 — Dimostrazione Costo `buildMaxHeap` (3 punti)
Dato un array disordinato di $n$ elementi:
1. Illustrare l'algoritmo `buildMaxHeap` che costruisce un max-heap in-place chiamando `maxHeapify` a ritroso a partire da $\lfloor n/2 \rfloor - 1$ fino a $0$.
2. Dimostrare formalmente, tramite la sommatoria delle altezze $\sum_{h=0}^{\lfloor \log_2 n \rfloor} \lceil \frac{n}{2^{h+1}} \rceil \mathcal{O}(h)$, che la complessità temporale di `buildMaxHeap` è linearmente delimitata da $\mathcal{O}(n)$ e non $\mathcal{O}(n \log n)$.

---

## Blocco 4: Grafi: Bipartizione e Visite (Punti: 8)

Teoria: [09 - Grafi, visite e ordinamento topologico](../appunti/09-grafi-visite-ordinamento-topologico.md) e [10 - Greedy, MST e Dijkstra](../appunti/10-greedy-mst-dijkstra.md).

Un grafo non orientato $G = (V, E)$ è rappresentato tramite liste di adiacenza:
```c
typedef struct adjNode {
    int dest;
    struct adjNode* next;
} AdjNode;

typedef struct {
    int numVertices;
    AdjNode** adjLists;
} Graph;
```

### Esercizio 4.1 — Rilevamento Grafo Bipartito (Colorazione a 2 Colori via BFS) (5 punti)
Un grafo è bipartito se e solo se non contiene cicli di lunghezza dispari.
Scrivere una funzione in C (o pseudocodice rigoroso a basso livello) `int isBipartite(Graph* G)` che, mediante una visita in ampiezza (BFS), colori i vertici con due colori alternati (0 e 1). Se la procedura incontra un vertice già colorato con lo stesso colore del nodo corrente, rileva un ciclo dispari e restituisce 0 (non bipartito); se l'intera visita termina senza conflitti su tutte le componenti connesse, restituisce 1 (bipartito).
Discutere la complessità temporale e spaziale in funzione di $|V|$ e $|E|$.

### Esercizio 4.2 — Dimostrazione Albero di Copertura Minimo (Taglio e Proprietà del Ciclo) (3 punti)
Sia $G = (V, E, w)$ un grafo connesso e non orientato con pesi reali sugli archi.
1. Formulare formalmente la **Proprietà del Taglio** (*Cut Property*).
2. Dimostrare che se un arco $e \in E$ è l'arco di peso strettamente minore che attraversa un taglio $(S, V \setminus S)$, allora $e$ appartiene necessariamente ad ogni Minimum Spanning Tree (MST) di $G$.

---

## Blocco 5: Teoria e Lower Bound (Punti: 6)

Teoria: [03 - Confini inferiori](../appunti/03-confini-esponenziale-programmazione-dinamica.md).

### Esercizio 5.1 — Lower Bound $\Omega(n \log n)$ per l'Ordinamento per Confronti (6 punti)
1. Definire il modello formale dell'**Albero di Decisione** per un algoritmo di ordinamento basato su confronti tra $n$ elementi distinti.
2. Dimostrare che l'altezza $h$ di tale albero di decisione soddisfa $h \ge \lceil \log_2(n!) \rceil$.
3. Utilizzando l'approssimazione di Stirling $\ln(n!) \approx n \ln n - n$ oppure la disuguaglianza $n! \ge (n/2)^{n/2}$, dimostrare che $h = \Omega(n \log n)$, concludendo che nessun algoritmo di ordinamento basato su confronti può avere complessità nel caso peggiore inferiore a $\Omega(n \log n)$.

---
---

# Soluzioni Guidate e Criteri di Correzione

### Soluzione Blocco 1 (Alberi n-ari in C)

#### 1.1 — maxDegree
```c
int maxDegree(kTree root) {
    if (root == NULL) return 0;

    // Conta i figli diretti del nodo corrente scorrendo la lista sibling del primo figlio
    int currentDegree = 0;
    kTree child = root->child;
    while (child != NULL) {
        currentDegree++;
        child = child->sibling;
    }

    // Ricorsione sui figli e sui fratelli per trovare il massimo nell'albero
    int maxChild = maxDegree(root->child);
    int maxSibling = maxDegree(root->sibling);

    int maxSub = (maxChild > maxSibling) ? maxChild : maxSibling;
    return (currentDegree > maxSub) ? currentDegree : maxSub;
}
```

#### 1.2 — countNodesAtLevel
```c
int countNodesAtLevel(kTree root, int k) {
    if (root == NULL || k < 0) return 0;
    if (k == 0) {
        // La radice è al livello 0; include eventuali fratelli se invocato ricorsivamente
        return 1 + countNodesAtLevel(root->sibling, k);
    }
    // I figli della radice si trovano a livello k - 1
    int inChildren = countNodesAtLevel(root->child, k - 1);
    // I fratelli della radice si trovano allo stesso livello k
    int inSiblings = countNodesAtLevel(root->sibling, k);

    return inChildren + inSiblings;
}
```

---

### Soluzione Blocco 2 (BST in C)

#### 2.1 — isBST con limiti min/max
```c
#include <limits.h>

static int isBSTUtil(BST node, long long minVal, long long maxVal) {
    if (node == NULL) return 1;
    if (node->key <= minVal || node->key >= maxVal) return 0;
    return isBSTUtil(node->left, minVal, node->key) &&
           isBSTUtil(node->right, node->key, maxVal);
}

int isBST(BST root) {
    return isBSTUtil(root, LLONG_MIN, LLONG_MAX);
}
```
*Complessità*: $\mathcal{O}(n)$, visita ogni nodo esattamente una volta propagando il vincolo di validità.

#### 2.2 — findSuccessor senza puntatore al padre
```c
BST findSuccessor(BST root, int targetKey) {
    BST curr = root;
    BST succ = NULL;

    while (curr != NULL) {
        if (targetKey < curr->key) {
            succ = curr; // Possibile candidato successore
            curr = curr->left;
        } else if (targetKey > curr->key) {
            curr = curr->right;
        } else {
            // Trovato il target: se ha sottoalbero destro, il successore è il minimo a destra
            if (curr->right != NULL) {
                BST temp = curr->right;
                while (temp->left != NULL) {
                    temp = temp->left;
                }
                return temp;
            }
            break; // Altrimenti il successore è l'ultimo antenato per cui abbiamo svoltato a sinistra
        }
    }
    return succ;
}
```
*Complessità*: $\mathcal{O}(h)$ dove $h$ è l'altezza dell'albero.

---

### Soluzione Blocco 3 (Heap Binari)

#### 3.1 — maxHeapify
```c
void maxHeapify(MaxHeap* h, int i) {
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;

    if (left < h->size && h->data[left] > h->data[largest])
        largest = left;
    if (right < h->size && h->data[right] > h->data[largest])
        largest = right;

    if (largest != i) {
        int temp = h->data[i];
        h->data[i] = h->data[largest];
        h->data[largest] = temp;
        maxHeapify(h, largest);
    }
}
```
*Dimostrazione costo*: L'albero binario quasi completo ha altezza $h = \lfloor \log_2 n \rfloor$. Ad ogni chiamata ricorsiva, l'elemento scende di un livello lungo l'albero. Il numero massimo di scambi è pari all'altezza del nodo $i$, delimitata superiormente da $\mathcal{O}(\log n)$.

#### 3.2 — Dimostrazione Costo Lineare `buildMaxHeap`
In un heap di $n$ nodi vi sono al più $\lceil n / 2^{h+1} \rceil$ nodi di altezza $h$. Poiché `maxHeapify` su un nodo ad altezza $h$ impiega tempo $\mathcal{O}(h)$, il costo totale è:
$$T(n) = \sum_{h=0}^{\lfloor \log_2 n \rfloor} \left\lceil \frac{n}{2^{h+1}} \right\rceil \mathcal{O}(h) \le \mathcal{O}\left( n \sum_{h=0}^\infty \frac{h}{2^h} \right)$$
Applicando la serie nota $\sum_{h=0}^\infty h x^h = \frac{x}{(1-x)^2}$ con $x = 1/2$:
$$\sum_{h=0}^\infty \frac{h}{2^h} = \frac{1/2}{(1 - 1/2)^2} = \frac{1/2}{1/4} = 2$$
Di conseguenza:
$$T(n) \le \mathcal{O}(n \cdot 2) = \mathcal{O}(n)$$

---

### Soluzione Blocco 4 (Grafi e Bipartizione)

#### 4.1 — isBipartite con BFS
```c
int isBipartite(Graph* G) {
    int n = G->numVertices;
    int* color = (int*)malloc(n * sizeof(int));
    for (int i = 0; i < n; i++) color[i] = -1; // -1: non visitato

    int* queue = (int*)malloc(n * sizeof(int));

    // Per gestire grafi non connessi con più componenti
    for (int start = 0; start < n; start++) {
        if (color[start] == -1) {
            color[start] = 0;
            int head = 0, tail = 0;
            queue[tail++] = start;

            while (head < tail) {
                int u = queue[head++];
                AdjNode* curr = G->adjLists[u];
                while (curr != NULL) {
                    int v = curr->dest;
                    if (color[v] == -1) {
                        color[v] = 1 - color[u]; // Colore alternato
                        queue[tail++] = v;
                    } else if (color[v] == color[u]) {
                        free(color);
                        free(queue);
                        return 0; // Conflitto: ciclo dispari trovato!
                    }
                    curr = curr->next;
                }
            }
        }
    }
    free(color);
    free(queue);
    return 1; // Bipartito
}
```
*Complessità*: Tempo $\mathcal{O}(|V| + |E|)$ (visita ogni vertice e arco una sola volta); Spazio $\mathcal{O}(|V|)$ per il vettore colori e la coda.

#### 4.2 — Dimostrazione Cut Property
Sia $T$ un MST di $G$. Supponiamo per assurdo che $e = (u, v)$ (l'arco di peso minimo che attraversa il taglio $(S, V \setminus S)$ con $u \in S, v \in V \setminus S$) non appartenga a $T$. Poiché $T$ è uno spanning tree, esiste in $T$ un cammino che unisce $u$ e $v$. Tale cammino deve necessariamente attraversare il taglio almeno una volta tramite un arco $e' = (u', v') \ne e$ con $u' \in S$ e $v' \in V \setminus S$.
Sostituendo $e'$ con $e$, otteniamo un nuovo albero $T' = (T \setminus \{e'\}) \cup \{e\}$. Il peso di $T'$ è:
$$w(T') = w(T) - w(e') + w(e)$$
Poiché $e$ è l'arco di peso minimo sul taglio, $w(e) < w(e')$, da cui $w(T') < w(T)$, contraddicendo l'ipotesi che $T$ sia un albero di copertura minimo. Quindi $e \in T$.

---

### Soluzione Blocco 5 (Lower Bound $\Omega(n \log n)$)
1. **Albero di Decisione**: È un albero binario in cui ogni nodo interno rappresenta un confronto $A[i] \le A[j]$ e ogni foglia rappresenta una permutazione ordinata degli elementi. Per ordinare correttamente ogni possibile istanza di $n$ elementi distinti, l'albero deve contenere almeno $n!$ foglie distinte (una per ciascuna possibile permutazione).
2. **Relazione tra foglie e altezza**: Un albero binario di altezza $h$ possiede al più $2^h$ foglie. Poiché le foglie sono almeno $n!$:
   $$2^h \ge (\#\text{foglie}) \ge n! \implies h \ge \log_2(n!)$$
3. **Calcolo asintotico**:
   $$n! \ge \prod_{i=\lceil n/2 \rceil}^n i \ge \left( \frac{n}{2} \right)^{n/2}$$
   Prendendo il logaritmo in base 2:
   $$\log_2(n!) \ge \log_2\left( \left(\frac{n}{2}\right)^{n/2} \right) = \frac{n}{2} \log_2\left(\frac{n}{2}\right) = \frac{n}{2}(\log_2 n - 1) = \Omega(n \log n)$$
   Poiché il tempo di esecuzione nel caso peggiore è pari alla lunghezza del cammino radice-foglia più lungo (ovvero l'altezza $h$), qualsiasi algoritmo di ordinamento basato su confronti richiede $\Omega(n \log n)$ confronti.

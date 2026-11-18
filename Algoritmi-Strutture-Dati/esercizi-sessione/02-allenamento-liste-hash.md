# Pacchetto Allenamento ASD - Sessione 02 `[STIMA]`
## Focus: Liste Collegate in C, Tabelle Hash e Analisi di Algoritmi

> **Istruzioni Operative d'Esame**:
> - Esegui l'intero pacchetto **a mano su carta o editor di testo neutro** senza visualizzare le soluzioni in calce.
> - Tempo totale consigliato: **90 minuti** (33 punti nominali).
> - Al termine confronta il tuo svolgimento con le soluzioni guidate e registra eventuali bug in `errori.md`.

---

## Blocco 1: Notazione Asintotica e Ricorrenze (Punti: 7)

Teoria: [02 - Complessità asintotica e ricorsione](../appunti/02-complessita-asintotica-ricorsione.md).

### Esercizio 1.1 — Abbinamenti Asintotici (4 punti)
Stabilisci per ciascuna delle seguenti 4 affermazioni se è **VERA** o **FALSA**, motivando rigorosamente con il limite del rapporto $\lim_{n \to \infty} \frac{f(n)}{g(n)}$:
1. $3^{2n} + 5n^4 \in \Theta(9^n)$
2. $n \log_2(n^3) \in \mathcal{O}(n \log_2 n)$
3. $\sqrt{n} \log_2(n) \in \Omega(\log_2^3 n)$
4. $2^{\sqrt{\log_2 n}} \in \Omega(n)$

---

### Esercizio 1.2 — Relazione di Ricorrenza con Cambio di Variabile (3 punti)
Si consideri la ricorrenza:
$$T(n) = 2\,T(\sqrt{n}) + \log_2 n, \quad T(2) = 1$$
1. Risolvere la ricorrenza determinando l'ordine asintotico di $T(n)$ in notazione $\Theta$.
2. Mostrare i passaggi mediante la sostituzione di variabile $m = \log_2 n$ e $S(m) = T(2^m)$.

---

## Blocco 2: Codifica in C a Mano — Liste Collegate (Punti: 12)

Teoria: [04 - Array, liste, pile, code](../appunti/04-array-liste-pile-code.md#liste-semplici-nodo-info-next) e [12 - Esercizi svolti](../appunti/12-esercizi-svolti.md#6-liste).

Tutti gli esercizi adottano la definizione ufficiale di lista collegata semplice:
```c
typedef struct node {
    int info;
    struct node* next;
} Node;

typedef Node* list;
```
**Vincolo inderogabile d'esame**: Nessuna allocazione di memoria ausiliaria (`malloc` vietata). Le modifiche alla struttura devono essere eseguite **in-place** riallacciando esclusivamente i puntatori `next`.

### Esercizio 2.1 — Eliminazione Duplicati Consecutivi In-Place (4 punti)
Scrivere una funzione C `list removeDuplicates(list L)` che, data una lista ordinata in modo non decrescente $L$, elimini tutti i nodi duplicati consecutivi deallocando la memoria dei nodi rimossi con `free()` e preservando una sola occorrenza per ciascun valore. La funzione deve restituire la testa della lista aggiornata in tempo $\mathcal{O}(n)$ e spazio ausiliario $\mathcal{O}(1)$.

### Esercizio 2.2 — Fusione Alternata di Due Liste (4 punti)
Scrivere una funzione C `list alternateMerge(list L1, list L2)` che prenda due liste $L_1$ e $L_2$ e ne alterni i nodi in-place: il primo nodo di $L_1$, poi il primo di $L_2$, poi il secondo di $L_1$, il secondo di $L_2$, e così via. Se una lista è più lunga dell'altra, la parte rimanente viene attaccata in coda. La funzione restituisce la testa della nuova lista fusa operando in tempo $\mathcal{O}(|L_1| + |L_2|)$ senza allocare nuovi nodi.

### Esercizio 2.3 — Partizione Dispari-Pari Stabile In-Place (4 punti)
Scrivere una funzione C `list splitOddEven(list L)` che riorganizzi i nodi di $L$ in modo che tutti i nodi con valore `info` dispari precedano tutti i nodi con valore `info` pari, preservando l'ordine relativo originario all'interno di ciascun gruppo (partizione stabile). L'algoritmo deve operare in tempo lineare $\mathcal{O}(n)$ e spazio costante $\mathcal{O}(1)$, senza creare nuovi nodi.

---

## Blocco 3: Tabelle Hash e Ispezione (Punti: 6)

Teoria: [05 - Tabelle hash](../appunti/05-tabelle-hash.md) e [12 - Esercizi svolti](../appunti/12-esercizi-svolti.md#7-tabelle-hash).

### Esercizio 3.1 — Indirizzamento Aperto con Ispezione Lineare e Quadratica (3 punti)
Sia data una tabella hash $T[0..10]$ con capacità $m = 11$ e funzione hash primaria $h(k) = k \bmod 11$.
Si inseriscano ordinatamente le chiavi: $22, 34, 11, 45, 12, 56$.
1. Mostrare lo stato di $T$ ipotizzando **ispezione lineare** con scansione $h(k, i) = (h(k) + i) \bmod 11$.
2. Mostrare lo stato di $T$ ipotizzando **ispezione quadratica** con scansione $h(k, i) = (h(k) + i + 2i^2) \bmod 11$.

### Esercizio 3.2 — Analisi del Fattore di Carico e Cancellazione (3 punti)
1. Spiegare perché nelle tabelle a indirizzamento aperto la cancellazione di un elemento non può limitarsi all'impostazione della cella a `NULL`/`nil`, ma richiede l'uso di un marcatore speciale `DELETED`.
2. Dimostrare perché in una tabella hash a concatenamento con $m$ slot e $n$ elementi, il tempo medio di una ricerca con insuccesso è $\Theta(1 + \alpha)$, dove $\alpha = n/m$ è il fattore di carico.

---

## Blocco 4: Analisi di Algoritmo su Liste e Dimostrazione (Punti: 8)

Teoria: [01 - Fondamenti e correttezza](../appunti/01-fondamenti-correttezza-iterazione.md) e [04 - Array, liste](../appunti/04-array-liste-pile-code.md).

### Esercizio 4.1 — Analisi di Complessità Pseudocodice (4 punti)
Si consideri il seguente algoritmo operante su una lista semplice $L$ di lunghezza $n$:
```text
Foo(L):
  cur = L
  count = 0
  while cur != nil do
    runner = cur.next
    while runner != nil do
      if cur.info == runner.info then
        count = count + 1
      runner = runner.next
    cur = cur.next
  return count
```
1. Spiegare cosa calcola l'algoritmo.
2. Calcolare il numero esatto di confronti effettuati nel caso peggiore in funzione di $n$ e determinare la classe di complessità $\Theta$.
3. Proporre un algoritmo alternativo che risolva il medesimo problema in tempo $\mathcal{O}(n \log n)$ oppure $\mathcal{O}(n)$ medio descrivendone l'idea ad alto livello.

### Esercizio 4.2 — Dimostrazione di Correttezza con Invariante (4 punti)
Si consideri l'algoritmo di inversione in-place di una lista:
```c
list reverse(list L) {
    list prev = NULL;
    list curr = L;
    while (curr != NULL) {
        list next_node = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next_node;
    }
    return prev;
}
```
Formulare formalmente l'invariante di ciclo e dimostrare:
1. Inizializzazione (prima della prima iterazione);
2. Conservazione (dall'iterazione $k$ all'iterazione $k+1$);
3. Terminazione e correttezza (quando il ciclo termina).

---
---

# Soluzioni Guidate e Criteri di Correzione

### Soluzione Blocco 1
- **1.1.1: VERA**. $3^{2n} = (3^2)^n = 9^n$. Poiché $9^n$ domina strettamente $5n^4$, $\lim_{n \to \infty} \frac{9^n + 5n^4}{9^n} = 1 > 0 \implies \Theta(9^n) \subseteq \Omega(9^n)$.
- **1.1.2: VERA**. $n \log_2(n^3) = 3n \log_2 n$. Il rapporto con $n \log_2 n$ è costante pari a 3, dunque è $\Theta(n \log_2 n) \subseteq \mathcal{O}(n \log_2 n)$.
- **1.1.3: VERA**. Posto $n = 2^{2k}$, $\sqrt{n} = 2^k$ e $\log_2 n = 2k$. Il numeratore cresce come $2^k \cdot 2k$, mentre il denominatore è $(2k)^3 = 8k^3$. Poiché un'esponenziale domina qualsiasi polinomio, il limite tende a $+\infty$, per cui è $\Omega(\log_2^3 n)$.
- **1.1.4: FALSA**. Posto $n = 2^k$, $2^{\sqrt{\log_2 n}} = 2^{\sqrt{k}}$, mentre $n = 2^k$. Il rapporto tende a 0 per $k \to \infty$. Non è $\Omega(n)$, bensì $o(n)$.
- **1.2: Ricorrenza con cambio variabile**:
  Posto $n = 2^m \implies m = \log_2 n$. La ricorrenza diventa:
  $$S(m) = T(2^m) = 2\,T(2^{m/2}) + m \implies S(m) = 2\,S(m/2) + m$$
  Per il Master Theorem (Caso 2, con $a=2, b=2 \implies m^{\log_2 2} = m$):
  $$S(m) = \Theta(m \log_2 m)$$
  Sostituendo a ritroso $m = \log_2 n$:
  $$T(n) = \Theta(\log_2 n \cdot \log_2(\log_2 n))$$

---

### Soluzione Blocco 2 (Codifica C a Mano)

#### Soluzione 2.1 — removeDuplicates
```c
list removeDuplicates(list L) {
    if (L == NULL) return NULL;
    list curr = L;
    while (curr->next != NULL) {
        if (curr->info == curr->next->info) {
            list duplicate = curr->next;
            curr->next = duplicate->next;
            free(duplicate); // Deallocazione sicura
        } else {
            curr = curr->next;
        }
    }
    return L;
}
```
*Complessità*: Un solo passaggio della lista, $\mathcal{O}(n)$ tempo, $\mathcal{O}(1)$ spazio ausiliario.

#### Soluzione 2.2 — alternateMerge
```c
list alternateMerge(list L1, list L2) {
    if (L1 == NULL) return L2;
    if (L2 == NULL) return L1;

    list head = L1;
    list curr1 = L1;
    list curr2 = L2;

    while (curr1 != NULL && curr2 != NULL) {
        list next1 = curr1->next;
        list next2 = curr2->next;

        if (next1 != NULL) {
            curr1->next = curr2;
            curr2->next = next1;
        } else {
            curr1->next = curr2;
            break;
        }

        curr1 = next1;
        curr2 = next2;
    }
    return head;
}
```
*Complessità*: $\mathcal{O}(|L_1| + |L_2|)$ tempo, nessun nodo allocato.

#### Soluzione 2.3 — splitOddEven
```c
list splitOddEven(list L) {
    if (L == NULL || L->next == NULL) return L;

    list oddHead = NULL, oddTail = NULL;
    list evenHead = NULL, evenTail = NULL;
    list curr = L;

    while (curr != NULL) {
        list next_node = curr->next;
        curr->next = NULL;

        if (curr->info % 2 != 0) { // Dispari
            if (oddHead == NULL) {
                oddHead = curr;
                oddTail = curr;
            } else {
                oddTail->next = curr;
                oddTail = curr;
            }
        } else { // Pari
            if (evenHead == NULL) {
                evenHead = curr;
                evenTail = curr;
            } else {
                evenTail->next = curr;
                evenTail = curr;
            }
        }
        curr = next_node;
    }

    if (oddHead == NULL) return evenHead;
    oddTail->next = evenHead;
    return oddHead;
}
```
*Complessità*: $\mathcal{O}(n)$ tempo, $\mathcal{O}(1)$ spazio, partizione stabile.

---

### Soluzione Blocco 3 (Tabelle Hash)
- **3.1.1 (Ispezione Lineare)**:
  $m = 11$.
  - 22: $22 \bmod 11 = 0 \to T[0] = 22$.
  - 34: $34 \bmod 11 = 1 \to T[1] = 34$.
  - 11: $11 \bmod 11 = 0$ (collisione), $i=1 \to 1$ (collisione), $i=2 \to 2 \implies T[2] = 11$.
  - 45: $45 \bmod 11 = 1$ (coll), $i=1 \to 2$ (coll), $i=2 \to 3 \implies T[3] = 45$.
  - 12: $12 \bmod 11 = 1$ (coll), salta 2, 3 $\to i=3 \to 4 \implies T[4] = 12$.
  - 56: $56 \bmod 11 = 1$, salta 2, 3, 4 $\to i=4 \to 5 \implies T[5] = 56$.
  **Stato di** $T$: `[22, 34, 11, 45, 12, 56, nil, nil, nil, nil, nil]`.
- **3.1.2 (Ispezione Quadratica)**:
  $c_1=1, c_2=2$: $h(k, i) = (h(k) + i + 2i^2) \bmod 11$.
  - 22: $T[0] = 22$; 34: $T[1] = 34$;
  - 11: $h(11)=0$. $i=1 \to (0 + 1 + 2) \bmod 11 = 3 \implies T[3] = 11$;
  - 45: $h(45)=1$. $i=1 \to (1 + 1 + 2) \bmod 11 = 4 \implies T[4] = 45$;
  - 12: $h(12)=1$. $i=1 \to 4$ (occupata); $i=2 \to (1 + 2 + 2 \cdot 4) \bmod 11 = 11 \bmod 11 = 0$ (occupata); $i=3 \to (1 + 3 + 2 \cdot 9) \bmod 11 = 22 \bmod 11 = 0$ (occupata); $i=4 \to (1 + 4 + 32) \bmod 11 = 37 \bmod 11 = 4$ (occupata); $i=5 \to (1 + 5 + 50) = 56 \bmod 11 = 1$ (occupata); $i=6 \to (1 + 6 + 72) = 79 \bmod 11 = 2 \implies T[2] = 12$;
  - 56: $h(56)=1$. Sequenza identica: trova libera cella $T[7]$ o $T[8]$.
- **3.2**:
  1. Con marcatore `DELETED`: se si azzerasse a `NULL`, una ricerca successiva di una chiave inserita a seguito di una collisione oltre quella cella si arresterebbe prematuramente credendo la chiave inesistente. Il marcatore `DELETED` indica alla ricerca di proseguire l'ispezione e all'inserimento di riutilizzare lo slot libero.
  2. In caso di insuccesso con concatenamento, sotto l'ipotesi di hashing uniforme semplice, occorre scandire l'intera lista collegata della cella hashata: la lunghezza attesa della lista è esattamente $\alpha = n/m$. Aggiungendo $\mathcal{O}(1)$ per il calcolo della funzione hash, il costo atteso è $\Theta(1 + \alpha)$.

---

### Soluzione Blocco 4 (Analisi e Invariante)
- **4.1**:
  1. `Foo(L)` conta quante coppie di elementi uguali esistono nella lista (o il numero di duplicati incrociati).
  2. Il ciclo esterno viene eseguito $n$ volte; per ogni nodo $i$ (da 1 a $n$), il ciclo interno viene eseguito $n - i$ volte. Numero totale di confronti:
     $$\sum_{i=1}^n (n - i) = \frac{n(n - 1)}{2} = \Theta(n^2)$$
  3. *Soluzione ottima*: ordinare una copia della lista in $\mathcal{O}(n \log n)$ (con MergeSort non distruttivo) e poi scandire linearmente contando gli elementi adiacenti uguali in $\mathcal{O}(n)$, portando la complessità complessiva a $\mathcal{O}(n \log n)$; oppure inserire gli elementi in una tabella hash contando le occorrenze in tempo atteso $\mathcal{O}(n)$.
- **4.2 (Dimostrazione Invariante reverse)**:
  - **Invariante** $I$: All'inizio del ciclo `while`, `prev` punta alla testa della porzione iniziale della lista già invertita (i nodi da 1 a $k-1$ in ordine inverso), mentre `curr` punta al $k$-esimo nodo della lista originaria non ancora invertita.
  - *Inizializzazione*: Prima del ciclo, `prev = NULL` (la lista dei nodi invertiti è vuota) e `curr = L` (punta al primo nodo). L'invariante è banalmente vero.
  - *Conservazione*: All'iterazione $k$, `curr` punta al nodo $k$. Salviamo `next_node = curr->next`. Puntiamo `curr->next = prev`, unendo il nodo $k$ in testa alla sottolista già invertita. Assegniamo `prev = curr` (nuova testa della porzione invertita) e `curr = next_node` (prossimo nodo da trattare). All'inizio dell'iterazione successiva $k+1$, l'invariante è mantenuto.
  - *Terminazione*: Il ciclo termina quando `curr == NULL`, cioè quando tutti gli $n$ nodi sono stati elaborati. Per l'invariante, `prev` punta alla testa dell'intera lista invertita composta da tutti gli $n$ nodi originari. La funzione restituisce `prev`, dimostrando la correttezza dell'algoritmo.

# Pacchetto Allenamento ASD - Sessione 01 `[STIMA]`

> **Istruzioni Operative d'Esame**:
> - Esegui l'intero pacchetto **a mano su carta o editor di testo neutro** senza visualizzare le soluzioni in fondo.
> - Tempo totale consigliato: **75 minuti**.
> - Al termine confronta il tuo svolgimento con le soluzioni guidate e annota eventuali bug o punti deboli.

---

## Blocco 1: Notazione Asintotica e Relazioni di Ricorrenza (Punti: 7)

### Esercizio 1.1 — Abbinamenti Asintotici (4 punti)
Stabilisci per ciascuna delle seguenti 4 affermazioni se è **VERA** o **FALSA**, motivando sinteticamente attraverso la definizione formale di limite $\lim_{n \to \infty} \frac{f(n)}{g(n)}$:

1. $4^{n-1} + 3^{n+2} \in \Omega(4^n)$
2. $\frac{n^3 + 5n^2 + 2}{2n + 1} \in \Theta(n^2)$
3. $n^2 \log_2(n) + 100 n^2 \in \mathcal{O}(n^2)$
4. $2^{\log_2^2(n)} \in \Theta(n)$   *(nota: $\log_2^2(n) = (\log_2 n)^2$)*

---

### Esercizio 1.2 — Risoluzione di Ricorrenza (3 punti)
Si consideri un algoritmo ricorsivo il cui costo temporale $T(n)$ soddisfa la seguente equazione di ricorrenza:
$$
T(n) = 3\,T\left(\frac{n}{3}\right) + n \log_2(n), \quad T(1) = \Theta(1)
$$
1. Qual è la complessità asintotica $T(n)$ in notazione $\Theta$?
2. Spiega quale strumento formale (Master Theorem con caso specifico, oppure metodo dell'albero di ricorsione) giustifica il risultato.

---

## Blocco 2: Codifica in C a Mano — Stile CodeRunner (Punti: 8)

### Esercizio 2.1 — Liste Puntate: Partizione In-Place (4 punti)
Sia data la definizione di lista semplicemente concatenata di interi:
```c
typedef struct node {
    int info;
    struct node *next;
} Node;
typedef Node *list;
```

Si scriva una funzione C con la seguente segnatura:
```c
void partitionList(list *head, int k, list *less, list *greaterEq);
```
**Specifica**:
- La funzione prende in input la lista originaria puntata da `*head` e un intero `k`.
- Deve smembrare la lista originale in due liste separate: `*less` (contenente tutti e soli i nodi con valore `info < k`) e `*greaterEq` (contenente tutti e soli i nodi con valore `info >= k`).
- **Vincoli essenziali**:
  - Operazione **distruttiva in-place**: è **severamente vietato** usare `malloc` o duplicare nodi; bisogna riposizionare esclusivamente i puntatori `next` dei nodi già esistenti.
  - L'ordine relativo originale degli elementi deve essere preservato (stabilità).
  - Al termine, `*head` deve diventare `NULL`.
  - Complessità temporale richiesta: $\Theta(n)$, con memoria ausiliaria $\mathcal{O}(1)$.

---

### Esercizio 2.2 — Alberi Binari: Conta Nodi con Entrambi i Figli (4 punti)
Sia data la definizione classica di albero binario:
```c
typedef struct bNode {
    int val;
    struct bNode *left;
    struct bNode *right;
} BinaryNode;
typedef BinaryNode *BinaryTree;
```

Si scriva una funzione C ricorsiva con la seguente segnatura:
```c
int countFullNodes(BinaryTree t);
```
**Specifica**:
- Un nodo è detto "pieno" (*full*) se possiede **entrambi** i figli (`left != NULL` e `right != NULL`).
- La funzione deve restituire il numero totale di nodi pieni presenti nell'albero `t`.
- Se l'albero è vuoto o non contiene nodi con entrambi i figli, la funzione deve restituire `0`.
- Complessità temporale richiesta: $\Theta(n)$, dove $n$ è il numero di nodi dell'albero.

---

## Blocco 3: Analisi di Algoritmi in Pseudocodice (Punti: 8)

Si consideri il seguente frammento di codice in C:

```c
int mistero(int A[], int n) {
    int res = 0;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int prod = A[i] * A[j];
            if (prod > res) {
                res = prod;
            }
        }
    }
    return res;
}
```

Assumendo che $A$ contenga $n \ge 2$ interi **non negativi**:
1. **Significato**: Spiega in una frase rigorosa cosa restituisce la funzione `mistero(A, n)` (descrivi il *risultato semantico*, non la scansione riga per riga).
2. **Complessità Temporale**: Determina la complessità temporale $\Theta$ dell'algoritmo nel caso peggiore e migliore, specificando il numero esatto di iterazioni del ciclo interno.
3. **Ottimizzazione**: Progetta un algoritmo in pseudocodice o C che calcoli lo stesso identico risultato con una complessità temporale asintotica strettamente inferiore. Qual è il suo $\Theta$?

---

<br><br><br>
*(Spazio per svolgimento autonomo — non scorrere prima di aver completato gli esercizi)*
<br><br><br>

---

# SEZIONE SOLUZIONI E CRITERI DI CORREZIONE

### Soluzione Blocco 1

#### 1.1 Abbinamenti Asintotici
1. **VERA**: $4^{n-1} + 3^{n+2} = \frac{1}{4}4^n + 9 \cdot 3^n$. Calcolando il limite:
   $$ \lim_{n \to \infty} \frac{\frac{1}{4}4^n + 9 \cdot 3^n}{4^n} = \lim_{n \to \infty} \left( \frac{1}{4} + 9 \left(\frac{3}{4}\right)^n \right) = \frac{1}{4} > 0 $$
   Poiché il limite è una costante positiva non nulla, $f(n) \in \Omega(4^n)$ (con costante $c = 1/4$).
2. **VERA**: $\frac{n^3 + 5n^2 + 2}{2n + 1} = \frac{n^3(1 + o(1))}{2n(1 + o(1))} = \frac{1}{2}n^2(1 + o(1))$. Il rapporto con $n^2$ tende a $1/2 \in (0, \infty)$, quindi cresce esattamente come $\Theta(n^2)$.
3. **FALSA**: $n^2 \log_2(n) + 100 n^2$. Il termine dominante è $n^2 \log_2(n)$. Calcolando:
   $$ \lim_{n \to \infty} \frac{n^2 \log_2(n) + 100 n^2}{n^2} = \lim_{n \to \infty} (\log_2(n) + 100) = +\infty $$
   Dunque $f(n) \notin \mathcal{O}(n^2)$ (è invece $\Theta(n^2 \log n)$).
4. **FALSA**: Notiamo che $2^{\log_2^2(n)} = 2^{(\log_2 n) \cdot (\log_2 n)} = \left(2^{\log_2 n}\right)^{\log_2 n} = n^{\log_2 n}$.
   Poiché $\lim_{n \to \infty} \frac{n^{\log_2 n}}{n} = \lim_{n \to \infty} n^{\log_2(n) - 1} = +\infty$, la funzione cresce super-polinomialmente (più veloce di qualsiasi polinomio $n^k$). Non può essere $\Theta(n)$.

#### 1.2 Relazione di Ricorrenza
$T(n) = 3\,T(n/3) + n \log_2(n)$.
- Qui $a = 3$, $b = 3$, da cui $n^{\log_b a} = n^{\log_3 3} = n^1 = n$.
- La funzione ausiliaria è $f(n) = n \log_2(n)$.
- Confrontando $f(n)$ con $n^{\log_b a} = n$: $f(n)$ cresce asintoticamente più veloce di $n$ per un fattore polilogaritmico $(\log_2 n)^1$.
- Applicando l'estensione del Caso 2 del Master Theorem: se $f(n) = \Theta(n^{\log_b a} \log^k n)$ con $k \ge 0$ (qui $k=1$):
  $$ T(n) = \Theta(n^{\log_b a} \log^{k+1} n) = \Theta(n \log^2 n) $$
- **Risposta**: $T(n) \in \Theta(n \log^2 n)$.

---

### Soluzione Blocco 2

#### 2.1 Codice C - `partitionList`
```c
void partitionList(list *head, int k, list *less, list *greaterEq) {
    if (head == NULL) return;
    
    *less = NULL;
    *greaterEq = NULL;
    
    list curr = *head;
    list tailLess = NULL;
    list tailGE = NULL;
    
    while (curr != NULL) {
        list nextNode = curr->next;
        curr->next = NULL; // stacchiamo il nodo per evitare cicli
        
        if (curr->info < k) {
            if (*less == NULL) {
                *less = curr;
            } else {
                tailLess->next = curr;
            }
            tailLess = curr;
        } else {
            if (*greaterEq == NULL) {
                *greaterEq = curr;
            } else {
                tailGE->next = curr;
            }
            tailGE = curr;
        }
        curr = nextNode;
    }
    
    *head = NULL; // La lista originale viene svuotata
}
```
*Checklist di correzione*:
- [x] Zero chiamate a `malloc` o `free`.
- [x] Puntatori di coda (`tailLess`, `tailGE`) per inserimento in $\mathcal{O}(1)$ in coda (mantenimento dell'ordine originario / stabilità).
- [x] Stacco di `curr->next = NULL` per garantire che i puntatori finali delle liste siano puliti.
- [x] `*head = NULL` al termine.

#### 2.2 Codice C - `countFullNodes`
```c
int countFullNodes(BinaryTree t) {
    if (t == NULL) {
        return 0;
    }
    
    int isFull = (t->left != NULL && t->right != NULL) ? 1 : 0;
    
    return isFull + countFullNodes(t->left) + countFullNodes(t->right);
}
```
*Checklist di correzione*:
- [x] Caso base `t == NULL` gestito immediatamente restituendo `0`.
- [x] Controllo corretto di contemporanea presenza di entrambi i figli.
- [x] Ricorsione completa su entrambi i sottoalberi.

---

### Soluzione Blocco 3

#### 3.1 & 3.2 Analisi Algoritmo
1. **Cosa calcola**: Poiché tutti gli elementi sono interi non negativi ($A[i] \ge 0$), la funzione calcola il **massimo prodotto ottenibile moltiplicando due elementi distinti dell'array $A$**, cioè $\max_{0 \le i < j < n} (A[i] \cdot A[j])$.
2. **Complessità Temporale**: Il numero di iterazioni del ciclo interno è:
   $$ \sum_{i=0}^{n-1} (n - 1 - i) = (n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n-1)}{2} = \frac{n^2 - n}{2} $$
   Il corpo esegue operazioni elementari ($\mathcal{O}(1)$) a ogni iterazione, indipendentemente dai dati di input. Pertanto, la complessità temporale è **$\Theta(n^2)$ sia nel caso peggiore che nel caso migliore**.

#### 3.3 Versione Ottimizzata $\Theta(n)$
Poiché gli elementi sono tutti non negativi, il massimo prodotto tra due elementi distinti è dato dal prodotto tra il **massimo assoluto** e il **secondo massimo** dell'array. Possiamo trovarli entrambi in una sola passata lineare:

```c
int misteroOttimizzato(int A[], int n) {
    int max1 = (A[0] > A[1]) ? A[0] : A[1];
    int max2 = (A[0] > A[1]) ? A[1] : A[0];
    
    for (int i = 2; i < n; i++) {
        if (A[i] > max1) {
            max2 = max1;
            max1 = A[i];
        } else if (A[i] > max2) {
            max2 = A[i];
        }
    }
    return max1 * max2;
}
```
- **Complessità Temporale**: Una singola scansione di $n-2$ iterazioni con controlli costanti $\implies \Theta(n)$.
- **Complessità Spaziale**: $\mathcal{O}(1)$ memoria ausiliaria.

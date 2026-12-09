# 02 - Complessità asintotica, ricorrenze, divide et impera, ricorsione

Fonte: doc Drive "Appunti" (sezioni: Complessità asintotica, Tempo di calcolo, Relazioni di O, Dispensa, Relazioni di ricorrenza, Ricorsione). La sezione sul Master theorem è **[INT]**: integrazione mia, non presente nelle fonti dell'utente.

## Mappa

Si parte da come si misura il costo di un algoritmo (funzione $T(n)$, casi migliore/peggiore/medio) e dalle notazioni $O$, $\Omega$, $\Theta$, $o$ con le loro proprietà; si vedono le regole per analizzare pseudocodice (con PARTITION come caso istruttivo), la nozione di ottimalità, poi il divide et impera con Merge sort e Quick sort e le relative ricorrenze (inclusa la sezione [INT] sul Master theorem), e infine la ricorsione nelle sue forme (lineare, di coda, ad albero) confrontata con l'iterazione.

- [Costo e casi](#costo-e-casi)
- [Notazioni (definizioni)](#notazioni-definizioni)
- [Regole per pseudocodice](#regole-per-pseudocodice)
- [Complessità del problema e ottimalità](#complessità-del-problema-e-ottimalità)
- [Divide et impera](#divide-et-impera)
- [Il Master theorem [INT]](#il-master-theorem-int)
- [Ricorsione](#ricorsione)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## Costo e casi

Per confrontare algoritmi non si misurano secondi ma **operazioni elementari**, espresse come funzione $T(n)$ della dimensione dell'input. Poiché a parità di dimensione input diversi possono costare molto diversamente, si distinguono tre misure:
- caso migliore: $T_{cm}(n)=\min_{\lvert x\rvert=n} T'(x)$;
- caso peggiore: $\boldsymbol{T_{cp}(n)=\max_{\lvert x\rvert=n} T'(x)}$ (la più usata, perché dà una garanzia);
- caso medio: $T_{medio}(n)=\sum_x T'(x)\cdot p_x$.

Il minimo di un vettore, per esempio, ha $T(n)=an+b$: lineare.

Ignorare le costanti moltiplicative è una scelta ragionevole, e lo si capisce da qualche conto. Con $T=2^n$, un hardware 1000 volte più veloce permette di risolvere istanze solo di poco più grandi: $2^{D'}/1000=2^D$ implica $D'=D+\log_2(1000)\approx D+10$ (e solo $+2$ con un hardware 4 volte più veloce). Un algoritmo da $100n$ batte uno da $2n^2$ per $n\gt 50$; $T_1=n^2/100$ contro $T_2=2n+300$ si incrociano a $n=300$ (con $n^2/200$ a $n\ge 517$). Conta l'ordine di crescita, non la macchina.

## Notazioni (definizioni)

Le notazioni asintotiche formalizzano proprio questa idea di "ordine di crescita". Le definizioni sono:
- $\boldsymbol{f\in O(g)} \iff \exists c\gt 0,\ \exists n_0\ \forall n\gt n_0:\ f(n)\le c\cdot g(n)$ ($g$ è un limite superiore).
- $\boldsymbol{f\in\Omega(g)} \iff \exists c\gt 0,\ \exists n_0\ \forall n\gt n_0:\ c\cdot g(n)\le f(n)$ (limite inferiore).
- $\boldsymbol{f\in\Theta(g)} \iff \exists c_1,c_2\gt 0,\ \exists n_0:\ c_1\cdot g\le f\le c_2\cdot g$, cioè $\boldsymbol{\Theta(f)=O(f)\cap\Omega(f)}$.
- $\boldsymbol{f\in o(g)} \iff \lim f/g = 0$; allora $f\in O(g) \land g\notin O(f)$ (crescita strettamente inferiore).

Quando i limiti esistono sono la via più rapida: se $\lim f/g = a$, allora $0\le a\lt \infty$ dà $O$, $0\lt a\le\infty$ dà $\Omega$ e $0\lt a\lt \infty$ dà $\Theta$. Le notazioni hanno una struttura ordinata. $O$ e $\Omega$ sono **duali**: $f\in O(g) \iff g\in\Omega(f)$, perché da $f\le c\cdot g$ segue $(1/c)\cdot f\le g$. $O$ è un **pre-ordine** (riflessiva e transitiva: $f\le c\cdot g\le c\cdot d\cdot h$), mentre $\Theta$ è una **relazione di equivalenza** (riflessiva, simmetrica, transitiva): è proprio per questo che si parla di "classi" di complessità.

Le proprietà operative più usate sono:
- una costante non conta: $c\cdot f=O(f)$;
- la somma è dominata dal termine maggiore: $f+g=O(\max\{f,g\})$;
- il prodotto si comporta bene: $O(f)\cdot O(g)=O(f\cdot g)$;
- un polinomio di grado $k$ è in $\Theta(n^k)$.

Due esempi svolti: $3n^2+7n+8 \in O(n^2)$ con $c=4$ e $n_0=8$ (basta che $7n+8\le n^2$ per $n\ge 8$); $4n^2+4n-1 \in \Theta(n^2)$ per somma e riflessività. Sul fattoriale si ha $2^n \le n! \le n^n$ quasi ovunque e soprattutto $\boldsymbol{\log_2(n!) \in \Theta(n \log n)}$, fatto che tornerà nel limite inferiore dell'ordinamento. L'ordine delle classi più comuni (la **gerarchia**) è:

$$
1 \lt  \log n \lt  n^{1/2} \lt  n \lt  n \log n \lt  n^2 \lt  n^p \lt  2^n
$$

Per darne un'idea, con $n=64$ si ha $n^2=4096$ ma $2^{64}\approx 1.8\cdot 10^{19}$.

## Regole per pseudocodice

Per analizzare un frammento di pseudocodice si compongono i costi con poche regole:
- **sequenza**: i costi si sommano, quindi $O(f)+O(g)=O(\max)$;
- **selezione**: si paga il test più il ramo più costoso;
- **for** con $m$ iterazioni: costa $m\cdot O(f(n))$;
- **while**: è il caso difficile, perché serve un limite superiore sul numero di iterazioni, che non è immediato.

Due esempi mostrano come procedere. IND-MIN (minimo in B di $m$ elementi) è $\Theta(m)$; SELECT-SORT è $(n-1)\cdot O(n) = \Theta(n^2)$. Più interessante è **PARTITION(A[i..j],m)**, che ha tre while apparentemente annidati e quindi una stima ingenua di $O(n^2)$. In realtà gli indici $i$ e $j$ si muovono ciascuno in un solo verso ($i$ cresce, $j$ decresce) e il totale dei movimenti è $\le n$, quindi il costo è $\boldsymbol{\Theta(n)}$: la lezione è che conviene contare i movimenti totali anziché moltiplicare i costi dei cicli. Questo si vede chiaramente nella riscrittura con un solo while (se A[i]<=m: i++; altrimenti se A[j]>m: j--; altrimenti scambia e i++, j--), dove ogni iterazione costa $O(1)$ e $j-i$ cala di almeno 1. Un ultimo esempio banale: inizializzare la matrice identità $n\times n$ è un doppio ciclo $O(n^2)$ più un ciclo sulla diagonale $O(n)$, in totale $O(n^2)$.

## Complessità del problema e ottimalità

Finora si è parlato di costo di un algoritmo; si può parlare anche di complessità di un *problema*. Il limite **inferiore** del problema ($\Omega$) vale per ogni algoritmo nel caso peggiore, mentre il limite **superiore** ($O$) è il costo del miglior algoritmo noto. Un algoritmo è **ottimo** quando il suo $O$ coincide con l'$\Omega$ del problema.

<p align="center">
<img src="img/02-somma17.png" width="560" alt="Il vettore A di cinque interi e il vettore caratteristico C con indici da 0 a 17, usati nella soluzione lineare di Somma17"><br>
<sub><i>Figura: il vettore caratteristico di Somma17 (slide 21).</i></sub>
</p>


L'esempio del doc è "somma 17": trovare due elementi di un vettore la cui somma sia 17. L'algoritmo ingenuo prova le coppie ed è $O(n^2)$; ma ogni elemento va visto almeno una volta, quindi il problema è $\Omega(n)$. Si può raggiungere quel limite con un vettore di presenza c[0..17] (c[x]=1 se x è presente e $x\le 17$) riempito in una passata, per poi controllare c[i]&&c[17-i] per $i=0..8$, che è $O(1)$: in totale $O(n)$ (**ottimo**).

## Divide et impera

Il divide et impera risolve un problema di taglia grande spezzandolo: se $n\le k$ lo si risolve direttamente; altrimenti lo si divide in sottoproblemi $P_1..P_h$, li si risolve ricorsivamente e se ne combinano i risultati. Il costo segue la ricorrenza $\boldsymbol{T(n)=D(n)+C(n)+\sum T(n_i)}$, dove $D$ e $C$ sono i costi di divisione e combinazione.

Il **Merge sort** è il caso da manuale: $B=\text{MS}(A[1..k])$, $C=\text{MS}(A[k+1..n])$, $\text{return MERGE}(B,C)$, con $k=\lfloor n/2\rfloor$. La ricorrenza è $\boldsymbol{T(n)=2T(\lfloor n/2\rfloor)+n}$. Nell'albero di ricorsione ci sono $\log_2 n$ livelli e su ciascuno si lavora per $n$ in tutto, quindi il costo è $\boldsymbol{\Theta(n \log n)}$ in tutti i casi; per sostituzione si ottiene lo stesso risultato: $T=2^k\cdot T(n/2^k)+kn$, con $k=\log_2 n$, da cui $n\cdot T(1)+n\cdot\log_2 n$. Il prezzo è lo spazio ausiliario $O(n)$.

Il **Quick sort** sposta il lavoro dalla fase di combinazione a quella di divisione: PARTITION (lineare) più due chiamate ricorsive, nessuna combinazione e ordinamento in-place. Nel caso peggiore le partizioni sono sbilanciate ($n-1$ e $0$, per esempio su input già ordinato con pivot primo) e si ha $\boldsymbol{T(n)=T(n-1)+n-1 \Rightarrow \Theta(n^2)}$. Nel caso medio, con posizioni del pivot equiprobabili, vale $T(n)\le 2(n+1)\cdot\sum_{k=3}^{n+1}\frac{1}{k}$ e quindi $\boldsymbol{O(n \log n)}$. Lo spazio è $O(\log n)$ in media e $O(n)$ nel caso peggiore.

Il confronto fra i due va letto così: Merge garantisce $O(n \log n)$ ma richiede $O(n)$ di memoria; Quick è migliore in pratica (costanti piccole, in-place) ma rischia $\Theta(n^2)$ su input ordinati o quasi ordinati.

## Il Master theorem [INT]

> Sezione **[INT]**: il doc Drive risolve le ricorrenze solo con albero di ricorsione e sostituzione, ma nelle slide ufficiali il **Teorema Master** (in forma polinomiale per relazioni lineari a partizione bilanciata $T(n)=aT(n/b)+cn^\beta$, con $\alpha=\log_b a$, applicato a Ricerca binaria e Merge Sort) **è presente** (fonte: Moodle, `05_-_Relazioni_di_ricorrenza.pdf`, pp. 44–46). Karatsuba e Strassen invece non compaiono nelle slide ufficiali e sono qui solo come esempi applicativi.

Le ricorrenze dei divide et impera hanno quasi sempre la forma $\boldsymbol{T(n) = a\cdot T(n/b) + f(n)}$, con $a \ge 1$ sottoproblemi, ciascuno di taglia $n/b$ con $b \gt  1$, e $f(n)$ il costo di divisione e combinazione. Il Master theorem le risolve confrontando $f(n)$ con la quantità $\boldsymbol{n^{\log_b a}}$. L'intuizione sta nell'albero di ricorsione: al livello $i$ ci sono $a^i$ nodi, ciascuno di taglia $n/b^i$, quindi il costo del livello $i$ è $a^i\cdot f(n/b^i)$. L'albero ha $\log_b n$ livelli e le foglie sono $a^{\log_b n} = n^{\log_b a}$. La domanda è dove si concentra il lavoro: se i costi per livello crescono verso il basso domina il lavoro alle foglie (caso 1), se sono costanti ogni livello pesa uguale (caso 2), se decrescono domina la radice (caso 3). Il teorema ha tre casi:

1. **Caso 1**: se $f(n) \in O(n^{\log_b a - \varepsilon})$ per qualche $\varepsilon\gt 0$, cioè $f$ cresce polinomialmente *meno* di $n^{\log_b a}$, allora $\boldsymbol{T(n) \in \Theta(n^{\log_b a})}$. Domina il lavoro alle foglie.
2. **Caso 2**: se $f(n) \in \Theta(n^{\log_b a})$, allora $\boldsymbol{T(n) \in \Theta(n^{\log_b a}\cdot \log n)}$. Ogni livello contribuisce quanto gli altri e si moltiplica per il numero di livelli. (Versione generale: se $f \in \Theta(n^{\log_b a}\cdot \log^k n)$ con $k\ge 0$, allora $T \in \Theta(n^{\log_b a}\cdot \log^{k+1} n)$.)
3. **Caso 3**: se $f(n) \in \Omega(n^{\log_b a + \varepsilon})$ per qualche $\varepsilon\gt 0$ **e** vale la condizione di regolarità $a\cdot f(n/b) \le c\cdot f(n)$ per qualche $c\lt 1$ (e $n$ grande), allora $\boldsymbol{T(n) \in \Theta(f(n))}$. Domina il lavoro alla radice.

Esempi svolti, tutti coerenti con quanto già ricavato a mano nel doc:

| Algoritmo | Ricorrenza | $a$, $b$, $n^{\log_b a}$, $f$ | Caso | Risultato |
|---|---|---|---|---|
| Merge sort | $T(n)=2T(n/2)+n$ | 2, 2, $n$, $n$ | 2 | $\Theta(n \log n)$ |
| Ricerca binaria | $T(n)=T(n/2)+1$ | 1, 2, $n^0=1$, 1 | 2 | $\Theta(\log n)$ |
| fastExp (vedi 03) | $T(n)=T(n/2)+1$ | 1, 2, 1, 1 | 2 | $\Theta(\log n)$ |
| slowExp (vedi 03) | $T(n)=2T(n/2)+1$ | 2, 2, $n$, 1 | 1 | $\Theta(n)$ |
| Karatsuba (moltiplicazione di interi) | $T(n)=3T(n/2)+n$ | 3, 2, $n^{\log_2 3}\approx n^{1.585}$, $n$ | 1 | $\Theta(n^{1.585})$ |
| Moltiplicazione di matrici ingenua | $T(n)=8T(n/2)+n^2$ | 8, 2, $n^3$, $n^2$ | 1 | $\Theta(n^3)$ |
| Strassen (matrici) | $T(n)=7T(n/2)+n^2$ | 7, 2, $n^{\log_2 7}\approx n^{2.807}$, $n^2$ | 1 | $\Theta(n^{2.807})$ |
| Esempio di caso 3 | $T(n)=T(n/2)+n$ | 1, 2, 1, $n$ | 3 | $\Theta(n)$ |

Per il caso 3 dell'ultimo esempio la regolarità si verifica con $1\cdot(n/2) \le (1/2)\cdot n$, quindi $c=1/2\lt 1$. Per la ricerca binaria il conto è lo stesso di fastExp: dimezza il problema e fa lavoro costante, e il caso 2 dà $\Theta(\log n)$.

Il teorema **non** copre tutto, e questi limiti sono domande da orale. Non si applica a ricorrenze con sottoproblemi di taglia $n-1$ come Quick sort nel caso peggiore, $T(n)=T(n-1)+n-1$, né a Fibonacci $T(n)=T(n-1)+T(n-2)+1$ (qui vale l'albero o la sostituzione, come nel doc). Non si applica nemmeno quando $f$ cade nelle "lacune" tra i casi, ad esempio $T(n)=2T(n/2)+n/\log n$: $f$ è più piccola di $n$ ma non polinomialmente più piccola, e il caso 1 non vale. Infine la condizione di regolarità del caso 3 va sempre verificata. Come regola pratica: si applica il Master theorem per ottenere subito la risposta e si controlla, quando è possibile, con l'albero di ricorsione.

## Ricorsione

La ricorsione si presenta in tre forme, in ordine crescente di efficienza.

<p align="center">
<img src="img/02-tartaglia.png" width="520" alt="Triangolo di Tartaglia con il coefficiente binomiale calcolato per ricorsione ad albero"><br>
<sub><i>Figura: coefficiente binomiale e triangolo di Tartaglia (slide 25).</i></sub>
</p>


<p align="center">
<img src="img/02-hanoi.png" width="500" alt="Le torri di Hanoi: sposta la torre dei dischi da A a B usando C, in tre passi"><br>
<sub><i>Figura: le torri di Hanoi (slide 45).</i></sub>
</p>


<p align="center">
<img src="img/02-albero-fib.png" width="520" alt="Albero di ricorsione di Fib(5) con i suoi sottoproblemi ripetuti"><br>
<sub><i>Figura: albero di ricorsione di Fibonacci (slide 21).</i></sub>
</p>


<p align="center">
<img src="img/02-pila-fattoriale.png" width="460" alt="Calcolo di fact(3) con la pila domande/risposte: fact(3), fact(2), fact(1), fact(0) impilati"><br>
<sub><i>Figura: valutazione di fact con la pila (slide 29).</i></sub>
</p>


La ricorsione **lineare** ha una sola chiamata ricorsiva: $\text{fact}(n)=n\cdot\text{fact}(n-1)$, con caso base $n=0$. Si ha una fase di espansione (le chiamate si accumulano nello stack) seguita da una di contrazione (i prodotti vengono calcolati al ritorno); tempo e spazio sono $O(n)$, con rischio di stack overflow. La ricorsione **di coda** fa sì che la chiamata ricorsiva sia l'ultima operazione e che lo stato viaggi negli accumulatori, quindi non c'è nulla da fare al ritorno: `fact_tail_helper(prod,counter,n)`: if counter==n return prod; else helper(prod*(counter+1), counter+1, n). Lo spazio scende a $O(1)$ e la funzione è equivalente al ciclo `while(counter!=n){prod*=counter+1; counter++;}` con invariante $\text{prod}=\text{counter}!$.

La ricorsione **ad albero** ha più chiamate per livello ed è insidiosa se i sottoproblemi si sovrappongono. $\text{Fib}(n)=\text{Fib}(n-2)+\text{Fib}(n-1)$ (base $n\lt 2 \to 1$) è esponenziale, $O(\varphi^n)$ con $\varphi\approx 1.618$: Fib(5) calcola Fib(3) 2 volte, Fib(2) 3 volte, Fib(1) 5 volte. Lo stesso accade per il coefficiente binomiale $C(n,k)=C(n-1,k-1)+C(n-1,k)$. La versione iterativa Fib_iter usa $a=0$, $b=1$ e un ciclo di $n$ iterazioni `temp=b; b=a+b; a=temp` con invariante $a=\text{Fib}(c-1)$, $b=\text{Fib}(c)$, ed è $O(n)$ in tempo e $O(1)$ in spazio. La stessa idea, generalizzata, è la programmazione dinamica (vedi 03).

Ricorsione e iterazione sono comunque **equivalenti**: ogni ricorsione si simula con un'iterazione più una **pila esplicita** (per fact(3): push di 3*?, 2*?, 1*?, poi i pop che completano i prodotti). Questo suggerisce un percorso di ottimizzazione che va dalla ricorsione generica a quella lineare, poi di coda e infine al ciclo. Un caso in cui la ricorsione è decisamente più chiara dell'iterazione sono le **Torri di Hanoi**: si spostano $n-1$ dischi da sorgente ad ausiliario, poi il disco $n$, poi $n-1$ da ausiliario a destinazione, per un totale di $\boldsymbol{2^n - 1}$ mosse.

Il **progetto ricorsivo induttivo** segue quattro passi:
1. scomporre il problema;
2. assumere l'IH sui sottoproblemi;
3. combinare i risultati;
4. trattare i casi base.

Come per l'iterazione, richiede come per l'iterazione, una dimostrazione di terminazione: gli argomenti devono decrescere in un ordine ben fondato ($g(n)=g(n)$ non termina; Collatz non è dimostrato). Come sintesi: la ricorsione è più leggibile ma rischia stack e ridondanze; l'iterazione ha spazio $O(1)$ e si debugga più facilmente.

## Esercizi svolti collegati

Le definizioni di $O$, $\Omega$, $\Theta$, $o$ e le loro regole si applicano negli esercizi del [§2 Crescita asintotica](12-esercizi-svolti.md#2-crescita-asintotica) (appartenenze con costanti $c$ e $n_0$, uso del limite e di de l'Hôpital, controesempi). Il metodo di srotolamento e il Master theorem sono usati nel [§4 Relazioni di ricorrenza](12-esercizi-svolti.md#4-relazioni-di-ricorrenza) (compreso il cambio di variabile per $T(\sqrt{n})$ e $T(n/2+17)$) e nel [§5 Analisi di algoritmi](12-esercizi-svolti.md#5-analisi-di-algoritmi), dove si ricavano le ricorrenze di Bump, Homer, Marge, Tim, Kim e Pow leggendo il codice. Lì c'è anche l'esempio da ricordare di una ricorrenza a cui il Master theorem non si applica (permutazioni, $T(n,k)=k\cdot T(n,k-1)$).

## Cose da saper fare all'esame

**Scritto**
- Dimostrare $f\in O/\Omega/\Theta(g)$ trovando $c$ e $n_0$ (anche col limite).
- Calcolare la complessità di pseudocodice con cicli annidati (attenzione a PARTITION-like: contare i movimenti totali).
- Scrivere e risolvere la ricorrenza di un divide et impera (albero/sostituzione, e verifica col Master theorem [INT]).
- Ordinare funzioni per crescita; usare $\log(n!)\in\Theta(n \log n)$.
- Trasformare ricorsione lineare -> di coda -> ciclo con invariante.

**Orale**
- Differenza algoritmo/problema, limite inferiore/superiore, algoritmo ottimo; Merge vs Quick (casi, spazio); perché Fibonacci ricorsivo è esponenziale; $\Theta$ è relazione di equivalenza, $O$ pre-ordine; enunciato dei tre casi del Master theorem e quando non si applica [INT].

## Dubbi
- Il doc Drive risolve le ricorrenze solo con albero/sostituzione, ma il **Teorema Master** (forma polinomiale con $\alpha=\log_b a$) è presente nelle slide ufficiali (fonte: Moodle, `05_-_Relazioni_di_ricorrenza.pdf`, pp. 44–46); Karatsuba e Strassen non risultano invece nelle slide del corso.
- Nel doc la gerarchia ha un refuso ("$O(n^2)$" ripetuto per cubica): qui riportato $n^p$.

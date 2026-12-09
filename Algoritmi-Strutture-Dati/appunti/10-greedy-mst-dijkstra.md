# 10 - Algoritmi greedy: MST (Kruskal, Prim) e cammini minimi (Dijkstra)

Fonte: doc Drive "Appunti" (Algoritmi greedy MST; Cammini minimi e algoritmo di Dijkstra).

## Mappa

Prima l'albero di copertura minimo: definizioni, arco sicuro, taglio e teorema del taglio, poi Kruskal (con Union-Find) e Prim (con coda di priorità). Poi i cammini minimi da sorgente singola: formulazione, lemmi, Relax, Dijkstra con dimostrazione di correttezza, il problema dei pesi negativi e la complessità; infine le integrazioni dalle slide 18 e 19.

- [MST](#mst)
- [Cammini minimi (sorgente singola)](#cammini-minimi-sorgente-singola)
- [Integrazioni dalle slide (18 e 19)](#integrazioni-dalle-slide-18-e-19)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## MST

Dato un grafo pesato non orientato $G=(V,E)$ con $w:E\to\mathbb{R}$, un **albero di copertura** è un insieme di archi $T\subseteq E$ connesso, aciclico, che copre $V$; un **MST** è un albero di copertura di peso $w(T)=\sum w$ minimo, e non è necessariamente unico. Il problema si presta a una soluzione **greedy**, cioè basata su una scelta localmente ottima più una sottostruttura ottima: si costruisce un insieme $A \subseteq \text{MST}$ aggiungendo un arco alla volta, purché sia un **arco sicuro**. Un arco $(u,v)$ è sicuro per $A$ se esiste un MST $T$ con $A\cup\lbrace(u,v)\rbrace\subseteq T$, cioè se aggiungerlo non preclude di arrivare a un MST.

<p align="center">
<img src="img/10-grafo-pesato.png" width="460" alt="Grafo non orientato pesato con pesi sugli archi da 2 a 12"><br>
<sub><i>Figura: un grafo pesato (slide 4).</i></sub>
</p>


<p align="center">
<img src="img/10-alberi-copertura.png" width="560" alt="Due alberi di copertura T e T' dello stesso grafo pesato, entrambi di peso 32"><br>
<sub><i>Figura: due alberi di copertura diversi con lo stesso peso (slide 7).</i></sub>
</p>


Il problema è come riconoscere un arco sicuro, e la risposta è il concetto di taglio:
- un **taglio** è una partizione $(S,V\setminus S)$ dei vertici;
- un arco lo **attraversa** se ha un estremo per parte;
- il taglio **rispetta** $A$ se nessun arco di $A$ lo attraversa;
- un **arco leggero** è un arco di peso minimo tra quelli che attraversano il taglio.

Il **teorema del taglio** afferma che, dato un taglio che rispetta $A$, ogni arco leggero che lo attraversa è sicuro per $A$. Tutti e due gli algoritmi seguenti sono solo modi diversi di scegliere tagli che rispettano A.

<p align="center">
<img src="img/10-teorema-taglio.png" width="560" alt="Un taglio che rispetta A e l'arco leggero (u,v) che lo attraversa, tratteggiato in rosso"><br>
<sub><i>Figura: il teorema del taglio (slide 11).</i></sub>
</p>


### Kruskal (basato sugli archi)
Kruskal ha una visione globale:
1. parte da una foresta in cui ogni vertice è un albero;
2. scorre gli archi in ordine di peso non decrescente;
3. se un arco collega due alberi distinti lo aggiunge (unione dei due alberi), altrimenti lo scarta perché chiuderebbe un ciclo.

Per sapere rapidamente se due vertici sono nello stesso albero si usa la struttura **Union-Find**, con le operazioni MakeSet(U), Find(x,P) (restituisce il rappresentante) e Union(x,y,P), ottimizzata con l'**unione per altezza/rango** e la **compressione dei cammini**.

La correttezza discende dal teorema del taglio: l'arco $(u,w)$ tra le componenti $U$ e $W$ è leggero per il taglio $(U,V\setminus U)$, che rispetta $A$, ed è quindi sicuro. Il costo è un ordinamento $O(m \log m)$, più MakeSet $O(n)$, più Find/Union ammortizzati $O(m \log n)$, in totale $O(m \log n)$ (poiché $m \ge n-1$, $\log m = O(\log n)$).

<p align="center">
<img src="img/10-kruskal-risultato.png" width="560" alt="Albero di copertura minima calcolato da Kruskal sul grafo di esempio, con gli archi scelti in verde"><br>
<sub><i>Figura: il risultato di Kruskal sul grafo di esempio (slide 33).</i></sub>
</p>


### Prim (basato sui vertici)
Prim ha invece una visione locale: cresce un solo albero a partire da un vertice arbitrario e a ogni passo aggiunge l'arco più leggero tra l'albero e il resto del grafo. Si usa una coda di **min-priorità** (heap) in cui v.key è il peso del più leggero arco che collega v all'albero ($\infty$ se non ce ne sono), con le operazioni **Extract-Min** e **Decrease-Key**. La correttezza è la stessa: Extract-Min seleziona l'arco leggero del taglio $(A, V\setminus A)$, che rispetta $A$, quindi sicuro.

Con un heap min il costo è: BuildHeap $O(n \log n)$ nel doc (in realtà $O(n)$, vedi 08), n Extract-Min per $O(n \log n)$ e al più m Decrease-Key per $O(m \log n)$, cioè $O(m \log n)$. In sintesi la complessità è la stessa di Kruskal; cambia l'approccio: Kruskal ordina tutti gli archi e usa Union-Find, Prim lavora sulla frontiera con una coda di priorità.

<p align="center">
<img src="img/10-prim-risultato.png" width="560" alt="Albero di copertura minima calcolato da Prim sul grafo di esempio, con i vertici neri e gli archi scelti in verde"><br>
<sub><i>Figura: il risultato di Prim sul grafo di esempio (slide 57).</i></sub>
</p>


## Cammini minimi (sorgente singola)

Il problema è dato da $G=(V,E)$ orientato, $w:E\to\mathbb{R}$ e una sorgente $s$, e l'output è l'albero dei cammini minimi $G_\pi$ radicato in $s$ (sui vertici raggiungibili). Per ogni vertice v si mantengono **v.d**, una stima della distanza, e **v.π**, il predecessore. Il peso di un cammino è $w(p)=\sum w(v_{i-1},v_i)$ e $\boldsymbol{\delta(u,v)}$ è il minimo peso dei cammini da $u$ a $v$ ($\infty$ se $v$ è irraggiungibile). Il problema è ben definito solo **senza cicli di peso negativo**, e Dijkstra richiede in più $\boldsymbol{w(u,v) \ge 0}$.

Due fatti sono alla base di tutto. Il **lemma dei sottocammini** dice che i sottocammini di un cammino minimo sono a loro volta minimi (per assurdo: se ne esistesse uno migliore lo si sostituirebbe). La **disuguaglianza triangolare** dice che $\delta(u,v) \le \delta(u,z)+\delta(z,v)$. L'operazione base è il rilassamento:

<p align="center">
<img src="img/10-bellman.png" width="500" alt="Cammino minimo da s a v e disuguaglianza triangolare: delta(s,v) minore o uguale di delta(s,u) più w(u,v)"><br>
<sub><i>Figura: disuguaglianza triangolare (slide 9).</i></sub>
</p>


`Relax(u,v,w): if v.d > u.d + w(u,v) then v.d <- u.d + w(u,v); v.π <- u`

Il **lemma di convergenza** assicura che se $s\to u\to v$ è un cammino minimo e $u.d=\delta(s,u)$, dopo Relax(u,v,w) vale $v.d=\delta(s,v)$.

<p align="center">
<img src="img/10-rilassamento.png" width="380" alt="Rilassamento dell'arco (u,v) di peso 2: la stima v.d scende da 9 a 7"><br>
<sub><i>Figura: rilassamento di un arco (slide 10).</i></sub>
</p>


### Dijkstra
L'idea di Dijkstra è quella di estrarre sempre, tra i vertici non ancora definitivi, quello con stima d più piccola, dichiararlo definitivo e rilassare i suoi archi uscenti. La coda di priorità contiene i vertici ancora da sistemare.

```
Dijkstra(G,w,s)
 for all v: v.d<-∞; v.π<-nil ; s.d<-0
 S<-∅ ; Q<-MakePriorityQueue(V)
 while Q≠∅       // inv: Q = V\S ∧ ∀v∈S. v.d = δ(s,v)
    u<-Extract-Min(Q); S<-S∪{u}
    for all v in Adj[u]: if v.d > u.d + w(u,v): v.d<-u.d+w(u,v); v.π<-u; Decrease-Key(v,v.d,Q)
```

Esempio delle slide (grafo orientato a 5 vertici $\{s, u, y, x, z\}$ con archi $(s,u)=10$, $(s,y)=5$, $(u,y)=2$, $(y,u)=3$, $(u,x)=1$, $(y,x)=9$, $(y,z)=2$, $(x,z)=4$, $(z,x)=6$, $(z,s)=7$; fonte: Moodle, `19_-_Dijkstra_minimum_cost_path.pdf`, p. 14): le estrazioni avvengono nell'ordine $s(0), y(5), z(7), u(8), x(9)$, con aggiornamenti $u: 10\to 8$, $x: \infty\to 14\to 13\to 9$, $z: \infty\to 7$.

<div align="center">

<table>
<tr>
<td align="center"><img src="img/10-dijkstra-inizio.png" height="210" alt="Dijkstra sul grafo di esempio all'inizio: la sorgente s ha distanza 0, gli altri vertici hanno stima infinita"><br><sub>Dijkstra: stato iniziale (slide 14).</sub></td>
<td align="center"><img src="img/10-dijkstra-fine.png" height="210" alt="Dijkstra sul grafo di esempio alla fine: tutti i vertici sono neri e gli archi dell'albero dei cammini minimi sono verdi"><br><sub>Dijkstra: stato finale (slide 19).</sub></td>
</tr>
</table>

</div>


**Correttezza.** L'invariante è che per ogni $v\in S$ vale $v.d=\delta(s,v)$. Per assurdo, sia $u$ il primo vertice inserito in $S$ con $u.d\gt \delta(s,u)$. Sul cammino minimo $p$ da $s$ a $u$ esiste un arco $(x,y)$ con $x\in S$ e $y\notin S$ ($y$ è il primo vertice fuori da $S$). Per la minimalità di $u$, $x.d=\delta(s,x)$; rilassando $(x,y)$, per convergenza $y.d=\delta(s,y)$. Poiché i pesi sono $\ge 0$, $\delta(s,y) \le \delta(s,u) \lt  u.d$. Quindi $y.d \lt  u.d$, ma Extract-Min avrebbe scelto y prima di u: contraddizione.

<p align="center">
<img src="img/10-correttezza.png" width="520" alt="Insieme S dei vertici definitivi, con s e x dentro e il primo vertice u con distanza errata fuori, usato nella dimostrazione per assurdo"><br>
<sub><i>Figura: la dimostrazione di correttezza di Dijkstra (slide 21).</i></sub>
</p>


**Pesi negativi.** Il controesempio è s→u (3), s→v (5), v→u (-4): u viene estratto con 3 e dichiarato definitivo, poi v permetterebbe di arrivare a u con 5-4=1, ma u è già in S, quindi il risultato (3 invece di 1) è sbagliato. Con pesi negativi (e senza cicli negativi) serve **Bellman-Ford**.

**Complessità.** Con heap binario si hanno $\lvert V\rvert$ Extract-Min da $O(\log V)$ e al più $\lvert E\rvert$ Decrease-Key da $O(\log V)$, cioè $O(V \log V + E \log V)$ = $O(E \log V)$ per un grafo connesso. La struttura è analoga a quella di Prim.

## Integrazioni dalle slide (18 e 19)

### Teorema del taglio e greedy
La **dimostrazione del teorema del taglio** è questa. Sia $T$ un MST con $A\subseteq T$ e $(u,v)$ un arco leggero non in $T$. Aggiungere $(u,v)$ a $T$ crea un ciclo, che attraversa il taglio con un altro arco $(x,y)$. Il nuovo albero $T' = T \setminus \lbrace(x,y)\rbrace \cup \lbrace(u,v)\rbrace$ ha $w(T') = w(T) - w(x,y) + w(u,v) \le w(T) \le w(T')$, quindi $T'$ è un MST e contiene $A\cup\lbrace(u,v)\rbrace$. Il **corollario** è che se $C$ è una componente (un albero) della foresta $G_A=(V,A)$ e $(u,v)$ è leggero per $(V_C, V\setminus V_C)$, allora $(u,v)$ è sicuro.

Per quanto riguarda il greedy in generale, servono una scelta greedy (un criterio di appetibilità tale che ogni soluzione ottima si possa modificare in un'altra ottima che lo rispetta) e una sottostruttura ottima. L'esempio didattico è il resto. Per 72 centesimi con monete da 50, 10, 1 il greedy dà $50+10+10+1+1$ ed è ottimo. Introducendo una moneta da 11c, la slide 18 (livello 1) mostra per 15 centesimi il greedy $11+4\times1$ (5 monete), ma nel testo estratto non riporta alcuna soluzione migliore: e infatti con tagli 50, 10, 11, 1 quella soluzione è ottima (l'alternativa $10+5\times1$ ne usa 6), quindi l'esempio del 15 non è un controesempio (possibile errore della slide, o parte grafica non estraibile). Un vero controesempio, verificato a mano da me (livello 4), è 20 centesimi: il greedy dà $11+9\times1$ (10 monete) mentre $10+10$ ne usa 2. [ASSUNZIONE: da verificare: la scelta del 20 come controesempio non proviene dalla slide] In ogni caso il greedy non è sempre ottimo.

### Kruskal e Union-Find
Lo pseudocodice di **MST-Kruskal** usa A (lista degli archi scelti), L (archi ordinati per peso) e P (partizione, cioè Union-Find): `while L≠nil: (u,w)=Head(L); if Find(u,P)≠Find(w,P) then A:=A∪{(u,w)}; Union(u,w,P)`; L:=Tail(L). L'**invariante** ha quattro punti:
1. $\exists T$ MST con $A\subseteq T$;
2. gli archi di $A$ collegano vertici nella stessa parte;
3. ogni parte $U\in P$ con $A[U]$ è un albero di $G_A$;
4. gli archi scartati non sono in $T\setminus A$.

Se $U=W$ l'arco chiuderebbe un ciclo, quindi non è in $T$; se $U\ne W$ attraversa il taglio $(U,V\setminus U)$, che rispetta $A$, ed è leggero, quindi è sicuro.

L'ADT **Union-Find** ha MakeSet(U) (partizione discreta), Union(x,y,P) e Find(x,P), che restituisce il rappresentante r(X). Si realizza con una **foresta di alberi pozzo** (vettore dei padri) la cui radice è il rappresentante; u e w stanno nella stessa parte se e solo se Find(u)=Find(w). Con l'**unione per rango** (l'albero più basso diventa figlio dell'altro) e la **compressione del cammino** (Find appiattisce il cammino percorso) si ha MakeSet $O(n)$ e Find/Union $O(m \log n)$ ammortizzato su $m$ operazioni (rif. Cormen §21.3).

<p align="center">
<img src="img/10-union-find.png" width="540" alt="Foresta di alberi che rappresenta gli insiemi Union-Find, con radice x che punta a se stessa, e la tabella dei vettori con i puntatori ai padri"><br>
<sub><i>Figura: Union-Find con una foresta di alberi (slide 36).</i></sub>
</p>


<p align="center">
<img src="img/10-unione-per-rango.png" width="520" alt="Unione per rango: l'albero di altezza minore con radice h diventa figlio della radice x dell'albero più alto"><br>
<sub><i>Figura: unione per rango (slide 38).</i></sub>
</p>


<p align="center">
<img src="img/10-compressione-cammino.png" width="560" alt="Compressione del cammino: dopo una Find tutti i nodi del cammino puntano direttamente alla radice d"><br>
<sub><i>Figura: compressione del cammino (slide 39).</i></sub>
</p>


### Prim
Per **MST-Prim** l'invariante è:
1. $\exists T$ MST con $A\subseteq T$;
2. $V[A]$ sono i vertici neri o grigi, cioè $V\setminus\lbrace v\in Q \mid v.key=\infty\rbrace$;
3. se $v\in Q$ e $v.key\lt \infty$ allora $v.key=w(u,v)$ per qualche $u\in V[A]\setminus Q$, per cui l'arco minimo tra V[A]\Q e la frontiera è leggero per A.

I colori hanno questo significato: bianchi (key=∞), grigi (frontiera, key<∞), neri (già nell'albero). I costi sono MakePriorityQueue (BuildHeap) $O(n \log n)$ secondo le slide (ma in realtà $O(n)$), Extract-Min $O(\log n)$, Decrease-Key $O(\log n)$ (per risalita), quindi $O(m \log n)$; poiché $G$ è connesso, $n=O(m)$.

### Altri algoritmi per i cammini minimi
**Bellman-Ford** (1957) gestisce i pesi negativi e costa $O(\vert V\vert \cdot \vert E\vert )$; **Pape-D'Esopo** (1974) è superpolinomiale nel caso peggiore ma quasi lineare su grafi planari o stradali con $\lvert E\rvert=O(\lvert V\rvert)$. La dimostrazione del lemma dei sottocammini procede per assurdo: $\delta(u,z)=w(pqr)=w(p)+w(q)+w(r) \gt  w(p)+w(q')+w(r)$ se $q'$ fosse migliore di $q$. La condizione di Bellman è $\delta(s,v) \le \delta(s,u)+w(u,v)$, e va ricordato che $v.d$ **è sempre una stima in eccesso**: $v.d \ge \delta(s,v)$.

In **Dijkstra** la coda Q è uno heap minimo con v.key = v.d. Esempio delle slide (grafo orientato a 5 vertici $\{s,u,y,x,z\}$ con archi $(s,u)=10,(s,y)=5,(u,y)=2,(y,u)=3,(u,x)=1,(y,x)=9,(y,z)=2,(x,z)=4,(z,x)=6,(z,s)=7$; fonte: Moodle, `19_-_Dijkstra_minimum_cost_path.pdf`, p. 14): i $d$ finali dopo le estrazioni sono $s=0, y=5, z=7, u=8, x=9$ (ordine di estrazione), con aggiornamenti $10\to 8$, $14\to 13\to 9$.

## Esercizi svolti collegati

Due esecuzioni a mano di Dijkstra (con stato della coda e cammini minimi) e la dimostrazione di esistenza dell'MST in un grafo connesso pesato sono nel [§10 Grafi](12-esercizi-svolti.md#10-grafi); lì si spiega a parole anche il ruolo della coda di priorità (nodi con cammino minimo ancora ignoto, priorità = stima).

## Cose da saper fare all'esame
**Scritto**
- Eseguire Kruskal (ordine archi, Union-Find) e Prim (da un vertice dato) e Dijkstra su un grafo dato con tabella di d, π, ordine di estrazione.
- Dimostrare la correttezza di Dijkstra (invariante + assurdo); mostrare un controesempio con peso negativo.
- Enunciare/usare il teorema del taglio per giustificare Kruskal/Prim.

**Orale**
- Differenza Kruskal/Prim; cosa sono arco sicuro, taglio, arco leggero; perché Dijkstra non funziona con pesi negativi; complessità con heap vs altre code.

## Dubbi
- Implementazioni di Union-Find (array/alberi con rango) e pseudocodice completo di Kruskal/Prim non nel doc (solo descrizione).
- Dijkstra con array non ordinato ($O(V^2)$) non menzionato nella slide 19 (che dà solo $O(E \log V)$ con heap): costa $\Theta(V^2)$ perché l'estrazione del minimo è una ricerca lineare, ed è preferibile allo heap sui grafi densi (fonte: Wikipedia, "Dijkstra's algorithm", https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm).


---

## Approfondimento ufficiale: Slide 19 — Dijkstra's Algorithm (de'Liguoro, Horvath)

- **Definizione del problema (Single-Source Shortest Path)**: dato un grafo orientato pesato $G=(V,E)$ con pesi non negativi $w \ge 0$ e sorgente $s \in V$, costruire un albero dei cammini minimi $G_\pi = (V_\pi, E_\pi)$ radicato in $s$ tale che $V_\pi \subseteq V$ sia l'insieme dei nodi raggiungibili da $s$ e ogni cammino $s \leadsto v$ in $G_\pi$ abbia peso minimo $\delta(s,v)$.
- **Confronto algoritmi**:
  - **Dijkstra (1959)**: richiede $w \ge 0$, complessità $O(|E|\log|V|)$ (struttura analoga a Prim con coda di priorità).
  - **Bellman-Ford (1957)**: ammette pesi negativi (rileva cicli negativi), complessità $O(|V|\cdot|E|)$.
  - **Pape-D'Esopo (1974)**: complessità super-polinomiale nel caso pessimo, ma quasi lineare in $|V|$ se $|E|=O(|V|)$ e grafo planare (es. reti stradali reali).
- **Proprietà fondamentali**:
  1. **Sottocammini ottimi**: ogni sottocammino di un cammino minimo è a sua volta minimo (dimostrazione per assurdo).
  2. **Disuguaglianza triangolare**: $\delta(u,v) \le \delta(u,z) + \delta(z,v)$.
  3. **Condizione di Bellman**: per ogni arco $(u,v)$, $\delta(s,v) \le \delta(s,u) + w(u,v)$.
  4. **Rilassamento (`Relax(u,v,w)`)**: se $v.d > u.d + w(u,v)$, aggiorna $v.d \leftarrow u.d + w(u,v)$ e $v.\pi \leftarrow u$. Se inizialmente $v.d = \infty$, vale sempre $v.d \ge \delta(s,v)$.
  5. **Lemma di convergenza**: se $s \leadsto u \to v$ è un cammino minimo e prima di `Relax(u,v,w)` si ha $u.d = \delta(s,u)$, allora dopo il rilassamento $v.d = \delta(s,v)$.
- **Correttezza (invariante di ciclo)**: ad ogni iterazione $Q = V \setminus S$ e $\forall v \in S.\; v.d = \delta(s,v)$. Dimostrazione per assurdo sul primo vertice $u$ estratto con $u.d \ne \delta(s,u)$: considerato il primo nodo $y \in V \setminus S$ lungo il cammino minimo $s \leadsto x \to y \leadsto u$, per convergenza $y.d = \delta(s,y) \le \delta(s,u) \le u.d$, ma poiché $u$ è scelto prima di $y$ si ha $u.d \le y.d$, da cui $u.d = \delta(s,u)$.
- **Controesempio con pesi negativi**: grafo con archi $(s,u)=3$, $(s,v)=5$, $(v,u)=-4$. Dijkstra estrae $u$ per primo con $u.d = 3$ e lo fissa in $S$, poi estrae $v$ con $v.d=5$, ma il cammino minimo reale è $\delta(s,u) = 5 - 4 = 1 \ne 3$.

# 03 - Cardinalità e induzione
Fonte: Drive "Logica Matematica - Appunti" (Cenni di Cardinalità, Le diverse forme del Principio di Induzione), "Formulario" (tabelle cardinalità), "Sintesi" §8. $(\mathrm{ET}) =$ esercizio tipo svolto da me.

## Mappa

Il capitolo ha due metà legate da un tema comune: ragionare sull'infinito. La prima misura la "taglia" degli insiemi tramite biezioni e iniezioni (equipotenza, ≾, Cantor-Schröder-Bernstein, numerabili, teorema di Cantor su $P(X)$, continuo). La seconda studia le diverse forme del principio di induzione (semplice, da k, forte, strutturale, principio del minimo, invarianti di ciclo), che sono lo strumento per dimostrare proprietà di infiniti oggetti costruiti passo dopo passo.

- [Cardinalità](#cardinalità)
- [Induzione](#induzione)
- [Esercizi svolti (dalle fonti)](#esercizi-svolti-dalle-fonti)
- [Esercizi tipo (ET)](#esercizi-tipo-et)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## Cardinalità
Per confrontare insiemi infiniti non si possono contare gli elementi, ma si possono accoppiare. Due insiemi sono equipotenti, $X\simeq Y (|X|=|Y|)$, quando esiste una biezione tra loro, e questa è una relazione di equivalenza. Si scrive $|X|\le |Y|$ (X≾Y) quando esiste un'iniezione $X\to Y$, il che per $X\neq \varnothing$ equivale a dire che esiste una suriezione $Y\to X$. Un insieme è finito se è equipotente a $\{0,\dots ,n-1\}$; l'infinito è semplicemente il non-finito, e lo si riconosce perché ha una biezione con un suo sottoinsieme proprio ($n\mapsto n+1$ tra $\mathbb{N}$ e $\mathbb{N}\setminus \{0\}$) e contiene una copia di $\mathbb{N}$.

Il teorema che rende maneggevole questo confronto è quello di **Cantor-Schröder-Bernstein (CSB)**: se $|X|\le |Y|$ e $|Y|\le |X|$ allora $|X|=|Y|$. È utilissimo perché costruire due iniezioni è quasi sempre più facile che costruire una biezione (per esempio per [0,1] contro (0,1)). L'idea della prova: date le iniezioni $f:X\to Y$ e $g:Y\to X$, si definisce $F(A)=g[Y\setminus f[X\setminus A]]$, una funzione monotona su $P(X)$, che è un reticolo completo; per il teorema di Tarski-Knaster ha un punto fisso A, e la biezione usa f su A e $g^{-1}$ fuori da A (i dettagli nel file 06).

Un insieme è **numerabile** se è equipotente a $\mathbb{N}$, cioè se si può elencare come x0,x1,…. Il quadro dei casi principali è il seguente.

| Insieme | Cardinalità | Tecnica |
|---|---|---|
| $\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{N}\times \mathbb{N}$, primi | numerabile | $\mathbb{Z}$: 0,-1,1,-2,2…; $\mathbb{N}\times \mathbb{N}$: diagonale/quadrata; $\mathbb{Q}$: suriezione da $\mathbb{Z}\times \mathbb{N}^{*}$ |
| $\mathbb{N}^{<\mathbb{N}}$ (sequenze finite), programmi Java, A* | numerabile | $f(\langle m0..mk\rangle )=p0^{m0+1}\cdot \dots \cdot pk^{mk+1}$ |
| $\mathbb{R}, P(\mathbb{N}), \{0,1\}^\mathbb{N}, \mathbb{N}^\mathbb{N}$, [a,b], $\mathbb{R}^{2}$ | continuo $=$ |$P(\mathbb{N})$| | più che numerabile |

Alcune regole di calcolo:
- il prodotto, l'unione e l'intersezione di insiemi numerabili sono numerabili;
- se A è infinito e $|B|\le |A|$ allora $|A\times B|=|A|$;
- se A è infinito e B finito allora $A\setminus B$ ha ancora cardinalità |A|.

La distinzione da non perdere è tra le sequenze **finite** su un alfabeto numerabile, che sono numerabili (si codificano con i numeri primi come in tabella), e le sequenze **infinite** $A^\mathbb{N} $ con $|A|\ge 2$, che sono più che numerabili. Vale anche il principio dei cassetti: se $m>n$ oggetti sono in n cassetti, un cassetto ne contiene almeno 2.

Che esistano insiemi non numerabili lo mostra **Cantor**: $|X|<|P(X)|$. La prova è diagonale: se esistesse una $g:X\to P(X)$ suriettiva, l'insieme $Y=\{x|x\notin g(x)\}$ sarebbe g(x̄) per qualche x̄, e allora $x̄\in Y\Leftrightarrow x̄\notin Y$, assurdo. Ne segue $|\mathbb{N}|<|P(\mathbb{N})|$ e quindi una gerarchia infinita di infiniti sempre più grandi. Il continuo è proprio la cardinalità di $P(\mathbb{N})$: $|\mathbb{R}|=|P(\mathbb{N})|$, perché $\mathbb{R}≾P(\mathbb{Q})$ tramite $r\mapsto \{q\in \mathbb{Q}|q<r\}$ (iniettiva per la densità di $\mathbb{Q}$), e $\mathbb{R}^{2}\simeq \mathbb{R}$ intrecciando le espansioni decimali (con l'avvertenza che $0,499\dots =0,500\dots$, che si risolve con CSB).

## Induzione
L'induzione serve a dimostrare $\forall n P(n)$ senza verificare infiniti casi. Nella forma **semplice** si dimostra la base $P(0)$ e il passo $\forall n(P(n)\to P(n+1))$, dove $P(n)$ è l'ipotesi induttiva e $P(n+1)$ la tesi: l'idea è una catena di modus ponens che da $P(0)$ arriva a ogni $P(n)$. Se serve, la base può essere un k qualunque e il passo vale per $n\ge k$. La forma **forte** assume l'ipotesi per tutti i casi precedenti, $\forall n(\forall m<n P(m) \to  P(n)) \Rightarrow  \forall nP(n)$, ed è quella adatta quando il passo richiede un caso molto più piccolo di n-1 (per esempio le fattorizzazioni, dove servono divisori $\ll  n-1$).

Con l'induzione forte è strettamente imparentato il **principio del minimo** (buon ordinamento): ogni $A\subseteq \mathbb{N}$ non vuoto ha un minimo, che equivale all'assenza di catene discendenti infinite. Lo si usa anche per la terminazione dei cicli, esibendo una funzione variante a valori in $\mathbb{N}$ che decresce strettamente a ogni iterazione. L'induzione **strutturale** estende lo schema agli insiemi definiti ricorsivamente ($\mathrm{Prop}(L)$, Term, Fml): si verifica la proprietà sugli atomi e si mostra che si trasmette lungo le regole di costruzione, il che equivale a un'induzione sull'altezza ht.

In informatica l'induzione si presenta come **invariante di ciclo**: per `while(b) S` si trova una proprietà vera prima del ciclo e preservata da S. Si distingue la correttezza parziale (se il programma termina, l'output è corretto) dalla totale (termina ed è corretto). Per la divisione per sottrazioni l'invariante è $X=q\cdot D+r$. Alcuni casi classici completano il quadro:
- **fallacia**: nella "dimostrazione" sulle n rette per un punto il passo da $n=2$ a 3 fallisce, perché le due sotto-famiglie non condividono due rette;
- **ricoprimento**: un quadrato $2^n$ a cui manca un quadretto si ricopre con tessere a L dividendolo in 4 blocchi $2^{n-1}$ e mettendo una tessera L al centro;
- **Chomp**: su una tavoletta $n\times n$ si toglie un blocco ($n-1)\times (n-1$) e si replica simmetricamente.

## Esercizi svolti (dalle fonti)
1. $\sum _{i=0}^n$ i $= n(n+1)/2$: base $0=0$; passo: $n(n+1)/2+(n+1)=(n+1)(n+2)/2$.
2. $\sum _{i=0}^n (2i+1)=(n+1)^{2}$: passo $(n+1)^{2}+2(n+1)+1=(n+2)^{2}$.
3. 3 | $n^{3}$-n: ($n+1)^{3}-(n+1)=(n^{3}-n)+3(n^{2}+n) = 3k+3(n^{2}+n$).
4. $2n+1<2^n$ falsa per $n=0,1,2$, vera $\forall n\ge 3$: base $P(3)$: $7<8$.
5. $16^n$ termina in $6 (n\ge 1)$.
6. Ogni $n\ge 2$ si scrive come prodotto di primi: minimo controesempio n è composto $n=m\cdot l$, m,l<n -> contraddizione.
7. $\mathrm{lh}(P)$ multiplo di 3 (induzione su ht, vedi file 01).

## Esercizi tipo (ET)
- **ET1** Passo di $2n+1<2^n$ da $n\ge 3$: $2(n+1)+1=(2n+1)+2<2^n+2\le 2^n+2^n=2^{n+1}$ (usa $2^n$$\ge 2$ per $n\ge 1$).
- **ET2** Passo di $16^n$: $16^{n+1}$$=16^n\cdot 16$; ultima cifra $6\cdot 6=36 -> 6$.
- **$\mathrm{ET3} \mathbb{Q}$ numerabile: $\mathbb{Q}≾\mathbb{Z}\times \mathbb{N}^{*}$ via $p/q\mapsto (p,q)$ in forma ridotta (iniettiva) e $\mathbb{N}\subseteq \mathbb{Q}$, poi CSB; oppure $\mathbb{Z}\times \mathbb{N}^{*}$ numerabile e suriezione su $\mathbb{Q}$.
- **ET4** L'insieme delle funzioni $f:\mathbb{N}\to \{0,1\}$ ha cardinalità continua: $\simeq P(\mathbb{N})$ via funzione caratteristica. Diagonale: dato un elenco f0,f1,… la $g(n)=1-f_n(n)$ differisce da ogni $f_n$.
- **ET5** Ogni sottoinsieme infinito S di $\mathbb{N}$ è numerabile: elenco in ordine crescente $s0=\mathrm{min} S, s_{k+1}=\mathrm{min}(S\setminus \{s0..sk\})$ (principio del minimo) $->$ biezione $k\mapsto s_k$.
- **ET6** Dim. $|\mathbb{Z}|=|\mathbb{N}|$: $f(n)=n/2$ se n pari, $-(n+1)/2$ se dispari (biezione).

## Esercizi svolti collegati

La cardinalità è esercitata in [file 08 §7](08-esercizi-ed-esami-svolti.md#7-cardinalità): $R^{n} \approx  R$, il fatto che $N^N$ ha la cardinalità del continuo (iniezione nei grafici più Cantor-Schröder-Bernstein), l'insieme delle funzioni iniettive o biettive, le sequenze finite binarie, le sequenze senza ripetizioni, l'insieme dei programmi, i numeri diadici e i termini chiusi del linguaggio $\{f, a\}$. Nell'[Esercizio 1 d'esame](08-esercizi-ed-esami-svolti.md#1-esercizio-1-quesiti-a-risposta-multipla) ricorrono i sottoinsiemi di NN "più che numerabili" e le stringhe X*. L'induzione ha un'intera sezione, [§8](08-esercizi-ed-esami-svolti.md#8-induzione-e-ricorsione), con ogni sommatoria, divisibilità, disuguaglianza e definizione ricorsiva del libretto e dei vecchi esami, l'induzione forte (francobolli, parentesi di un prodotto) e l'errore nella "dimostrazione" che tutti i naturali coincidono (il passo da 1 a 2 non regge).

## Cose da saper fare all'esame
- Classificare un insieme (finito / numerabile / continuo) e **motivare** (biezione o $\mathrm{iniezione}+\mathrm{CSB}$; diagonale; sequenze finite vs infinite).
- Dimostrazioni per induzione (sommatorie, divisibilità, disuguaglianze con base k), scrivendo base / ipotesi / passo / tesi.
- Spiegare l'argomento diagonale di Cantor; enunciare CSB.
- Individuare l'errore in una "dimostrazione" induttiva (passo che non regge per i primi n).

## Dubbi
- Verificato: la notazione corretta per le sequenze finite (inclusi i programmi Java su un alfabeto finito) è $X^{<\mathbb{N}}$ (se $X$ è finito o numerabile, $X^{<\mathbb{N}}$ è numerabile), non $X^{\mathbb{N}}$ (fonte: Moodle, `2.4 - Cenni di Cardinalita-Moodle.pdf`, pp. 15-16, 22).
- Verificato: nella prova per induzione della somma dei primi $n+1$ naturali il risultato è $(n+1)(n+2)/2$, e la disuguaglianza è $2n+1 < 2^n$ (gli errori negli appunti originali erano artefatti di conversione; fonte: Moodle, `3.1 - Le Diverse Forme del Principio di Induzione-Moodle.pdf`).
- Verificato: la dimostrazione completa di Cantor-Schröder-Bernstein via Knaster-Tarski si trova nelle slide sui reticoli: su $\langle \mathcal{P}(X), \subseteq \rangle$ (ordine completo) la funzione $F(A) = g[Y \setminus f[X \setminus A]]$ è monotona, quindi ha un punto fisso $A = F(A)$, da cui $f[X \setminus A] = Y \setminus g^{-1}[A]$; la biezione cercata è $h(x) = f(x)$ se $x \notin A$ e $h(x) = g^{-1}(x)$ se $x \in A$ (attenzione: $f$ agisce fuori da $A$ e $g^{-1}$ su $A$; fonte: Moodle, `7.1 - Reticoli-Moodle.pdf`, pp. 18-19).
- ET5 e ET6 (e gli altri ET) sono miei, non tratti dalle fonti: controllare con le slide.


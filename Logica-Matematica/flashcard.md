# Flashcard - Logica Matematica
Formato D/R. Appello 2027-02-08; soglia: 18/32 con almeno 10 nel 1° esercizio (risposta multipla, ogni opzione V/F indipendente). [INT] $=$ esempio/ET integrato da me negli appunti, non dalle fonti. [DA VERIFICARE] $=$ punto dubbio negli appunti.

## 01 - Logica proposizionale

D: Quando è falsa $A\to B?$
R: Solo con $A=1$ e $B=0$. Se $A=0$ è vera per verità vacua (nessun nesso causale richiesto).

D: Come si traduce "A ma B" / "A però B"?
R: $A\land B$.

D: $\lor$ è inclusivo o esclusivo? Come si esprime $A\oplus B?$
R: $\lor$ è inclusivo. $A\oplus B \equiv  \lnot (A\leftrightarrow B)$.

D: Valutazione aritmetica dei connettivi (v in $\{0,1\})?$
R: $v(\lnot P)=1-v(P)$; $\land =\mathrm{min}$; $\lor =\mathrm{max}$; $v(P\to Q)=\mathrm{max}\{1-v(P),v(Q)\}$; $v(P\leftrightarrow Q)=1-|v(P)-v(Q)|$.

D: Quante righe ha la tavola con k lettere? Regola di metodo per le conseguenze?
R: $2^k$ righe. Una SOLA tavola con le colonne di premesse e conclusione (mai tavole separate).

D: Equivalenze dell'implicazione?
R: $A\to B \equiv  \lnot A\lor B \equiv  \lnot B\to \lnot A$ (contronominale); $\lnot (A\to B) \equiv  A\land \lnot B$.

D: Leggi di De Morgan?
R: $\lnot (A\land B) \equiv  \lnot A\lor \lnot B$; $\lnot (A\lor B) \equiv  \lnot A\land \lnot B$.

D: $A\to B$ equivale a $B\to A?$
R: No. Controesempio $A=0, B=1 (1$ vs 0). Equivale solo alla contronominale $\lnot B\to \lnot A$. [INT]

D: $A\leftrightarrow B$ come si riscrive?
R: ($A\to B)\land (B\to A$).

D: ($A\to B)\land (A\to C$) a cosa equivale?
R: $A\to (B\land C)$.

D: Quali insiemi di connettivi sono funzionalmente completi?
R: $\{\lnot ,\lor \}, \{\lnot ,\land \}, \{\lnot ,\to \}$; NAND e NOR da soli. NON completi: $\{\lnot ,\leftrightarrow \}$ e $\{\lnot ,\oplus \}$.

D: Come si esprime $\lnot P$ e $P\land Q$ con il solo NAND?
R: $\lnot P \equiv  P\uparrow P$; $P\land Q \equiv  (P\uparrow Q)\uparrow (P\uparrow Q)$.

D: Modus ponens, legge della disgiunzione, ex falso?
R: $P\to Q, P \models  Q$; $P\lor Q, \lnot P \models  Q$; $P\land \lnot P \models  Q$ (vacuamente vera: nessuna interpretazione rende vere le premesse).

D: Come si costruisce Prop(L)?
R: $\mathrm{Prop0} =$ atomi (A); $\mathrm{Prop}(n+1) = \mathrm{Prop}(n) \cup  \{(\lnot P)\} \cup  \{(P□Q)\}$; $\mathrm{Prop}(L) =$ unione di tutti gli stadi.

D: Altezza $\mathrm{ht}(P)$: valori e regola?
R: Atomo 0; negazione +1; binario $= \mathrm{max}\{\mathrm{ht}\}+1 (\mathrm{NON}$ la somma). ht $=$ altezza dell'albero - 1.

D: Lunghezza lh: quanto vale per un atomo e che proprietà ha?
R: $\mathrm{lh}((A))=3$; lh è sempre multiplo di 3 (induzione su ht). Se lh non è multiplo di 3 la stringa non è formula.

D: Come si trova il connettivo principale di una stringa?
R: Secondo simbolo $\lnot  ->$ negazione. Se "(", contatore parentesi fino alla ")" che chiude (torna a 0): il simbolo subito dopo è il connettivo principale.

D: Priorità e associatività dei connettivi nella scrittura abbreviata?
R: $\lnot  > \land  > \lor  > \to  > \leftrightarrow$, associazione a destra: $A\to B\to C \equiv  A\to (B\to C)$. $\lnot A\lor B \neq  \lnot (A\lor B)$.

D: Cos'è un'interpretazione e una valutazione?
R: i: $L\to \{0,1\}$ sulle lettere; i* è la sua estensione unica a tutte le formule (composizionalità). i*(P) dipende solo dalle lettere che occorrono in P (irrilevanza).

D: Quando i è modello di P? E di un insieme $\Gamma ?$
R: i $\models  P$ se $i*(P)=1$. i $\models  \Gamma$ se soddisfa ogni elemento di $\Gamma$ (per $\Gamma$ finito $=$ la congiunzione).

D: $\Gamma =\{A,\lnot A\}$: ogni elemento è soddisfacibile. L'insieme?
R: Insoddisfacibile. Soddisfacibilità dei singoli elementi non implica quella dell'insieme.

D: Tautologia, soddisfacibile, contraddizione in base alla colonna finale?
R: Tautologia $=$ tutta 1; soddisfacibile $=$ almeno un 1; contraddizione $=$ tutta 0. Ogni tautologia è soddisfacibile; "non contraddizione" $\neq$ "tautologia".

D: Definizione di $\Gamma  \models  Q$ e come si confuta?
R: Ogni interpretazione che rende vere tutte le premesse rende vera Q. Si confuta con un controesempio: premesse a 1, conclusione a 0.

D: Tre "ponti" tra conseguenza, validità e soddisfacibilità?
R: $P_{1}..\mathrm{Pn} \models  Q \Leftrightarrow  \models  (P_{1}\land ..\land \mathrm{Pn})\to Q$; P valida $\Leftrightarrow  \lnot P$ insoddisfacibile; $\Gamma  \models  Q \Leftrightarrow  \Gamma \cup \{\lnot Q\}$ insoddisfacibile (metodo per assurdo).

D: Differenza tra $\equiv$ e $\leftrightarrow ?$
R: $\equiv$ è relazione tra formule (stesse colonne); $\leftrightarrow$ è un connettivo dentro una formula. $P\equiv Q \Leftrightarrow  \models P\leftrightarrow Q \Leftrightarrow  P\models Q$ e $Q\models P$.

D: $A\to B, \lnot B \models  \lnot A$ vale? Perché?
R: Sì (modus tollens). Per assurdo: $A=1$ e $B=0$ (da $\lnot B$) rendono falsa $A\to B$, contraddizione. [INT]

D: $A\to B, B\to C \models  A\to C$ vale?
R: Sì (sillogismo ipotetico). Se $A=1, C=0$: da $A\to B$ si ha $B=1$ ma allora $B\to C=0$. [INT]

D: $A\lor (B\to C) \models  A\land B?$ 
R: No. Controesempio $A=B=C=0$ (premessa 1, conclusione 0).

D: $\{A\lor B, \lnot A\lor C\} \models  B\lor C?$
R: Sì (risoluzione). Se $B=C=0$ allora $A=1$ e $A=0$, impossibile. [INT]

D: ($(A\to \lnot B)\land (B\to \lnot A))\to (A\lor B$) è tautologia?
R: No. Controesempio $A=B=0$.

D: ($(C\to A)\land \lnot B)\to (A\lor B$): classificazione?
R: Vera ovunque tranne $A=B=C=0$: soddisfacibile, non tautologia.

D: Errore del Formulario sulla soddisfacibilità di un insieme?
R: Dice "un'unica interpretazione": serve ALMENO UNA interpretazione che renda vere tutte le formule (fonte: Moodle, `4.3 - Conseguenza logica, validità, soddisfacibilita-Moodle.pdf`, p. 2).

## 02 - Insiemi, relazioni, funzioni

D: Principio di estensionalità e come si prova $A=B?$
R: $A=B \Leftrightarrow  \forall x(x\in A\leftrightarrow x\in B)$. Si prova con la doppia inclusione $A\subseteq B$ e $B\subseteq A$. Ordine e ripetizioni non contano.

D: Appartenenza vs inclusione? $\varnothing$ e inclusione?
R: $1\in \mathbb{N}$ ma pari $\subseteq  \mathbb{N}$. $\varnothing \subseteq A$ per ogni A (verità vacua).

D: Corrispondenza connettivi-operazioni insiemistiche?
R: $\cap  \leftrightarrow  \land$; $\cup  \leftrightarrow  \lor$; $A\setminus B = x\in A\land x\notin B$; $A△B=(A\cup B)\setminus (A\cap B)$; $A^C$$=U\setminus A$.

D: Unione e intersezione di famiglia $(\mathrm{Ai})i\in I?$
R: $\cup  = \{x | \exists i x\in \mathrm{Ai}\}$; $\cap  = \{x | \forall i x\in \mathrm{Ai}\}$.

D: De Morgan per insiemi?
R: $(A\cup B)^C = A^C\cap B^C$; $(A\cap B)^C = A^C\cup B^C$ (la fonte testuale scriveva $\cap$ nel secondo per refuso; fonte: Moodle, `2.1 - Insiemi-Moodle.pdf`, p. 10).

D: Come si confuta un'identità insiemistica con la tavola di verità?
R: La riga con esito F indica il tipo di punto x controesempio. Es. $A\cap (B\cup C) \neq  A\cup (B\cap C)$: $A=\{1\}, B=C=\varnothing  -> sx=\varnothing , dx=\{1\}$. [INT]

D: |P(A)| se $|A|=n? P(\{1\})$ e $P(P(\{1\}))?$
R: $2^n$. Con $A=\{1\}$: $P(A)=\{\varnothing ,A\}$; $P(P(A))=\{\varnothing ,\{\varnothing \},\{A\},\{\varnothing ,A\}\}$.

D: Prodotto $A\times B$ e $A^n$?
R: $A\times B =$ coppie ordinate (($0,1)\neq (1,0$)); $A^n =$ n-uple.

D: Definizione di relazione n-aria e di dom, rng, inversa?
R: Sottoinsieme di $A_{0}\times ..\times A(n-1)$. $\mathrm{dom}(R)=\{a|\exists b \mathrm{aRb}\}$; $\mathrm{rng}(R)=\{b|\exists a \mathrm{aRb}\}$; $R^{-1}$$=\{(b,a)|(a,b)\in R\}$.

D: Definisci riflessiva, simmetrica, antisimmetrica, transitiva, irriflessiva.
R: $\forall x$ xRx; $\mathrm{xRy}\to \mathrm{yRx}$; $\mathrm{xRy}\land \mathrm{yRx}\to x=y$; $\mathrm{xRy}\land \mathrm{yRz}\to \mathrm{xRz}$; $\forall x\lnot \mathrm{xRx}$.

D: Antisimmetria è il contrario di simmetria?
R: NO. Una relazione può essere simmetrica e antisimmetrica (la sola diagonale), oppure nessuna delle due.

D: Preordine, ordine parziale, ordine stretto, equivalenza?
R: Preordine $= \mathrm{rifl}+\mathrm{trans}$; ordine $= \mathrm{rifl}+\mathrm{antisim}+\mathrm{trans}$; ordine stretto $= \mathrm{irrifl}+\mathrm{trans}$; equivalenza $= \mathrm{rifl}+\mathrm{sim}+\mathrm{trans}$.

D: "Avere intersezione non vuota" tra insiemi: che proprietà ha?
R: Riflessiva e simmetrica, non transitiva.

D: Ortogonalità tra rette: proprietà? Parallelismo?
R: Ortogonalità: simmetrica, né riflessiva né transitiva. Parallelismo: equivalenza.

D: Equivalenza e partizione: cosa corrisponde?
R: Classi [$a]=\{x|\mathrm{xEa}\}$ formano una partizione (blocchi non vuoti, disgiunti, unione $= A$); quoziente $A/E =$ insieme delle classi. Ogni partizione dà un'equivalenza.

D: R su $\mathbb{Z}$: xRy $\Leftrightarrow  3 |$ x-y. Che relazione è? Quante classi?
R: Equivalenza (rifl: 0; sim: $x-y\to y-x$; trans: somma). 3 classi [0],[1],[2]; $\mathbb{Z}/R$ ha 3 elementi. [INT]

D: $R=\{(1,1),(1,2),(2,2)\}$ su $\{1,2\}?$
R: Riflessiva, antisimmetrica, transitiva: ordine; non simmetrica. [INT]

D: Divisibilità in $\mathbb{N}$: minimo e massimo?
R: 1 è minimo, 0 è massimo (ogni numero divide 0).

D: Regole del diagramma di Hasse?
R: Punti $=$ elementi; linea tra x e y (y sopra) solo se y copre x. Si omettono cappi e archi derivati dalla transitività.

D: Coperture di Div(20)?
R: 1-2, 1-5, 2-4, 2-10, 5-10, 4-20, 10-20. [INT]

D: Hasse di Div(105)?
R: Coperture 1-3,1-5,1-7; 3-15,3-21; 5-15,5-35; 7-21,7-35; 15-105,21-105,35-105: cubo booleano (3 primi). [INT]

D: Quando f: $A\to B$ è funzione?
R: Totalità ($\forall a\exists b$) e univocità (un solo b per ogni a).

D: Dominio, codominio, immagine: differenza?
R: Dominio A, codominio B, immagine $\mathrm{rng}(f)=\{f(a)\} \subseteq  B$. La suriettività dipende dal codominio dichiarato.

D: f[C] e $f^{-1}$[D]?
R: f[C] immagine di $C\subseteq A$; $f^{-1}$[$D]=\{a|f(a)\in D\}$ è sempre un insieme (anche vuoto). $f^{-1}$(b) è ambigua: evitarla.

D: ($g\circ f)(x$) con $f=x^{2}$, $g=2x+3?$
R: $2x^{2}+3$; $(g\circ f)(2)=11$.

D: Perché la sottrazione non è operazione su $\mathbb{N}?$ E $\langle \mathbb{N},-\rangle$ è struttura?
R: $3-5\notin \mathbb{N}$: non è chiusa/totale. Non è L-struttura. Su $\mathbb{Z}$ invece sì.

D: Definisci iniettiva, suriettiva, biettiva.
R: Inj: $f(a1)=f(a2)\Rightarrow a1=a2$ (al più una freccia in arrivo); surj: $\forall b\exists a f(a)=b$; bij: entrambe, esiste l'inversa $f^{-1}$.

D: Test grafico di iniettività e suriettività?
R: Retta orizzontale taglia il grafico in al più un punto $=$ inj; in almeno un punto $=$ surj.

D: Iniettiva e suriettiva coincidono?
R: Solo tra insiemi finiti di pari cardinalità (cassetti). Nell'infinito no: $n\mapsto n+1$ in $\mathbb{N}$ è inj non surj; + : $\mathbb{N}^{2}\to \mathbb{N}$ è surj non inj.

D: $f(x)=3x+4 \mathbb{R}\to \mathbb{R}?$
R: Biettiva. 

D: $h(x)=2|x| \mathbb{R}\to \mathbb{R}?$
R: Né iniettiva ($h(1)=h(-1)$) né suriettiva (niente negativi).

D: $k(x)=-2|x| \mathbb{R}\to \mathbb{R}?$
R: Non iniettiva; suriettiva sul codominio $\le 0 (b\le 0 \leftarrow  x=-b/2)$, ma NON suriettiva come $\mathbb{R}\to \mathbb{R}$. Attenzione al codominio dichiarato.

D: g: $\mathbb{Q}\to \mathbb{R}, g(x)=3x+4$: controesempio corretto di non suriettività?
R: $4+3\sqrt{2}$ (irrazionale) non è raggiunto. Il controesempio 1/2 degli Esercizi è sbagliato ($x=-7/6\in \mathbb{Q}$; verificato sulla definizione di suriettività in `2.3 - Funzioni-Moodle.pdf`).

D: Vero o falso: f iniettiva e B finito $\Rightarrow  A$ finito?
R: Vero. Anche: f suriettiva e A finito $\Rightarrow  B$ finito.

D: Vero o falso: f iniettiva $\Rightarrow$ ogni controimmagine ha esattamente un elemento?
R: Falso (può essere vuota). Falso anche: f iniettiva e B infinito $\Rightarrow  A$ infinito.

D: Equivalenza indotta da f: $X\to Y?$
R: $x1 R_f x2 \Leftrightarrow  f(x1)=f(x2)$; proiezione canonica $X\to X/R_f$. Per $x^{2}$ le classi sono $\{r,-r\}$; per la congruenza mod $n z1\equiv z2$ mod n.

## 03 - Cardinalità e induzione

D: Quando $X \simeq  Y$ (equipotenti)? E $|X|\le |Y|?$
R: $\simeq$: esiste una biezione (relazione di equivalenza). $|X|\le |Y|$: esiste un'iniezione $X\to Y$ (per $X\neq \varnothing$ equivale a una suriezione $Y\to X$).

D: Enuncia Cantor-Schröder-Bernstein.
R: Se $|X|\le |Y|$ e $|Y|\le |X|$ allora $|X|=|Y|$. Utile perché due iniezioni sono più facili di una biezione (es. [0,1] e (0,1)).

D: Idea della prova di CSB?
R: Date $f:X\to Y, g:Y\to X$ iniettive, $F(A)=g[Y\setminus f[X\setminus A]]$ è monotona su $\mathcal{P}(X)$ (ordine completo); per Knaster-Tarski ha un punto fisso $A = F(A)$; biezione $h(x) = f(x)$ per $x \notin A$ e $g^{-1}(x)$ per $x \in A$ (fonte: Moodle, `7.1 - Reticoli-Moodle.pdf`, pp. 18-19).

D: Definizione di insieme finito e caratterizzazione dell'infinito?
R: Finito $=$ equipotente a $\{0..n-1\}$. Infinito $=$ non finito: ha una biezione con un suo sottoinsieme proprio e contiene una copia di $\mathbb{N}$.

D: Quali sono numerabili: $\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{N}\times \mathbb{N}$, primi?
R: Tutti numerabili. $\mathbb{Z}$: 0,-1,1,-2,2..; $\mathbb{N}\times \mathbb{N}$: diagonale; $\mathbb{Q}$: suriezione da $\mathbb{Z}\times \mathbb{N}^{*}$.

D: Biezione $\mathbb{Z}\leftrightarrow \mathbb{N}?$
R: $f(n)=n/2$ se n pari, $-(n+1)/2$ se dispari. [INT]

D: Perché $\mathbb{Q}$ è numerabile (via CSB)?
R: $\mathbb{Q}≾\mathbb{Z}\times \mathbb{N}^{*}$ con $p/q\mapsto (p,q)$ in forma ridotta (iniettiva) e $\mathbb{N}\subseteq \mathbb{Q}$; poi CSB. [INT]

D: Cardinalità di $\mathbb{R}, P(\mathbb{N}), \{0,1\}^\mathbb{N}, \mathbb{N}^\mathbb{N}$, [a,b], $\mathbb{R}^{2}?$
R: Tutti il continuo $= |P(\mathbb{N})|$, più che numerabili.

D: Sequenze finite vs infinite su un alfabeto?
R: Finite (A*, $\mathbb{N}^{}$<ℕ}, programmi Java) numerabili, codifica f(<m0..mk>$)=p0^{m0+1}\cdot ..\cdot pk^{mk+1}$. Infinite $A^\mathbb{N} $ con $|A|\ge 2$: continuo.

D: Quali operazioni preservano la numerabilità e quali regole su A infinito?
R: Prodotto, unione e intersezione di numerabili sono numerabili. A infinito, $|B|\le |A| \Rightarrow  |A\times B|=|A|$; A infinito, B finito $\Rightarrow  |A\setminus B|=|A| (A\setminus B$ infinito).

D: Enuncia il principio dei cassetti.
R: Se $m>n$ oggetti sono in n cassetti, un cassetto ne contiene almeno 2.

D: Teorema di Cantor e sua prova?
R: $|X|<|P(X)|$. Se $g:X\to P(X)$ fosse suriettiva, $Y=\{x|x\notin g(x)\}=g(x̄)$ darebbe $x̄\in Y\Leftrightarrow x̄\notin Y$: assurdo.

D: Perché $|\mathbb{R}|=|P(\mathbb{N})|?$
R: $\mathbb{R}≾P(\mathbb{Q})$ via $r\mapsto \{q\in \mathbb{Q}|q<r\}$ (iniettiva per densità di $\mathbb{Q}$); $P(\mathbb{N})≾\mathbb{R}$; poi CSB. $\mathbb{R}^{2}\simeq \mathbb{R}$ intrecciando i decimali ($0,499..=0,500$.. risolto con CSB).

D: Funzioni $\mathbb{N}\to \{0,1\}$: cardinalità e diagonale?
R: Continuo ($\simeq P(\mathbb{N})$ via funzione caratteristica). Dato un elenco f0,f1,.., $g(n)=1-f_n(n)$ differisce da ogni $f_n$. [INT]

D: Ogni sottoinsieme infinito $S\subseteq \mathbb{N}$ è numerabile: perché?
R: $s0=\mathrm{min} S, s_{k+1}=\mathrm{min}(S\setminus \{s0..sk\})$ (principio del minimo): $k\mapsto s_k$ è biezione. [INT]

D: Schema dell'induzione semplice.
R: Base $P(0) +$ passo $\forall n(P(n)\to P(n+1)) (P(n)$ ipotesi induttiva, $P(n+1)$ tesi) $\Rightarrow  \forall n P(n)$. Base può partire da k, passo per $n\ge k$.

D: Induzione forte?
R: $\forall n(\forall m<n P(m) \to  P(n)) \Rightarrow  \forall n P(n)$. Adatta quando il passo usa casi molto più piccoli di n-1 (es. fattorizzazioni).

D: Principio del minimo e uso?
R: Ogni $A\subseteq \mathbb{N}$ non vuoto ha minimo ($\equiv$ nessuna catena discendente infinita). Per terminazione dei cicli: funzione variante in $\mathbb{N}$ strettamente decrescente.

D: Induzione strutturale?
R: Per insiemi definiti ricorsivamente ($\mathrm{Prop}(L)$, Term, Fml): proprietà vera sugli atomi e trasmessa dalle regole di costruzione; equivale all'induzione su ht.

D: Invariante di ciclo; correttezza parziale vs totale?
R: Per while(b) S: proprietà vera prima del ciclo e preservata da S. Parziale $=$ se termina, output corretto; totale $=$ termina ed è corretto. Divisione per sottrazioni: $X=q\cdot D+r$.

D: $\sum _{i=0}^n$ i e $\sum _{i=0}^n (2i+1)?$
R: $n(n+1)/2$ (passo: $n(n+1)/2+(n+1)=(n+1)(n+2)/2$) e $(n+1)^{2}$ (passo: $(n+1)^{2}+2(n+1)+1=(n+2)^{2}$).

D: Induzione: 3 | $n^{3}$-n.
R: $(n+1)^{3}-(n+1) =$ ($n^{3}$$-n)+3(n^{2}+n) = 3k+3(n^{2}+n$), divisibile per 3.

D: $2n+1<2^n$: per quali n vale e come si prova?
R: Falsa per $n=0,1,2$; vera $\forall n\ge 3$. Base $P(3)$: $7<8$. Passo: $2(n+1)+1=(2n+1)+2<2^n+2\le 2^n+2^n=2^{n+1}$ ($2^n$$\ge 2$). Trappola: la base parte da 3.

D: $16^n$ termina in $6 (n\ge 1)$: passo?
R: $16^{n+1}$$=16^n\cdot 16$, ultima cifra $6\cdot 6=36 -> 6$. [INT]

D: Ogni $n\ge 2$ è prodotto di primi: schema di prova?
R: Induzione forte / minimo controesempio: n composto, $n=m\cdot l$ con m,l<n, ciascuno prodotto di primi -> contraddizione.

D: Dove fallisce la "dimostrazione" induttiva sulle n rette per un punto?
R: Nel passo da $n=2$ a $n=3$: le due sotto-famiglie non condividono due rette. Il passo non regge per i primi n.

D: Ricoprimento di un quadrato $2^n$ senza un quadretto con tessere a L?
R: Si divide in 4 blocchi $2^{n-1}$, una tessera L al centro (tocca i 3 blocchi senza buco) e si applica l'ipotesi induttiva ai 4 blocchi.

## 04 - Logica del primo ordine

D: Componenti di un linguaggio del primo ordine?
R: $L =$ Const $\cup$ Fun $\cup$ Rel (con arietà), variabili Vbl, uguaglianza $=$, connettivi $\lnot \land \lor \to \leftrightarrow$, quantificatori $\forall \exists$.

D: Differenza fondamentale tra termini e formule?
R: I termini denotano ELEMENTI (variabili, costanti, f(t1..tk)); le formule hanno valore di verità. Una relazione non costruisce termini: f(R(x,y)) è un errore.

D: Formule atomiche?
R: R(t1..tn) con $n=\mathrm{ar}(R)$, oppure $t1=t2$.

D: Come si riconosce se una stringa senza virgole è un termine?
R: Primo simbolo variabile/costante $=$ primo argomento; se è funzione h, l'argomento arriva alla ")" che bilancia h; si ripete per $\mathrm{ar}(f)$ argomenti. Arietà violata ($f(xx)$ con ar $f=1) ->$ non è termine.

D: Cosa sono i termini in $L=\{+,\cdot ,1\}?$
R: I polinomi a coefficienti in $\mathbb{N}$: $+(+(\cdot (x,x),\cdot (+(1,1),x)),1)$ è $x^{2}$$+2x+1$; $3 = 1+(1+1)$.

D: Priorità in FOL?
R: $\lnot ,\forall ,\exists$ legano più di tutti ma solo la formula atomica o parentesizzata seguente; poi $\land ,\lor$ (stessa priorità: NON si possono mescolare senza parentesi, es. $A\land B\lor C$ è priva di significato); poi $\to ,\leftrightarrow$ (associazione a destra). $\forall zP(z)\to Q(z) = (\forall zP(z))\to Q(z)$; serve $\forall z(P(z)\to Q(z))$ (fonte: Moodle, `4.1 - Sintassi della logica proposizionale-Moodle.pdf`, p. 24).

D: Occorrenza libera o vincolata?
R: Si parla di occorrenze, non di lettere: vincolata se subito dopo $\forall /\exists$ o nel raggio di un quantificatore su quella variabile. La stessa lettera può essere libera e vincolata nella stessa formula.

D: Calcolo ricorsivo di FV?
R: Atomica: tutte le variabili; $\mathrm{FV}(\lnot \psi )=\mathrm{FV}(\psi )$; $\mathrm{FV}(\psi □\chi )=\mathrm{FV}(\psi )\cup \mathrm{FV}(\chi )$; $\mathrm{FV}(\forall x\psi )=\mathrm{FV}(\exists x\psi )=\mathrm{FV}(\psi )\setminus \{x\}$.

D: Cos'è un enunciato? Cosa significa $\varphi (x1..xn)?$
R: Formula con $\mathrm{FV}=\varnothing$ (a cui ha senso chiedere se vale in una struttura). $\varphi (x1..xn)$ significa $\mathrm{FV}(\varphi )\subseteq \{x1..xn\}$ (limite superiore).

D: FV e ht di $(\forall x(P(x,y)\to \exists z R(z,x)))\lor S(z)?$
R: $\mathrm{FV}=\{y,z\} (z$ di $S(z)$ libera, z di $R(z,x)$ vincolata). $\mathrm{ht}=4$. [INT]

D: Definizione di L-struttura.
R: Dominio $A\neq \varnothing$; ogni relazione $R -> R^A\subseteq A^n$; ogni funzione $f -> f^A$:$A^n$$\to A$ TOTALE; ogni costante $c -> c^A\in A$. $\langle \mathbb{N},-\rangle$ non è struttura.

D: Come si valuta un termine in una struttura con assegnazione?
R: Variabile $=$ elemento assegnato; costante $c^A$; $f(t1..tk) = f^A$($t1^A$,..,tk^A). Dipende solo dalle variabili che occorrono.

D: Quando $A \models  \exists y\psi$ e $A \models  \forall y\psi ?$
R: $\exists$: esiste $b\in A$ tale che $\psi$ è vera sostituendo b a y; $\forall$: per ogni $b\in A$. L'assegnazione data a y viene ignorata (sovrascritta).

D: Quali occorrenze contano nell'assegnazione?
R: Solo quelle LIBERE. In $\exists z(P(x,z)\land P(z,y))$ in $\langle \mathbb{N},<\rangle$ con 2/x, 4/y, 4/z: vera con $z=3$; 4/z non conta.

D: Definisci validità, soddisfacibilità, insoddisfacibilità in FOL.
R: Valida ($\models \varphi$): vera in OGNI struttura; soddisfacibile: esiste $A\models \varphi$; insoddisfacibile: nessuna. $\Gamma  \models  \varphi$: ogni $A\models \Gamma$ ha $A\models \varphi  (\Gamma$ anche infinito).

D: Tre usi di $\models$ in FOL?
R: $A\models \varphi [ā/x̄]$ (soddisfazione), $\models \varphi$ (validità), $\Gamma \models \varphi$ (conseguenza).

D: Ponti in FOL?
R: $\varphi$ valida $\Leftrightarrow  \lnot \varphi$ insoddisfacibile; $\Gamma \models \varphi  \Leftrightarrow  \Gamma \cup \{\lnot \varphi \}$ insoddisfacibile; $\psi 1..\psi n\models \varphi  \Leftrightarrow  \models (\psi 1\land ..\land \psi n)\to \varphi$; $\varphi \equiv \psi  \Leftrightarrow$ stessi modelli $\Leftrightarrow  \models \varphi \leftrightarrow \psi$.

D: Metodo di dimostrazione in FOL (nessuna tavola di verità)?
R: Soddisfacibilità, non-validità, non-conseguenza: si ESIBISCE una struttura (modello/contromodello). Validità e conseguenza: argomento generale PER OGNI struttura.

D: Negazione dei quantificatori?
R: $\lnot \forall xP \equiv  \exists x\lnot P$; $\lnot \exists xP \equiv  \forall x\lnot P$.

D: $\exists$ distribuisce su $\land ? \forall$ su $\lor ?$
R: $\exists x(P\land Q) \models  \exists xP\land \exists xQ$ ma non viceversa. $\forall$ distribuisce su $\land$ con equivalenza; su $\lor$ vale solo $(\forall xP\lor \forall xQ) \models  \forall x(P\lor Q)$ (tutti pari o dispari, non tutti pari o tutti dispari). $\exists$ distribuisce su $\lor$ con equivalenza.

D: Controesempio a $\exists xP(x)\land \exists xQ(x) \models  \exists x(P(x)\land Q(x))?$
R: $A=\langle \{0,1\}, P=\{0\}, Q=\{1\}\rangle$: $\exists xP\land \exists xQ$ è vera ma $\exists x(P\land Q)$ è falsa. [INT]

D: $\forall x\exists y x<y$ e $\exists y\forall x x<y$ in $\langle \mathbb{N},<\rangle ?$ Che ne segue?
R: Prima vera ($y=x+1$), seconda falsa (nessun massimo, nemmeno $y<y$). Quindi $\forall x\exists yP \nvDash  \exists y\forall xP$; contromodello $\langle \mathbb{N},<\rangle$. L'implicazione inversa $\exists y\forall x \models  \forall x\exists y$ vale.

D: $\exists z(x<z\land z<y)$ in $\langle \mathbb{N},<\rangle$ con 2/x, 3/y; poi con 2/x, 4/y?
R: Falsa (nessun n con $2<n<3$); vera con $4 (n=3)$. [INT]

D: $\forall x\forall y\exists z(z+y=x)$: in $\mathbb{Z}, \mathbb{N}, \mathbb{Z}$ con + letto come prodotto?
R: Vera in $\mathbb{Z}$; falsa in $\mathbb{N}$ (manca la sottrazione); falsa in $\mathbb{Z}$ con prodotto.

D: $\exists x\forall y P(x,y)$ in $\langle \mathbb{N},\le \rangle , \langle \mathbb{Z},\le \rangle , \langle \mathbb{N},\ge \rangle ?$
R: Vera in $\langle \mathbb{N},\le \rangle  (x=0)$; falsa in $\langle \mathbb{Z},\le \rangle$ (nessun minimo) e in $\langle \mathbb{N},\ge \rangle$ (nessun massimo).

D: Densità $\forall x\forall y(R(x,y)\to \exists z(z\neq x\land z\neq y\land R(x,z)\land R(z,y)))$: dove vale?
R: Vera in $\langle \mathbb{R},<\rangle$, falsa in $\langle \mathbb{Z},<\rangle$.

D: $\forall x R(x,x)$ è valida? Soddisfacibile?
R: Soddisfacibile ($\langle \mathbb{N},\le \rangle$), non valida ($\langle \mathbb{N},<\rangle$). [INT]

D: $\forall y\exists x f(x)=y$: valida?
R: Soddisfacibile (f identità) ma non valida (f costante in un dominio con 2 elementi).

D: Assiomi di equivalenza e di ordine come enunciati?
R: Equivalenza: $\forall xR(x,x), \forall x\forall y(R(x,y)\to R(y,x))$, trans. Ordine: rifl, antisim $\forall x\forall y(R(x,y)\land R(y,x)\to x=y)$, trans. Indipendenza: $\langle \mathbb{N},\le \rangle$ soddisfa $\mathrm{rifl}+\mathrm{trans}$ ma non sim.

D: Enunciato di primalità in $L=\{f,c\}$: $\varphi$: $\forall x\forall y(f(x,y)=c\to \forall z f(x,z)=z \lor  \forall z f(y,z)=z)?$
R: Vera in $\langle \mathbb{N},\cdot ,17\rangle$, falsa in $\langle \mathbb{N},\cdot ,12\rangle$. $\forall z f(x,z)=z$ definisce $x=1$.

D: Linearità $\forall x\forall y(R(x,y)\lor R(y,x))$ in $\langle \mathrm{Div}(k),|\rangle$: per quali k vale?
R: Se e solo se k è potenza di un primo: per $1\le k\le 10, k\in \{1,2,3,4,5,7,8,9\}$; non per 6 e 10.

D: $\forall x\exists y(x<y) \land$ irriflessività $\land$ transitività: modelli?
R: Soddisfacibile ($\langle \mathbb{N},<\rangle$) ma senza modelli finiti. [INT]

D: ET: $\forall x(S(x)\to P(x)), \forall x(A(x,c)\to S(x)) \models  \forall x(A(x,c)\to P(x))?$
R: Sì. Sia $A\models \mathrm{premesse}$, a con $A(a,c)$: dalla 2ª $S(a)$, dalla 1ª $P(a)$. Vale per ogni A e a. [INT]

## 05 - Formalizzazione

D: Procedura di formalizzazione?
R: 1) Fissa linguaggio e universo (se universo $\mathbb{R}$ serve $N(x)$ per $\mathbb{N}$). 2) Costanti $=$ nomi propri, predicati $=$ proprietà/legami, funzioni. 3) Traduci con le regole d'oro e controlla le variabili libere. 4) Se manca una costante, de-sugaring ($2 = 1+1$).

D: Traduzione di "Ogni P è Q" e "Esiste un P che è Q"?
R: $\forall x(P(x)\to Q(x))$ e $\exists x(P(x)\land Q(x))$.

D: Perché $\forall x(P\land Q)$ e $\exists x(P\to Q)$ sono quasi sempre errori?
R: $\forall x(P\land Q)$ dice che TUTTO è P; $\exists x(P\to Q)$ è banalmente vera appena c'è un elemento non-P.

D: "Nessun P è Q"?
R: $\forall x(P(x)\to \lnot Q(x)) \equiv  \lnot \exists x(P(x)\land Q(x))$.

D: "Non tutti i P sono Q"?
R: $\exists x(P(x)\land \lnot Q(x))$. Diverso da "tutti i P sono non-Q".

D: "Arbitrariamente grandi" vs "sufficientemente grandi" per P?
R: Arbitrariamente: $\forall x\exists y(x<y\land P(y))$. Sufficientemente: $\exists x\forall y(x<y\to P(y))$.

D: Quando serve il predicato di restrizione?
R: Solo se l'universo è più grande del dominio dell'enunciato (es. universo $\mathbb{R}$ e frase su $\mathbb{N}$).

D: "x è pari" e "x è dispari" in $\langle \mathbb{N},+\rangle ?$
R: $\exists y(x=y+y)$; $\lnot \exists y(x=y+y)$.

D: Come definire "x è zero" in $\langle \mathbb{N},+\rangle$ e "x è uno" in $\langle \mathbb{N},\cdot \rangle ?$
R: $\psi 0(x)$: $\forall y(x+y=y)$; $\psi 1(x)$: $\forall y(x\cdot y=y)$.

D: "x è primo" in $\langle \mathbb{N},+,\cdot \rangle ?$
R: $\lnot \psi 0(x)\land \lnot \psi 1(x)\land \forall y\forall z(y\cdot z=x\to y=x\lor z=x)$.

D: "x è primo" in $\langle \mathbb{N},\cdot ,1\rangle$ e in $\langle \mathbb{N},1,<,+,|\rangle ?$
R: $\lnot (x=1)\land \forall y\forall z(y\cdot z=x\to y=1\lor z=1)$; $1<x\land \forall y(y|x\to y=1\lor y=x)$.

D: "z $= \mathrm{sup}\{x,y\}$" come formula?
R: $\psi (x,y,z)\land \forall w(\psi (x,y,w)\to z\le w)$, con $\psi  = x\le z\land y\le z$ (maggiorante). Sup $=$ minimo dei maggioranti.

D: "Ogni primo $>2$ è dispari" senza la costante 2?
R: $\forall x(1+1<x\land pr(x)\to \lnot ((1+1)|x))$.

D: "Ogni elemento non nullo ha inverso" (in $\cdot )?$
R: $\forall x(\lnot \forall z(z\cdot x=x)\to \exists y\forall z((y\cdot x)\cdot z=z))$.

D: "Almeno due P" e "almeno tre P"?
R: $\exists x\exists y(x\neq y\land P(x)\land P(y))$; $\exists x\exists y\exists z(x\neq y\land x\neq z\land y\neq z\land P(x)\land P(y)\land P(z))$.

D: "Al più uno P" e "esiste un unico P"?
R: $\forall x\forall y(P(x)\land P(y)\to x=y)$; $\exists x(P(x)\land \forall y(P(y)\to y=x))$.

D: "Al più 2 Q" ed "esattamente 2"?
R: Al più 2: $\lnot \exists x\exists y\exists z(\mathrm{distinti}\land Q(x)\land Q(y)\land Q(z))$. Esattamente $2 =$ almeno $2 \land$ al più 2.

D: f iniettiva e f suriettiva come enunciati?
R: $\forall x\forall y(f(x)=f(y)\to x=y)$; $\forall y\exists x f(x)=y$.

D: Parentele con $B(x,y)=x$ genitore di y: fratelli y,z?
R: $\exists x(B(x,y)\land B(x,z)\land y\neq z)$.

D: Nonno x di y; zio y di z?
R: Nonno: $\exists w(B(x,w)\land B(w,y))$. Zio y di z: $\exists w\exists x(B(w,z)\land B(x,w)\land B(x,y)\land w\neq y)\land D(y)$ (zia: $\lnot D(y)$).

D: Primo tra due quadrati consecutivi $(L=\{\cdot ,<,1,+,P\})?$
R: $\forall x(1<x\to \exists z(P(z)\land x\cdot x<z\land z<(x+1)\cdot (x+1)))$.

D: "Ogni naturale $\neq 0$ è somma di due naturali distinti" in $\mathbb{N}$ e in $\mathbb{R}?$
R: $\mathbb{N}$: $\forall x(x\neq 0\to \exists y\exists z(y\neq z\land y+z=x))$. In $\mathbb{R}$ servono $N(x), N(y), N(z)$.

D: Ladro gentiluomo: $\forall x(L(x)\to \lnot O(x)$) $\land  \exists x(L(x)\land G(x)\land O(x)$) è coerente?
R: No: le due parti sono contraddittorie (nessun ladro onesto contro un ladro gentiluomo onesto).

D: Goldbach in $L=\{+,\cdot ,<,1,P\}?$
R: $\forall x((\exists y x=y+y)\land (1+1)<x \to  \exists u\exists v(P(u)\land P(v)\land x=u+v))$. [INT]

D: "Esiste un massimo" ($L=\{R\}$, massimo $= R(y,x)$) e sua negazione?
R: $\exists x\forall y R(y,x)$. Negazione: $\forall x\exists y\lnot R(y,x)$ (confermato per dualità dei quantificatori, fonte: Moodle, `6.4 - Formalizzazione-Moodle.pdf`). [INT]

D: "Chi studia passa" ($S\to P$): contronominale e trappola?
R: Contronominale $\lnot P\to \lnot S$. NON equivale a $\lnot S\to \lnot P$. [INT]

D: Costante o funzione per "capoufficio"/"Donatella"?
R: Dipende dalla struttura: Donatella (nome proprio) $=$ costante c; capoufficio di $x =$ funzione $c(x)$.

D: Equivalenza utile per spostare quantificatori?
R: $\forall x\forall y\forall z(G(y,x)\land G(z,y)\to A(x,z)) \equiv  \forall x\forall y(\exists z(G(z,x)\land G(y,z))\to A(x,y))$.

D: Massimo/minimo/due predecessori distinti da un Hasse?
R: Massimo: $\forall y(y\le x)$; minimo: $\forall y(x\le y)$; due predecessori: $\exists y\exists z(y\neq z\land R(y,x)\land R(z,x))$. Strategia: a strati partendo da minimo e massimo.

D: Retta per due punti distinti, esistenza e unicità?
R: $\forall x\forall y(P(x)\land P(y)\land x\neq y\to \exists z(R(z)\land Q(x,z)\land Q(y,z)\land \forall w(R(w)\land Q(x,w)\land Q(y,w)\to z=w)))$.

## 06 - Ordini e reticoli

D: Definizione di sup e inf di $X\subseteq P$.
R: Maggiorante $= p \ge$ ogni $x\in X$. sup $X =$ MINIMO dei maggioranti (unico, se esiste); inf $X =$ massimo dei minoranti.

D: Quando il sup non esiste?
R: Se l'insieme dei maggioranti non ha minimo. Es. $\{a,b,c,d\}, a,b<c,d$ con c,d incomparabili: $\{a,b\}$ ha maggioranti $\{c,d\}$ senza minimo, non è reticolo. [INT]

D: Definizione di reticolo; esempi?
R: Poset non vuoto in cui ogni coppia ha sup (join $\lor$) e inf (meet $\land$). Esempi: catene, $\mathrm{Div}(n)$ (mcm, $\mathrm{MCD}), P(X)$ con $\subseteq  (\cup ,\cap )$.

D: Come ordine e operazioni si determinano a vicenda?
R: $x\le y \Leftrightarrow  x\land y=x \Leftrightarrow  x\lor y=y$.

D: Principio di dualità?
R: $R^{-1}$ dà il poset duale; un enunciato valido in tutti i reticoli vale anche col duale (scambiando $\land \leftrightarrow \lor$ e invertendo $\le$).

D: Due assiomatizzazioni del reticolo?
R: $L_{ord}$: rifl, antisim, trans + esistenza di sup e inf. $L_{ret}$: commutatività e associatività di $\land ,\lor  +$ assorbimento $(x\lor y)\land y=y, (x\land y)\lor y=y$.

D: Reticolo completo; Dedekind; $\mathbb{R}?$
R: Completo: sup X e inf X esistono per OGNI $X\subseteq P$ (anche vuoto/infinito); ogni reticolo finito è completo. Dedekind (totali): ogni $X\neq \varnothing$ limitato ha sup. $\langle \mathbb{R},\le \rangle$ è Dedekind-completo ma NON reticolo completo; [a,b] sì.

D: $\langle \mathbb{Q}\cap [0,1],\le \rangle$ è reticolo completo?
R: È reticolo (totale) ma non completo: $X=\{q|q^{2}<1/2\}$ non ha sup in $\mathbb{Q}$. [INT]

D: Enuncia Tarski-Knaster.
R: P reticolo completo, $f:P\to P$ monotona $\Rightarrow  f$ ha almeno un punto fisso.

D: Dimostrazione di Tarski-Knaster?
R: $A=\{x|x\le f(x)\}, a=\mathrm{sup} A$. $x\in A \Rightarrow  x\le a \Rightarrow  x\le f(x)\le f(a)$, quindi $a\le f(a)$. Per monotonia $f(a)\le f(f(a))$, cioè $f(a)\in A$, quindi $f(a)\le a$. Antisimmetria: $f(a)=a$.

D: $f(n)=n+1$ su $\mathbb{N}$: contraddice Tarski-Knaster?
R: No: $\langle \mathbb{N},\le \rangle$ non è reticolo completo (manca sup di $\mathbb{N}$). Su [0,1] ogni f monotona ha punto fisso. [INT]

D: Monotona, antitona, omomorfismo di reticoli?
R: Monotona: $x\le y\Rightarrow f(x)\le f(y)$; antitona: $f(y)\le f(x)$. Omomorfismo: $f(a\land b)=f(a)\land f(b), f(a\lor b)=f(a)\lor f(b)$ (implica monotona); isomorfismo $=$ omomorfismo biettivo.

D: Sottoreticolo e sottoreticolo completo: trappola?
R: Sottoreticolo $=$ chiuso per $\land ,\lor$ di R. S sottoreticolo e reticolo completo NON implica sottoreticolo completo ($\mathrm{sup}_R(X)\le \mathrm{sup}_S(X)$ per X infinito).

D: Distributività: leggi e semplificazione?
R: $x\land (y\lor z)=(x\land y)\lor (x\land z)$ e $x\lor (y\land z)=(x\lor y)\land (x\lor z)$; basta che valga una delle due (ciascuna implica l'altra).

D: In ogni reticolo vale $(x\land y)\lor (x\land z) \le  x\land (y\lor z)?$
R: Sì: $x\land y\le x\land (y\lor z)$ e $x\land z\le x\land (y\lor z)$, quindi anche il sup. L'altra disuguaglianza richiede la distributività. [INT]

D: Teorema di Birkhoff?
R: Un reticolo è distributivo $\Leftrightarrow$ non contiene sottoreticoli isomorfi a N5 (pentagono) o M3 (diamante con 3 atomi incomparabili). $\mathrm{Div}(n)$ e $P(X)$ sono distributivi.

D: $\mathrm{Div}(12)$: elementi, $4\lor 6, 4\land 6, 2\lor 3?$ Distributivo?
R: 1,2,3,4,6,12. $4\lor 6=\mathrm{mcm}=12$; $4\land 6=\mathrm{MCD}=2$; $2\lor 3=6$. Reticolo distributivo. [INT]

D: $\mathrm{Div}(30)$ è distributivo?
R: Sì ($\mathrm{Div}(n)$ lo è sempre; $\mathrm{Div}(30)$ è il cubo booleano su 2,3,5).

D: Somma disgiunta $P\sqcup Q$ è un reticolo?
R: Mai (se P,Q non vuoti): mancano i sup tra elementi di P e di Q.

D: Somma lineare $P\oplus Q$ e prodotto $P\times Q?$
R: $P\oplus Q$: P sotto Q, è reticolo se lo sono P e Q. $P\times Q$: $(p,q)\le (p',q') \Leftrightarrow  p\le p'$ e $q\le q'$, operazioni componente per componente.

D: Down(P)?
R: Segmenti iniziali ($y\le x\in X\Rightarrow y\in X$); sottoreticolo di $P(P)$ chiuso per $\cup ,\cap$: sempre reticolo distributivo.

D: Punti dubbi su N5 e M3 negli appunti?
R: In $N_5$ ci sono $\mathbf{0}, \mathbf{1}$, a sinistra la catena $c < a$ e a destra $b$: $(a\land b)\lor(a\land c) = c \neq a = a\land(b\lor c)$ (fonte: Moodle, `7.1 - Reticoli-Moodle.pdf`, p. 11). La "nuance" slide 23 mostra un reticolo a 6 elementi (massimo $d$, tre nodi $a,c,b$, due nodi $a\land c, b\land c$, minimo $\mathbf{0}$) dove $(a\lor b)\land c = (a\land c)\lor(b\land c) = c$ ma $(a\land b)\lor c = c \neq d = (a\lor c)\land(b\lor c)$ (fonte: Moodle, `7.1 - Reticoli-Moodle.pdf`, p. 12).

## 07 - Trappole d'esame

D: Soglia di superamento e struttura del 1° esercizio?
R: $\ge 18/32$ con $\ge 10$ nel 1° esercizio (14 pt, 7 quesiti a risposta multipla da 2 pt; ogni opzione V/F indipendente, "A e B" falsa se una parte è falsa). Es. 2: aperto (9 pt, ordini/reticoli, insiemi di verità o conseguenza logica); Es. 3: formalizzazione (9 pt) (fonte: Moodle, `EsameLogica.pdf` e `EsameLogica_soluzioni_v1.pdf` 2026).

D: Trappola: ht binario e lh?
R: ht $= \mathrm{max}+1$ (non somma); ht $=$ altezza albero - 1; lh atomo $= 3$ e sempre multiplo di 3.

D: Trappola: tavole di verità per conseguenze?
R: Una sola tavola per premesse e conclusione.

D: Trappola: assegnazioni e quantificatori?
R: Contano solo le occorrenze libere; $\exists z/\forall z$ sovrascrivono il valore assegnato a z.

D: Trappola: simboli di relazione e di funzione?
R: Una relazione non costruisce termini. Una funzione deve essere totale nella struttura ($\langle \mathbb{N},-\rangle$ non è struttura).

D: Trappola: quantificatori e connettivi?
R: $\forall$ con $\to , \exists$ con $\land$. $\forall x\exists y \neq  \exists y\forall x$. In $\forall zP\to Q$ il quantificatore copre solo P.

D: Trappola: finito vs infinito (funzioni)?
R: $\mathrm{inj}\Leftrightarrow \mathrm{surj}$ solo tra finiti di pari cardinalità. f inj e B infinito non dà A infinito; la controimmagine di una inj può essere vuota.

D: Trappola: cardinalità, riepilogo?
R: Sequenze finite numerabili, infinite continuo; $\mathbb{R}, P(\mathbb{N}), \mathbb{N}^\mathbb{N}, \{0,1\}^\mathbb{N}$ stesso continuo; $\mathbb{Q}, \mathbb{Z}, \mathbb{N}\times \mathbb{N}$ numerabili.

D: V/F: A infinito e B finito $\Rightarrow  A\setminus B$ infinito?
R: Vero (ha ancora cardinalità |A|).

D: V/F: $\exists x\forall y R(x,y) \models  \forall y\exists x$ R(x,y)? E il viceversa?
R: Vero (dato x0 per tutti, per ogni y prendi x0). Il viceversa è falso: $R(x,y)\Leftrightarrow x=y$ su $\mathbb{N}$.

D: V/F: biezione tra $\mathbb{Q}$ e $\mathbb{Z}\times \mathbb{N}?$
R: Vero, entrambi numerabili.

D: V/F: sequenze infinite di $\{0,1\}$ sono numerabili?
R: Falso, continuo.

D: V/F: $\langle \mathbb{N},-\rangle$ è una L-struttura per $L=\{f\}, f$ binario?
R: Falso (non totale).

D: Trappola: divisibilità e sup?
R: 0 massimo, 1 minimo. Sup $=$ MINIMO dei maggioranti e può non esistere.

D: Trappola: distributività?
R: $\mathrm{Div}(n)$ e $P(X)$ sì; con M3 o N5 come sottoreticolo no (Birkhoff).

D: Trappola: induzione con base diversa da 0?
R: Base da k se serve ($2n+1<2^n$ da $n\ge 3$) e verificare che il passo regga per tutti gli n della base.

D: Trappola: codominio e immagine?
R: Suriettività dipende dal codominio dichiarato: $x\mapsto -2|x| \mathbb{R}\to \mathbb{R}\le 0$ è suriettiva, $x\mapsto 2|x| \mathbb{R}\to \mathbb{R}$ no.

D: Trappola: validità vs soddisfacibilità in FOL?
R: Validità: dimostrazione per ogni struttura; soddisfacibilità (o non-validità): un esempio (contro)modello.

D: "Esiste un massimo" vs "esiste un unico P"?
R: Massimo: $\exists x\forall y R(y,x)$. Unico P: $\exists x(P(x)\land \forall y(P(y)\to y=x))$. Non confondere: la seconda richiede "$=$".

D: Formalizza "infiniti primi" e "pari" in $L=\{<,+,P\}$ su $\mathbb{N}$.
R: $\forall x\exists y(x<y\land P(y))$; x pari: $\exists z(x=z+z)$.

D: "Ogni numero tranne un numero finito è somma di due primi"?
R: $\exists x\forall y(x<y\to \exists u\exists v(P(u)\land P(v)\land y=u+v))$.

D: In $\langle \{0,1,2\},<\rangle$: esiste minimo? massimo? $\forall x\exists y(x<y)?$
R: Minimo $V (x=0)$; massimo $V (x=2)$; $\forall x\exists y x<y F (x=2$ non ha y).


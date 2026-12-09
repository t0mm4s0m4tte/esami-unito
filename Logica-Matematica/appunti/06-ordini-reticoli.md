# 06 - Ordini e reticoli
Fonte: Drive "Logica Matematica - Appunti" (Relazioni §9, Reticoli), "Formulario" (Hasse, reticolo), "Sintesi" §9. $(\mathrm{ET}) =$ esercizio tipo svolto da me. Il documento Appunti si interrompe a metà della dimostrazione di CSB (§7).

## Mappa

Questo capitolo prende gli ordini parziali introdotti nel file 02 e ne studia la struttura fine. Si parte da poset, estremo superiore e inferiore, minimo e massimo, e si arriva ai reticoli e alla dualità; si osserva che un reticolo si può vedere sia come struttura relazionale ($L_{ord}$) sia come struttura algebrica ($L_{ret}$). Seguono la completezza e il teorema di Tarski-Knaster, gli omomorfismi e i sottoreticoli, la distributività (con i reticoli proibiti N5 e M3) e alcune costruzioni (somme, prodotti, $\mathrm{Down}(P)$).

- [Poset e reticoli](#poset-e-reticoli)
- [Completezza](#completezza)
- [Morfismi, sottoreticoli](#morfismi-sottoreticoli)
- [Distributività](#distributività)
- [Costruzioni](#costruzioni)
- [Esercizi svolti / tipo (ET)](#esercizi-svolti--tipo-et)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## Poset e reticoli
Un poset $\langle P,\le \rangle$ è un insieme con una relazione riflessiva, antisimmetrica e transitiva. Dato $X\subseteq P$, un **maggiorante** è un elemento p maggiore o uguale a ogni $x\in X$; il **sup X** è il *minimo dei maggioranti* (unico, se esiste) e l'inf X è il massimo dei minoranti. La clausola "se esiste" è essenziale: due elementi incomparabili in fondo, sotto due maggioranti a loro volta incomparabili, non hanno sup, perché l'insieme dei maggioranti non ha un minimo.

Un **reticolo** è un poset non vuoto in cui ogni coppia $\{x,y\}$ ha sup ($x\lor y$, il join) e inf ($x\land y$, il meet); in questo modo $\lor$ e $\land$ diventano vere operazioni binarie. Sono reticoli gli ordini totali (le catene), $\mathrm{Div}(n)$ con la divisibilità ($\lor =\mathrm{mcm}, \land =\mathrm{MCD}$, e risulta distributivo) e $P(X)$ con l'inclusione ($\cup , \cap$). L'ordine e le operazioni si determinano a vicenda: $x\le y \Leftrightarrow  x\land y=x \Leftrightarrow  x\lor y=y$.

Vale una **dualità**: la relazione inversa $R^{-1}$ inverte l'ordine e produce il poset duale $P^\Delta $; di conseguenza se un enunciato scritto con $\{\land ,\lor ,\le \}$ vale in tutti i reticoli, vale anche il suo duale, ottenuto scambiando $\land \leftrightarrow \lor$ e invertendo $\le$. In pratica la dualità dimezza il lavoro nelle dimostrazioni. Un reticolo si può assiomatizzare in due modi: con $L_{ord}$, cioè riflessività, antisimmetria, transitività più l'esistenza di sup e inf, oppure con il linguaggio algebrico $L_{ret}$ ($\sum _{ret}$), cioè commutatività e associatività di $\land$ e $\lor$ più le leggi di assorbimento $(x\lor y)\land y=y$ e $(x\land y)\lor y=y$. Nei diagrammi di Hasse gli elementi più bassi sono più piccoli e si disegna solo la copertura.

## Completezza
Un reticolo è **completo** se sup X e inf X esistono per **ogni** $X\subseteq P$, anche infinito o vuoto; ogni reticolo finito è completo. È una condizione più forte di quella di Dedekind (per gli ordini totali: ogni $X\neq \varnothing$ limitato superiormente ha un sup): $\langle \mathbb{R},\le \rangle$ è Dedekind-completo ma non è un reticolo completo, perché manca di minimo e massimo, mentre l'intervallo [$a,b]\subseteq \mathbb{R}$ lo è.

Il risultato centrale è il teorema di **Tarski-Knaster**: se P è un reticolo completo e $f:P\to P$ è monotona ($x\le y\Rightarrow f(x)\le f(y)$), allora f ha almeno un punto fisso. La dimostrazione considera $A=\{x | x\le f(x)\}$ e $a=\mathrm{sup} A$:
1. per ogni $x\in A$ si ha $x\le a$, quindi $f(x)\le f(a)$ per monotonia, e siccome $x\le f(x)$ si ottiene $x\le f(a)$;
2. dunque $f(a)$ è un maggiorante di A e perciò $a\le f(a)$;
3. applicando f, per monotonia $f(a)\le f(f(a))$, cioè $f(a)\in A$, e allora $f(a)\le a$;
4. per antisimmetria $f(a)=a$.

Il teorema è esattamente ciò che serve a CSB (file 03): la funzione $F:P(X)\to P(X), F(A)=g[Y\setminus f[X\setminus A]]$ è monotona su un reticolo completo, e il suo punto fisso A fornisce la biezione, che usa f su A e $g^{-1}$ fuori.

## Morfismi, sottoreticoli
Una funzione tra poset è monotona se $x\le y\Rightarrow f(x)\le f(y)$ e antitona se $x\le y\Rightarrow f(y)\le f(x)$. Tra reticoli si chiede di più: un **omomorfismo** conserva le operazioni, $f(a\land b)=f(a)\land f(b)$ e $f(a\lor b)=f(a)\lor f(b)$, e ne segue la monotonia; un isomorfismo è un omomorfismo biettivo. Un sottoinsieme $S\subseteq R$ è un sottoreticolo quando è chiuso per $\land$ e $\lor$ di R. Attenzione a un falso amico: che S sia sottoreticolo e reticolo completo **non** implica che sia un sottoreticolo completo, perché per X infinito sup_S(X) può differire da sup_R(X) (si ha $\mathrm{sup}_R(X)\le \mathrm{sup}_S(X)$).

## Distributività
Un reticolo è distributivo quando $x\land (y\lor z)=(x\land y)\lor (x\land z)$ e $x\lor (y\land z)=(x\lor y)\land (x\lor z)$; basta in realtà che valga una delle due leggi, perché globalmente ciascuna implica l'altra. Una caratterizzazione strutturale è data dal teorema di **Birkhoff**: un reticolo è distributivo se e solo se non contiene un sottoreticolo isomorfo a **N5** (il pentagono, in cui a $\land  (b\lor c) \neq  (a\land b)\lor (a\land c)$) o a **M3** (il diamante, con tre atomi incomparabili tra 0 e 1). $\mathrm{Div}(n)$ è sempre distributivo. Per dimostrare che un reticolo non è distributivo, se contiene M3 o N5 come sottoreticolo basta esibire la violazione sui tre elementi.

## Costruzioni
Dai reticoli se ne costruiscono altri, e si vuole sapere quando il risultato è ancora un reticolo:
- la **somma disgiunta** $P\sqcup Q$ (universo $P\times \{0\}\cup Q\times \{1\}$, ordini separati) non è mai un reticolo se P e Q non sono vuoti, perché mancano i sup tra un elemento di P e uno di Q;
- la **somma lineare** $P\oplus Q$ mette ogni elemento di P sotto ogni elemento di Q ed è un reticolo se lo sono P e Q;
- il **prodotto** $P\times Q$ ha ordine $(p,q)\le (p',q') \Leftrightarrow  p\le p'$ e $q\le q'$, con operazioni componente per componente;
- **$\mathrm{Down}(P)$**, l'insieme dei segmenti iniziali ($y\le x\in X\Rightarrow y\in X$), è un sottoreticolo di $P(P)$ chiuso per $\cup$ e $\cap$, e quindi è sempre un reticolo distributivo.

## Esercizi svolti / tipo (ET)
- **$\mathrm{ET1} \{a,b,c,d\}$ con a,b<c,d (c,d incomparabili): {a,b} ha maggioranti {c,d} senza minimo -> sup non esiste $->$ non reticolo (esempio Sintesi).
- **$\mathrm{ET2} \mathrm{Div}(12)$: elementi 1,2,3,4,6,12. $4\lor 6=\mathrm{mcm}=12, 4\land 6=\mathrm{MCD}=2, 2\lor 3=6$. Reticolo distributivo.
- **$\mathrm{ET3} \mathrm{Div}(20) (1,2,4,5,10,20)$ e $\mathrm{Div}(105)$ (cubo booleano $2^{3}$) sono reticoli distributivi (vedi coperture in file 02).
- **$\mathrm{ET4} P(\{a,b,c\})$ con $\subseteq$: 8 elementi, reticolo distributivo, $\lor =\cup , \land =\cap$; sup di $\{\{a\},\{b\}\} = \{a,b\}$.
- **ET5** Dimostrare $x\land (y\lor z) \ge  (x\land y)\lor (x\land z)$ in ogni reticolo: $x\land y\le x\land (y\lor z)$ e $x\land z\le x\land (y\lor z)$ (monotonia dell'inf), quindi il loro sup ($x\land y)\lor (x\land z$) è $\le  x\land (y\lor z)$. (La disuguaglianza opposta richiede distributività.)
- **$\mathrm{ET6} \langle \mathbb{Q}\cap [0,1],\le \rangle$ è reticolo (totale) ma non completo: $X=\{q|q^{2}<1/2\}$ non ha sup in $\mathbb{Q}$.
- **$\mathrm{ET7} f:\mathbb{N}\to \mathbb{N}, f(n)=n+1$ è monotona senza punto fisso: $\langle \mathbb{N},\le \rangle$ non è reticolo completo (manca il sup di $\mathbb{N}) ->$ Tarski non applicabile; su [0,1] ogni f monotona ha punto fisso.

## Esercizi svolti collegati

Gli esercizi su ordini e reticoli sono quelli dell'[Esercizio 2 d'esame](08-esercizi-ed-esami-svolti.md#2-esercizio-2-ordini-reticoli-strutture-e-conseguenza-logica) (22/06: sei elementi su due livelli, maggioranti o minoranti, "non è un reticolo perché il minimo dei maggioranti non esiste", insieme di verità della catena $x<y<z$), dei quesiti su $\mathrm{Down}(P)$, somme e prodotti di ordini e algebre di Boole nel [primo esercizio](08-esercizi-ed-esami-svolti.md#1-esercizio-1-quesiti-a-risposta-multipla), e delle slide 7.1 ([§12](08-esercizi-ed-esami-svolti.md#12-reticoli-slide-71)): Hasse di insiemi di divisori, sup e inf nell'ordine $\{1..7\}$, il reticolo mancato $\{1,2,4,5,6,12,20,30,60\}$ e la dualità delle formule. Nessun esercizio nel materiale Moodle riguarda il teorema di Tarski-Knaster o la costruzione di Cantor-Schröder-Bernstein, che qui restano teoria da studiare sulle slide 7.2 e 2.4.

## Cose da saper fare all'esame
- Dato un Hasse/poset: trovare minimo, massimo, minimali/massimali, maggioranti/minoranti, sup/inf; stabilire se è reticolo (cerca coppie senza sup/inf) e se è distributivo (cerca M3/N5).
- Disegnare Hasse di $\mathrm{Div}(n), P(A)$, catene, prodotti.
- Enunciare e dimostrare Tarski-Knaster; spiegare il ruolo in CSB.
- Costruire $\land /\lor$ in prodotti e somme; usare la dualità.

## Dubbi
- Verificato: nel diagramma di $N_5$ ci sono $\mathbf{0}$ in basso, $\mathbf{1}$ in alto, a sinistra la catena $c < a$ e a destra $b$ (inconfrontabile con $a$ e $c$); quindi $(a\land b)\lor(a\land c) = \mathbf{0}\lor c = c \neq a = a\land \mathbf{1} = a\land(b\lor c)$ (fonte: Moodle, `7.1 - Reticoli-Moodle.pdf`, p. 11, slide 22).
- Verificato: sulla "nuance strutturale" (slide 23), in ogni reticolo vale $\forall x,y,z\;\varphi(x,y,z) \leftrightarrow \forall x,y,z\;\psi(x,y,z)$ (le due leggi distributive sono globalmente equivalenti), ma **non** vale il rafforzamento puntuale $\forall x,y,z(\varphi(x,y,z)\leftrightarrow\psi(x,y,z))$; il controesempio è un reticolo a 6 elementi (massimo $d$, tre elementi $a,c,b$ sotto $d$, sotto $a,c$ un nodo $a\land c$, sotto $c,b$ un nodo $b\land c$, minimo $\mathbf{0}$) in cui $(a\lor b)\land c = (a\land c)\lor(b\land c) = c$, ma $(a\land b)\lor c = c \neq d = (a\lor c)\land(b\lor c)$ (fonte: Moodle, `7.1 - Reticoli-Moodle.pdf`, p. 12, slide 23).
- Verificato: la dimostrazione completa di CSB via Knaster-Tarski è presente nelle slide sui reticoli: $F(A) = g[Y \setminus f[X \setminus A]]$ è monotona su $\langle \mathcal{P}(X), \subseteq \rangle$, ha un punto fisso $A = F(A)$, e la biezione è $h(x) = f(x)$ se $x \notin A$ e $h(x) = g^{-1}(x)$ se $x \in A$ (fonte: Moodle, `7.1 - Reticoli-Moodle.pdf`, pp. 18-19, slide 36-37).
- ET1-ET7 sono miei, non delle fonti.


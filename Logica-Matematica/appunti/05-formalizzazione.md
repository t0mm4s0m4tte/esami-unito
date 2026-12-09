# 05 - Formalizzazione (italiano -> logica del primo ordine)
Fonte: Drive "Logica Matematica - Appunti" (Formalizzazione, Esercizi di Formalizzazione, Simboli logici pt.2 §8), "Formulario" (pattern), "Sintesi" §5 e §10. $(\mathrm{ET}) =$ esercizio tipo svolto da me.

## Mappa

Formalizzare significa tradurre una frase in italiano in una formula del primo ordine, ed è la parte del corso che più si impara con l'allenamento. Il capitolo raccoglie le regole di traduzione ($\forall \to , \exists \land$, negazioni), i pattern ricorrenti (aritmetici, di conteggio e unicità, di parentela), il modo di ricavare formule da diagrammi di Hasse o grafi, e le scelte preliminari di linguaggio e universo del discorso, che condizionano tutto il resto.

- [Procedura](#procedura)
- [Regole d'oro](#regole-doro)
- [Pattern aritmetici (Formulario/Sintesi)](#pattern-aritmetici-formulariosintesi)
- [Conteggio e identità (si usa "=")](#conteggio-e-identità-si-usa-)
- [Parentele (B(x,y)= x genitore di y, D(x)= x maschio)](#parentele-bxy-x-genitore-di-y-dx-x-maschio)
- [Esercizi dalle fonti](#esercizi-dalle-fonti)
- [Formule da diagrammi (Sintesi §10)](#formule-da-diagrammi-sintesi-10)
- [Esercizi tipo (ET)](#esercizi-tipo-et)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## Procedura
Prima di scrivere una formula bisogna decidere in che mondo si sta parlando, e per questo conviene seguire sempre gli stessi passi.
1. Fissa il **linguaggio** L (costanti, funzioni, relazioni con arietà) e l'**universo del discorso**: se è $\mathbb{R}$ serve un predicato $N(x)$ per restringere a $\mathbb{N}$, se è $\mathbb{N}$ no.
2. Individua costanti (nomi propri), predicati (proprietà e legami), funzioni ($c(x)="\mathrm{capoufficio}$ di x").
3. Traduci secondo le regole d'oro e controlla le variabili libere: un enunciato ne ha 0, una "proprietà di x" ne ha 1.
4. Se manca una costante (per esempio 2) costruiscila: $2 = 1+1$ (**de-sugaring**).

## Regole d'oro
Quasi tutti gli errori di formalizzazione vengono dall'abbinare male quantificatore e connettivo. La coppia canonica è questa:
- "Ogni P è Q" si traduce con **$\forall x(P(x)\to Q(x))$**;
- "Esiste un P che è Q" con **$\exists x(P(x)\land Q(x))$**.

Le combinazioni $\forall \land$ e $\exists \to$ sono quasi sempre errori: $\forall x(P\land Q)$ afferma che tutto è $P, \exists x(P\to Q)$ è banalmente vera appena c'è un elemento che non è P. Le negazioni seguono dalle equivalenze del file 04: "Nessun P è Q" è $\forall x(P\to \lnot Q) \equiv  \lnot \exists x(P\land Q)$; "Non tutti i P sono Q" è $\exists x(P\land \lnot Q)$, e va distinta da "tutti i P sono non-Q" (un "non tutti sono onesti" non vuol dire "tutti disonesti").

L'ordine dei quantificatori cambia il significato: in $\forall x\exists y$ la y può dipendere da x, in $\exists y\forall x$ no. Questo permette di esprimere sfumature come "arbitrariamente grandi", $\forall x\exists y(x<y\land P(y))$, contro "sufficientemente grandi", $\exists x\forall y(x<y\to P(y))$. Una equivalenza utile per spostare i quantificatori è $\forall x\forall y\forall z(G(y,x)\land G(z,y)\to A(x,z)) \equiv  \forall x\forall y(\exists z(G(z,x)\land G(y,z))\to A(x,y))$. Sul piano della notazione, quella infissa si associa a destra ($t1+t2+t3 = t1+(t2+t3)$), e i predicati unari di restrizione vanno aggiunti solo se l'universo è più grande del dominio dell'enunciato.

## Pattern aritmetici (Formulario/Sintesi)
Le proprietà aritmetiche si esprimono con pochi schemi che conviene ricordare a memoria, perché ricompaiono in quasi ogni esame. Il punto concettuale è che zero e uno si definiscono tramite il loro comportamento (elemento neutro di + e di $\cdot$), e da questi si costruiscono pari e primi; il "sup" si definisce come il minimo dei maggioranti, replicando la definizione del file 06.

| Proprietà | Formula (x libera) |
|---|---|
| x pari | $\exists y(x=y+y)$ |
| x dispari | $\lnot \exists y(x=y+y)$ |
| x zero $(\langle \mathbb{N},+\rangle ) \psi 0(x)$ | $\forall y(x+y=y)$ |
| x uno $(\langle \mathbb{N},\cdot \rangle ) \psi 1(x)$ | $\forall y(x\cdot y=y)$ |
| x primo in $\langle \mathbb{N},+,\cdot \rangle$ | $\lnot \psi 0(x) \land  \lnot \psi 1(x) \land  \forall y\forall z(y\cdot z=x \to  y=x \lor  z=x)$ |
| x primo in $\langle \mathbb{N},\cdot ,1\rangle$ | $\lnot (x=1) \land  \forall y\forall z(y\cdot z=x \to  y=1 \lor  z=1)$ |
| x primo in $\langle \mathbb{N},1,<,+,\|\rangle$ | $1<x \land  \forall y(y\|x \to  y=1 \lor  y=x)$ |
| z maggiorante di x,y | $\psi (x,y,z)= x\le z \land  y\le z$ |
| $z = \mathrm{sup}\{x,y\}$ | $\psi (x,y,z) \land  \forall w(\psi (x,y,w)\to z\le w)$ |
| ogni elemento non nullo ha inverso | $\forall x(\lnot \forall z(z\cdot x=x) \to  \exists y\forall z((y\cdot x)\cdot z=z))$ |
| ogni primo $>2$ è dispari (senza costante 2) | $\forall x(1+1<x \land  pr(x) \to  \lnot ((1+1)\|x))$ |

Per una proprietà come "x è primo" si lascia **x libera**: è una proprietà di x, non un enunciato.

## Conteggio e identità (si usa "=")
Per dire quanti elementi hanno una proprietà serve l'uguaglianza, perché solo con essa si possono dichiarare distinti due elementi:
- **almeno due P**: $\exists x\exists y(x\neq y\land P(x)\land P(y))$;
- **almeno tre P**: si aggiunge un terzo elemento distinto dagli altri due, $\exists x\exists y\exists z(x\neq y\land x\neq z\land y\neq z\land P(x)\land P(y)\land P(z))$;
- **al più** è la negazione di "almeno uno in più": al più 2 Q è $\lnot \exists x\exists y\exists z(\mathrm{distinti} \land  Q(x)\land Q(y)\land Q(z))$, e al più 1 è $\forall x\forall y(P(x)\land P(y)\to x=y)$;
- **esattamente** combina i due: **esiste un unico P** è $\exists x(P(x)\land \forall y(P(y)\to y=x))$, ed "esattamente 2" è "almeno 2" e "al più 2".

Con lo stesso strumento si esprimono proprietà delle funzioni: f iniettiva è $\forall x\forall y(f(x)=f(y)\to x=y), f$ suriettiva è $\forall y\exists x(f(x)=y)$, e l'elemento neutro o lo zero si scrivono come sopra.

## Parentele (B(x,y)= x genitore di y, D(x)= x maschio)
Le parentele si costruiscono componendo la sola relazione di genitorialità:
- **fratelli/sorelle** y e z: hanno un genitore comune e sono diversi, $\exists x(B(x,y)\land B(x,z)\land y\neq z)$;
- **nonno** x di y: è il genitore di un genitore, $\exists w(B(x,w)\land B(w,y))$;
- **zio** y di z: è fratello di un genitore di z, ed è maschio, $\exists w\exists x(B(w,z)\land B(x,w)\land B(x,y)\land w\neq y) \land  D(y)$; per la zia si usa $\lnot D(y)$.

## Esercizi dalle fonti
Gli esercizi delle fonti si dividono in tre famiglie. Quelli aritmetici sfruttano i pattern della tabella: "primo tra due quadrati consecutivi" (con $\cdot ,<,1,+,P$) è $\forall x(1<x \to  \exists z(P(z)\land x\cdot x<z<(x+1)\cdot (x+1)))$; "primi $p, p+k$ arbitrariamente grandi" è $\forall x\forall y\exists z(y<z\land P(z)\land P(z+x)\land \lnot \exists w(z<w<z+x\land P(w)))$; "il più piccolo primo è pari" è $\forall x(P(x)\land \forall y(P(y)\land y\neq x\to x<y)\to \exists z(x=z+z))$; infine "ogni naturale $\neq 0$ è somma di due naturali distinti" in $\mathbb{N}$ è $\forall x(x\neq 0\to \exists y\exists z(y\neq z\land y+z=x))$, mentre in $\mathbb{R}$ servono i predicati $N(\cdot )$ su x, y, z.

Quelli in linguaggio naturale mettono alla prova la scelta di costanti e funzioni. Barbara (b), amica di Donatella (c), ama il teatro e non il cinema: $A(b,c)\land T(b)\land \lnot C(b)$; si noti che c è qui una costante (Donatella) mentre nell'esercizio di Ugo è una funzione (capoufficio), perché la scelta dipende dalla struttura. Il "ladro gentiluomo" dà $\forall x(L(x)\to \lnot O(x)$) $\land  \exists x(L(x)\land G(x)\land O(x)$), le cui due parti sono contraddittorie (nessun ladro onesto contro un ladro gentiluomo onesto). Il modus tollens di Andrea è $\forall x(T(x)\to B(x))\land \lnot B(a) \to  \lnot T(a)$, e "se ci sono almeno due P allora f è suriettiva" è $\exists x\exists y(P(x)\land P(y)\land x\neq y)\to \forall y\exists x f(x)=y$. Nell'esercizio Ugo/capoufficio ($c(x), I$ impiegato, B lavora bene, $L(x,y)=x$ licenzia y) l'ingiustizia è $\exists x(I(x)\land B(x)\land L(c(x),x))$, "il capo di Ugo non licenzia chi lavora bene" è $\forall x(I(x)\land B(x)\to \lnot L(c(u),x))$ e "chi non lavora bene è licenziato salvo Ugo" è $\forall x(I(x)\land \lnot B(x)\land x\neq u\to L(c(x),x))$. Nell'esame di logica, chi non studia e non svolge alcun esercizio non supera l'esame: $\lnot S(x)\land \forall y(E(y)\to \lnot F(x,y)) \to  \lnot P(x,f(l))$ (sotto $\forall x$).

L'ultima famiglia è geometrica: "per due punti distinti passa una e una sola retta" combina esistenza e unicità in $\forall x\forall y(P(x)\land P(y)\land x\neq y\to \exists z(R(z)\land Q(x,z)\land Q(y,z)\land \forall w(R(w)\land Q(x,w)\land Q(y,w)\to z=w)))$.

## Formule da diagrammi (Sintesi §10)
Un diagramma di Hasse o un grafo si traduce in logica descrivendo la posizione dei nodi con la sola relazione disponibile. Le proprietà elementari sono:
- x è massimo: $\forall y(y\le x)$; minimo: $\forall y(x\le y)$;
- "ha due predecessori distinti": $\exists y\exists z(y\neq z\land R(y,x)\land R(z,x))$;
- una catena stretta di lunghezza 2 sotto x: $\exists y\exists z(y\le x\land z\le y\land x\neq y\land y\neq z)$.

La strategia è costruire a strati: prima le formule semplici per i nodi vicini a minimo e massimo, poi quelle più complesse in funzione della distanza da essi. Per isolare un nodo si contano gli archi entranti e uscenti e si sfrutta la proprietà che lo rende unico.

## Esercizi tipo (ET)
- **ET1** "Ogni numero pari maggiore di 2 è somma di due primi" ($L=\{+,\cdot ,<,1,P\}$): $\forall x((\exists y x=y+y)\land (1+1)<x \to  \exists u\exists v(P(u)\land P(v)\land x=u+v))$.
- **ET2** "C'è un massimo" ($L=\{R\}$): $\exists x\forall y R(y,x)$. La sua negazione: $\forall x\exists y \lnot R(y,x)$ (ogni x ha qualcuno non sotto di sé).
- **ET3** "Esiste esattamente un P e ogni P è Q": $\exists x(P(x)\land \forall y(P(y)\to y=x))\land \forall x(P(x)\to Q(x))$.
- **ET4** "Nessuno studente che ha studiato è bocciato": $\forall x(\mathrm{St}(x)\land S(x)\to \lnot B(x))$. Trappola: "chi studia passa" ($S\to P$) non equivale a "chi non studia non passa" ($\lnot S\to \lnot P$); la contronominale è $\lnot P\to \lnot S$.
- **ET5** In $\langle \mathbb{N},|\rangle$: "x è primo" in linguaggio $\{|,1\}$: $x\neq 1 \land  \forall y(y|x\to y=1\lor y=x)$ (se 1 è costante).

## Esercizi svolti collegati

La formalizzazione vale 9 punti su 32 ed è esercitata a fondo: i quattro appelli del 2026 ([§3 file 08](08-esercizi-ed-esami-svolti.md#3-esercizio-3-formalizzazione)) chiedono ogni volta formalizzazioni di parentele (zia, nonno, "una zia i cui nonni hanno tutti la barba"), di prerequisiti d'esame (condizione necessaria con $\forall x(P\to \dots )$) e di "conosce/parente" con le sue tre frasi quantificate, e il fac-simile 2022 la formalizzazione di "dispari", "uguale a 1", "primo" e "ogni dispari sufficientemente grande è somma di tre primi". Il [§11](08-esercizi-ed-esami-svolti.md#11-formalizzazione-eserciziari) raccoglie le soluzioni del docente (slide 6.4: primo fra $n^{2}$ e $(n+1)^{2}$, primi consecutivi, nipoti e nonni, ladri onesti, "almeno tre/al più due") e le mie per i quasi cento esercizi dei due eserciziari (quadrati, cubi, divisibilità, congruenze, sup, figli unici, cugini). Il lavoro sulle abbreviazioni (Pari, Pr, $\iota$ per "1") è il modo per tenersi nel linguaggio ristretto richiesto dal testo.

## Cose da saper fare all'esame
- Memoria dei pattern: pari, dispari, zero, uno, primo (3 versioni), sup, inverso; parentele (fratello, nonno, zio).
- Tradurre frasi con "ogni / esiste / nessuno / almeno n / al più n / esattamente uno" scegliendo linguaggio e universo; sapere quando serve il predicato di restrizione.
- Leggere una formula e dire cosa dice in una struttura data; ricavare formule da diagrammi di Hasse.
- Evitare: $\forall$ con $\land$ interno, $\exists$ con $\to$ interno, dimenticare le parentesi dopo un quantificatore.

## Dubbi
- Verificato: i simboli $\neq$ al posto di $\lnot$ nel documento originale convertito erano artefatti; nelle slide ufficiali è sempre $\lnot$ (fonte: Moodle, `6.4 - Formalizzazione-Moodle.pdf`).
- Verificato: la formalizzazione di "esiste un massimo" ($\exists x \forall y R(y,x)$) e la sua negazione ($\forall x \exists y \lnot R(y,x)$) seguono esattamente le regole standard di dualità dei quantificatori $\lnot \exists x \varphi \equiv \forall x \lnot \varphi$ e $\lnot \forall y \psi \equiv \exists y \lnot \psi$ (fonte: Moodle, `6.4 - Formalizzazione-Moodle.pdf`).
- Verificato: l'esempio "Si vendono impermeabili per bambini di gomma" compare effettivamente solo come esempio discorsivo di ambiguità del linguaggio naturale, senza formalizzazione (fonte: Moodle, `6.4 - Formalizzazione-Moodle.pdf`, p. 3).
- Esercizi (documento "Esercizi"): sezione 1 "Insiemi, relazioni, funzioni, cardinalità" presente, es. 3 vuoto; nessun esercizio svolto di formalizzazione nel documento Esercizi (solo nelle slide 6.4).


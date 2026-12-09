# 04 - Logica del primo ordine: sintassi e semantica
Fonte: Drive "Logica Matematica - Appunti" (Linguaggi del primo ordine, Termini, Formule, Variabili libere e vincolate, Strutture, Interpretazione, Conseguenza logica/validità/soddisfacibilità), "Formulario", "Sintesi" §2-3. $(\mathrm{ET}) =$ esercizio tipo svolto da me.

## Mappa

La logica proposizionale non può esprimere frasi come "ogni numero ha un successore", perché non guarda dentro le proposizioni. Il primo ordine aggiunge ciò che manca: un linguaggio $L =$ Const $\cup$ Fun $\cup$ Rel (simboli con arietà), le variabili Vbl, l'uguaglianza $=$, i connettivi $\lnot \land \lor \to \leftrightarrow$ e i quantificatori $\forall \exists$. Il capitolo segue lo schema già visto: prima la sintassi (termini, formule atomiche e composte, variabili libere e vincolate, enunciati), poi la semantica (L-strutture, assegnazioni, interpretazione di termini e formule), infine verità, validità, soddisfacibilità e conseguenza per gli enunciati.

- [Sintassi](#sintassi)
- [Variabili libere/vincolate](#variabili-liberevincolate)
- [Semantica](#semantica)
- [Esempi dalle fonti](#esempi-dalle-fonti)
- [Esercizi tipo (ET)](#esercizi-tipo-et)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## Sintassi
Nel primo ordine esistono due categorie sintattiche distinte, e confonderle è l'errore più frequente. I **termini** denotano *elementi* dell'universo (non verità): $\mathrm{Term0}=\mathrm{Vbl}\cup \mathrm{Const}$ e $\mathrm{Term}(n+1)=\mathrm{Term}(n) \cup  \{f(t1..tk) | k=\mathrm{ar}(f)\}$. Un simbolo di relazione non costruisce mai termini, per cui f(R(x,y)) è un errore: le relazioni producono formule, le funzioni producono termini. Anche qui $\mathrm{ht}(t)$ è il minimo n con $t\in \mathrm{Term}(n)$, cioè l'altezza dell'albero meno uno, e lh è il numero di simboli. Un esempio dalla fonte: h(f(h(x,z,g(f(c),y))),g(x,f(g(z,y))),f(h(f(z),h(y,c,x),z))), con ar $f=1, g=2, h=3$, ha $\mathrm{lh}=48$ e $\mathrm{ht}=5$ (ricontrollato: 48 simboli senza virgole, profondità di parentesi 5).

Le stringhe senza virgole si analizzano così:
1. se il primo simbolo è una variabile o una costante, è il primo argomento t1;
2. se è un simbolo di funzione h, t1 arriva fino alla ")" che bilancia h;
3. si ripete finché non si sono letti $\mathrm{ar}(f)$ argomenti.

Per esempio f(g(g(x))cf(g(z)xg(c))) con ar $f=3$ dà $t1=g(g(x)), t2=c, t3=f(g(z)xg(c))$. Se l'arietà è violata ($f(xx)$ con ar $f=1$, oppure $h(\mathrm{abx})$ senza parentesi) la stringa non è un termine. Un caso istruttivo: i termini nel linguaggio $L=\{+,\cdot ,1\}$ sono esattamente i polinomi a coefficienti in $\mathbb{N}$, per esempio $+(+(\cdot (x,x),\cdot (+(1,1),x)),1)$ rappresenta $x^{2}$$+2x+1$, e 3 si costruisce come $1+(1+1)$.

Le **formule atomiche** sono R(t1..tn) con $n=\mathrm{ar}(R)$, oppure $t1=t2$ (un solo simbolo "$=$"). Le formule si ottengono da quelle atomiche con ($\lnot \varphi ), (\varphi □\psi ), (\forall x\varphi ), (\exists x\varphi$); come prima Fml0 sono le atomiche, $\mathrm{Fml}(n+1)$ aggiunge l'applicazione di una regola, e $\mathrm{ht}(\varphi )$ è l'altezza dell'albero meno uno. La costante logica principale si riconosce dal secondo simbolo:
- se è $\lnot$, la formula è una negazione;
- se è $\forall$ o $\exists$, è un quantificatore e la sottoformula è tutto ciò che segue la variabile;
- se è "(", il connettivo principale è quello che segue la ")" bilanciata.

Sulle priorità c'è un punto in cui sbagliare è facile. $\lnot , \forall$ e $\exists$ legano più di tutti, ma legano soltanto la formula atomica o parentesizzata che li segue; subito dopo vengono $\land$ e $\lor$, infine $\to$ e $\leftrightarrow$, con associazione a destra. Quindi $\forall zP(z)\to Q(z)$ significa ($\forall zP(z))\to Q(z$), e per far entrare Q nel raggio del quantificatore servono le parentesi: $\forall z(P(z)\to Q(z))$. Un esempio dalla fonte: $\exists xP(x)\to \forall zR(z,y)\land g(x)=f(x,y)$ si legge ($\exists xP(x))\to ((\forall zR(z,y))\land (g(x)=f(x,y))$).

## Variabili libere/vincolate
Ci si riferisce alle singole **occorrenze** di una variabile, non alla lettera: un'occorrenza è vincolata se compare subito dopo $\forall /\exists$ o nel raggio d'azione di un quantificatore su quella variabile, altrimenti è libera. Ne consegue che la stessa lettera può essere libera in un punto e vincolata in un altro della stessa formula. L'insieme FV delle variabili libere si calcola per ricorsione:
- per una formula atomica sono tutte quelle che vi compaiono;
- $\mathrm{FV}(\lnot \psi )=\mathrm{FV}(\psi )$;
- $\mathrm{FV}(\psi □\chi )=\mathrm{FV}(\psi )\cup \mathrm{FV}(\chi )$;
- $\mathrm{FV}(\forall x\psi )=\mathrm{FV}(\exists x\psi )=\mathrm{FV}(\psi )\setminus \{x\}$.

Sull'albero basta risalire dalla foglia verso la radice: se si incontra $\forall x$ o $\exists x$ su quella variabile l'occorrenza è vincolata, altrimenti è libera.

Un **enunciato** è una formula con $\mathrm{FV}=\varnothing$: è l'unica a cui ha senso chiedere se "vale" in una struttura senza assegnazioni. Scrivere $\varphi (x1..xn)$ significa $\mathrm{FV}(\varphi )\subseteq \{x1..xn\}$, un limite superiore. Esempio dalla fonte: in (($\exists x f(x,y)=c)\to ((\forall zR(z))\lor S(z)$)) la x è vincolata, la y è libera, e la z di $R(z)$ è vincolata da $\forall z$ mentre quella di $S(z)$ è **libera**.

## Semantica
Dare significato a una formula del primo ordine richiede di fissare un mondo in cui interpretarla. Una **L-struttura** A è una tupla $\langle A, R^A\subseteq A^n$, $f^A$:$A^n$$\to A, c^A\in A\rangle$ con dominio $A\neq \varnothing$, in cui a ogni simbolo di relazione corrisponde una relazione, a ogni simbolo di funzione una funzione *totale* e a ogni costante un elemento. Per questo $\langle \mathbb{N},-\rangle  \mathrm{NON}$ è una struttura ($3-5\notin \mathbb{N}$); simboli distinti possono comunque avere la stessa interpretazione. Una **assegnazione** a1/x1,… associa elementi del dominio alle variabili. I termini si valutano per ricorsione, $t^A$[ā/x̄]: una variabile vale l'elemento assegnato, una costante vale $c^A$, f(t1..tk) vale $f^A$($t1^A$,…,tk^A); il risultato dipende solo dalle variabili che vi occorrono.

Le formule si valutano nello stesso modo: $t=s$ è vera se i due termini denotano lo stesso elemento, R(t1..tk) è vera se ($t1^A$$,\dots ,tk^A)\in R^A$, i connettivi funzionano come nel proposizionale. I quantificatori sono il punto nuovo: $A\models \exists y\psi$ se esiste $b\in A$ tale che $\psi$ è vera sostituendo b a $y, A\models \forall y\psi$ se ciò vale per ogni $b\in A$. In entrambi i casi l'assegnazione data alla variabile quantificata viene ignorata (sovrascritta). Esempio: $\exists z(P(x,z)\land P(z,y))$ in $\langle \mathbb{N},<\rangle$ con 2/x, 4/y, 4/z è vera con $z=3$, e l'assegnazione 4/z non conta. Dalle flashcard della fonte, in ($\mathbb{R},+,\cdot ,0$): f(g(z,z),y) con $y=-2, z=\sqrt{2}$ dà $2-2=0$; $g(f(c,c),g(c,c))=0$; f(c,f(g(x,c),y)) con $x=2/3, y=-2$ dà -2.

A partire da qui le nozioni sono le stesse del proposizionale, con "struttura" al posto di "interpretazione". Una formula è valida ($\models \varphi$) se è vera in **ogni** struttura, soddisfacibile se esiste una $A\models \varphi$, insoddisfacibile se non ne esiste nessuna; per insiemi $\Gamma$, anche infiniti, $A\models \Gamma$ significa $A\models \mathrm{ogni}$ elemento di $\Gamma$. La conseguenza $\Gamma \models \varphi$ vale quando ogni $A\models \Gamma$ ha $A\models \varphi$, e restano validi i ponti già noti: $\varphi$ valida $\Leftrightarrow  \lnot \varphi$ insoddisfacibile; $\Gamma \models \varphi  \Leftrightarrow  \Gamma \cup \{\lnot \varphi \}$ insoddisfacibile; $\psi 1..\psi n\models \varphi  \Leftrightarrow  \models (\psi 1\land \dots \land \psi n)\to \varphi$; $\varphi \equiv \psi  \Leftrightarrow$ stessi modelli $\Leftrightarrow  \models \varphi \leftrightarrow \psi$. Il simbolo $\models$ ha quindi tre usi da non confondere:
- $A\models \varphi [ā/x̄]$: soddisfazione;
- $\models \varphi$: validità;
- $\Gamma \models \varphi$: conseguenza.

La differenza decisiva rispetto al proposizionale è metodologica: non esiste una tavola di verità, perché le strutture sono infinite e di ogni taglia. Per dimostrare soddisfacibilità, non-validità o non-conseguenza si **esibisce una struttura** (un modello o un contromodello); per dimostrare validità o conseguenza bisogna ragionare **per ogni struttura**, con un argomento generale.

Le regole sui quantificatori vanno conosciute con precisione, perché qui sta metà degli errori:
- le negazioni scambiano i quantificatori: $\lnot \forall xP \equiv  \exists x\lnot P$ e $\lnot \exists xP \equiv  \forall x\lnot P$;
- $\exists$ distribuisce su $\lor$ con equivalenza, ma su $\land$ solo come conseguenza: $\exists x(P\land Q)\models \exists xP\land \exists xQ$, e non viceversa;
- dualmente $\forall$ distribuisce su $\land$ con equivalenza, mentre su $\lor$ vale solo ($\forall xP\lor \forall xQ)\models \forall x(P\lor Q$) (ogni numero è pari o dispari, ma non vale che tutti siano pari o tutti dispari);
- l'ordine dei quantificatori cambia il senso: $\forall x\exists y x<y$ è vera in $\mathbb{N}$, mentre $\exists y\forall x x<y$ è falsa perché non c'è un massimo.

## Esempi dalle fonti
Gli esempi delle fonti mostrano bene come la stessa formula cambi verità al cambiare della struttura. $\forall x\forall y\exists z(z+y=x)$ è vera in $\mathbb{Z}$, falsa in $\mathbb{N}$ (manca la sottrazione) e falsa anche in $\mathbb{Z}$ se + viene interpretato come prodotto; analogamente $\exists x\forall yP(x,y)$ è vera in $\langle \mathbb{N},\le \rangle$ (con $x=0$) ma falsa in $\langle \mathbb{Z},\le \rangle$ e in $\langle \mathbb{N},\ge \rangle$, perché lì manca un minimo o un massimo. La densità $\forall x\forall y(R(x,y)\to \exists z(z\neq x\land z\neq y\land R(x,z)\land R(z,y)))$ è vera in $\langle \mathbb{R},<\rangle$ e falsa in $\langle \mathbb{Z},<\rangle$, mentre la suriettività $\forall y\exists x f(x)=y$ è soddisfacibile ma non valida.

Molte proprietà note si lasciano scrivere come insiemi di enunciati. Un'**equivalenza** soddisfa $\{\forall xR(x,x)$, simmetria, transitività}; un **ordine** soddisfa $\{\mathrm{rifl}$, antisim $\forall x\forall y(R(x,y)\land R(y,x)\to x=y), \mathrm{trans}\}$; e l'indipendenza degli assiomi si mostra con una struttura che ne soddisfa alcuni ma non altri, per esempio $\langle \mathbb{N},\le \rangle$ soddisfa $\mathrm{rifl}+\mathrm{trans}$ ma non la simmetria. Due esempi più fini: la primalità in $L=\{f,c\}$, con $\varphi$: $\forall x\forall y(f(x,y)=c\to \forall z f(x,z)=z \lor  \forall z f(y,z)=z)$, è soddisfatta da $\langle \mathbb{N},\cdot ,17\rangle$ ma non da $\langle \mathbb{N},\cdot ,12\rangle$ (si ricordi che $\forall z f(x,z)=z$ definisce $x=1$); la linearità $\forall x\forall y(R(x,y)\lor R(y,x))$ in $\langle \mathrm{Div}(k),|\rangle$ è vera se e solo se k è potenza di un primo, quindi per $1\le k\le 10$ vale per $k\in \{1,2,3,4,5,7,8,9\}$ ed è esclusa per 6 e 10.

## Esercizi tipo (ET)
- **ET1** Calcola ht e FV di ($\forall x(P(x,y)\to \exists z R(z,x)))\lor S(z$). ht: atomiche 0; $\exists zR(z,x)$: 1; $P(x,y)\to \exists zR$: 2; $\forall x(\dots )$: 3; $\lor$ con $S(z)$: 4. $\mathrm{FV}=\{y,z\} (z$ di $S(z)$ libera; z di $R(z,x)$ vincolata da $\exists z$).
- **ET2** In $\langle \mathbb{N},<\rangle$ valuta $\forall x\exists y(x<y)$ e $\exists y\forall x(x<y)$: prima vera ($y=x+1$), seconda falsa (nessun y maggiore di tutti, nemmeno di sé stesso: $y<y$ falso). Dunque $\forall x\exists yP \nvDash  \exists y\forall xP$: contromodello $\langle \mathbb{N},<\rangle$.
- **ET3** Mostra $\forall x(S(x)\to P(x)), \forall x(A(x,c)\to S(x)) \models  \forall x(A(x,c)\to P(x))$: sia $A\models \mathrm{premesse}, a\in A$ con $A(a,c)$; dalla 2ª $S(a)$; dalla 1ª $P(a)$. Vale per ogni A e a: conseguenza.
- **$\mathrm{ET4} \exists x(P(x)\land Q(x)) \models  \exists xP(x)\land \exists xQ(x)$ vale; il viceversa no: $A=\langle \{0,1\},P=\{0\},Q=\{1\}\rangle$ rende vera la conclusione ma $\exists x(P\land Q)$ falsa.
- **$\mathrm{ET5} L=\{R\}, \forall x R(x,x)$ è soddisfacibile ($\langle \mathbb{N},\le \rangle$) e non valida ($\langle \mathbb{N},<\rangle$).
- **ET6** Valuta in $\langle \mathbb{N}$,<⟩ con 2/x,3/y: ∃z(x<z∧z<y): servirebbe n con 2<n<3 -> falsa; con $2/x,4/y ->$ vera ($n=3$).

## Esercizi svolti collegati

Per la sintassi e le variabili libere/vincolate vedi [file 08 §9](08-esercizi-ed-esami-svolti.md#9-sintassi); per la semantica ([§10](08-esercizi-ed-esami-svolti.md#10-semantica-del-primo-ordine)) ci sono la valutazione di termini e formule con un'assegnazione, gli insiemi di verità in strutture aritmetiche e in $\langle N, |\rangle$, la verità degli enunciati nelle strutture finite o numeriche, la soddisfacibilità e validità di enunciati con funzioni iniettive, la conseguenza logica con controesempio costruito (per esempio $\exists x(P\to Q)$ non implica $\exists xP\to \exists xQ$). Agli esami la semantica compare come [quesiti sulle variabili libere e sull'insieme di verità](08-esercizi-ed-esami-svolti.md#1-esercizio-1-quesiti-a-risposta-multipla) e nell'[Esercizio 2](08-esercizi-ed-esami-svolti.md#2-esercizio-2-ordini-reticoli-strutture-e-conseguenza-logica), dove si dimostra o si confuta una conseguenza logica e si calcolano gli insiemi di verità $\varphi , \psi$ e $\pi$ in $\langle N, |\rangle$ (il calcolo di $\pi (A)$ del 23 settembre ha un errore nella soluzione ufficiale, segnalato nel file). Le notazioni delle quattro versioni cambiano solo nei nomi.

## Cose da saper fare all'esame
- Dire se una stringa è termine/formula; ht, lh, albero; sottoformule; costante principale; ripristinare parentesi dalle priorità.
- Elencare FV e classificare ogni occorrenza di variabile; riconoscere enunciati.
- Valutare termini e formule in una L-struttura con assegnazione (ricorsione sull'albero).
- Dimostrare/confutare validità, soddisfacibilità, conseguenza, equivalenza con strutture esplicite ($\langle \mathbb{N},<\rangle , \langle \mathbb{Z},\le \rangle , \langle \mathbb{R},<\rangle$, strutture finite $\{a,b,c\}$ con relazioni disegnate).
- Distinguere verità per enunciati (struttura) e per formule aperte (struttura + assegnazione).

## Dubbi
- Verificato: $\land$ e $\lor$ hanno la **stessa priorità** e **non si possono mescolare senza parentesi** — la scrittura $A \land B \lor C$ è priva di significato perché ambigua (fonte: Moodle, `4.1 - Sintassi della logica proposizionale-Moodle.pdf`, p. 24).
- Verificato: simboli come `ð`/`ð«`/`𝔄` negli appunti convertiti erano artefatti di conversione per la struttura $\mathfrak{A}$ e i quantificatori (fonte: Moodle, `5.1 - Linguaggi del primordin-Moodle.pdf` e `6.1 - Strutture-Moodle.pdf`).
- Verificato: il termine corretto che rappresenta $x^2+1$ in $L=\{+,\cdot,1\}$ è $+(\cdot(x,x),1)$ (fonte: Moodle, `5.1 - Linguaggi del primordin-Moodle.pdf`, p. 16).
- Verificato: per $\exists x(\lnot R(x,c)\land (P(x)\to f(x)=c))$, l'altezza della formula è $\mathrm{ht}(\varphi) = 4$, uguale all'altezza dell'albero sintattico diminuita di 1 (fonte: Moodle, `5.1 - Linguaggi del primordin-Moodle.pdf`, pp. 31-32).
- ET1-ET6 sono miei, non delle fonti.


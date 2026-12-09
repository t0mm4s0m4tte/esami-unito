# Flashcard - Matematica Discreta e Algebra e Geometria

Formato: $D =$ domanda, $R =$ risposta. Una carta per blocco. Tag nelle risposte: [DA VERIFICARE] $=$ punto non confermato dalle fonti o dal programma; [ASSUNZIONE: da verificare] $=$ affermazione senza fonte (dispense, libro, web) letta e confermata, da controllare; [INT] $=$ ricavato da me con i metodi del corso, non scritto nelle lezioni. Basate sugli appunti 01-15 (calcoli ricontrollati con sympy).

## 01 - Insiemi, funzioni, induzione

D: Come si dimostra che due insiemi A e B coincidono? Perché si usa quasi sempre questo metodo?
R: Doppia inclusione: $A = B \Leftrightarrow  A \subseteq  B$ e $B \subseteq  A$. Si prende un elemento generico di uno e si mostra che sta nell'altro, e viceversa.

D: Nega: "per ogni x in A vale $P(x)$" e "esiste x in A con $P(x)$".
R: Non(per ogni x, $P(x)) \Leftrightarrow$ esiste x in A con non-P(x). Non(esiste x, $P(x)) \Leftrightarrow$ per ogni x in A vale non-P(x).

D: Differenza fra $\varnothing$ e $\{\varnothing \}?$ Quanti elementi ha $P(\varnothing )$ e quanti $P(\{a,b,c\})?$
R: $\varnothing$ non ha elementi; $\{\varnothing \}$ ne ha uno (l'insieme vuoto). $P(\varnothing ) = \{\varnothing \}$ ha 1 elemento, $P(\{a,b,c\})$ ne ha $8 (\varnothing$, 3 singoletti, 3 coppie, A).

D: Dimostra per induzione che $|A| = n$ implica $|P(A)| = 2^n$.
R: Base $n=0$: $P(\varnothing ) = \{\varnothing \}$ ha $1 = 2^0$ elemento. Passo: $A = \{a_{1}$..$a_{n+1}$}; i sottoinsiemi senza $a_{n+1}$ sono i sottoinsiemi di $\{a_{1}..an\}, 2^n$ per ipotesi induttiva; quelli con $a_{n+1}$ sono in biezione con i primi (si aggiunge/toglie $a_{n+1}$), altri $2^n$. Totale $2\cdot 2^n = 2^{n+1}$.

D: Enuncia il principio di induzione (ipotesi!) e dimostra il passo per $\sum _{k=1}^n k^{2} = n(n+1)(2n+1)/6$.
R: Se $P(0)$ è vera e per ogni $n P(n) \Rightarrow  P(n+1)$, allora P vale per ogni n (si può partire da n0 qualsiasi). Passo: $n(n+1)(2n+1)/6 + (n+1)^{2} = (n+1)(2n^{2}+7n+6)/6 = (n+1)(n+2)(2n+3)/6$. Base $n=1$: $1 = 1\cdot 2\cdot 3/6$.

D: V/F: "$2^n$ > $n^{2}$ per ogni $n \ge$ 1".
R: Falso. Per $n=2 (4>4), n=3 (8>9), n=4 (16>16)$ non vale. Vale per $n \ge  5$ e l'induzione parte da $n=5$ (stessa cosa per $n^{2} > 2n+1$, che vale per n $\ge  3$).

D: Ricoprimento vs partizione. $R = \cup [n,n+1]$ è una partizione di R?
R: Ricoprimento: unione $= X$. Partizione: ricoprimento con pezzi non vuoti e a due a due disgiunti. Gli intervalli $[n,n+1]$ si toccano negli estremi, quindi è un ricoprimento ma NON una partizione.

D: Cos'è il problema della buona definizione per una funzione sull'insieme quoziente? Esempio di fallimento.
R: Definendo f([x]) tramite un rappresentante x bisogna verificare che il valore non dipenda dalla scelta. Funziona $f([x]) = (-1)^x$ su pari/dispari. Fallisce sulla partizione di N per numero di cifre con f($E_n$) $= [2x]$: 4 e 7 stanno in E1 ma $[8]=E_{1}$ e $[14]=E_{2}$.

D: Definizione di funzione. Perché 1/x è una funzione $R\\{0\} \to  R$ ma non $R \to$ R?
R: Terna $(A,B,\Gamma ), \Gamma  \subseteq  A\times B$, tale che per ogni a in A esista un unico b con (a,b) in $\Gamma$. Dominio e codominio fanno parte della funzione: in 0 la regola 1/x non assegna alcun valore.

D: Criterio per iniettività/suriettività con le controimmagini dei punti.
R: f suriettiva $\Leftrightarrow  |f^{-1}(b)| \ge  1$ per ogni b; f iniettiva $\Leftrightarrow  |f^{-1}(b)| \le  1$ per ogni b. (Es. $x^{2}$ su R: $f^{-1}$$(-1) = \varnothing$ e $f^{-1}$(1) ha 2 elementi.)

D: f: $Z\to Z, f(n) = 2n+1$ è iniettiva? suriettiva?
R: Iniettiva ($2m+1 = 2n+1 \Rightarrow  m = n$), non suriettiva perché Im $f = 2Z+1 \neq  Z$.

D: $g\circ f$ iniettiva $\Rightarrow$ cosa si può dire di f e g? E se $g\circ f$ è suriettiva?
R: $g\circ f$ iniettiva $\Rightarrow  f$ iniettiva. $g\circ f$ suriettiva $\Rightarrow  g$ suriettiva. Non si può dire che g sia iniettiva: f: $\{1\}\to \{1,2\}, g$: $\{1,2\}\to \{1\}$ costante, $g\circ f$ è iniettiva ma g no.

D: Quando f ammette inversa? Formula per $(g\circ f)^{-1}$ e perché l'ordine si inverte.
R: f ha inversa $\Leftrightarrow  f$ è biettiva, e l'inversa è unica. $(g\circ f)^{-1} = f^{-1}\circ g^{-1}$: per disfare "prima f poi g" bisogna disfare prima g.

D: Dimostra l'unicità dell'elemento neutro e dell'inverso (operazione associativa).
R: Neutro: e $=$ e*e' $=$ e' (e neutro, e' neutro). Inverso: se b e b' inversi di a, $b =$ b*e $= b*(a*b') = (b*a)*b' =$ e*b' $=$ b'.

D: Invertibili in ($Z,\cdot ), (N,+$), ($F_X$$,\circ ), (P(X),\cap ), (P(X),\cup$).
R: ($Z,\cdot$): solo ±1. (N,+): solo 0. ($F_X$$,\circ$): le funzioni biettive. ($P(X),\cap$): solo X. ($P(X),\cup$): solo $\varnothing$.

D: $f(x) = x^{2}+2x$: come renderla biettiva e qual è l'inversa?
R: Dominio $[-1,\infty$) e codominio $[-1,\infty$): $f(x)+1 = (x+1)^{2}$. Inversa $f^{-1}$$(y) = -1 + \sqrt{y+1}$.

D: Operazione m*n $= m+n+1$ su N: associativa? commutativa? neutro? [INT]
R: Associativa ($(m*n)*p = m+n+p+2 = m*(n*p)$) e commutativa. Il neutro e dovrebbe soddisfare $m+e+1 = m$, cioè e $= -1 \notin  N$: in N non c'è neutro (in Z sì, e $= -1$).

## 02 - Cardinalità e combinatorica

D: Quando due insiemi sono equipollenti? Esempi sorprendenti.
R: Se esiste una biezione $A \to  B$. Così $N \approx  2N (n \to  2n), Z \approx  N (0,1,-1,2,-2$,...), $N\times N \approx  N, Q \approx  N$.

D: Enuncia Schröder-Bernstein e dà la definizione di $|A| \le  |B|$.
R: $|A| \le  |B|$ se esiste una funzione iniettiva $A \to  B$ (equivalente: suriettiva B $\to  A$). Schröder-Bernstein: $|A| \le  |B|$ e $|B| \le  |A| \Rightarrow  |A| = |B|$ (enunciato senza dimostrazione negli appunti).

D: Definizione di insieme finito e infinito senza usare i numeri.
R: A è infinito se esiste f: $A\to A$ iniettiva non suriettiva (equipollente a un sottoinsieme proprio); finito se ogni f: $A\to A$ iniettiva è biettiva. Per A finito: iniettiva $\Leftrightarrow$ suriettiva $\Leftrightarrow$ biettiva.

D: Principio dei cassetti: enunciato e applicazione a 10001 smartphone con PIN a 4 cifre.
R: Se |A| > |B| non esiste f: $A\to B$ iniettiva. I PIN sono $10^4 = 10000 < 10001$ smartphone, quindi due hanno lo stesso PIN.

D: Formula di inclusione-esclusione per 2 e 3 insiemi.
R: $|A\cup B| = |A|+|B|-|A\cap B|$. $|A\cup B\cup C| = |A|+|B|+|C| - |A\cap B| - |A\cap C| - |B\cap C| + |A\cap B\cap C|$.

D: Quanti $n \le  180$ non sono divisibili né per 3 né per 5?
R: $|D_{3}|=60, |D_{5}|=36, |D_{15}|=12, |D_{3}\cup D_{5}| = 60+36-12 = 84$. Risposta $180-84 = 96$.

D: Quanti n in [1,660] sono divisibili per 5, 6 o 11?
R: $132+110+60 - 22 (D_{30}) - 12 (D_{55}) - 10 (D_{66}) + 2 (\mathrm{D330}) = 260$. (I divisibili per a e b sono i divisibili per $\mathrm{mcm}(a,b)$.)

D: 129 biglietti venduti; spettatori dei film 109, 76, 55; film $1\cap 2 = 52, 2\cap 3 = 44, 1\cap 3 = 28$. Quanti hanno visto tutti e tre?
R: Inclusione-esclusione al contrario: $129 = 109+76+55-52-44-28+x = 116+x$, quindi $x = 13$ (calcolo verificato; Mori, cap. 3, Esercizi es. 1, riporta invece 23: incoerenza nel testo di Mori, fonte: Mori; gli appunti 02 riportano 13).

D: Metodo delle scelte successive: quando si moltiplica e quando si somma?
R: Se la situazione richiede k scelte successive con $n_i$ possibilità ciascuna, gli esiti sono $n_{1}\cdot ...\cdot nk$ (Prop 3.16). Se i casi sono alternativi (si escludono a vicenda) si sommano. Es. PIN a 4 cifre: $10^4$.

D: Quante sono le funzioni $A \to  B$ con $|A| = m, |B| =$ n? Quante le iniettive?
R: $n^m$ (per ogni elemento di A si sceglie l'immagine fra n). Le iniettive (se m $\le  n$) sono n!/(n-m)!, zero se m > n.

D: Anagrammi di MATEMATICA.
R: $10!/(3!\cdot 2!\cdot 2!) = 151200 (A\times 3, M\times 2, T\times 2)$. Formula generale $n!/(r_{1}!\cdot \cdot \cdot \mathrm{rk}!)$.

D: Differenza fra disposizioni con e senza ripetizione; podio con 12 atleti.
R: Con ripetizione di ordine k su n elementi: $n^k$. Semplici: n!/(n-k)! (0 se $k>n$). Podio: $12\cdot 11\cdot 10 = 1320$.

D: Definisci $C(n,k)$ e dimostra la simmetria $C(n,k) = C(n,n-k)$. Calcola $C(100,96)$.
R: $C(n,k) =$ n!/(k!(n-k)!) $=$ numero dei sottoinsiemi di k elementi. Il passaggio al complementare è una biezione fra sottoinsiemi di k e di n-k elementi. $C(100,96) = C(100,4) = 3921225$.

D: Dimostra la formula di Stiefel $C(n,k) = C(n-1,k) + C(n-1,k-1)$.
R: Si fissa a in A. I sottoinsiemi di k elementi o contengono a (C(n-1,k-1) modi) o non lo contengono (C(n-1,k) modi).

D: Perché $\sum _{k=0}^n C(n,k) = 2^n$? Quanto fanno le somme sui k pari e dispari?
R: Newton con $x=y=1$ (o conteggio di |P(A)| per cardinalità). Con $x=1,y=-1$ si ha 0 per $n \ge  1$, quindi $\sum _\mathrm{pari} = \sum _\mathrm{dispari} = 2^{n-1}$.

D: Combinazioni con ripetizione: formula e idea della dimostrazione. Monomi di grado 9 in 4 variabili.
R: $C(n+k-1,k)$ (stelle e barre: k caselle e n-1 separatori in $k+n-1$ posizioni). Monomi: $n=4, k=9$: $C(12,3) = 220$.

D: 12 rose di 5 colori, tutti presenti: quante scelte?
R: Si assegna una rosa per colore e si distribuiscono le 7 rimaste: $C(7+5-1,7) = C(11,7) = 330$.

D: Quante rose servono per essere sicuri di averne almeno 5 dello stesso colore (5 colori)?
R: Principio dei cassetti: $5\cdot 4+1 = 21$.

D: Tabella: ordine/ripetizioni $\to$ formula.
R: Ordine sì, tutti gli n: n!. Ordine sì, k su n, no rip.: n!/(n-k)!. Ordine sì, rip.: $n^k$. Ordine no, no rip.: $C(n,k)$. Ordine no, rip.: $C(n+k-1,k)$. Anagrammi con ripetizioni: $n!/(r_{1}!\cdot \cdot \cdot \mathrm{rk}!)$.

D: 5 ballerini su 9 e 3 ballerine su 11: quante squadre?
R: $C(9,5)\cdot C(11,3) = 126\cdot 165 = 20790$ (calcolo verificato). (Mori, cap. 3 es. 1, scrive $C(9,5)=C(9,4)=84$ e $13860 = 84\cdot 165$, ma $C(9,5)=126$ e $84 = C(9,3)$: errore nel testo, fonte: Mori.)

D: Sei amici in fila: quanti modi se Bruno e Daniele devono stare vicini?
R: Si tratta la coppia come un blocco: 5! ordinamenti dei blocchi per 2 ordini interni $= 240$.

## 03 - Interi e aritmetica modulare
Nota: tutta la teoria oltre il §1 è ricostruita come teoria standard dagli appunti [ASSUNZIONE: da verificare su Mori cap. 4/7] (Mori è leggibile solo fino alla Def 4.3, Facchini è una scansione senza testo); gli esempi numerici sono calcolo verificato.

D: Definizione di divisibilità e casi limite (0, ±1). Invertibili in ($Z,\cdot$).
R: a | b se esiste k in Z con $b =$ ka. Ogni n divide 0; 0 divide solo 0; ±1 dividono tutto e sono gli unici invertibili di ($Z,\cdot$).

D: Prop 4.2: come si comporta la divisibilità rispetto alla somma $s = a+b?$
R: Un divisore comune di a e b divide s; un divisore di s e di uno degli addendi divide anche l'altro ($b =$ s-a).

D: Definizione di irriducibile e relazione con "primo".
R: $n \notin  \{0,±1\}$ è irriducibile se $n =$ ab implica a o b invertibile (±1). Primo: n | ab $\Rightarrow  n |$ a o n | b. In Z le due nozioni sono equivalenti. [DA VERIFICARE la definizione di "primo" usata da Mori]

D: Enuncia la divisione euclidea e la relazione fra MCD e mcm. [ASSUNZIONE: da verificare]
R: Per a in Z e b > 0 esistono unici q, r con a $= bq+r$ e $0 \le  r < b$. $\mathrm{MCD}(a,b)\cdot \mathrm{mcm}(a,b) = |ab|$.

D: Calcola $\mathrm{MCD}(252,198)$ con Euclide e scrivi Bézout.
R: $252 = 1\cdot 198+54$; $198 = 3\cdot 54+36$; $54 = 1\cdot 36+18$; $36 = 2\cdot 18$. $\mathrm{MCD} = 18 = 4\cdot 252 - 5\cdot 198$ (calcolo verificato). [ASSUNZIONE: da verificare]

D: Enuncia l'identità di Bézout e il criterio di coprimalità. Qual è il lemma "a | bc"?
R: Esistono x,y in Z con $ax+by = \mathrm{MCD}(a,b)$. a,b coprimi $\Leftrightarrow$ esistono x,y con $ax+by = 1$. Se a | bc e $\mathrm{MCD}(a,b) = 1$ allora a | c; se p primo e p | ab allora p | a o p | b. [ASSUNZIONE: da verificare]

D: Cos'è la congruenza mod n e perché le operazioni su $Z_n$ sono ben definite?
R: a $\equiv  b$ (mod n) $\Leftrightarrow  n |$ a-b (stesso resto). Se a $\equiv$ a' e $b \equiv$ b' allora $a+b \equiv  a'+b'$ e ab $\equiv$ a'b', quindi $[a]+[b] = [a+b]$ e $[a][b] = [ab]$ non dipendono dai rappresentanti. [ASSUNZIONE: da verificare]

D: Quando $Z_n$ è un campo? Esempio di zero divisori.
R: $Z_n$ è campo $\Leftrightarrow  n$ primo. Per n composto manca la legge di annullamento: in $Z_6$$, 2\cdot 3 = 0$. [ASSUNZIONE: da verificare]

D: Quando [a] è invertibile in $Z_n$? Calcola $7^{-1}$ mod 26.
R: [a] invertibile $\Leftrightarrow  \mathrm{MCD}(a,n) = 1$; l'inverso si trova con Bézout ($ax+ny = 1 \Rightarrow  a^{-1} = x$). $7\cdot 15 = 105 = 4\cdot 26+1$, quindi $7^{-1} \equiv  15$ (mod 26). (calcolo verificato) [ASSUNZIONE: da verificare]

D: Definisci $\varphi (n)$ e calcola $\varphi (12), \varphi (36), \varphi (360)$.
R: $\varphi (n) =$ numero dei k in [1,n] coprimi con $n = |Z_n^{*}|$. $\varphi (p) = p-1$, $\varphi ($$p^k$) $= p^k - p^{k-1}$, moltiplicativa su coprimi. $\varphi (12)=4, \varphi (36)=12, \varphi (360)=96$. (calcolo verificato) [ASSUNZIONE: da verificare]

D: Enuncia Eulero e Fermat con le ipotesi.
R: Eulero: se $\mathrm{MCD}(a,n) = 1$ allora $a^{\varphi (n)} \equiv  1$ (mod n). Fermat: se p è primo e $p \nmid$ a, $a^{p-1} \equiv  1$ (mod p) (e $a^p \equiv$ a per ogni a). Entrambi seguono da Lagrange su $Z_n^{*}$. (fonte parziale: Mori, Introduzione: il teorema di Eulero è dimostrato con una proprietà dei gruppi del cap. 6, cioè Lagrange; enunciato esatto non leggibile) [ASSUNZIONE: da verificare]

D: Calcola $3^{100}$ mod 7.
R: $3^6 \equiv  1$ (Fermat), $100 = 96+4$, quindi $3^{100} \equiv  3^4 = 81 \equiv  4$ (mod 7).

D: Calcola $2^{1000} \bmod 13$ e $7^{222} \bmod 10$.
R: $2^{12} \equiv  1$ mod $13, 1000 = 12\cdot 83+4$, quindi $2^4 = 16 \equiv  3$. Per $7^{222}$ mod 10: $\varphi (10) = 4, 222 = 4\cdot 55+2$, quindi $7^{2} = 49 \equiv  9$.

D: Quando ax $\equiv  b$ (mod n) ha soluzioni e quante? Risolvi $14x \equiv  21$ (mod 35).
R: Ha soluzioni $\Leftrightarrow  d = \mathrm{MCD}(a,n)$ divide b, e ne ha d modulo n. Qui $d=7 | 21$: $2x \equiv  3$ (mod 5) $\Rightarrow  x \equiv  4$ (mod 5) $\Rightarrow  x$ in $\{4,9,14,19,24,29,34\}$. (calcolo verificato) [ASSUNZIONE: da verificare]

D: Risolvi $4x \equiv  6$ (mod 26) e $6x \equiv  4$ (mod 9).
R: Prima: $d=2 | 6, 2x \equiv  3$ (mod 13) $\Rightarrow  x \equiv  8$ (mod 13) $\Rightarrow  x$ in $\{8, 21\}$. Seconda: $d = 3$ non divide 4, nessuna soluzione. (calcolo verificato) [ASSUNZIONE: da verificare]

D: Enuncia il teorema cinese dei resti e risolvi $x\equiv 2 (3), x\equiv 3 (5), x\equiv 2 (7)$.
R: Se m1..mk sono a due a due coprimi, il sistema $x \equiv  a_i$ (mod $m_i$) ha soluzione unica mod $m_{1}\cdot \cdot \cdot mk$. Qui $x \equiv  23$ (mod 105). (calcolo verificato) [ASSUNZIONE: da verificare]

D: $Z_7^{*}$ è ciclico? Perché?
R: Sì: le potenze di 3 mod 7 sono 3,2,6,4,5,1, quindi 3 ha ordine $6 = \varphi (7)$ e $Z_7^{*} = \langle 3\rangle$. (calcolo verificato) [ASSUNZIONE: da verificare]

## 04 - Permutazioni e gruppi
Nota: oltre la definizione di gruppo/campo (Buzano) il materiale è teoria standard ricostruita [ASSUNZIONE: da verificare su Mori cap. 5-6] (testo non leggibile su Drive).

D: Definizione di gruppo e di gruppo abeliano. Esempi di non-gruppi.
R: (G,*) con associatività, neutro e, inverso per ogni elemento; abeliano se vale anche a*b $=$ b*a. Non sono gruppi (N,+) (manca l'opposto) e ($Z\\{0\},\cdot$) (2 non ha inverso).

D: Definizione di campo. Z è un campo? E $Z_p$?
R: ($A,+,\cdot$) con (A,+) gruppo abeliano di neutro $0, (A\\{0\},\cdot )$ gruppo abeliano di neutro 1 e distributività. Z non è un campo; Q, R, C e $Z_p$ (p primo) sì.

D: Quanti elementi ha $S_n$? È abeliano?
R: n! elementi (biezioni di $\{1..n\}$); è un gruppo con la composizione, non abeliano per $n \ge  3$. [ASSUNZIONE: da verificare]

D: Scrivi $\sigma  = [3 5 1 6 2 4$] in cicli, trova il segno e l'ordine.
R: $1\to 3\to 1, 2\to 5\to 2, 4\to 6\to 4$, quindi $\sigma  = (1 3)(2 5)(4 6), 3$ trasposizioni: segno -1; ordine $2 (\sigma ^{2}$ $=$ id). (calcolo verificato) [ASSUNZIONE: da verificare]

D: Ordine e segno di (0 1 2)(3 4) in $S_5$.
R: Ordine $= \mathrm{mcm}(3,2) = 6$. Un k-ciclo ha segno $(-1)^{k-1}$: 3-ciclo +1, trasposizione -1, totale segno -1. (calcolo verificato) [ASSUNZIONE: da verificare]

D: Perché il segno è ben definito? Segno di un k-ciclo e ordine di $A_n$.
R: La decomposizione in trasposizioni non è unica, ma la parità del numero sì, quindi $\mathrm{sgn}(\sigma ) = (-1)^m$; $\mathrm{sgn}(\sigma \tau ) = \mathrm{sgn}(\sigma )\mathrm{sgn}(\tau )$. Un k-ciclo ha segno $(-1)^{k-1}$. $A_n$ (permutazioni pari) ha ordine n!/2. Il segno compare nella definizione del determinante (fonte per questo legame e per $\mathrm{sgn}=(-1)^k$: Buzano, Lezioni_08-10.pdf, Def 9.1); il resto della scheda [ASSUNZIONE: da verificare]

D: Calcola il prodotto (1 2)(1 3) in $S_3$ con la convenzione "si applica prima il fattore di destra". [INT]
R: $1\to 3\to 3, 3\to 1\to 2, 2\to 2\to 1$: risulta (1 3 2). Convenzione destra-sinistra ($g\circ f$) confermata negli appelli del docente (fonte: Moodle, `MDAG1-2025/generale/Prob 23-24.pdf`, p. 1).

D: Teorema di Lagrange: enunciato, ipotesi e conseguenze.
R: Se G è finito e $H \le  G$ allora |H| divide |G| (G è unione disgiunta di classi laterali aH tutte di cardinalità |H|). Conseguenze: $\mathrm{ord}(a) | |G|$; $a^{\vert G\vert } =$ e; i gruppi di ordine primo sono ciclici; con $G = Z_n^{*}$ si ottengono Eulero e Fermat. [ASSUNZIONE: da verificare]

D: Criterio per un sottogruppo e definizione di ordine di un elemento.
R: $H \le  G$ se $H \neq  \varnothing$ e a*$b^{-1} \in  H$ per ogni a,b in H (o: chiuso per prodotto e inverso). $\mathrm{ord}(a) =$ minimo $n \ge  1$ con $a^n =$ e $= |\langle a\rangle |$. [ASSUNZIONE: da verificare]

D: Omomorfismo di gruppi: definizione e criterio di iniettività.
R: $f(ab) = f(a)f(b)$; ne seguono $f(e) =$ e' e f($a^{-1}$) $= f(a)^{-1}$. Ker $f = \{g | f(g) = e'\}$ è sottogruppo e f è iniettivo $\Leftrightarrow$ Ker $f = \{e\}$. Esempio: sgn: $S_n \to  \{±1\}$ con nucleo $A_n$. [ASSUNZIONE: da verificare]

D: V/F: "$Z_n^{*}$ è sempre ciclico".
R: Falso: lo è per n primo ($Z_7^{*}$ $= \langle 3\rangle$) ma $Z_8^{*}$ non lo è. Invece ($Z_n$,+) è sempre ciclico, generato da [1], con $\varphi (n)$ generatori. (calcolo verificato) [ASSUNZIONE: da verificare]

## 05 - Numeri complessi e polinomi

D: Dimostra che $\sqrt{2}$ non è razionale.
R: Per assurdo $\sqrt{2} = a/b$ ridotta ai minimi termini: $a^{2} = 2b^{2}$, quindi a pari, a $= 2k, b^{2} = 2k^{2}$, quindi anche b è pari: contraddizione.

D: C è un campo ordinato? Perché?
R: C è un campo ma non è ordinato: in un campo ordinato $i^{2}$ dovrebbe essere $\ge  0$, mentre $i^{2} = -1$.

D: Come si inverte $z \neq$ 0? Calcola $(2+i)^{-1}$.
R: $z\cdot z̄ = |z|^{2}$, quindi $z^{-1} = z̄/|z|^{2}$. $(2+i)^{-1} = (2-i)/5$.

D: Calcola ($7+i)(4-i$).
R: (ac-bd) $+ (\mathrm{ad}+bc)i = (28+1) + (-7+4)i = 29 - 3i$.

D: Proprietà di coniugio e modulo da saper dimostrare.
R: $|z| =$ |z̄|, $\mathrm{conj}(z+w) =$ z̄+w̄, $\mathrm{conj}(zw) =$ z̄w̄, $|zw| = |z||w|, |z^{-1}| = 1/|z|, |z+w| \le  |z|+|w|$. z è reale $\Leftrightarrow  z =$ z̄.

D: Forma polare di $1 - i\sqrt{3}$ e di -3.
R: $|1-i\sqrt{3}| = 2$, arg $= -\pi /3$: $2e^{-i\pi /3}$. $-3 = 3e^{i\pi }$.

D: Come si moltiplicano due complessi in forma polare? Calcola (1-i)^3.
R: $\mathrm{z1z2} = \mathrm{r1r2} e^{i(\theta 1+\theta 2)}$ (moduli si moltiplicano, argomenti si sommano). $1-i = \sqrt{2} e^{-i\pi /4}$, quindi $(1-i)^3 = 2\sqrt{2} e^{-3i\pi /4} = -2-2i$.

D: Quante soluzioni ha $z^n = z_{0} (z_{0} \neq  0)$ e come sono disposte?
R: Esattamente n: $z_k = ^{n}\sqrt{r0} e^{i(\theta 0/n + 2k\pi /n)}, k=0..n-1$, vertici di un n-gono regolare di raggio $^{n}\sqrt{r0}$ centrato nell'origine.

D: Risolvi $z^3 = -8$ e $z^4 =$ i.
R: $z^3 = -8$: $r=2$, argomenti $\pi /3, \pi , 5\pi /3$: $z = 1+\sqrt{3}$ i, $-2, 1-\sqrt{3}$ i. $z^4 =$ i: $z_k = e^{i(\pi /8+k\pi /2)}, k=0..3$ (quattro vertici di un quadrato inscritto nel cerchio unitario).

D: Teorema di Ruffini (Prop 4.2): enunciato e dimostrazione.
R: a è radice di $p \Leftrightarrow$ (x-a) | p. Dim.: $p = q(x-a)+r_{0}$ e sostituendo $x=a$ si ottiene $p(a) = r_{0}$.

D: Quante radici ha al più un polinomio di grado n? E nel caso complesso?
R: Al più n radici contate con molteplicità (Teo 4.6, per induzione da Ruffini). Su C (teorema fondamentale dell'algebra) ha esattamente n radici con molteplicità.

D: Se $p \in  R[x]$ e $z \in  C$ è radice, cosa si può dire di z̄? Conseguenza per i gradi dispari.
R: Anche z̄ è radice (si coniuga $p(z)=0$ usando coefficienti reali). Un polinomio reale di grado dispari ha almeno una radice reale.

D: Risolvi $x^{2}$$+(1-i)x-i = 0$.
R: $\Delta  = (1-i)^{2}+4i = 2i, \sqrt{2i} = ±(1+i)$, quindi $x =$ i oppure $x = -1$.

D: Dividi $x^{3}$+1 per $x^{2}$-1 e fattorizza $x^{3}$+1.
R: $x^{3}$$+1 = x(x^{2}-1) + (x+1)$, resto $x+1$. Ruffini: $x^{3}$$+1 = (x+1)(x^{2}-x+1)$.

D: V/F: "un polinomio reale di grado 4 può avere esattamente una radice non reale".
R: Falso: le radici non reali di un polinomio reale vengono a coppie coniugate (con molteplicità), quindi il numero di radici non reali è pari.

D: Descrivi nel piano complesso $\{\mathrm{Re} z >$ Im $z\}, \{|z-2| \le  2\}, \{z +$ z̄ $= i\}$.
R: Semipiano x > y; disco chiuso di centro 2 e raggio 2; z + z̄ $= 2\mathrm{Re} z$ è reale, non può valere i: insieme vuoto [enunciato da ricontrollare negli appunti].

## 06 - Spazi vettoriali

D: Assiomi di spazio vettoriale su K.
R: (V,+) gruppo commutativo con neutro $0_V$; $\lambda (v+w) = \lambda v+\lambda w$; $(\lambda +\mu )v = \lambda v+\mu v$; $(\lambda \mu )v = \lambda (\mu v)$; $1v = v$.

D: Dimostra $0\cdot v = 0_V$ dagli assiomi.
R: $0v = (0+0)v = 0v+0v$; sommando l'opposto di 0v si ottiene $0v = 0_V$.

D: Definizione di sottospazio e test rapido per sottoinsiemi definiti da equazioni.
R: $W \subseteq  V$ sottospazio se $0 \in  W, v+v' \in  W, \lambda v \in  W$. Un sottoinsieme definito da equazioni lineari omogenee è un sottospazio; se l'equazione non è omogenea (es. $x+y-z=1$) non contiene 0 e non lo è.

D: I polinomi di grado esattamente k formano un sottospazio di K[x]? E quelli di grado $\le$ k?
R: Esattamente $k (k \ge  1)$: no (manca lo 0 e la somma può abbassare il grado). Grado $\le  k$: sì, $K_k$[x] ha dimensione $k+1$.

D: Dimostra che Span(v1..vk) è un sottospazio.
R: Contiene 0 (tutti i $\lambda$ nulli); $(\sum \lambda _iv_i)+(\sum \mu _iv_i) = \sum (\lambda _i+\mu _i)v_i$ e $c(\sum \lambda _iv_i) = \sum (c\lambda _i)v_i$ sono ancora combinazioni lineari.

D: Definizione di vettori indipendenti. Quando due vettori sono dipendenti?
R: v1..vk indipendenti se $\sum \lambda _iv_i = 0$ implica tutti i $\lambda _i = 0$. Un vettore è dipendente $\Leftrightarrow  v = 0$; due vettori $\Leftrightarrow$ sono multipli.

D: V/F: tre vettori a coppie indipendenti sono indipendenti.
R: Falso: $v_{1}=(1,1,0), v_{2}=(0,1,1), v_{3}=(1,0,-1)$ sono a coppie indipendenti ma $v_{1}-v_{2}-v_{3} = 0$.

D: Cos'è una base? Perché la dimensione è ben definita? Dimensioni di $K^{n}$, $K_n$$[x], M(m,n)$.
R: Insieme di vettori indipendenti e generatori. Due basi di V hanno lo stesso numero di elementi (Teo 7.10). dim $K^{n} = n$, dim $K_n$$[x] = n+1$, dim $M(m,n) =$ mn, dim $K[x] = \infty$.

D: Se dim $V = n$, cosa basta per avere una base? E più o meno di n vettori?
R: n vettori sono base $\Leftrightarrow$ indipendenti $\Leftrightarrow$ generano (Teo 7.12). Più di n vettori sono sempre dipendenti, meno di n non generano.

D: Perché le coordinate di v in una base sono uniche?
R: Se $\sum \lambda _iv_i = \sum \mu _iv_i$ la differenza dà una combinazione nulla $\sum (\lambda _i-\mu _i)v_i = 0$, quindi per indipendenza $\lambda _i = \mu _i$.

D: Coordinate di $v = (2,3,3)$ nella base $B = \{(1,0,2),(1,1,2),(1,2,1)\}$.
R: Si risolve $\lambda 1(1,0,2)+\lambda 2(1,1,2)+\lambda 3(1,2,1) = (2,3,3)$: $\lambda 3 = 1, \lambda 2 = 1, \lambda 1 = 0$. $[v]_B = (0,1,1)$ (verifica: ($1,1,2)+(1,2,1) = (2,3,3$)).

D: $U = \langle (1,0,1),(1,1,1)\rangle , V = \langle (0,1,2),(0,1,1)\rangle$: $\mathrm{dim}(U\cap V)?$ (formula di Grassmann: fonte: Slide MANNO, Lezione18_Alg.pdf)
R: dim $U =$ dim $V = 2, \mathrm{dim}(U+V) =$ rango delle quattro colonne $= 3$. Grassmann: $\mathrm{dim}(U\cap V) = 2+2-3 = 1$. La formula $\mathrm{dim}(U+W) =$ dim U + dim $W - \mathrm{dim}(U\cap W)$ è usata nei compiti ma non è nelle lezioni estratte.

## 07 - Matrici e determinante

D: Come si trasforma la trasposta di un prodotto? Quando è definito AB?
R: ${}^{t} (AB) = {}^{t} B {}^{t} A$ (ordine invertito). AB è definito se il numero di colonne di A è uguale al numero di righe di B: $A m\times n, B n\times p \Rightarrow  AB m\times p$.

D: Il prodotto di matrici è commutativo? Controesempio.
R: No. $A = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, B = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$: $AB = B, BA = 0$.

D: Interpreta Ax come combinazione lineare. Perché il prodotto riga per colonna rappresenta la composizione?
R: Ax $= \mathrm{x1A}^{1}+...+\mathrm{xnA}^{n}$ (combinazione delle colonne di A con coefficienti $x_i$). Per questo $L_A$$\circ L_B = L_{AB}$.

D: Dimostra o enuncia $\mathrm{tr}(AB) = \mathrm{tr}(BA)$. Esempio con taglie diverse.
R: $\mathrm{tr}(AB) = \sum _i\sum _j A_{ij} B_{ji}$ è simmetrica nei due fattori; vale anche con AB e BA di taglie diverse. Es. $A 3\times 2 = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{bmatrix}, B 2\times 3 = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}$: $\mathrm{tr}(AB) = 9+26+51 = 86 = 22+64 = \mathrm{tr}(BA)$.

D: Definizione di rango. Qual è il legame col rango della trasposta? E $\mathrm{rk}(A\cdot {}^{t} A)?$
R: rk $A =$ dim $\mathrm{Span}(\mathrm{colonne}) =$ numero di pivot; $\mathrm{rk}({}^{t} A) = \mathrm{rk}(A)$ (Prop 8.6). Per A reale vale $\mathrm{rk}(A\cdot {}^{t} A) = \mathrm{rk}(A)$ (usato nei quiz) [ASSUNZIONE: da verificare] (nessuna fonte trovata su Drive; ragionamento proprio: $\Vert {}^{t} \mathrm{Ax}\Vert ^{2} = {}^{t} x\cdot A\cdot {}^{t} A\cdot x$, quindi $\mathrm{Ker}(A\cdot {}^{t} A) = \mathrm{Ker}({}^{t} A)$).

D: Definizione del determinante e determinanti di triangolari.
R: det $A = \sum _{\sigma \in S_n} \mathrm{sgn}(\sigma ) a_{1\sigma (1)}\cdot \cdot \cdot a_{n\sigma (n)}$: n! addendi, uno per riga e colonna. Per le triangolari (e diagonali) è il prodotto degli elementi diagonali; det $I = 1$; det ${}^{t} A =$ det A.

D: Come cambia il determinante con le mosse di Gauss? Quanto vale det(cA)?
R: Scambio di due righe: cambia segno. Riga per c: det per c. Riga + multiplo di un'altra: invariato. Quindi $\mathrm{det}(cA) = c^{n}$ det A.

D: Enuncia Binet e le conseguenze su inverse e prodotti.
R: $\mathrm{det}(AB) =$ det $A\cdot \mathrm{det} B$ (senza dimostrazione). Segue det($A^{-1}$) $= 1/\mathrm{det} A$.

D: Elenca le condizioni equivalenti a det $A = 0$.
R: Una riga (colonna) è combinazione lineare delle altre $\Leftrightarrow$ colonne dipendenti $\Leftrightarrow$ rk $A < n \Leftrightarrow$ Ax $= 0$ ha soluzioni non banali $\Leftrightarrow  0$ è autovalore $\Leftrightarrow  A$ non è invertibile.

D: Calcola det $\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}$ e det $\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$.
R: Primo: R2-R1... si ottiene una riga nulla: det $= 0$ (rango 2, nucleo $\langle (1,-2,1)\rangle$). Secondo: det $= -3$ (rango 3).

D: Calcola con Laplace det $\begin{bmatrix} 2 & 0 & 1 \\ 3 & 1 & 4 \\ 0 & 0 & 5 \end{bmatrix}$.
R: Sviluppo sulla terza riga: $5\cdot (+1)\cdot \mathrm{det}\begin{bmatrix} 2 & 0 \\ 3 & 1 \end{bmatrix} = 5\cdot 2 = 10$.

D: Quando A è invertibile e formula dell'inversa con i cofattori? Calcola l'inversa di $\begin{bmatrix} 2 & 1 \\ 5 & 3 \end{bmatrix}$.
R: A invertibile $\Leftrightarrow$ det $A \neq  0, A^{-1} = (1/\mathrm{det} A)\cdot {}^{t} \mathrm{cof}(A)$. Per $\begin{bmatrix} 2 & 1 \\ 5 & 3 \end{bmatrix}$: det $= 1$, inversa $\begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix}$.

D: Dimostra che $A\cdot {}^{t} \mathrm{cof}(A) = \mathrm{det}(A)\cdot I$ (idea) e perché serve.
R: Sviluppando lungo la riga i si ha det $A = \sum _j a_{ij}$ cof_ij (diagonale); moltiplicando una riga per i cofattori di un'altra si ottiene lo sviluppo di una matrice con due righe uguali, quindi 0 (fuori diagonale). Da qui la formula dell'inversa (Prop 10.7-10.8).

D: $A_k = \begin{bmatrix} k & 2 \\ 3 & k-1 \end{bmatrix}$: per quali k è invertibile e qual è $A_k^{-1}$?
R: det $= k^{2}-k-6 = (k-3)(k+2)$: invertibile $\Leftrightarrow  k \neq  3, -2$. Allora $A_k^{-1} = (1/((k-3)(k+2)))\cdot \begin{bmatrix} k-1 & -2 \\ -3 & k \end{bmatrix}$.

D: Determinante di $[[1,1,1],[1,x,x^{2}],[1,x^{2},x^{4}$]]?
R: $x(x-1)^{3}(x+1)$ (verificato con sympy).

D: Inversa di un prodotto e della trasposta.
R: $(AB)^{-1} = B^{-1}A^{-1}$ e $({}^{t} A)^{-1} =$ ${}^{t} ($$A^{-1}$). Il sistema Ax $= b$ con det $A \neq  0$ ha l'unica soluzione $x = A^{-1}b$.

## 08 - Sistemi lineari

D: Quali sono le mosse di Gauss e perché non cambiano le soluzioni?
R: (I) scambiare due righe; (II) moltiplicare una riga per $\lambda  \neq  0$; (III) sostituire Ri con Ri $+ \lambda \mathrm{Rj}$. Trasformano il sistema in uno equivalente (Prop 11.4), quindi S non cambia.

D: Cos'è un pivot e come si calcola il rango? Gauss vs Gauss-Jordan.
R: Pivot $=$ primo elemento non nullo di una riga a scalini. rk $A =$ numero di pivot. Gauss porta a scalini, Gauss-Jordan azzera anche sopra i pivot e li rende 1 (rref), comodo per scrivere le soluzioni.

D: Come si leggono le soluzioni dalla matrice ridotta?
R: Se la colonna dei termini noti ha un pivot (riga 0 $= 1$) il sistema è impossibile. Altrimenti le variabili senza pivot sono libere (parametri), le altre si esprimono in funzione dei parametri.

D: Enuncia Rouché-Capelli.
R: Ax $= b$ ha soluzioni $\Leftrightarrow$ rk $A = \mathrm{rk}(A|b)$; in tal caso l'insieme delle soluzioni è un sottospazio affine di dimensione n - rk $A (n =$ numero delle incognite).

D: Schema delle soluzioni: casi in base ai ranghi.
R: rk(A|b) > rk A: nessuna soluzione. rk $A = \mathrm{rk}(A|b) = n$: una sola. rk $A = \mathrm{rk}(A|b) < n$: infinite ($\infty ^{n-r} A\}$). Nei quiz "$\infty ^{1}$" significa rk $= n-1$.

D: Struttura delle soluzioni di Ax $= b$ e del sistema omogeneo.
R: $S_{0} =$ soluzioni di Ax $= 0$ è un sottospazio di $K^{n} (=$ Ker $L_A$). Se $S \neq  \varnothing , S = x_p + S_{0}$ con $x_p$ soluzione particolare: sottospazio affine con giacitura $S_{0}$. S non è un sottospazio per $b \neq  0$ (non contiene 0).

D: V/F: il sistema omogeneo Ax $= 0$ con 3 equazioni e 4 incognite ha sempre infinite soluzioni.
R: Vero: è compatibile ($x=0$) e rk $A \le  3 < 4$, quindi $\infty ^{4-r} A\}$ soluzioni. (Invece un sistema non omogeneo $3\times 4$ può essere impossibile.)

D: Quando Ax $= b$ (A quadrata) ha una sola soluzione?
R: $\Leftrightarrow$ rk $A = n \Leftrightarrow$ det $A \neq  0$, e allora $x = A^{-1}b$. Per $b = 0$: solo $x = 0$ se det $\neq  0$, infinite altrimenti.

D: Risolvi $x+y+2z=9, 2x+4y-3z=1, 3x+6y-5z=0$.
R: Gauss: R2-2R1, R3-3R1, poi R3-(3/2)R2 dà $-z/2 = -3/2$: $z=3, y=2, x=1$. Soluzione unica (1,2,3).

D: Risolvi $x+2y+z=-1, 2x+y+z=1, 5x+4y+3z=1$; poi con termini noti (1,1,1).
R: Gauss-Jordan: $z=t$ libera, $x=1-t/3, y=-1-t/3$: $S = (1,-1,0)+t(-1/3,-1/3,1)$, rk $A = \mathrm{rk}(A|b) = 2 < 3$. Con (1,1,1): rk $A = 2 < \mathrm{rk}(A|b) = 3$, nessuna soluzione.

D: Discuti $x+ky = 4-k, kx+4y = 4$ al variare di k.
R: R2-kR1: $[[1,k|4-k],[0,4-k^{2}|(k-2)^{2}$]]. $k=2$: $0=0, \mathrm{rk}=1, \infty ^{1}$ soluzioni. $k=-2$: $0\cdot y=16$, rk $A=1 < \mathrm{rk}(A|b)=2$, nessuna. $k \neq$ ±2: $\mathrm{rk}=2$, soluzione unica. ($k=1$: $y=1/3, x=8/3$.)

D: Nei sistemi con parametro, qual è l'errore da evitare nella riduzione?
R: Non si può dividere per un'espressione che si annulla per certi valori del parametro: i valori critici (zeri dei pivot) vanno trattati a parte.

D: Come si stabilisce con un sistema se $v_{1}..vk \in  R^{n}$ sono indipendenti o generano $R^{n}$?
R: Indipendenti $\Leftrightarrow  \mathrm{rk}(v_{1}|...|vk) = k$; generano $R^{n} \Leftrightarrow$ rk $= n$; se $k = n$ basta det $\neq  0$. Es. (1,1,0),(0,1,1),(1,0,-1) hanno det 0, rango 2: dipendenti.

D: Coordinate di $v=(3,4,5)$ rispetto alla base (1,1,0),(0,1,1),(1,1,-1).
R: Si risolve $(w_{1}|w_{2}|w_{3})\lambda  = v$: det $= -1 \neq  0, \lambda  = (7,1,-4)$ (verifica: $7(1,1,0)+(0,1,1)-4(1,1,-1) = (3,4,5)$).

D: Esempio di $S = x_p + S_{0}$: $\{x-y+z=1, y-z=2\}$.
R: $S_{0} = \{(0,t,t)\}$, soluzione particolare (3,0,-2), quindi $S = (3, t, t-2)$.

## 09 - Applicazioni lineari

D: Definizione di applicazione lineare e test per riconoscere le non lineari.
R: $f(v+w) = f(v)+f(w)$ e $f(\lambda v) = \lambda f(v)$; segue $f(0) = 0$. Non sono lineari $T(a,b) = (a+2,b-1) (T(0) \neq  0)$ e $T(a,b) =$ ($a^{2}$, $a+b$). Test: le componenti devono essere polinomi omogenei di grado 1.

D: Definisci Ker e Im; sono sottospazi? Criterio di iniettività.
R: Ker $f = \{v | f(v)=0\} \subseteq  V$, Im $f = f(V) \subseteq  W$, entrambi sottospazi. f iniettiva $\Leftrightarrow$ Ker $f = \{0\}$ ($f(v)$ $= f(v') \Leftrightarrow$ v-v' $\in$ Ker); f suriettiva $\Leftrightarrow$ Im $f = W$.

D: Enuncia il teorema della dimensione e le conseguenze per f: $R^8 \to  R^4$.
R: Se dim $V = n$ finita, dim Ker f + dim Im $f = n$. Per f: $R^8$$\to R^4$: dim Im $\le  4$, quindi dim Ker $\ge  4$: mai iniettiva. In generale dim V > dim $W \Rightarrow$ non iniettiva; dim $V <$ dim $W \Rightarrow$ non suriettiva; dim $V =$ dim $W \Rightarrow$ iniettiva $\Leftrightarrow$ suriettiva $\Leftrightarrow$ isomorfismo. (fonte: Buzano, Lezioni_14-16.pdf, Teor. 14.13, Cor. 14.14, Prop. 15.3-15.4; dimostrazione anche in Slide MANNO, Lezione22_Alg.pdf.)

D: Come si trovano Ker e Im di $L_A$?
R: Ker $=$ soluzioni di Ax $= 0$ (una base ha un vettore per parametro libero). Im $=$ Span(colonne di A): una base è data dalle colonne di A (originale!) corrispondenti ai pivot. Controllo: dim Ker + dim Im $= n$.

D: $f(x,y,z) = (x+y+z, 2x+3y+4z)$: Ker, Im, suriettiva?
R: $A = \begin{bmatrix} 1 & 1 & 1 \\ 2 & 3 & 4 \end{bmatrix}$: Ker $= \langle (1,-2,1)\rangle$, dim 1; rk $= 2$, Im $= R^{2}$, suriettiva; $1+2 = 3$.

D: f: $R_2$$[x] \to  R, f(p) = p(1)+p(-1)$: Ker e Im.
R: Su $a+bx+cx^{2}$: $f = 2a+2c$. Ker $= \{a = -c\}$, base $\{x, 1-x^{2}\}$, dim 2; Im $= R$, dim 1; $2+1 = 3$.

D: f: $M_{2}$$(R) \to  M_{2}(R), f(A) = A - {}^{t} A$: Ker e Im.
R: Ker $=$ matrici simmetriche (dim 3), Im $=$ matrici antisimmetriche (dim 1, generata da $\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$); $3+1 = 4$.

D: Quando due spazi vettoriali sono isomorfi? Cosa fanno le coordinate?
R: $V \cong  W \Leftrightarrow$ dim $V =$ dim W. Ogni spazio di dimensione n su K è isomorfo a $K^{n}$ tramite le coordinate (che dipendono dalla base scelta). L'inversa di un isomorfismo è automaticamente lineare.

D: Cosa contengono le colonne della matrice associata [f]_B^C? Qual è la formula per f(v)?
R: La colonna j contiene le coordinate di f($v_j$) rispetto a C (base di arrivo). $[f(v)]_C = [f]_B^C [v]_B$.

D: f: $R_2$$[x] \to  R^{2}, f(p) = (p(2),p(-2))$: matrice nelle basi canoniche e immagine di $3x^{2}+5x+1$.
R: $f(1) = (1,1), f(x) = (2,-2)$, f($x^{2}$) $= (4,4)$: $[f] = \begin{bmatrix} 1 & 2 & 4 \\ 1 & -2 & 4 \end{bmatrix}$. Su (1,5,3): ($23,3) = (p(2),p(-2)$).

D: Definisci la matrice di cambiamento di base [id]_B^C e come si usa.
R: La colonna j contiene le coordinate di $v_j$ (vecchia base B) rispetto a C; $[v]_C = M[v]_B$, e l'inversa $M^{-1} = [\mathrm{id}]_C^B$. Es. con $B = \{(1,2,3),(0,2,1),(0,1,1)\}$: $[\mathrm{id}]_A^B = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & -1 \\ -4 & -1 & 2 \end{bmatrix}$ (inversa di (w1|w2|w3)).

D: Come si compongono le matrici associate? Cosa dice l'isomorfismo?
R: $[g\circ f]_B^D = [g]_C^D [f]_B^C$ (il prodotto di matrici riflette la composizione). f è un isomorfismo $\Leftrightarrow  [f]$ invertibile, e [$f^{-1}$] $= [f]^{-1}$.

D: Come cambia la matrice di un endomorfismo con la base? Definisci matrici simili.
R: Se $M = [\mathrm{id}]_B^C, [f]_B^B = M^{-1}[f]_C^C M$. A,B simili se $A = M^{-1}BM$ con M invertibile; è una relazione di equivalenza e rappresenta lo stesso endomorfismo in basi diverse.

D: Invarianti per similitudine.
R: Se A ~ B allora rk $A =$ rk B, det $A =$ det B (Binet), A invertibile $\Leftrightarrow  B$ invertibile, stesso polinomio caratteristico.

D: $f(x,y) = (x+y,-y)$, base $B = \{(1,0),(-1,2)\}$: matrice in B?
R: $[f]_C = \begin{bmatrix} 1 & 1 \\ 0 & -1 \end{bmatrix}, M = \begin{bmatrix} 1 & -1 \\ 0 & 2 \end{bmatrix}$: $M^{-1}$$[f]M = \mathrm{diag}(1,-1)$ (f fissa (1,0) e ribalta (-1,2)).

D: Quiz: $f(x,y,z) = (x+y,x+y)$ è iniettiva/suriettiva? E $f(x,y,z) = (x+4y,x-2y)?$
R: Prima: rk 1, Im $=$ retta, né iniettiva né suriettiva. Seconda: rk 2, suriettiva su $R^{2}$, non iniettiva ($R^{3}$$\to R^{2}$) con Ker $= \langle (0,0,1)\rangle$.

## 10 - Autovalori e diagonalizzazione

D: Definisci autovettore e autovalore. Può essere nullo l'autovettore? E l'autovalore?
R: $v \neq  0$ con $T(v) = \lambda v$; $\lambda$ è l'autovalore. L'autovettore non può essere nullo, l'autovalore può essere 0. Ogni multiplo $\mu v (\mu  \neq  0)$ è autovettore con lo stesso $\lambda$.

D: V/F: la rotazione di angolo $\theta$ in $R^{2}$ ha autovettori reali.
R: Falso per $\theta  \neq  0, \pi$ (ruota ogni vettore). Per $\theta  = 0, \pi$ è ±id e ogni vettore è autovettore.

D: Quando T è diagonalizzabile e cos'è la matrice diagonalizzante?
R: T è diagonalizzabile $\Leftrightarrow$ esiste una base di autovettori; in tale base la matrice è $\mathrm{diag}(\lambda 1..\lambda n)$. Per A: $D = M^{-1}AM$ con M che ha per colonne gli autovettori, nello stesso ordine degli autovalori in $D (AM = MD)$.

D: Come si calcola $A^k$ per A diagonalizzabile? Esempio $A = \begin{bmatrix} 3 & -4 \\ 0 & 2 \end{bmatrix}$.
R: $A^k = M D^k M^{-1}$. Qui autovettori $(1,0) (\lambda =3), (4,1) (\lambda =2), M = \begin{bmatrix} 1 & 4 \\ 0 & 1 \end{bmatrix}$: $A^{100} = [[3^{100}, -4(3^{100} - 2^{100})],[0, 2^{100}$]] (per $k=2$ dà $\begin{bmatrix} 9 & -20 \\ 0 & 4 \end{bmatrix}$).

D: Definisci $p_A$ e dimostra che gli autovalori sono le sue radici.
R: $p_A$$(\lambda ) = \mathrm{det}(A-\lambda I)$ (di grado n). $\lambda$ autovalore $\Leftrightarrow$ esiste $x\neq 0$ con $(A-\lambda I)x=0 \Leftrightarrow  A-\lambda I$ non invertibile $\Leftrightarrow  \mathrm{det}(A-\lambda I) = 0$.

D: Il polinomio caratteristico dipende dalla base? Perché?
R: No: è invariante per similitudine. Se $A = M^{-1}BM, A-\lambda I = M^{-1}(B-\lambda I)M$ e per Binet i determinanti coincidono.

D: Relazioni tra $p_A$, traccia e determinante.
R: Il termine noto di $p_A$ è det A e il coefficiente di $\lambda ^{n-1}$ è ±tr A: somma degli autovalori $=$ tr A, prodotto $=$ det A, A invertibile $\Leftrightarrow  0$ non è autovalore. Prodotto $=$ det A: fonte Slide MANNO, Lezione29_Complementi_Alg.pdf; A invertibile $\Leftrightarrow  0$ non è autovalore: fonte Buzano Prop 17.13 e 10.8; somma degli autovalori $=$ tr A: [ASSUNZIONE: da verificare] (nessuna fonte trovata).

D: Prop 18.1 e Cor 18.2: enunciati. V/F: $p_T$ con radici non distinte implica non diagonalizzabile.
R: Autovettori di autovalori distinti sono indipendenti; se $p_T$ ha n radici distinte in K, T è diagonalizzabile (condizione sufficiente, non necessaria). Falso: ad esempio I ha autovalore 1 con $m_a = n$ ed è diagonale.

D: Molteplicità algebrica e geometrica: definizioni e disuguaglianza.
R: $m_a$$(\lambda ) =$ molteplicità di $\lambda$ come radice di $p_T$; $m_g$$(\lambda ) =$ dim $V_\lambda  = n - \mathrm{rk}(A-\lambda I)$. Sempre $1 \le  m_g \le  m_a$; se $m_a = 1$ allora $m_g = 1$.

D: Teorema di diagonalizzabilità (Teo 18.10).
R: T è diagonalizzabile $\Leftrightarrow  (1) p_T$ ha n radici in K contate con molteplicità (su C sempre vero, su R no) e (2) $m_a$($\lambda ) = m_g(\lambda$) per ogni autovalore $\lambda$. Dim.: $\sum m_g \le  \sum m_a \le  n$, uguaglianza $\Leftrightarrow$ somma degli autospazi $= V$.

D: $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ è diagonalizzabile?
R: No: $p = (\lambda -1)^{2}, m_a(1) = 2$, ma A-I $= \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ha rango 1 quindi $m_g$$(1) = 1 \neq  2$.

D: $A = \begin{bmatrix} 3 & 0 & 0 \\ -4 & -1 & -8 \\ 0 & 0 & 3 \end{bmatrix}$: è diagonalizzabile?
R: $p = (3-\lambda )^{2}(-1-\lambda )$. A-3I ha rango 1 quindi $m_g$$(3) = 2 = m_a$; $\lambda =-1$ semplice. Sì: $V_3 = \langle (-1,1,0),(-2,0,1)\rangle , V_{-1} = \langle (0,1,0)\rangle$.

D: $A_k = \begin{bmatrix} 3 & k+4 & 1 \\ -1 & -3 & -1 \\ 0 & 0 & 2 \end{bmatrix}$: per quali k è diagonalizzabile su R?
R: $p = (2-\lambda )(\lambda ^{2}+k-5)$, radici $2, ±\sqrt{5-k}$. k > 5: una sola radice reale, non diagonalizzabile su R. $k < 5, k \neq  1$: tre radici reali distinte, sì. $k = 1$: autovalori -2,2,2 con A-2I di rango $1, m_g(2)=2$, sì. $k = 5$: autovalori 2,0,0 con rk $A = 2, m_g(0)=1 \neq  2$, no. Conclusione: diagonalizzabile su $R \Leftrightarrow  k < 5$.

D: $\begin{bmatrix} 1 & 0 & 0 \\ k & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}$: per quali k è diagonalizzabile?
R: Autovalore 1 con $m_a = 2$, A-I $= \begin{bmatrix} 0 & 0 & 0 \\ k & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ ha rango 1 se $k=0, 2$ se $k\neq 0$. Quindi $m_g = 2$ solo per $k = 0$: diagonalizzabile solo per $k = 0$.

D: Quiz: $p_T$$(t) = t(t-3)^{3}, T$ non simmetrico. Cosa si può dire di Ker, Im e $V_3$?
R: dim Ker $T = m_g(0) = m_a(0) = 1$, dim Im $T = 3, T$ non suriettivo (0 è autovalore). Su $V_3$ si sa solo $m_g$$(3) \in  \{1,2,3\}$.

D: Quiz: $p(\lambda ) = -\lambda ^{3}+3\lambda ^{2}-2\lambda$. Cosa se ne deduce?
R: $= -\lambda (\lambda -1)(\lambda -2)$: tre radici distinte $\Rightarrow$ diagonalizzabile; 0 è autovalore $\Rightarrow$ non biunivoca; autospazi distinti si intersecano solo in 0.

## 11 - Prodotti scalari

D: Assiomi di prodotto scalare reale; cosa significano degenere e definito positivo?
R: Bilineare (additività e omogeneità nel primo argomento) e simmetrica $\langle v,w\rangle  = \langle w,v\rangle$. Degenere: esiste $v \neq  0$ con $\langle v,w\rangle  = 0$ per ogni w. Definito positivo: $\langle v,v\rangle  > 0$ per ogni $v \neq  0$.

D: Perché un prodotto definito positivo è non degenere?
R: Se $v \neq  0$ fosse degenere avremmo $\langle v,v\rangle  = 0$, contro $\langle v,v\rangle  > 0$ (Prop 19.3).

D: Su $R_2$[x] classifica $\langle p,q\rangle  = p(0)q(0)+p(1)q(1)+p(2)q(2)$, poi con solo i punti 0,1, poi con -p(2)q(2).
R: Con tre punti: definito positivo ($\langle p,p\rangle$ $= 0$ dà 3 radici ma deg $\le  2$). Con due punti: degenere ($p =$ x(1-x) è ortogonale a tutto). Con -p(2)q(2): non degenere ma non definito positivo ($p =$ x-1 ha $\langle p,p\rangle  = 1+0-1 = 0$).

D: Come si associa una matrice a un prodotto scalare e come si calcola g(v,w)?
R: Base B: $S_{ij} =$ g($v_i$,$v_j$); $g(v,w) = {}^{t} [v]_B S [w]_B$. Viceversa S simmetrica dà $g_S$(x,y) $= {}^{t} \mathrm{xSy}$. Es. euclideo su $R^{2}$ in base $\{(1,0),(1,1)\}$: $S = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$.

D: Come cambia S cambiando base? Differenza fra congruenza e similitudine.
R: S' $= {}^{t} M S M$ con $M = [\mathrm{id}]_{B'}^B$ (congruenza); per gli endomorfismi invece A' $= M^{-1}AM$ (similitudine). La congruenza non conserva il determinante ma ne conserva il segno (det S' $=$ (det $M)^{2}$ det S).

D: Scrivi la matrice simmetrica di $q = x1^{2}+4\mathrm{x1x2}-x2^{2}+4x_{3}^{2}$.
R: Termini quadratici sulla diagonale, coefficienti misti divisi a metà: $S = \begin{bmatrix} 1 & 2 & 0 \\ 2 & -1 & 0 \\ 0 & 0 & 4 \end{bmatrix}$.

D: Definisci norma, enuncia Cauchy-Schwarz e disuguaglianza triangolare.
R: $\Vert v\Vert  = \sqrt\langle v,v\rangle$. $|\langle v,w\rangle | \le  \Vert v\Vert \Vert w\Vert$ e $\Vert v+w\Vert  \le  \Vert v\Vert +\Vert w\Vert$.

D: Dimostra Cauchy-Schwarz.
R: $0 \le  \Vert av+bw\Vert ^{2} = a^{2}\Vert v\Vert ^{2}+b^{2}\Vert w\Vert ^{2}+2ab\langle v,w\rangle$; con a $= \Vert w\Vert ^{2}, b = -\langle v,w\rangle$ si ottiene $0 \le  \Vert w\Vert ^{4}\Vert v\Vert ^{2}-\langle v,w\rangle ^{2}\Vert w\Vert ^{2}$; dividendo per $\Vert w\Vert ^{2} (w \neq  0)$: $\langle v,w\rangle ^{2} \le  \Vert v\Vert ^{2}\Vert w\Vert ^{2}$.

D: Come si definisce l'angolo fra v,w $\neq  0$ e perché è ben definito?
R: $\mathrm{cos}\theta  = \langle v,w\rangle /(\Vert v\Vert \Vert w\Vert ), \theta  \in  [0,\pi ]$. È ben definito perché Cauchy-Schwarz garantisce che il rapporto stia in [-1,1]. Acuto/retto/ottuso se $\langle v,w\rangle$ è $>0, =0, <0$.

D: Formula della proiezione ortogonale di v su w e coefficiente di Fourier. Proietta (-1,3,4) su (1,2,0) e su (2,4,0).
R: $p_w$$(v) = (\langle v,w\rangle /\langle w,w\rangle ) w$, e $k = \langle v,w\rangle /\langle w,w\rangle$ è il coefficiente di Fourier. Su (1,2,0): $\langle v,w\rangle  = 5, \Vert w\Vert ^{2} = 5$: $p = (1,2,0)$. Su (2,4,0): 10/20 $=$ 1/2: $p = (1,2,0)$.

D: Proietta (1,-1,1) sul piano $x+y+z=0$.
R: Si toglie la componente lungo $n=(1,1,1)$: $v - (\langle v,n\rangle /\Vert n\Vert ^{2})n = (1,-1,1) - (1/3)(1,1,1) = (2/3,-4/3,2/3)$.

D: Complemento ortogonale: definizione e proprietà (prodotto definito positivo).
R: $W^\bot  = \{v | \langle v,w\rangle  = 0$ per ogni $w \in  W\}$, sottospazio. Con prodotto definito positivo $V = W \oplus  W^\bot$, quindi dim W + dim $W^\bot  =$ dim V (fonte: Slide MANNO, Lezione24_Alg.pdf, enunciato per sottospazi di $R^n$ con prodotto euclideo, lasciato per esercizio; per prodotto definito positivo generico [ASSUNZIONE: da verificare]).

D: Coordinate in una base ortogonale $\{v_i\}$.
R: $v = \sum  (\langle v,v_i\rangle /\langle v_i,v_i\rangle ) v_i$: le coordinate sono i coefficienti di Fourier, ottenuti con un prodotto scalare ciascuna.

D: Descrivi Gram-Schmidt e proprietà.
R: $w_{1} = v_{1}$; $w_i = v_i - \sum _{j<i}(\langle v_i,w_j\rangle /\langle w_j,w_j\rangle ) w_j$. I $w_i$ sono ortogonali, $\mathrm{Span}(w_{1}..wi) = \mathrm{Span}(v_{1}..\mathrm{vi})$; dividendo per le norme si ha una base ortonormale.

D: Applica Gram-Schmidt a $v_{1}=(1,1,0), v_{2}=(0,1,1), v_{3}=(1,0,1)$.
R: $w_{1} = (1,1,0)$; $w_{2} = (0,1,1)-(1/2)(1,1,0) = (-1/2,1/2,1)$; $w_{3} = (1,0,1) - (1/2)w_{1} - (1/3)w_{2} = (2/3,-2/3,2/3)$. Controllo: i prodotti scalari a coppie sono nulli.

## 12 - Geometria analitica: isometrie, prodotto vettoriale, rette e piani

D: Cos'è una matrice ortogonale e quanto vale il suo determinante?
R: A con ${}^{t} AA = I$: le colonne sono una base ortonormale, $A^{-1} = {}^{t} A, L_A$ è un'isometria di $R^{n}$ euclideo. Da Binet det $A =$ ±1.

D: Classifica le matrici ortogonali $2\times 2$ e le isometrie di $R^{2}$.
R: Rotazioni $\mathrm{Rot}_\theta  = \begin{bmatrix} \mathrm{cos}\theta & -\mathrm{sin}\theta \\ \mathrm{sin}\theta & \mathrm{cos}\theta \end{bmatrix}$ (det +1) e riflessioni $\mathrm{Rif}_\theta  = \begin{bmatrix} \mathrm{cos}\theta & \mathrm{sin}\theta \\ \mathrm{sin}\theta & -\mathrm{cos}\theta \end{bmatrix}$ (det -1, rispetto alla retta per l'origine con angolo $\theta /2$). Le isometrie di $R^{2}$ sono rotazioni e riflessioni. [Segni ricostruiti dagli appunti]

D: Definisci $v\times w$ in $R^{3}$ e calcola ($1,2,-1)\times (2,0,3$).
R: $v\times w = (\mathrm{v2w3}-\mathrm{v3w2}, \mathrm{v3w1}-\mathrm{v1w3}, \mathrm{v1w2}-\mathrm{v2w1})$. Qui (6,-5,-4); controlli: ortogonale a $v (6-10+4=0)$ e a $w (12-12=0)$.

D: Proprietà fondamentali di $v\times w$.
R: Ortogonale a v e w; $=0 \Leftrightarrow$ v,w dipendenti; ($v,w,v\times w$) è base positiva se indipendenti; antisimmetrico e bilineare ma non associativo; identità di Lagrange $\Vert v\times w\Vert ^{2}+\langle v,w\rangle ^{2} = \Vert v\Vert ^{2}\Vert w\Vert ^{2}$; $\Vert v\times w\Vert  = \Vert v\Vert \Vert w\Vert \mathrm{sin}\theta  =$ area del parallelogramma.

D: Il prodotto vettoriale è associativo?
R: No: $(e_{1}\times e_{2})\times e_{2} = e_{3}\times e_{2} = -e_{1}$, mentre $e_{1}\times (e_{2}\times e_{2}) = 0$.

D: Cos'è un sottospazio affine e quando $x+W$ e x'+W' sono lo stesso insieme?
R: $S = x+W$ con W sottospazio (giacitura), dim $S =$ dim W. Descrivono lo stesso insieme $\Leftrightarrow  W =$ W' e x-x' $\in  W$. Es. $(1,0)+\langle (1,1)\rangle$ e $(0,-1)+\langle (1,1)\rangle$ sono la stessa retta $y = x-1$.

D: Da piano parametrico a cartesiano: $\pi  = (1,2,-3)+t(1,0,1)+s(2,-1,0)$.
R: $n = (1,0,1)\times (2,-1,0) = (1,2,-1)$, quindi $x+2y-z = d$; con P0: $d = 1+4+3 = 8$, cioè $\pi$: $x+2y-z = 8$.

D: Piano per $A=(1,0,0), B=(0,1,0), C=(0,0,1)$. [INT]
R: ($B-A)\times (C-A) = (-1,1,0)\times (-1,0,1) = (1,1,1$); $d = 1$ da A: $x+y+z = 1$.

D: Come si trova la direzione di una retta data da due piani?
R: È il prodotto vettoriale delle due normali: $v = n_{1}\times n_{2}$ (in forma cartesiana la retta è l'intersezione dei due piani).

D: Intersezione di sottospazi affini: struttura e criterio di incidenza.
R: Se $S\cap S' \neq  \varnothing$ e x è un punto comune, $S\cap S' = x+(W\cap W')$. Se $\mathrm{giac}(S)+\mathrm{giac}(S') = R^{n}$ allora S e S' sono incidenti (es. due piani non paralleli in $R^{3}$ si incontrano in una retta).

D: Posizione reciproca di due rette $r=P+tv, s=Q+uw$ in $R^{3}$. [INT]
R: $v\times w=0$: parallele (coincidenti se Q-P $\in  \langle v\rangle$). $v\times w\neq 0$: se $\mathrm{det}[v|w|Q-P] = 0$ incidenti in un punto, altrimenti sghembe. Ortogonali se $\langle v,w\rangle  = 0$ (anche sghembe).

D: Posizione di una retta $r=P+tv$ rispetto al piano $ax+by+cz=d$. [INT]
R: Con $n=(a,b,c)$: $\langle v,n\rangle \neq 0 \Rightarrow$ incontra $\pi$ in un punto; $\langle v,n\rangle =0 \Rightarrow$ parallela a $\pi$, contenuta se un punto soddisfa l'equazione. Ortogonale $\Leftrightarrow  v \parallel  n$.

D: Posizione di due piani. [INT]
R: $n_{1}\times n_{2} \neq  0$: si incontrano in una retta di direzione $n_{1}\times n_{2}$. $n_{1}\times n_{2} = 0$: paralleli, coincidenti se i termini noti sono proporzionali come i coefficienti.

D: Compito 14/07/2023: r: $x-y=2, y+z=0$; s: (t,-t,-t). Posizione? [INT]
R: Direzioni ($1,-1,0)\times (0,1,1) = (-1,-1,1$) e (1,-1,-1): non parallele (prodotto (2,0,2)), non ortogonali ($\langle v,w\rangle =-1$). Con $P=(2,0,0), Q=(0,0,0)$: $\mathrm{det}[v|w|Q-P] = -4 \neq  0$, quindi sghembe.

D: Compito 28/06/2023: r: $x-z=0, x-y+4=0$; s: ($t,-t+2,2t+1$). Posizione? [INT]
R: Direzioni (-1,-1,-1) e (1,-1,2): non parallele e non ortogonali ($\langle v,w\rangle =-2$); il determinante con $P=(0,4,0), Q=(0,2,1)$ è 0, quindi incidenti nel punto ($-1,3,-1) (t=-1$ su s). La chiave del compito non è negli appunti.

## 13 - Angoli e distanze

D: Angolo fra due rette incidenti con direzioni v,v'.
R: $\mathrm{cos}\theta  = |\langle v,v'\rangle |/(\Vert v\Vert \Vert v'\Vert )$, convenzionalmente acuto (cambiare il verso di v sostituisce $\theta$ con $\pi -\theta$).

D: Angolo fra retta e piano: formula con la normale.
R: Se $\alpha$ è l'angolo fra v e la normale $n, \theta  = \pi /2 - \alpha$, cioè $\mathrm{sin}\theta  = |\langle v,n\rangle |/(\Vert v\Vert \Vert n\Vert )$ (Prop 24.4). Equivale all'angolo fra v e la sua proiezione su $\pi$.

D: Angolo fra e3 e il piano $x+y-z = 0$.
R: $n = (1,1,-1), \mathrm{cos}\alpha  = 1/\sqrt{3}, \mathrm{sin}\theta  = 1/\sqrt{3}, \theta  = \pi /2 - \mathrm{arccos}(1/\sqrt{3}) = \mathrm{arccos}(\sqrt{6}/3) \approx  0.615$ rad $\approx  35.3^{\circ}$. Con proiezione: (1/3)(1,1,2) di norma $\sqrt{6}/3$.

D: Angolo fra i piani $x+y-z=3$ e $x-y-z=9$.
R: È l'angolo fra le normali: $n_{1}=(1,1,-1), n_{2}=(1,-1,-1), \langle n_{1},n_{2}\rangle  = 1, \Vert n_i\Vert  = \sqrt{3}$: $\mathrm{cos}\theta  =$ 1/3, $\theta  \approx  70.5^{\circ}$.

D: Angolo fra la retta di direzione (1,1,0) e il piano $x+y+z = 0$. [INT]
R: $\mathrm{sin}\theta  = |\langle v,n\rangle |/(\Vert v\Vert \Vert n\Vert ) = 2/(\sqrt{2}\sqrt{3}) = 2/\sqrt{6}, \theta  \approx  54.7^{\circ}$.

D: Formula della distanza punto-retta e dimostrazione.
R: $d(P,r) = \Vert v_{0}\times v_{1}\Vert /\Vert v_{0}\Vert$ con $r = P_{0}+\langle v_{0}\rangle , v_{1} = P-P_{0}$. Il parallelogramma di lati v0,v1 ha area $\Vert v_{0}\times v_{1}\Vert$ e anche $\mathrm{base}\cdot \mathrm{altezza} = \Vert v_{0}\Vert \cdot d$.

D: Calcola $d(P,r)$ per $v_{0}=(3,2,1), v_{1}=(2,-2,2)$.
R: $v_{0}\times v_{1} = (6,-4,-10)$, norma $\sqrt{152}, \Vert v_{0}\Vert  = \sqrt{14}$: $d = \sqrt{76/7} = 2\sqrt{133}/7$.

D: Distanza di $P=(1,2,3)$ dalla retta $\langle (1,1,0)\rangle$ per l'origine. [INT]
R: ($1,1,0)\times (1,2,3) = (3,-3,1$), norma $\sqrt{19}$; $d = \sqrt{19}/\sqrt{2} = \sqrt{38}/2$.

D: Distanza fra rette parallele e sghembe.
R: Parallele: $d(r,r') = d(P_{0},r')$. Sghembe: $d = |\mathrm{det}(v|v'|v'')|/\Vert v\times v'\Vert$ con v'' $= P_{0}'-P_{0}$ (volume del parallelepipedo $=$ area base $\times$ altezza).

D: $r = \langle (1,1,0)\rangle$, r' $= (1,0,1)+u(0,1,1)$: distanza? [INT]
R: $v\times v' = (1,-1,1)$, norma $\sqrt{3}$; $\mathrm{det}[v|v'|v''] = 2 \neq  0$ (sghembe); $d = 2/\sqrt{3} = 2\sqrt{3}/3$.

D: Distanza punto-piano e dimostrazione.
R: $d(P_{0},\pi ) =$ $|\mathrm{ax0}+\mathrm{by0}+\mathrm{cz0}-d|/\sqrt{}$$a^{2}$+$b^{2}$+$c^{2}$): lunghezza della proiezione di $P_{0}-Q_{0} (Q_{0} \in  \pi )$ lungo $n, |\langle P_{0}-Q_{0},n\rangle |/\Vert n\Vert$ [dimostrazione INT, non negli appunti].

D: Distanza di $P_{0}=(2,1,-2)$ dal piano $2x-y+z = 4$.
R: $|4-1-2-4|/\sqrt{6} = 3/\sqrt{6} = \sqrt{6}/2$.

D: Distanza fra i piani paralleli $2x-y+2z=3$ e $2x-y+2z=-6$. [INT]
R: $|d_{1}-d_{2}|/\sqrt{}$$a^{2}$+$b^{2}$+$c^{2}$) $=$ 9/3 $= 3$.

D: Area del triangolo $A=(1,0,0), B=(0,2,0), C=(0,0,3)$. [INT]
R: $\Vert (B-A)\times (C-A)\Vert /2 = \Vert (-1,2,0)\times (-1,0,3)\Vert /2 = \Vert (6,3,2)\Vert /2 =$ 7/2.

D: Distanza retta-piano e volume del parallelepipedo. [INT]
R: Retta e piano incidenti: 0; retta parallela al piano: distanza di un suo punto dal piano. Volume del parallelepipedo di spigoli u,v,w: |det[u|v|w]|.

## 14 - Teorema spettrale e forme quadratiche

D: Definizione di prodotto hermitiano e perché il coniugio.
R: $\langle \cdot ,\cdot \rangle$: $V\times V \to  C$ lineare nel primo argomento con $\langle v,w\rangle  = \mathrm{conj}(\langle w,v\rangle )$. Il coniugio garantisce che $\langle v,v\rangle$ sia reale (uguale al suo coniugato), così si può chiedere $\langle v,v\rangle  > 0$. È sesquilineare: $\langle v,\lambda w\rangle  = \mathrm{conj}(\lambda )\langle v,w\rangle$. Euclideo su $C^{n}$: $\langle x,y\rangle  = {}^{t} x \mathrm{conj}(y)$.

D: Cos'è una matrice hermitiana? Esempio. Quando una reale è hermitiana?
R: ${}^{t} H = \mathrm{conj}(H)$, cioè $H_{ij} =$ conj($H_{ji}$); la diagonale è reale. Es. $\begin{bmatrix} 2 & 1+i \\ 1-i & 1 \end{bmatrix}$. Una matrice reale è hermitiana $\Leftrightarrow$ simmetrica.

D: Definisci T autoaggiunto. Quando la sua matrice è simmetrica/hermitiana?
R: $\langle T(v),w\rangle  = \langle v,T(w)\rangle$ per ogni v,w. In una base ORTONORMALE B: T autoaggiunto $\Leftrightarrow  [T]_B$ è hermitiana (reale: simmetrica). La condizione "ortonormale" è essenziale: $A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ in una base non ortonormale può diventare non simmetrica ($\begin{bmatrix} 0 & 1 \\ -1 & 3 \end{bmatrix}$).

D: Prop 25.10: se U è T-invariante (T autoaggiunto), cosa si può dire di $U^\bot ?$ Dimostralo.
R: Anche $U^\bot$ è T-invariante. Per $v \in  U^\bot$, u $\in  U$: $\langle T(v),u\rangle  = \langle v,T(u)\rangle  = 0$ perché $T(u) \in  U$.

D: Enuncia il teorema spettrale (Teo 26.1).
R: T: $V\to V$ è autoaggiunto $\Leftrightarrow$ ha una base ortonormale di autovettori e tutti i suoi autovalori sono reali.

D: Dimostra che gli autovalori di un autoaggiunto sono reali.
R: Se $T(v) = \lambda v, v \neq  0$: $\lambda \langle v,v\rangle  = \langle T(v),v\rangle  = \langle v,T(v)\rangle  = \mathrm{conj}(\lambda )\langle v,v\rangle$ e $\langle v,v\rangle  > 0$, quindi $\lambda  = \mathrm{conj}(\lambda )$.

D: Schema della dimostrazione di ($\Rightarrow$) del teorema spettrale per induzione.
R: $n=1$ banale. $n>1$: esiste un autovettore v (teorema fondamentale dell'algebra); $\mathrm{Span}(v)$ è T-invariante, quindi lo è $U = \mathrm{Span}(v)^\bot$ (Prop 25.10); T|_U è autoaggiunto di dimensione n-1, ha base ortonormale di autovettori per ipotesi induttiva; aggiungendo $v/\Vert v\Vert$ si ottiene la base di V.

D: Versione matriciale del teorema spettrale (Cor 26.2).
R: Per $A \in  M(n,R)$ equivalgono: A simmetrica; $L_A$ ha una base ortonormale di autovettori; esiste M ortogonale con ${}^{t} MAM = M^{-1}AM = D$ diagonale.

D: Procedura per diagonalizzare ortogonalmente una simmetrica.
R: Polinomio caratteristico e autovalori (tutti reali); per ogni autovalore base dell'autospazio, ortogonalizzata con Gram-Schmidt se la dimensione è $\ge  2$ (autospazi di autovalori diversi sono già ortogonali); normalizzare e mettere i vettori in colonna in M.

D: $A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & 1 \end{bmatrix}$: diagonalizza ortogonalmente.
R: $p = \lambda (\lambda -2)^{2}$; $V_0 = \langle (1,0,-1)\rangle , V_2 = \langle (1,0,1),(0,1,0)\rangle$ (già ortogonali). $M = [(1,0,-1)/\sqrt{2} | (1,0,1)/\sqrt{2} | (0,1,0)], {}^{t} MAM = \mathrm{diag}(0,2,2)$.

D: $B = \begin{bmatrix} 3 & 1 \\ 0 & 1 \end{bmatrix}$: esiste una base ortonormale di autovettori?
R: No: B non è simmetrica; autovettori ($1,0) (\lambda =3$) e ($-1,2) (\lambda =1$) hanno $\langle v_{1},v_{2}\rangle  = -1 \neq  0$ e ogni autovettore è multiplo di uno dei due.

D: Cos'è la forma canonica di una forma quadratica?
R: Con P ortogonale tale che ${}^{t} PAP = \mathrm{diag}(\lambda 1..\lambda n)$, nelle coordinate $X (x = PX) q = \lambda 1X_{1}^{2}+...+\lambda \mathrm{nXn}^{2}$, dove $\lambda _i$ sono gli autovalori di A (reali).

D: Classifica una forma quadratica con gli autovalori.
R: Definita positiva: tutti $>0$; semidefinita positiva: tutti $\ge 0$ e uno $=0$; definita negativa: tutti $<0$; semidefinita negativa: tutti $\le 0$ con uno $=0$; indefinita: autovalori di segno opposto.

D: $q = 5x^{2}+14y^{2}+4yz+11z^{2}$ è definita?
R: Matrice $\begin{bmatrix} 5 & 0 & 0 \\ 0 & 14 & 2 \\ 0 & 2 & 11 \end{bmatrix}$, autovalori 5,10,15: forma canonica $5X^{2}+10Y^{2}+15Z^{2}$, definita positiva.

D: $q = 2xy+2xz+2yz$: carattere?
R: Matrice con zeri sulla diagonale e 1 altrove, autovalori 2,-1,-1: forma $2X^{2}-Y^{2}-Z^{2}$, indefinita.

D: $q = x^{2}-2xy+y^{2}$: carattere? Su quali vettori si annulla?
R: Autovalori 0,2: semidefinita positiva ($q=(x-y)^{2}$). In generale q si annulla su Ker A (qui $x=y$).

D: V/F: "$q(x,y,z) = 0 \Leftrightarrow$ (x,y,z) $=$ 0" per q con autovalori 1,2,0.
R: Falso: è vero solo se q è definita (positiva o negativa); con un autovalore nullo (semidefinita) q si annulla su Ker $A \neq  0$.

D: Come si studia "q(x,y,x-y) $\ge  0$ per ogni x,y"?
R: Si sostituisce il vincolo $z=x-y$ e si studia la forma ristretta in due variabili (restrizione a un sottospazio), non la q di partenza.

D: Regola di Cartesio per i segni degli autovalori di una simmetrica. (Approfondimento: solo in Manno 33, non in Moodle `Dispense 2024.pdf`)
R: Per polinomi reali con TUTTE le radici reali (come $p_A$ di una simmetrica): estrarre $t^k$ per le radici nulle, rendere positivo il coefficiente direttore, scrivere i segni (zeri come +); ogni coppia attigua concorde $=$ una radice negativa, discorde $=$ una radice positiva.

D: Applica Cartesio a $t^{5}$$-13t^{3}-12t^{2}$ e a -$t^{3}$$+7t^{2}-9t+3$. (Approfondimento, non in Moodle `Dispense 2024.pdf`)
R: $t^{2}$($t^{3}$-13t-12): due radici nulle; $t^{3}$$+0t^{2}-13t-12$ ha segni + + − −: due concordi, una discorde, quindi 2 negative e 1 positiva (radici 0,0,-1,-3,4). -$t^{3}$$+7t^{2}-9t+3 \to  +,-,+,-$: tre discordanze, 3 positive (q definita positiva).

D: Criterio di Sylvester (enunciato). (Approfondimento, non in Moodle `Dispense 2024.pdf`)
R: $\Delta _k =$ determinante del minore principale $k\times k$ in alto a sinistra. A simmetrica è definita positiva $\Leftrightarrow  \Delta _k > 0$ per ogni k; definita negativa $\Leftrightarrow  (-1)^k\Delta _k > 0$. Se qualche $\Delta _k = 0$ il criterio non è conclusivo per i semidefiniti (servono tutti i minori principali).

D: Studia $A_k = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & k \end{bmatrix}$ con Sylvester. (Approfondimento, non in Moodle `Dispense 2024.pdf`)
R: $\Delta  = 1, 2, 2k-2$. Definita positiva $\Leftrightarrow  k > 1$. $k = 1$: semidefinita positiva (autovalori 0,2,2). $k < 1$: indefinita ($\Delta 1,\Delta 2$ > 0 ma det $< 0$).

D: In dimensione 2, quando una simmetrica è definita positiva (det/traccia)? (Approfondimento, non in Moodle `Dispense 2024.pdf`)
R: $\Leftrightarrow$ det > 0 e traccia > 0 (equivalente a $\Delta 1 > 0$ e $\Delta 2 > 0$). Es. $\begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}$: $\Delta 1 = 2, \Delta 2 = 5$, definita positiva; $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$: $\Delta 2 = -3$, indefinita (autovalori 3,-1).

D: Come si riconosce una conica $ax^{2}+\mathrm{bxy}+cy^{2}+dx+ey+f=0?$ (Approfondimento: solo Manno 33, non in Moodle `Dispense 2024.pdf`)
R: 1) Centro: $2au+bv+d=0, bu+2cv+e=0$. 2) Traslare $x=X+u, y=Y+v$. 3) Ruotare con P ortogonale che diagonalizza $\begin{bmatrix} a & b/2 \\ b/2 & c \end{bmatrix}$: $\lambda 1X̃^{2}+\lambda 2Ỹ^{2}=-F(u,v)$. Autovalori concordi e concordi a -F: ellisse; discordi: iperbole; $-F=0$: degenere.

D: Riconosci $3x^{2}+2xy+3y^{2}-8x-8y+4=0$. [INT]
R: Centro $(1,1), F(1,1)=-4$; $A=\begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$ ha autovalori 2 (autovettore (-1,1)) e 4 (autovettore (1,1)); equazione $2X̃^{2}+4Ỹ^{2}=4$, cioè $X̃^{2}/2+Ỹ^{2}=1$: ellisse con assi lungo (1,1) e (-1,1).

## 15 - Esercizi su endomorfismi

D: Qual è lo schema standard di un esercizio sugli endomorfismi?
R: (1) matrice in una base data (colonne $=$ coordinate delle immagini; attenzione all'ordine della base); (2) base di Ker (Gauss) e Im (colonne pivot); (3) autovalori, $m_a$ e $m_g (\mathrm{rk}(A-\lambda I))$, autospazi, diagonalizzabilità. In $R_2$[x] riscrivere gli autovettori come polinomi.

D: Compito 29/06/2022: $f(a+bx+cx^{2}) = a\cdot p_{1}+b\cdot p_{2}+c\cdot p_{3}, p_{1}=-2+x-3x^{2}, p_{2}=-1+x-x^{2}, p_{3}=2-x+3x^{2}$. Matrice, Ker, Im.
R: $A = \begin{bmatrix} -2 & -1 & 2 \\ 1 & 1 & -1 \\ -3 & -1 & 3 \end{bmatrix}$, rk 2. $p_{1}+p_{3} = 0$, quindi Ker $f = \langle 1+x^{2}\rangle$; base di Im: $\{p_{1},p_{2}\}$.

D: Stesso esercizio: autovalori e diagonalizzabilità.
R: $p_A = t(t-1)^{2}$; $V_0 =$ Ker f. Per $\lambda =1$: A-I ha rango 2, $m_g$$(1) = 1 < 2 = m_a$: non diagonalizzabile (autovettore 1-x+$x^{2}$).

D: Stesso schema con $p_{1}=-4-4x^{2}, p_{2}=-2-x-3x^{2}, p_{3}=2-x+x^{2}$.
R: $A = \begin{bmatrix} -4 & -2 & 2 \\ 0 & -1 & -1 \\ -4 & -3 & 1 \end{bmatrix}$; $p_{1}-p_{2}+p_{3} = 0 \Rightarrow$ Ker $f = \langle 1-x+x^{2}\rangle$; $p = t(t+2)^{2}$; $A+2I$ ha rango $2 \Rightarrow  m_g(-2) = 1 < 2$, non diagonalizzabile (autovettore x+$x^{2}$).

D: $A_k = \begin{bmatrix} 1 & 0 & 0 \\ k & 2 & 0 \\ 2 & k-3 & 1 \end{bmatrix}$ (lettura incerta): invertibile? Diagonalizzabile? [DA VERIFICARE sul PDF originale]
R: Triangolare: det $= 2 \neq  0$ per ogni k, sempre invertibile. Autovalori 1 ($m_a$$=2), 2$ (semplice). A-I ha rango 2 se $k^{2}$$-3k-2 \neq  0$, rango 1 se $k = (3±\sqrt{17})/2$: diagonalizzabile $\Leftrightarrow  k = (3±\sqrt{17})/2$. Per $k=3$: $m_g$$(1)=1$, non diagonalizzabile. La matrice potrebbe essere letta male dal PDF.

D: $f(x,y,z) = (x+2y, 2x+y, 3z)$: Ker, Im, autovalori, diagonalizzabilità.
R: A simmetrica con det $-9 \neq  0$: Ker $= \{0\}$, Im $= R^{3}$. $p = (t+1)(t-3)^{2}$; $m_g$$(3) = 2$; $V_{-1} = \langle (-1,1,0)\rangle , V_3 = \langle (1,1,0),(0,0,1)\rangle$. Diagonalizzabile con base ortonormale: ${}^{t} MAM = \mathrm{diag}(-1,3,3)$.

D: $f(X) = {}^{t} X$ su $R^{2,2}$: autovalori e diagonalizzabilità.
R: $f^{2} =$ id, autovalori ±1: $V_1 =$ simmetriche (dim 3), $V_{-1} =$ antisimmetriche (dim 1). $m_g = m_a$ per entrambi: diagonalizzabile, $p = (t-1)^{3}(t+1)$, Ker $f = \{0\}$, det $= -1$.

D: $A_k = \begin{bmatrix} 1 & 1 \\ k & 1 \end{bmatrix}$: diagonalizzabilità al variare di k.
R: $p = (1-t)^{2}-k$, radici $1±\sqrt{k}$. $k>0$: due reali distinte, diagonalizzabile su R. $k=0$: autovalore 1 doppio, A-I di rango 1, non diagonalizzabile. $k<0$: non su R, ma su $C (1±i\sqrt|k|)$. Su $R \Leftrightarrow  k>0$; su $C \Leftrightarrow  k\neq 0$.

D: Per $A_k = \begin{bmatrix} 1 & 1 \\ k & 1 \end{bmatrix}$, risolvi $A_k x = 0$.
R: det $= 1-k$. $k\neq 1$: solo $x=0$. $k=1$: $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ rango 1, nucleo $\langle (1,-1)\rangle$; in accordo con gli autovalori 0 e 2 per $k=1$.

D: Piano per l'origine che contiene la retta ($1,0,2)+t(1,1,-1$); distanza da $P=(1,1,1)$. [INT]
R: Normale ⟂ a $v=(1,1,-1)$ e a (1,0,2): $n = (2,-3,-1)$ (a meno di segno), $\pi$: $2x-3y-z=0$. Distanza $|2-3-1|/\sqrt{14} = 2/\sqrt{14} = \sqrt{14}/7$.

D: $q = 2x^{2}+2y^{2}+2z^{2}+2xy+2xz+2yz$: autovalori, forma canonica, min/max su $\Vert x\Vert =1$. [INT]
R: $A = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$: autovalori 1 (doppio, piano $x+y+z=0$) e 4 (autovettore (1,1,1)). Base ortonormale $\{(-1,1,0)/\sqrt{2}, (-1,-1,2)/\sqrt{6}, (1,1,1)/\sqrt{3}\}$, forma $Y1^{2}$+$Y2^{2}$$+4Y_{3}^{2}$, definita positiva. Su $\Vert x\Vert =1$ minimo 1, massimo 4.

D: V/F: in $R^{2,2}$ un autovettore di $f(X)={}^{t} X$ relativo a $\lambda =-1$ è una matrice simmetrica.
R: Falso: gli autovettori di $\lambda =-1$ sono le matrici antisimmetriche (${}^{t} X$ $=$ -X); le simmetriche sono per $\lambda =1$.


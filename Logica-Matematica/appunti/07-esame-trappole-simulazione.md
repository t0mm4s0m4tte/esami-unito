# 07 - Strategia d'esame, trappole, mini-simulazione
Fonte: "Sintesi_Logica_Matematica" (regole d'esame e trappole) + "Formulario" (tabelle V/F). Simulazione: esercizi tipo scritti da me sulla falsariga delle fonti.

## Regole d'esame (da Sintesi)
Per superare l'esame servono **almeno 18 punti su 32, di cui almeno 10 nel primo esercizio**, che è composto da quesiti a risposta multipla; l'appello è il 2027-02-08. Questa soglia sul primo esercizio rende i quesiti a risposta multipla la parte da non sbagliare: conviene trattare ogni opzione (a, b, c, d) come un'affermazione V/F **indipendente** dalle altre, e ricordare che un'opzione del tipo "A e B" è falsa se anche una sola delle due parti è falsa. La struttura confermata su tutti gli appelli 2026 e sul fac-simile è: **Esercizio 1** (14 punti: 7 quesiti a risposta multipla da 2 punti ciascuno, segnare tutte le corrette), **Esercizio 2** (9 punti: esercizio aperto su ordini/reticoli, insiemi di verità o conseguenza logica) ed **Esercizio 3** (9 punti: formalizzazione in logica del prim'ordine), per un totale di 32 punti (fonte: Moodle, `EsameLogica.pdf` e `EsameLogica_soluzioni_v1.pdf` 2026).

## Trappole (checklist rapida)
Le trappole seguenti sono quelle in cui gli esercizi di questo corso fanno cadere più spesso; sono raccolte in una checklist da rileggere subito prima dell'esame, ciascuna con il rimando al file in cui è spiegata.
1. **Antisimmetrica $\neq$ non simmetrica.** Un ordine può essere simmetrico solo sulla diagonale.
2. ht binario $= \mathrm{max}+1$ (non somma); ht $=$ altezza albero - 1; lh $\mathrm{atomo}=3$, lh sempre multiplo di 3.
3. $A\to B$: falsa solo con $V\to F$. "Non contraddizione" $\neq$ "tautologia".
4. Tavole di verità: **una sola** per premesse e conclusione.
5. Nell'assegnazione contano solo le occorrenze **libere**; $\exists z$ sovrascrive il valore assegnato a z.
6. **Un simbolo di relazione non costruisce termini.** Un simbolo di funzione deve essere totale nella struttura ($\langle \mathbb{N},-\rangle$ non è struttura).
7. $\forall$ con $\to , \exists$ con $\land$. $\forall x\exists y \neq  \exists y\forall x$. $\forall zP\to Q$: il quantificatore copre solo P.
8. Finito vs infinito: $\mathrm{iniettiva}\Leftrightarrow \mathrm{suriettiva}$ solo se $|A|=|B|$ finiti. f iniettiva e B infinito non dà A infinito; la controimmagine di una iniettiva può essere vuota.
9. Cardinalità: sequenze **finite** numerabili, **infinite** continuo; $\mathbb{R}, P(\mathbb{N}), \mathbb{N}^\mathbb{N}, \{0,1\}^\mathbb{N}$ stesso continuo; $\mathbb{Q}, \mathbb{Z}, \mathbb{N}\times \mathbb{N}$ numerabili.
10. Divisibilità: 0 massimo, 1 minimo. sup $=$ *minimo* dei maggioranti, può non esistere.
11. Distributività: $\mathrm{Div}(n)$ e $P(X)$ sì; M3 e N5 no (Birkhoff).
12. Induzione: base da k se serve ($2n+1<2^n$ da $n\ge 3$); verificare che il passo regga per tutti gli n della base.
13. Codominio $\neq$ immagine: $k:\mathbb{R}\to \mathbb{R}\le 0, x\mapsto -2|x|$ è suriettiva, $h:\mathbb{R}\to \mathbb{R}, x\mapsto 2|x|$ no.
14. Validità FOL: dimostrazione per ogni struttura; soddisfacibilità: un esempio.

## Tavola V/F veloce (da Formulario)
Le affermazioni su funzioni e cardinalità vengono spesso proposte in forma V/F, e la maggior parte si decide ricordando che nel finito valgono i principi dei cassetti mentre nell'infinito cadono. Sono vere:
- se f è iniettiva e B è finito allora A è finito;
- se f è suriettiva e A è finito allora B è finito;
- se $|A|=|B|$ sono finiti e f è iniettiva allora è suriettiva;
- il prodotto di numerabili è numerabile;
- se A è infinito e $|B|\le |A|$ allora $|A\times B|=|A|$;
- se A è infinito e B finito allora $A\setminus B$ è infinito.

Sono invece false:
- "f iniettiva $\Rightarrow$ ogni controimmagine ha **esattamente** 1 elemento";
- "f iniettiva e B infinito $\Rightarrow  A$ infinito".

## Esercizi svolti collegati

Le regole d'esame di questo file sono ora verificate su tracce vere: il [file 08 §0](08-esercizi-ed-esami-svolti.md#0-comè-fatto-lesame) conferma che l'esame ha 32 punti (14 + 9 + 9), che la sufficienza è 18 con almeno 10 nel primo esercizio e che i secondi due esercizi sono un esercizio aperto su ordini/semantica/conseguenza logica e una formalizzazione, e dà le soluzioni dei quattro appelli del 2026 (sedici versioni). Le trappole 5 (assegnazioni e $\exists z), 6$ (relazione non costruisce termini), 8 (iniettiva/suriettiva nel finito) e 11 (distributività) compaiono proprio nei quesiti a risposta multipla dei temi; nella stessa fonte ci sono due punti dove la chiave ufficiale e la verifica divergono (relazione "coprima" e $\pi (A)$ in $\langle N, |\rangle$), riportati nella tabella degli errori. La mini-simulazione qui sotto resta quella scritta da me: per allenarsi su tracce ufficiali usare il file 08.

## Mini-simulazione (tempo ~90 min, svolta dopo aver provato da solo)
La simulazione ricalca la struttura dell'esame: un primo esercizio a risposta multipla, uno di formalizzazione, uno di semantica e uno di dimostrazione. Va svolta prima da soli e poi confrontata con le soluzioni.

**Es. 1 (risposta multipla, $\ge 10$ punti).** Per ciascuna dire V/F.
a) $\exists x\forall y R(x,y) \models  \forall y\exists x R(x,y)$. **V** (dato x0 che vale per tutti, per ogni y prendi x0).
$b) \forall y\exists x R(x,y) \models  \exists x\forall y R(x,y)$. **F**: $R(x,y)\Leftrightarrow x=y$ su $\mathbb{N} (\forall y\exists x$ vera, $\exists x\forall y$ falsa).
$c) A\to B \equiv  \lnot B\to \lnot A$. **V.**
d) Esiste una biezione tra $\mathbb{Q}$ e $\mathbb{Z}\times \mathbb{N}$. **V** (entrambi numerabili).
e) $\langle \mathbb{N},-\rangle$ è una L-struttura per $L=\{f\}, f$ binario. **F** (non totale).
f) Il reticolo $\mathrm{Div}(30)$ è distributivo. **V.**
g) sequenze infinite di cifre $\{0,1\}$: numerabili. **F.**

**Es. 2 (formalizzazione).** In $L=\{<,+,P\}$ su $\mathbb{N}$: (i) "esistono infiniti primi": $\forall x\exists y(x<y\land P(y))$. (ii) "ogni numero tranne forse un numero finito è somma di due primi": $\exists x\forall y(x<y\to \exists u\exists v(P(u)\land P(v)\land y=u+v))$. (iii) "x è pari": $\exists z(x=z+z)$.

**Es. 3 (semantica).** Struttura $\langle \{0,1,2\},<\rangle$. Valuta: $\exists x\forall y(x<y\lor x=y)$ (esiste un minimo): $V (x=0)$. $\exists x\forall y(y<x\lor y=x)$ (massimo): $V (x=2)$. $\forall x\exists y(x<y)$: $F (x=2$ non ha y). Ulteriore: $\forall x\exists y(x<y) \land  \forall x\lnot (x<x) \land$ trans. è soddisfacibile ($\langle \mathbb{N},<\rangle$) ma non ha modelli finiti.

**Es. 4 (dimostrazione).** (a) Per induzione $\sum _{i=0}^n (2i+1)=(n+1)^{2}$. (b) Dimostrare $|\mathbb{N}|<|P(\mathbb{N})|$ (diagonale). (c) Hasse $\mathrm{Div}(12)$ e dire se è distributivo.


# 01 - Logica proposizionale
Fonte: Drive "Logica Matematica - Appunti" (Schede 1, Simboli logici pt.1-2, Sintassi, Semantica, Conseguenza logica) + "Formulario" + "Sintesi". Esercizi tipo marcati $(\mathrm{ET}) =$ svolti da me, non presenti nelle fonti.

## Mappa

Il capitolo parte dai connettivi e dalle loro tavole di verità, passa alle equivalenze notevoli e alla completezza funzionale, poi separa con cura la sintassi (le formule come stringhe: $\mathrm{Prop}(L)$, altezza, lunghezza, albero, parsing) dalla semantica (interpretazioni, valutazioni, modelli). Chiude con le nozioni di tautologia, soddisfacibilità e conseguenza logica, che sono il vero oggetto di studio e verranno riprese quasi identiche nel primo ordine (file 04).

- [Connettivi (V=1, F=0)](#connettivi-v1-f0)
- [Equivalenze da sapere a memoria](#equivalenze-da-sapere-a-memoria)
- [Sintassi](#sintassi)
- [Semantica](#semantica)
- [Conseguenza ed equivalenza](#conseguenza-ed-equivalenza)
- [Esempi svolti (dalle fonti)](#esempi-svolti-dalle-fonti)
- [Esercizi tipo (ET)](#esercizi-tipo-et)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## Connettivi (V=1, F=0)
La logica proposizionale studia come la verità di una frase composta dipende soltanto dalla verità delle sue parti. Ogni connettivo è quindi una funzione sui valori $\{0,1\}$, descritta interamente da una tavola:

| A B | $\lnot A$ | $A\land B$ | $A\lor B$ | $A\to B$ | $A\leftrightarrow B$ | $A\oplus B$ | $A\uparrow B$ | $A\downarrow B$ |
|---|---|---|---|---|---|---|---|---|
| 1 1 | 0 | 1 | 1 | 1 | 1 | 0 | 0 | 0 |
| 1 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 |
| 0 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 |
| 0 0 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 1 |

Con k lettere servono $2^k$ righe, e vale una regola di metodo che costa punti se violata: per decidere questioni che coinvolgono più formule (le premesse e la conclusione di una conseguenza, per esempio) si costruisce una sola tavola con tutte le colonne, mai tavole separate, perché solo così si confrontano i valori sulla stessa interpretazione.

Il connettivo che crea più confusione è l'implicazione. $A\to B$ è falsa soltanto quando $A=1$ e $B=0$; se l'antecedente è falso l'implicazione è vera per verità vacua, e non è richiesto alcun nesso causale tra A e B. Tra le altre corrispondenze con il linguaggio naturale conviene ricordare che "ma" e "però" si traducono con $\land$, che $\lor$ è inclusivo (il latino *vel*) e che $A\oplus B$ (o esclusivo) equivale a $\lnot (A\leftrightarrow B)$. Quando i valori di verità vengono trattati come numeri, i connettivi diventano operazioni aritmetiche: $v(\lnot P)=1-v(P)$; $v(P\land Q)=\mathrm{min}$; $v(P\lor Q)=\mathrm{max}$; $v(P\to Q)=\mathrm{max}\{1-v(P),v(Q)\}$; $v(P\leftrightarrow Q)=1-|v(P)-v(Q)|$.

## Equivalenze da sapere a memoria
Due formule sono equivalenti quando hanno la stessa colonna nella tavola di verità; le equivalenze che seguono servono a riscrivere una formula in una forma più comoda, e si usano di continuo sia qui sia nella formalizzazione:
- **implicazione**, che si può sempre eliminare: $A\to B \equiv  \lnot A\lor B \equiv  \lnot B\to \lnot A$ (contronominale), da cui $\lnot (A\to B) \equiv  A\land \lnot B$;
- **De Morgan**: $\lnot (A\land B) \equiv  \lnot A\lor \lnot B$ e $\lnot (A\lor B) \equiv  \lnot A\land \lnot B$; dicono come la negazione scambia $\land$ e $\lor$ e permettono di scrivere ciascuno dei due in termini dell'altro: $A\land B \equiv  \lnot (\lnot A\lor \lnot B)$ e $A\lor B \equiv  \lnot (\lnot A\land \lnot B)$;
- **distributività** in entrambe le direzioni: $A\lor (B\land C) \equiv  (A\lor B)\land (A\lor C)$ e $A\land (B\lor C) \equiv  (A\land B)\lor (A\land C)$;
- **altre**: $A\leftrightarrow B \equiv  (A\to B)\land (B\to A), (A\to B)\land (A\to C) \equiv  A\to (B\land C), \lnot \lnot A \equiv  A$.

Queste riscritture hanno una conseguenza profonda, la **completezza funzionale**: bastano pochi connettivi per esprimere tutti gli altri. Gli insiemi $\{\lnot ,\lor \}, \{\lnot ,\land \}$ e $\{\lnot ,\to \}$ sono completi, e NAND e NOR lo sono addirittura da soli ($\lnot P \equiv  P\uparrow P$; $P\land Q \equiv  (P\uparrow Q)\uparrow (P\uparrow Q)$). Al contrario $\{\lnot ,\leftrightarrow \}$ e $\{\lnot ,\oplus \} \mathrm{NON}$ sono completi. Accanto alle equivalenze si usano alcune regole di inferenza:
- **modus ponens**: $P\to Q, P \models  Q$;
- **legge della disgiunzione**: $P\lor Q, \lnot P \models  Q$;
- **ex falso**: $P\land \lnot P \models  Q$, vacuamente vera perché non esiste interpretazione che renda vere le premesse.

## Sintassi
Per ragionare sulle formule in modo rigoroso bisogna prima definirle come oggetti puramente sintattici, cioè stringhe costruite da regole. Si parte da un insieme L non vuoto di lettere proposizionali; l'alfabeto comprende le lettere, i connettivi $\lnot ,\land ,\lor ,\to ,\leftrightarrow$ e le parentesi. L'insieme delle formule $\mathrm{Prop}(L)$ si costruisce per stadi: $\mathrm{Prop0}(L)=\{(A) | A\in L\}$ contiene le formule atomiche, e $\mathrm{Prop}(n+1)=\mathrm{Prop}(n) \cup  \{(\lnot P)\} \cup  \{(P□Q)\}$ aggiunge una negazione o un connettivo binario applicati a formule già costruite; $\mathrm{Prop}(L)$ è l'unione di tutti gli stadi. Questa costruzione a strati è ciò che rende possibili le dimostrazioni per induzione sulle formule.

L'altezza $\mathrm{ht}(P)$ è il minimo n tale che $P\in \mathrm{Prop}(n)$, ed è uguale all'altezza dell'albero sintattico meno uno. Un atomo ha $\mathrm{ht}=0$, una negazione aggiunge 1, un connettivo binario vale $\mathrm{max}\{\mathrm{ht}\}+1$: è il massimo dei due rami, NON la somma. La lunghezza $\mathrm{lh}(P)$ è il numero di simboli della stringa (un atomo (A) ha $\mathrm{lh}=3$). Poiché ogni passo di costruzione aggiunge sempre un multiplo di 3 simboli, lh è sempre multiplo di 3 (si prova per induzione su ht), il che fornisce un test rapido di non-buona-formazione: se la lunghezza non è divisibile per 3, la stringa non è una formula.

Per analizzare una stringa serve trovarne il connettivo principale, cioè l'ultimo applicato. Si guarda il secondo simbolo: se è $\lnot$, il connettivo principale è la negazione; se è "(", si cerca la parentesi ")" che la chiude (con un contatore che sale di 1 a ogni "(" e scende di 1 a ogni ")", fino a tornare a 0) e il simbolo subito dopo è il connettivo principale. Nella scrittura abbreviata si omettono le parentesi seguendo le priorità $\lnot  > \land  > \lor  > \to  > \leftrightarrow$, con associazione a destra ($A\to B\to C \equiv  A\to (B\to C)$); le parentesi che cambiano il significato restano però ineliminabili: $\lnot A\lor B$ è diverso da $\lnot (A\lor B)$.

## Semantica
La semantica dà significato alle stringhe. Un'interpretazione è una funzione i: $L\to \{0,1\}$ che assegna un valore a ogni lettera; per composizionalità essa si estende in modo unico a una valutazione i* su tutte le formule, calcolando dalle foglie verso la radice dell'albero. Vale il principio di irrilevanza: i*(P) dipende solo dalle lettere che occorrono in P, e quindi per valutare una formula basta fissare il valore delle sole lettere presenti.

Un'interpretazione i è un **modello** di P (i $\models  P$) quando $i*(P)=1$. Per un insieme $\Gamma$ di formule, i $\models  \Gamma$ significa che i soddisfa ogni $P\in \Gamma$, il che per $\Gamma$ finito equivale a soddisfare la congiunzione. È importante notare che soddisfacibilità di ogni singolo elemento non basta a quella dell'insieme: $\Gamma =\{A,\lnot A\}$ è insoddisfacibile benché ogni suo elemento sia soddisfacibile. In base alla colonna finale della tavola una formula è:
- una **tautologia** ($\models P$) se è tutta di 1;
- **soddisfacibile** se contiene almeno un 1;
- una **contraddizione** se è tutta di 0.

Ogni tautologia è soddisfacibile, ma attenzione a non confondere "non contraddizione" con "tautologia".

## Conseguenza ed equivalenza
La conseguenza logica formalizza il ragionamento valido. $\Gamma  \models  Q$ vuol dire che ogni interpretazione che rende vere tutte le premesse rende vera anche Q; di conseguenza essa è falsa se e solo se esiste un **controesempio**, cioè un'interpretazione con premesse a 1 e conclusione a 0. È questo il modo più rapido di rispondere negativamente: basta esibirne uno.

Conseguenza, validità e soddisfacibilità sono tre facce della stessa nozione, e i ponti tra di esse sono lo strumento standard delle dimostrazioni:
- $P_{1}..\mathrm{Pn} \models  Q$ equivale a $\models  (P_{1}\land \dots \land \mathrm{Pn})\to Q$;
- una formula P è valida se e solo se $\lnot P$ è insoddisfacibile, ed è soddisfacibile se e solo se $\lnot P$ non è valida;
- soprattutto, $\Gamma  \models  Q$ se e solo se $\Gamma \cup \{\lnot Q\}$ è insoddisfacibile: è il metodo per assurdo, che consiste nell'ipotizzare le premesse vere e la conclusione falsa e cercare una contraddizione;
- $P \equiv  Q$ equivale a $\models  P\leftrightarrow Q$, a "$P\models Q$ e $Q\models P$" e all'uguaglianza delle colonne.

Va tenuta distinta la relazione $\equiv$, che sta tra formule, dal connettivo $\leftrightarrow$, che è parte di una formula.

## Esempi svolti (dalle fonti)
1. ($(C\to A)\land \lnot B)\to (A\lor B$): 8 righe, vera ovunque tranne $A=B=C=0$ (antecedente 1, conseguente 0). Soddisfacibile, non tautologia.
2. $A\to B, B\to C \models  \lnot A\lor C$: nelle righe dove le premesse sono vere (righe 1,5,7,8) la conclusione è sempre $1 ->$ vale.
3. $A\lor (B\to C) \nvDash  A\land B$: controesempio $A=B=C=0$ (premessa 1, conclusione 0).
4. "Se io ho ragione tu hai torto, e viceversa: quindi almeno uno ha ragione": ($(A\to \lnot B)\land (B\to \lnot A))\to (A\lor B$) non è tautologia; controesempio $A=B=0$.

## Esercizi tipo (ET)
- **$\mathrm{ET1} A\to B, \lnot B \models  \lnot A$ (modus tollens). Per assurdo esiste i con $A=1$ e premesse vere; $\lnot B$ vera $=> B=0$; allora $A\to B = 1\to 0 = 0$, contraddice la 1ª premessa. Vale.
- **$\mathrm{ET2} A\to B, B\to C \models  A\to C$: se per assurdo $A=1,C=0$ allora da $A\to B$ si ha $B=1$, ma $B\to C=0$: contraddice le premesse. Vale (sillogismo ipotetico).
- **$\mathrm{ET3} \lnot (A\land B) \equiv  \lnot A\lor \lnot B$: tabella 4 righe, colonne (0,1,1,1) coincidono.
- **$\mathrm{ET4} (A\to B) \equiv  (\lnot B\to \lnot A)$ e ($A\to B) \mathrm{NON} \equiv  (B\to A$): controesempio $A=0,B=1 (1$ vs 0).
- **$\mathrm{ET5} \{A\lor B, \lnot A\lor C\} \models  B\lor C$ (risoluzione): se $B=0$ e $C=0$ allora $A=1$ (1ª) e $\lnot A=1$ cioè $A=0$ (2ª): impossibile. Vale.

## Esercizi svolti collegati

Le tavole di verità, la classificazione tautologia/soddisfacibile/contraddizione e le conseguenze logiche sono esercitate in [file 08 §5](08-esercizi-ed-esami-svolti.md#5-logica-proposizionale-eserciziari): le leggi logiche (De Morgan, Peirce, Dummett, importazione), i ventidue esercizi "conseguenza o equivalenza" dei vecchi esami con il verdetto di ogni voce e il problema delle pizze (A, B, C) risolto come sistema di vincoli. Nei temi del 2026 la logica proposizionale compare nell'[Esercizio 1](08-esercizi-ed-esami-svolti.md#1-esercizio-1-quesiti-a-risposta-multipla) come quesiti V/F sulla soddisfacibilità di disgiunzioni e congiunzioni e sulla relazione $\models$ come preordine (23/09). La sintassi (ht, lh, parentesi) è nel [§9](08-esercizi-ed-esami-svolti.md#9-sintassi), con la convenzione che un atomo si scrive (A).

## Cose da saper fare all'esame
- Costruire la tavola completa ($2^k$ righe, colonne intermedie) e classificare: tautologia / soddisfacibile / contraddizione.
- Decidere $P_{1}..\mathrm{Pn} \models  Q$ con **una tavola unica** o per assurdo (cerca controesempio); decidere $P \equiv  Q$.
- Calcolare ht, lh, albero sintattico, connettivo principale; ripristinare le parentesi dalle convenzioni.
- Calcolare i*(P) per una i data (singola riga).
- Valutare opzioni a risposta multipla ciascuna indipendentemente V/F (una opzione "AND" è falsa se una parte è falsa).

## Dubbi
- Verificato: un insieme $\Gamma$ è soddisfacibile se esiste **almeno una** interpretazione $i$ tale che $i \models \Gamma$, non "un'unica" (refuso del Formulario) (fonte: Moodle, `4.3 - Conseguenza logica, validità, soddisfacibilita-Moodle.pdf`, p. 2).
- Verificato: nelle fonti testuali convertite il simbolo $\lnot$ compare spesso come "$\neq$" (artefatto di conversione; nelle slide ufficiali è sempre $\lnot$, fonte: Moodle, `4.1 - Sintassi della logica proposizionale-Moodle.pdf`, p. 1).
- Verificato: la tabella "i1" ripetuta due volte negli appunti originali per $L=\{A,B\}$ è un refuso di trascrizione (la seconda è $i_2$, fonte: Moodle, `4.2 - Semantica della logica proposizionale-Moodle.pdf`).


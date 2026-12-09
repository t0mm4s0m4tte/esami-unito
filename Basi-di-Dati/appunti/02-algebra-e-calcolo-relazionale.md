# 02 - Algebra Relazionale e Calcolo Relazionale

**Fonte:** doc Drive "Basi di Dati - Appunti" (Lezioni 03, 04, 06) + slide. Schema di riferimento: PAZIENTI, REPARTI, MEDICI, RICOVERI (vedi file 01).

## Mappa

1. Operatori base: $\sigma$, $\pi$, $\cup \cap$ −, $\rho$, $\times$, join, semi-join
2. Composizione e correttezza sintattica
3. Negazione (inessenziale/essenziale), U−P, massimo, "un solo"
4. Quantificazione universale: divisione ($\div$)
5. NULL e logica a 3 valori
6. Outer join
7. Proprietà/equivalenze (per ottimizzazione -> file 07)
8. Calcolo relazionale su tuple (TRC) e legame con SQL; limiti

- [1. Operatori](#1-operatori)
- [2. Negazione](#2-negazione)
- [3. Quantificazione universale: quoziente](#3-quantificazione-universale-quoziente)
- [4. NULL e logica a tre valori (3VL)](#4-null-e-logica-a-tre-valori-3vl)
- [5. Outer join](#5-outer-join)
- [6. Proprietà (base dell'ottimizzazione logica)](#6-proprietà-base-dellottimizzazione-logica)
- [7. Calcolo relazionale su tuple (TRC) con range](#7-calcolo-relazionale-su-tuple-trc-con-range)
- [Cose da saper fare all'esame](#cose-da-saper-fare-allesame)
- [Dubbi](#dubbi)

## 1. Operatori

L'algebra relazionale è un linguaggio **procedurale**: si descrive *come* ottenere il risultato componendo operatori che prendono relazioni in ingresso e restituiscono una relazione (virtuale) in uscita. Poiché le relazioni sono insiemi, il risultato non contiene mai duplicati. Questa chiusura rispetto agli operatori è ciò che permette di annidarli liberamente.

Gli operatori si dividono in tre famiglie. La **selezione** $\sigma$ filtra le righe e la **proiezione** $\pi$ sceglie le colonne; unione, intersezione e differenza lavorano sulle tuple come insiemi e richiedono schemi identici (la differenza, a differenza delle altre due, non è commutativa). La **ridenominazione** $\rho$ cambia i nomi degli attributi senza toccare i dati, e serve a rendere compatibili due schemi e a fare self-join. Infine prodotto e join combinano relazioni diverse: il prodotto cartesiano genera tutte le combinazioni ed è quasi mai utile da solo; il theta-join è un prodotto seguito da una selezione, ed è lo strumento con cui, in un modello senza puntatori, si seguono i legami fra tabelle.

| Op | Sintassi | Note |
|---|---|---|
| Selezione | $\sigma_p(r)$ | schema invariato; atomi `Ai Θ c`, `Ai Θ Aj`, Θ $\in \{=, \neq$,<,≤,>$, \ge \}$; $0 \le$ \|$\sigma$\| $\le$ \|r\| |
| Proiezione | $\pi_{\mathrm{Ai},\mathrm{Aj}}(r)$ | elimina duplicati; se X contiene una superchiave \|$\pi_X(r)$\| = \|r\|, altrimenti può scendere |
| Unione/Interse./Differenza | $r \cup s, r \cap s$, r−s | schemi identici; − non commutativa |
| Ridenominazione | $\rho_{B \leftarrow A}(r)$ | cambia nomi, non dati; serve per compatibilità e self-join |
| Prodotto | r×s | tutte le combinazioni, quasi mai utile da solo |
| Theta-join | $r \bowtie_\Theta s = \sigma_\Theta (r \times s)$ | equi-join se Θ è `=`; **natural join** $\bowtie$: equi-join sugli attributi omonimi, colonne duplicate rimosse |
| Semi-join | r ⋉_Θ s | tuple di r con **almeno** una corrispondenza in s (nessuna colonna di s) |

Per evitare ridenominazioni si può usare la dot-notation `RICOVERI.Reparto = REPARTI.COD`.

Un'espressione è **corretta** solo se il predicato di $\sigma$ usa attributi presenti nell'argomento. L'errore classico è fare $\pi_{\mathrm{COD},\mathrm{Nome}}$ e poi $\sigma_{\mathrm{Residenza}=...}$: dopo la proiezione l'attributo Residenza non esiste più.

**Esempi**
- Cod. e nome pazienti di TO o VC: $\pi_{\mathrm{COD},\mathrm{Nome}}(\sigma_{\mathrm{Residenza}=\text{'TO'} \lor \mathrm{Residenza}=\text{'VC'}}(\mathrm{PAZIENTI}))$.
- Medici non primari: $\pi_{\mathrm{MATR}}(\mathrm{MEDICI}) - \rho_{\mathrm{MATR} \leftarrow \mathrm{Primario}}(\pi_{\mathrm{Primario}}(\mathrm{REPARTI}))$. Sui dati: primari = 203,574,530,405 -> non primari = 461, 501.
- **Self-join** per "almeno due ricoveri" (l'algebra non sa contare, quindi si confronta una tupla con un'altra dello stesso paziente): $\sigma_{\mathrm{R1.PAZ}=\mathrm{R2.PAZ} \land \mathrm{R1.Inizio}<\mathrm{R2.Inizio}}(\rho_{\mathrm{R1}}(\mathrm{RICOVERI}) \times \rho_{\mathrm{R2}}(\mathrm{RICOVERI}))$, poi $\pi_{\mathrm{R1.PAZ}}$. Sui dati: A102 e S555.

## 2. Negazione

Non tutte le negazioni sono uguali. Quella **inessenziale** si risolve con un semplice confronto di disuguaglianza: i pazienti non residenti a TO sono $\sigma_{\mathrm{Residenza} \neq \text{'TO'}}$. Quella **essenziale** riguarda invece l'appartenenza a una relazione (i medici che *non* sono primari): non esiste un attributo da confrontare e serve la **differenza**. Dietro c'è la Closed World Assumption: ciò che non è in base di dati è falso.

Per la negazione essenziale esiste un metodo in tre fasi, **U − P**:
1. si calcola l'universo U (per esempio $\pi_\mathrm{MATR}(\mathrm{MEDICI})$);
2. si calcola P, cioè chi soddisfa la condizione *positiva*;
3. il risultato è R = U − P.

L'unico accorgimento è che **gli schemi di U e P devono coincidere** (stessa proiezione), altrimenti la differenza non è definita. Gli stessi ingredienti servono per "mai curati da X", che è U − (curati da X).

Dalla stessa idea nascono altri due schemi ricorrenti. "Un solo ricovero" è "almeno 1" meno "almeno 2": $\pi_\mathrm{PAZ}(\mathrm{RICOVERI}) - \pi_{\mathrm{R1.PAZ}}$(self-join con Inizio diverso). Sui dati: B444. Il **massimo**, per cui non c'è un operatore MAX, si ottiene togliendo tutti gli elementi che hanno qualcuno di più grande: $r - \pi_{\mathrm{N1}}(\sigma_{\mathrm{N1}<\mathrm{N2}}(\rho_{\mathrm{N1}}(r) \times \rho_{\mathrm{N2}}(r)))$. Per esempio con {3,5,2} le coppie con N1<N2 danno {2,3} e quindi il massimo è {5}.

## 3. Quantificazione universale: quoziente

Per le richieste con "tutti" o "ogni" non c'è un operatore di base, ma una doppia negazione: "x ha superato tutti i corsi" equivale a "non esiste un corso che x non ha superato". Il **quoziente** $\div$ incapsula questo ragionamento:

> **$r(A,B) \div s(B) = \pi_A(r) - \pi_A$( $(\pi_A(r) \times s) - r$ )**

Si costruisce cioè tutto ciò che *dovrebbe* esistere $(\pi_A(r) \times s)$, si sottrae ciò che esiste davvero per trovare i "mancanti", si tolgono dall'universo gli A che hanno almeno un mancante. Passi per lo studente che ha superato *tutti* i corsi del piano P:
1. U = $\pi_\mathrm{MATR}(\mathrm{ESAMI})$;
2. teorico U×P;
3. mancanti (U×P) − E;
4. incompleti = $\pi_\mathrm{MATR}$(mancanti);
5. risultato U − incompleti.

## 4. NULL e logica a tre valori (3VL)

Quando in una tupla c'è un NULL, un confronto non è né vero né falso: è **Unknown**. Gli operatori logici seguono perciò una logica a tre valori:

| AND | T | F | U | | OR | T | F | U | | NOT | |
|---|---|---|---|---|---|---|---|---|---|---|---|
| T | T | F | U | | T | T | T | T | | T | F |
| F | F | F | F | | F | T | F | U | | F | T |
| U | U | F | U | | U | T | U | U | | U | U |

La regola pratica è che una tupla è selezionata **solo se il predicato è True**: Unknown viene scartato come False. Ne seguono due conseguenze da ricordare:
- `A = NULL` non funziona mai, bisogna usare IS [NOT] NULL;
- viene meno il terzo escluso: `Status=10 OR Status<>10` NON restituisce le righe con Status NULL, perché per esse entrambi i disgiunti sono Unknown.

## 5. Outer join

Il join interno elimina le *dangling tuples*, cioè le tuple che non trovano corrispondenza nell'altra relazione. Quando serve conservarle si usa l'outer join, che riempie con NULL i campi mancanti:
- il **Left** (⟕) conserva tutta la sinistra;
- il **Right** (⟖) tutta la destra;
- il **Full** (⟗) entrambe.

Esempio CLIENTI-AGENZIE: Longo (TO) resta nel risultato anche senza agenzia.

## 6. Proprietà (base dell'ottimizzazione logica)

Le equivalenze fra espressioni algebriche sono il materiale con cui l'ottimizzatore riscrive una query in una forma più economica (file 07):
- join e prodotto sono commutativi e associativi;
- le selezioni si possono applicare a cascata, $\sigma_{p \land q}(r) \equiv \sigma_p(\sigma_q(r))$, e si possono distribuire sulla differenza: $\sigma_p(r - s) \equiv \sigma_p(r) - \sigma_p(s)$;
- una selezione si "spinge" dentro un join, $\sigma_p(r \bowtie_\Theta s) \equiv \sigma_p(r) \bowtie_\Theta s$, **solo se** gli attributi di p appartengono a r;
- le proiezioni si distribuiscono sull'unione, $\pi_X(r \cup s) \equiv \pi_X(r) \cup \pi_X(s)$, ma **NON sulla differenza**.

Controesempio per la differenza: R={(a,b1)}, S={(a,b2)}. Allora $\pi_A(R - S)$={a} (la tupla di R non è in S), mentre $\pi_A(R) - \pi_A(S)= \varnothing$ (dopo la proiezione i due a coincidono).

## 7. Calcolo relazionale su tuple (TRC) con range

Il calcolo relazionale è il linguaggio **dichiarativo** corrispondente all'algebra: dice *cosa* si vuole, non *come* ottenerlo, ed è fondato sulla logica del primo ordine. L'ottimizzazione è lasciata al DBMS. Si studia il calcolo sulle tuple (e non quello sui domini) perché ha ispirato SQL e non richiede la nozione di "safe formulas".

La forma è **$\{T \mid L \mid F\}$**:
- **T**, Target list: `x.*`, `x.A`, `x.(A,B)`, alias `Eti: x.A`;
- **L**, Range list: `x(REL)`;
- **F**, Formula: costruita con atomi (`x.A Θ c`, `x.A Θ y.B`), connettivi ($\land \lor \lnot \to$) e quantificatori ($\exists x(R)(F), \forall x(R)(F)$).

Le variabili di T sono libere, quelle dei quantificatori vincolate. Il connettivo $\to$ serve soprattutto a restringere l'universo nei $\forall$, grazie a α $\to$ β ≡ $\lnot α \lor$ β.

La corrispondenza con SQL è diretta: T = SELECT, L = FROM, F = WHERE, con i join espressi come uguaglianze in WHERE. L'UNION resta fuori dal blocco base, ed è un limite del TRC.

**Pattern**
- Esistenza/join: $\{m.(\mathrm{Cognome},\mathrm{Nome}) \mid m(\mathrm{MEDICI}) \mid \exists r(\mathrm{RICOVERI})(r.\mathrm{Reparto}=m.\mathrm{Reparto} \land r.\mathrm{PAZ}=\text{'A102'})\}$
- Negazione: $\{p.(\mathrm{Cognome},\mathrm{Nome}) \mid p(\mathrm{PAZIENTI}) \mid \lnot \exists m(\mathrm{MEDICI})(m.\mathrm{Cognome}=p.\mathrm{Cognome} \land m.\mathrm{Nome}=p.\mathrm{Nome})\}$ ≡ $\forall m(...)(m.\mathrm{Cognome} \neq p.\mathrm{Cognome} \lor m.\mathrm{Nome} \neq p.\mathrm{Nome})$ (De Morgan)
- Divisione (pazienti ricoverati in ogni reparto): $\{p.* \mid p(\mathrm{PAZIENTI}) \mid \forall r(\mathrm{REPARTI})(\exists r{}'(\mathrm{RICOVERI})(r.\mathrm{COD}=r{}'.\mathrm{Reparto} \land p.\mathrm{COD}=r{}'.\mathrm{PAZ}))\}$; in SQL = doppio NOT EXISTS.
- Con implicazione (autori mai unici firmatari): $\{a.* \mid a(\mathrm{AUTORI}) \mid \forall f(\mathrm{FIRMA})(f.\mathrm{A}=a.\mathrm{COD} \to \exists f{}'(\mathrm{FIRMA})(f{}'.P=f.\mathrm{P} \land f{}'.A \neq a.\mathrm{COD}))\}$
- Confronto tra tuple (capi i cui subalterni guadagnano tutti di più): {i.* | i(IMPIEGATI) $| \forallo(ORGANIGRAMMA)(o.\mathrm{Capo}=i.\mathrm{MATR} \to \exists i{}'(\mathrm{IMPIEGATI})(i{}'.\mathrm{MATR}=o.\mathrm{Impiegato} \land$ i'.Stipendio>i.Stipendio))}

**Limiti**: il TRC non esprime l'unione in un'unica espressione, e né TRC né algebra esprimono la **ricorsione/chiusura transitiva**. Nonni e bisnonni si ottengono con un numero fisso di join, ma "antenati" no, perché il numero di passi non è noto in anticipo. Il rimedio è nelle CTE ricorsive di SQL moderno.

## Esercizi svolti collegati

Ogni appello dal 2025 ha una domanda di algebra e una di calcolo su tuple con range, e sono raccolte nel file esercizi. La **negazione** (§2 qui) serve per "stand che non vendono prodotti senza glutine", "case editrici con Strega solo prima del 1980" e "utenti con una sola squadra" ([§1 Algebra](09-esercizi-ed-esami-svolti.md#1-algebra-relazionale)); il **quoziente** (§3) per "strade a senso unico con tutti i tipi di edificio", "partecipanti che hanno prenotato tutte le lezioni di Calcio Binario" e "mostre con didascalia in tutte le lingue"; il confronto fra due copie della stessa relazione per "il prezzo più basso" e "il premio più alto". Il **calcolo su tuple** (§7) è esercitato con le formule $\exists / \lnot \exists$ e $\forall$ con implicazione di [§2 Calcolo](09-esercizi-ed-esami-svolti.md#2-calcolo-relazionale-su-tuple): "solo analisi nella norma", "ordini con solo prodotti vegani", "case editrici con tutti i premi nazionali". La logica a tre valori (§4) e gli outer join (§5) non compaiono nelle domande di teoria, ma il loro uso pratico si vede negli esercizi SQL ([3.1](09-esercizi-ed-esami-svolti.md#31-domande-a-bassa-complessità-join-filtro-ordinamento), foglio S-P-SP [§3.4](09-esercizi-ed-esami-svolti.md#34-foglio-di-esercizi-sullo-schema-fornitori-parti-s-p-sp)). Le equivalenze del §6 sono applicate nell'ottimizzazione logica ([§6](09-esercizi-ed-esami-svolti.md#6-ottimizzazione-logica-e-conteggio-delle-tuple-mosse)).

## Cose da saper fare all'esame
- Tradurre una richiesta in algebra: riconoscere negazione essenziale -> U−P; "almeno due" -> self-join; "tutti" $-> \div /$ doppia negazione; "massimo" -> r − (esiste uno maggiore).
- Scrivere lo stesso quesito in TRC e poi in SQL.
- Disegnare l'albero sintattico di un'espressione; verificarne la correttezza degli attributi.
- Applicare le equivalenze (push-down di $\sigma$), citare il controesempio $\pi$/differenza.
- Tabelle di verità 3VL; prevedere cosa restituisce una query con NULL.
- Dire cosa produce left/right/full join su un esempio.

## Dubbi
- Confermato sulle slide: la cardinalità dell'equi-join con vincolo di integrità referenziale $r(\dots A_i \dots) \to s(\dots B_j \dots)$ è $|r \bowtie_{A_i=B_j} s| = |r| = \mathrm{CARD}(r)$ (fonte: Moodle, `bdb_ottimizzazione.pdf`, p. 54); senza attributi comuni il join degenera nel prodotto cartesiano ($|r|\cdot|s|$).
- Confermato sulle slide: nella semantica di Codd (3VL), qualunque confronto con un attributo NULL (sia `Ai θ costante` sia `Ai θ Aj`, incluso `NULL θ NULL`) restituisce `Unknown` (U), quindi una tupla con attributo NULL non supera la selezione e va cercata esplicitamente con `IS NULL` / `IS NOT NULL` (fonte: Moodle, `bdb_algebra_relazionale_parteII.pdf`, pp. 55–58, 67).
- Differenza esatta tra semi-join e join+proiezione sui dati duplicati: non trattata.


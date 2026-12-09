# Logica Matematica - appunti d'esame (6 CFU, UniTO Informatica)
Appello: 2027-02-08. Scopo: ripasso denso, condensato da "Logica Matematica - Appunti" (lungo), "Formulario", "Sintesi_Logica_Matematica.md", "Esercizi" (Drive, cartella Logica Matematica). Gli esercizi tipo (ET) e la mini-simulazione sono aggiunte mie, non presenti nelle fonti.

## Indice
| File | Contenuto |
|---|---|
| [01-logica-proposizionale.md](01-logica-proposizionale.md) | connettivi, tavole, equivalenze, sintassi (ht/lh/parsing), semantica, conseguenza |
| [02-insiemi-relazioni-funzioni.md](02-insiemi-relazioni-funzioni.md) | insiemi, relazioni (equivalenza, ordine, Hasse), funzioni (inj/surj/bij) |
| [03-cardinalita-induzione.md](03-cardinalita-induzione.md) | numerabili/continuo, Cantor, CSB, induzione (semplice, forte, strutturale, invarianti) |
| [04-logica-primo-ordine.md](04-logica-primo-ordine.md) | termini, formule, FV, L-strutture, interpretazione, validità/conseguenza |
| [05-formalizzazione.md](05-formalizzazione.md) | regole $\forall \to /\exists \land$, pattern aritmetici e parentele, conteggio, formule da diagrammi |
| [06-ordini-reticoli.md](06-ordini-reticoli.md) | poset, sup/inf, reticoli, Tarski-Knaster, distributività (N5/M3) |
| [07-esame-trappole-simulazione.md](07-esame-trappole-simulazione.md) | regole d'esame, trappole, tavola V/F, mini-simulazione |
| [08-esercizi-ed-esami-svolti.md](08-esercizi-ed-esami-svolti.md) | 4 appelli 2026 (16 versioni), fac-simile 2022, eserciziari (proposizionale, insiemi, cardinalità, induzione, primo ordine, formalizzazione, reticoli, 80 quesiti a risposta multipla) |

## Ordine di ripasso suggerito
$01 -> 02 -> 03 -> 04 -> 05 -> 06 -> 07$. Formalizzazione e primo ordine pesano sugli esercizi aperti, mentre il 1° esercizio a risposta multipla richiede $\ge 10$ punti su 32 totali (soglia 18).

## Dubbi aperti (riassunto globale)
- Verificato: struttura dell'esame e punteggi (32 punti totali: Es. 1 risposta multipla 14 pt con soglia $\ge 10$, Es. 2 aperto 9 pt, Es. 3 formalizzazione 9 pt; soglia totale $\ge 18$) confermati sugli appelli 2026 e fac-simile (fonte: Moodle, `EsameLogica.pdf` e `EsameLogica_soluzioni_v1.pdf`).

- Verificato: gli errori individuati negli appunti/fonti originali sono stati confermati rispetto alle slide ufficiali Moodle:
  - nel Formulario "un'unica interpretazione" va letto come almeno una (fonte: Moodle, `4.3 - Conseguenza logica, validità, soddisfacibilita-Moodle.pdf`, p. 2);
- negli Insiemi la legge di De Morgan $(A\cap B)^C$ è scritta con $\cap$;
- nel tuo doc Esercizi, es. 2 (g), il controesempio -7/6 è razionale;
- nell'Induzione ci sono refusi nelle somme;
- il simbolo $\lnot$ è reso come $\neq$.

- Verificato: la dimostrazione completa di CSB via Knaster-Tarski è stata recuperata dalle slide ufficiali Moodle (fonte: Moodle, `7.1 - Reticoli-Moodle.pdf`, pp. 18-19).

- Verificato: i diagrammi chiave (Hasse di $N_5$, $M_3$, reticolo della slide 23, diagrammi degli appelli 2026 e del fac-simile) sono stati verificati visivamente sui PDF ufficiali Moodle; restano da confrontare solo eventuali disegni personali degli Esercizi es. 1.

Infine "Logica Matematica - Esercizi" contiene solo gli es. 1-2 (es. 3 vuoto): servono più esercizi ufficiali per allenarsi.

## Materiale Moodle (esami ed esercizi)
Il file [08](08-esercizi-ed-esami-svolti.md) integra il materiale scaricato dal Moodle (`_moodle-raw/Logica-Matematica`). I **temi d'esame datati ci sono**: quattro appelli del 2026 (22/06, 13/07, 08/09, 23/09), ciascuno in quattro versioni con le risposte e le soluzioni, più un fac-simile dell'11/01/2022 senza soluzioni; ciò chiarisce la struttura dell'esame ($14 + 9 + 9 = 32$ punti, sufficienza 18 con almeno 10 nel primo esercizio) e chiude il dubbio sulla "struttura degli altri esercizi". I tre eserciziari (libretto per capitoli, "esami vecchi", venti pagine di quesiti a risposta multipla) **non hanno soluzioni**: quelle del file 08 sono mie, controllate con un programma dove possibile; le slide 3.2, 6.4 e 7.1 hanno soluzioni del docente per una parte degli esercizi. Nel materiale ho trovato due punti in cui la chiave ufficiale diverge dalla verifica (la relazione "coprima" non è irriflessiva; $\pi (A)$ in $\langle N, |\rangle$ include 1). Non riletti riga per riga: le 21 slide di teoria. Non leggibili: i diagrammi di Hasse e il diagramma a frecce del fac-simile. I quiz Moodle non sono stati scaricati.


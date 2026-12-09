# Matematica Discreta e Algebra e Geometria - Indice degli appunti

Appunti scritti in prosa discorsiva (formule, tabelle ed esempi svolti inclusi), con in fondo di ogni file "Cose da saper fare all'esame" e "Dubbi". Fonte principale: Buzano-Radeschi, *Algebra Lineare e Geometria*, più compiti d'esame 2019-2023 e slide di Manno (per autovalori e forme quadratiche).

## Indice dei file

| File | Contenuto |
|---|---|
| 01-insiemi-funzioni-induzione | Insiemi, funzioni, induzione |
| 02-combinatorica | Calcolo combinatorio |
| 03-interi-e-aritmetica-modulare | Interi, divisibilità, congruenze |
| 04-permutazioni-e-gruppi | Permutazioni, gruppi, campi |
| 05-numeri-complessi-e-polinomi | Numeri complessi, polinomi |
| 06-spazi-vettoriali | Spazi vettoriali, sottospazi, basi, dimensione, coordinate |
| 07-matrici-e-determinante | Prodotto, rango, traccia, determinante, inversa |
| 08-sistemi-lineari | Gauss, Rouché-Capelli, sistemi con parametro |
| 09-applicazioni-lineari | Nucleo/immagine, matrice associata, cambio di base, similitudine |
| 10-autovalori-e-diagonalizzazione | Autovalori, autospazi, criterio di diagonalizzabilità |
| 11-prodotti-scalari | Prodotti scalari, norma, ortogonalità, Gram-Schmidt |
| 12-geometria-analitica-rette-piani | Isometrie e matrici ortogonali, prodotto vettoriale, forma cartesiana/parametrica, intersezioni, posizioni reciproche |
| 13-angoli-e-distanze | Angoli retta-retta/retta-piano/piano-piano, distanze punto-retta, rette sghembe, punto-piano |
| 14-teorema-spettrale-e-forme-quadratiche | Prodotti hermitiani, autoaggiunti, teorema spettrale, forma canonica e carattere, Cartesio, Sylvester, coniche |
| 15-esercizi-endomorfismi | Esercizi risolti: compiti 2022 su endomorfismi, diagonalizzazione con parametro, esercizi misti |
| [16-esami-md-2024-2025](16-esami-md-2024-2025.md) | Esami di Matematica Discreta 2024-25: formato, quiz tipo, problemi su aritmetica modulare, gruppi, permutazioni, combinatoria |
| [17-esami-ag-2024-2025](17-esami-ag-2024-2025.md) | Esami di Algebra Lineare 2024-25: formato, quiz tipo, problemi su autovalori con parametro, geometria in $R^3$, Gram-Schmidt |

## Ordine di ripasso consigliato

Per gli appelli del **2027-01-22** e del **2027-02-05** conviene seguire la catena logica del corso, perché ogni blocco riusa i precedenti.

1. Prima base comune (01-05): induzione, combinatorica, aritmetica modulare, gruppi, complessi e polinomi (servono per campi, radici del polinomio caratteristico, esercizi su C).
2. Nucleo dell'algebra lineare ($06 \to  07 \to  08$): spazi e basi, poi matrici e determinante, poi sistemi. Il file 08 è il più usato negli esercizi, da padroneggiare con Rouché-Capelli e i parametri.
3. Applicazioni e diagonalizzazione ($09 \to  10$): teorema della dimensione, matrici associate, poi autovalori con discussione al variare di un parametro.
4. Prodotti scalari (11): Gram-Schmidt e proiezioni.
5. Geometria analitica ($12 \to  13$): isometrie e prodotto vettoriale, rette e piani, poi angoli e distanze (riusano proiezione e prodotto scalare del file 11).
6. Teorema spettrale e forme quadratiche (14), poi esercizi sugli endomorfismi (15) per fissare 09-10-14 con compiti veri.
7. Ultimi giorni prima di ciascun appello: rifare le sezioni "Cose da saper fare all'esame" di ogni file, i quiz tipici e le dimostrazioni elencate.

Per il secondo appello (2027-02-05) vale lo stesso ordine, usando le due settimane di scarto per ripetere i punti segnati in "Dubbi" e rifare i compiti 2019-2023.

## Lacune note

- **Programma ufficiale**: gli esami 2024-25 del Moodle (file 16 e 17) confermano come argomenti d'esame aritmetica modulare, gruppi ciclici e omomorfismi, permutazioni, combinatoria, complessi, spazi vettoriali, autovalori con parametro, geometria in $R^3$ e Gram-Schmidt; restano non confermati forme quadratiche, formula di Grassmann e Cartesio (non compaiono nei quiz letti).
- **Programma ufficiale, verifica sui materiali Moodle**: in `MDAG2-2024/generale/Dispense 2024.pdf` (p. 101-102) e `Lezioni_19-21.pdf` (p. 8-9) sono trattate le **forme quadratiche**, mentre **formula di Grassmann**, **regola di Cartesio**, **criterio di Sylvester** e **coniche** non compaiono né nelle dispense né nelle lezioni 01-26 (fonte: Moodle, `MDAG2-2024/generale/`).
- **Uso del Facchini**: il testo di Facchini non è citato né in `Dispense 2024.pdf` né in `Regole Esame 24-25.pdf`; gli appunti attuali si basano sulle dispense ufficiali Buzano-Radeschi e materiale Manno (fonte: Moodle, `MDAG2-2024/generale/`).
- **File 12-15 ora presenti**, ma con limiti: il criterio di Sylvester, la regola di Cartesio e le coniche non compaiono in Buzano-Radeschi (`MDAG2-2024/generale/Dispense 2024.pdf` e `Lezioni_01-26.pdf`; solo Cartesio/coniche nelle slide Manno); le posizioni reciproche di rette e piani (file 12) sono ricavate dai metodi delle lezioni [INT]; i compiti $2022_{07}$ e $2022_{09}$ non sono stati risolti (coefficienti illeggibili) e la matrice $A_k$ di febbraio 2022 potrebbe essere letta male; i quiz di geometria dei compiti 2019-2023 sono stati letti solo in parte.
- Punti aperti già segnati nei singoli file: dimostrazione del teorema della dimensione, della formula dim W + dim $W^\bot  =$ dim $V, \mathrm{rk}(A\cdot {}^{t} A)=\mathrm{rk}(A)$, formula di Grassmann; alcuni esercizi (8.17, 9.13-9.14, 10.9-10.10, 12.10-12.11, 15.14) hanno entrate illeggibili nell'estrazione.


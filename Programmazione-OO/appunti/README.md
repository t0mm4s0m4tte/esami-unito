# Principi di Programmazione Orientata agli Oggetti (9 CFU) - Appunti d'esame
Scritto: 2027-01-21 | Orale: 2027-01-28. Linguaggio del corso: Java.

Le fonti sono su Google Drive, nella cartella PPOO: il doc "Principi di Programmazione Oritentata agli Oggetti - Appunti" (Teoria Lez. 01-23 + Lab 1), il PDF di teoria (stesso contenuto) e "Slide Decks - Lab/Lab 1.pdf". Il doc "Argomenti dei Corsi - II Anno" non elenca questa materia.

Gli appunti seguono il filo del corso: si parte dai concetti OOP e dalla gestione della memoria (01), si passa a costruttori, identità degli oggetti e incapsulamento dei dati aggregati (02), poi alle strutture dati dinamiche (03). Da lì si sale al polimorfismo, che regge generici, astratte e interfacce (04), e lo si applica agli alberi (05). Eccezioni e design pattern (06) chiudono la teoria; il file 07 raccoglie gli esercizi tipo e le domande d'orale.

## Indice
1. [01 - Fondamenti, classi, memoria, incapsulamento, invarianti](01-fondamenti-classi-memoria.md) (Lez. 01-03, 05-06, Lab 1)
2. [02 - Costruttori, equals, aggregati (AddressBook), UML, security leak](02-costruttori-equals-aggregati-uml.md) (Lez. 04, 07, 08, 09)
3. [03 - Array estendibili, liste, DynamicStack, Iterator](03-array-estendibili-liste-iterator.md) (Lez. 08-10, 15, 20)
4. [04 - Generici, ereditarietà, binding dinamico, astratte, interfacce](04-generici-ereditarieta-polimorfismo-interfacce.md) (Lez. 11-16, 18-20)
5. [05 - Alberi binari di ricerca](05-alberi-di-ricerca.md) (Lez. 17-19, 23)
6. [06 - Eccezioni e design pattern](06-eccezioni-design-pattern.md) (Lez. 21-22)
7. [07 - Esercizi tipo scritto e domande orale](07-esercizi-tipo-scritto-orale.md) (Lez. 23)
8. [08 - Esercizi ed esami svolti](08-esercizi-ed-esami-svolti.md) (esercizi d'esame 23-24 con uscite eseguite, 3 quiz di laboratorio con soluzioni, esame di laboratorio "Banca")

## Priorità di ripasso
Conviene partire da binding dinamico, cast e tipi (04, 07A), che sono il punto più insidioso, poi invarianti e classi con stato (01), quindi liste e alberi ricorsivi (03, 05), per finire con eccezioni (06) e pattern (06).

## Lacune segnalate
- Dal Moodle (POO-B, POO-LAB) sono stati integrati gli esercizi d'esame 23-24, tre quiz di laboratorio e l'esame di laboratorio "Banca" (file 08); non risultano esami con data e appello, quindi non è possibile dire quali esercizi siano usciti davvero. Restano non leggibili le 11 "Note iPad" (scrittura a mano) e i codici di lezione in zip, non riletti riga per riga. I quiz Moodle non sono scaricati.
- Alcuni codici (push/pop DynamicStack, insert/remove Tree, reverse Cons/Nil) sono descritti ma non riportati nel doc: ricostruiti e marcati.
- Punti dubbi verificati con fonti Moodle/JLS (o marcati `[ASSUNZIONE: da verificare]` / `[DA VERIFICARE]`) in fondo a ogni file.


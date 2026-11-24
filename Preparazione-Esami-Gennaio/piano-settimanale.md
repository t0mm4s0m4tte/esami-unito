# Piano settimanale 16 novembre 2026 - 7 febbraio 2027 (Revisione 2026-11-18)

Tutte le ore sono `[STIMA]`. Il piano rispetta rigorosamente i vincoli dell'architettura di studio aggiornata:
1. **Tetto giornaliero assoluto**: **ESATTAMENTE AL MASSIMO 1 sessione al mattino e 1 sessione al pomeriggio per giorno**. Mai 3 sessioni, mai 2 sessioni nella stessa fascia.
2. **Slot fissi Reti e TWeb**:
   - **TWeb**: Gio 11:00–13:00 (mattina) e Ven 14:00–16:00 (pomeriggio) → Studio TWeb (teoria e/o avanzamento progetto pratico in fallback).
   - **Reti**: Mar 14:00–16:00 (pomeriggio), Mer 14:00–16:00 (pomeriggio) e Ven 11:00–13:00 (mattina) → **Esercizi Reti** (esercizi numerici Kurose/Sereno: ritardi, HTTP/DNS, TCP/AIMD/RTT, IP/CIDR/NAT, Dijkstra/DV, TLS/sicurezza).
3. **ASD**: **100% esercizi pratici a mano** (asintotica, ricorrenze, codifica C a mano su liste/alberi/heap/hash stile CodeRunner, pseudocodice, simulazioni a tempo). Zero teoria passiva.
4. **EGTE**: **100% scritto** (scelta confermata, no project work). Schede di sintesi e domande aperte a risposta sintetica (8-10 righe).
5. **Rispetto dei vincoli di vita e lavoro**: pasti, **lavoro fino al 30/11 con tetto inderogabile: lo studio nei giorni di lavoro non va MAI oltre le 16:30** (30-60 min di cuscinetto prima del turno serale delle 17:30), zero studio dopo cena, festivi liberi (24-26/12, 31/12, 1/1, 6/1).

---

## Griglia Oraria Settimanale Standard (dal 23/12/2026 a fine lezioni)

| Giorno | Fascia Mattina (Max 1) | Fascia Pomeriggio (Max 1) |
|---|---|---|
| **Lunedì** | 08:45–10:45: **EGTE** (Schede / Domande aperte scritto) | 14:00–16:30: **ASD** (Esercizi a mano / Coding C) |
| **Martedì** | 08:45–10:45: **ASD** (Esercizi a mano / Ricorrenze / Asintotica) | 14:00–16:00: **Esercizi Reti** (Numerici Kurose/Sereno) |
| **Mercoledì** | 08:45–10:45: **ASD** (Coding C: Liste / Alberi / BST) | 14:00–16:00: **Esercizi Reti** (Numerici Kurose/Sereno) |
| **Giovedì** | 11:00–13:00: **Studio TWeb** (Teoria / Fallback Progetto) | 16:00–18:30: **EGTE** (Domande aperte / Casi studio) |
| **Venerdì** | 11:00–13:00: **Esercizi Reti** (Numerici Kurose/Sereno) | 14:00–16:00: **Studio TWeb** (Progetto pratico / Architettura) |
| **Sabato** | 09:00–12:00: **ASD** (Simulazione completa d'esame a tempo) | *Libero / Recupero fisiologico* |
| **Domenica** | *Riposo* | *Riposo* |

*Nota di transizione fino al 22/12/2026*: fino a fine lezioni, gli slot pomeridiani di Reti (Mar/Mer 14-16) e gli slot TWeb (Gio 11-13, Ven 14-16) e lezioni EGTE (Gio 16-19, Ven 16-18) coprono la frequenza/esercitazione attiva, mentre la mattina ospita la sessione unica del giorno lavorativo (ASD o EGTE).

---

## Ore Settimanali di Studio Esercizi/Progetto (Lezioni escluse) `[STIMA]`

| Periodo | Sett. | ASD (Esercizi) | Reti (Esercizi) | TWeb (Prog/Es) | EGTE (Scritto) | Totale h/sett |
|---|---|---|---|---|---|---|
| 16/11 - 30/11 (lavoro attivo) | 2 | 5 h | 0 h | 0 h | 2 h | **7 h** (+ lezioni) |
| 01/12 - 22/12 (post-lavoro) | 3 | 7 h | 4 h | 4 h | 4 h | **19 h** (+ lezioni) |
| 23/12 - 10/01 (pausa/festivi) | 2,5 | 7 h | 6 h | 4 h | 4 h | **21 h** (netti da festivi) |
| 11/01 - 24/01 (full focus) | 2 | 8 h | 6 h | 6 h | 5 h | **25 h** |
| 25/01 - 31/01 (settimana scritto ASD) | 1 | 9 h (fino al 27/1) | 6 h | 6 h | 4 h | **25 h** |
| 01/02 - 07/02 (chiusura TWeb/Reti) | 1 | 0 h | 8 h | 12 h (consegna 8/2) | 5 h | **25 h** |
| 08/02 - 16/02 (rush finale EGTE) | 1 | 0 h | 0 h | 0 h | 18 h | **18 h** |

---

## Settimana per Settimana: Roadmap Operativa

- **18–22 Nov 2026**:
  - ASD: Eseguire a mano il [Pacchetto Allenamento 01](Algoritmi-Strutture-Dati/esercizi-sessione/01-allenamento.md) (75 min timer).
  - EGTE: Scadenza elenco 20/11 ignorata (modalità 100% scritto confermata).
  - TWeb/Reti: frequenza lezioni e categorizzazione argomenti in fallback esercizi.
  - Verifica urgente: accesso e stato git dei laboratori ASD su `gitlab2.educ.di.unito.it`.
- **23–29 Nov 2026**:
  - ASD: 2 sessioni di coding C a mano (liste in-place e alberi binari).
  - Reti: primo carotaggio esercizi numerici capitolo 1 e 2 Kurose (ritardi di trasmissione/propagazione, HTTP persistente vs non persistente).
- **30 Nov – 06 Dic 2026**:
  - Termine impegno lavorativo (30/11): sblocco pieno delle fasce mattutine.
  - TWeb: avvio setup scheletro progetto Aeolus (database / schema dati / API REST) nello slot fisso del giovedì/venerdì.
  - Reti: esercizi numerici TCP (finestra di congestione, slow start, AIMD, timeout stimato RTT).
  - ASD: coding a mano heap binari (`maxHeapify`, `buildMaxHeap`) e analisi frammenti pseudocodice.
- **07–20 Dic 2026**:
  - Consolidamento ritmo standard (1 mattina + 1 pomeriggio).
  - Chiusura lezioni universitarie (presunta 22/12).
- **23 Dic 2026 – 10 Gen 2027**:
  - Entrata in vigore orario fisso sulle ore delle lezioni. Festivi saltati completamente (24-26/12, 31/12, 1/1, 6/1).
  - Punto di decisione al 10/01: verifica simulazione Reti ed eventuale data appello pubblicata.
- **11–24 Gen 2027**:
  - ASD: simulazioni complete a tempo settimanali (sabato mattina ore 9-12).
  - TWeb: completamento core funzionalità progetto in vista della release candidata.
- **25–31 Gen 2027**:
  - **27/01/2027**: **SCRITTO ASD**.
  - Dal 28/01: switch totale degli slot ASD su rifinitura progetto TWeb e ripasso finale Reti.
- **01–16 Feb 2027**:
  - **03/02/2027**: Target scritto Reti.
  - **05/02/2027**: Target scritto TWeb.
  - **08/02/2027**: Consegna definitiva progetto TWeb.
  - **16/02/2027**: Target scritto EGTE ore 15:00 (100% scritto; primo appello 28/01 ore 15:00).

---

## Log Aggiornamenti Calendario (2026-11-24)
- **Risoluzione sovrapposizioni lezioni**: riallineate 26 sessioni di studio sul calendario "Appunti" per azzerare qualsiasi conflitto di orario con gli eventi ricorrenti "Tommy - Lezione" sul calendario principale. Tutte le sessioni mantengono max 1 blocco mattutino e 1 pomeridiano negli slot liberi da pasti, lezioni e allenamenti.
- **Sincronizzazione Moodle**: integrati in `_moodle-raw/26-27-nuovi/` i nuovi file di ASD, Reti e TWeb (incluse le slide React aggiornate il 24/11).


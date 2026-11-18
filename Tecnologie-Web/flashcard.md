# Flashcard - Tecnologie Web

Formato: `D:` domanda / `R:` risposta. Fonte: `appunti/` (file 01–06). `[STIMA]` = formulazione stimata stile esame; `[DA VERIFICARE]` = punto ambiguo nelle fonti.

> **Lacune note del materiale didattico (da non colmare a memoria)**: Mancano su Moodle le slide ufficiali su React Router, Spring Boot, Spring Data JPA, gestione Sessioni e Credenziali lato server; il repo `gitlab2.educ.di.unito.it/tweb2627` (LendABook) richiede autenticazione separata.

---

## 01 - Architettura Web e Protocollo HTTP

D: Quali metodi HTTP sono definiti "sicuri" e quali "idempotenti"?
R: Sicuri (non modificano lo stato del server): `GET`, `HEAD`, `OPTIONS`; Idempotenti (eseguire la richiesta più volte produce lo stesso stato finale): `GET`, `HEAD`, `PUT`, `DELETE`. `POST` non è né sicuro né idempotente; `PATCH` non è sicuro e generalmente non idempotente.

D: Qual è la differenza semantica tra PUT e PATCH in un'API REST?
R: `PUT` rimpiazza integralmente la risorsa target con il payload inviato; `PATCH` applica una modifica parziale modificando solo i campi specificati.

D: A cosa servono gli status code HTTP 200, 201, 204, 304, 400, 401, 403, 404, 500?
R: 200 OK (successo generico); 201 Created (risorsa creata con successo); 204 No Content (richiesta eseguita senza body di risposta); 304 Not Modified (risorsa in cache ancora valida); 400 Bad Request (richiesta malformata); 401 Unauthorized (manca autenticazione); 403 Forbidden (autenticato ma non autorizzato); 404 Not Found (risorsa inesistente); 500 Internal Server Error (errore generico server).

D: Come funziona il meccanismo CORS (Cross-Origin Resource Sharing)?
R: Quando un client effettua una richiesta cross-origin verso un dominio/porta differente, il browser invia opzionalmente una richiesta preflight `OPTIONS`. Il server deve rispondere con l'header `Access-Control-Allow-Origin` autorizzando l'origine del client, altrimenti il browser blocca la lettura della risposta.

## 02 - HTML e CSS

D: Qual è la differenza tra i valori `content-box` e `border-box` di `box-sizing` in CSS?
R: Con `content-box` (default W3C), la larghezza specificata con `width` include solo l'area di contenuto (padding e border si sommano all'esterno aumentando la larghezza totale); con `border-box`, `width` include content + padding + border, facilitando il calcolo del layout responsive.

D: Differenza tra elementi block-level e inline in HTML?
R: Elementi block-level (`<div>`, `<p>`, `<section>`) iniziano su una nuova riga e occupano l'intera larghezza disponibile; elementi inline (`<span>`, `<a>`, `<strong>`) occupano solo lo spazio necessario al contenuto e non accettano proprietà verticali di `width` o `margin-top/bottom`.

D: Quali sono i tre valori fondamentali della proprietà `display` per il layout moderno?
R: 1) `block`/`inline-block`; 2) `flex` (layout monodimensionale flessibile per riga o colonna); 3) `grid` (layout bidimensionale a righe e colonne con aree denominate).

## 03 - JavaScript, DOM ed Event Loop

D: Come funziona l'Event Loop di JavaScript tra Stack, Microtask Queue e Macro-task Queue?
R: Lo stack di esecuzione sincrono viene processato fino a svuotamento. A quel punto, l'Event Loop svuota interamente la Microtask Queue (Promise `then/catch`, `queueMicrotask`, `async/await`) prima di prelevare e processare un singolo evento dalla Macro-task Queue (Timer `setTimeout`, I/O, eventi DOM).

D: Cos'è una Closure in JavaScript?
R: È una funzione che conserva e ha accesso all'ambiente lessicale (variabili dello scope genitore) in cui è stata creata, anche quando viene eseguita al di fuori di tale scope.

D: Perché il metodo `fetch()` non entra nel blocco `.catch()` in caso di status HTTP 404 o 500?
R: Perché la Promise restituita da `fetch()` viene rigettata (*rejected*) esclusivamente in caso di fallimento di rete o blocco CORS; se il server risponde con qualsiasi codice HTTP valido (inclusi 4xx e 5xx), la Promise viene risolta (*resolved*) e occorre verificare manualmente `response.ok === true`.

D: In TypeScript, qual è la differenza tra `type` e `interface`?
R: Le `interface` supportano la fusione di dichiarazioni (*declaration merging*) e sono estendibili tramite `extends`, risultando ideali per definire contratti di oggetti e classi; i `type` alias sono più espressivi per tipi unione, intersezione, tuple e tipi mappati, ma non possono essere riaperti per aggiungere proprietà.

## 04 - Bootstrap 5

D: Come funziona la griglia a 12 colonne di Bootstrap 5?
R: Si struttura con `.container` (o `.container-fluid`), `.row` (che definisce una riga flexbox con margini negativi) e `.col-{breakpoint}-{n}` dove `{n}` indica il numero di colonne occupate da 1 a 12 per quel breakpoint (`sm`, `md`, `lg`, `xl`, `xxl`).

## 05 - React (Componenti e Hooks)

D: Cos'è JSX e come viene interpretato dal browser?
R: JSX è un'estensione sintattica di JavaScript che consente di scrivere markup dichiarativo simile a HTML. Non è eseguibile direttamente dal browser e viene compilato da Babel in normali chiamate a funzione `React.createElement()` o `_jsx()`.

D: Quali sono le 2 regole fondamentali degli Hooks di React?
R: 1) Chiamare gli Hooks solo al livello più alto del componente (mai dentro cicli `for`, istruzioni condizionali `if` o funzioni annidate), per preservare l'ordine fisso di chiamata; 2) Chiamare gli Hooks solo da componenti funzionali React o da Custom Hooks.

D: Come funziona la funzione di cleanup in `useEffect`?
R: Se la callback di `useEffect` restituisce una funzione, React esegue tale funzione di pulizia prima di rieseguire l'effetto al re-render successivo e al momento dello smontaggio del componente (*unmount*), prevenendo memory leak e aggiornamenti di stato orfani.

D: Cosa significa "Lifting State Up" in React?
R: Spostare lo stato condiviso al componente antenato comune più vicino nella gerarchia dell'albero dei componenti, passando lo stato ai figli tramite `props` e modificandolo tramite funzioni di callback passate come eventi.

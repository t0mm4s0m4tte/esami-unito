# Schemi da Carta — Tecnologie Web

**Legenda simboli per carta:** `→` implica/passo successivo | `↔` scambio/relazione | `⚡` punto chiave d'esame | `⚠️` trappola/errore comune | `≠` differenza critica

## Indice dei Capitoli

1. [[01] Uno sguardo di insieme alle applicazioni web](#01-uno-sguardo-di-insieme-alle-applicazioni-web) — Architettura client/server, URL, DNS, porte, transazione HTTP, full stack e strati.
2. [[02] La base dello sviluppo client-side: UI con HTML e CSS](#02-la-base-dello-sviluppo-client-side-ui-con-html-e-css) — Sandbox browser, markup HTML, form, selettori/cascata CSS e layout (flow, flex, grid).
3. [[03] Programmare lato client: JavaScript, DOM, Promise e TypeScript](#03-programmare-lato-client-javascript-dom-promise-e-typescript) — JS, closure, DOM API, event loop, prototipi, fetch/Promise/async-await, JSON e TypeScript.
4. [[04] Bootstrap: interfacce responsive con un framework CSS](#04-bootstrap-interfacce-responsive-con-un-framework-css) — Breakpoint mobile-first, griglia 12 colonne, utility, componenti `data-bs-*` e personalizzazione.
5. [[05] React: interfacce dichiarative a componenti](#05-react-interfacce-dichiarative-a-componenti) — Componenti, JSX, props, state, hook e gestione del rendering lato client.
6. [[06] Esercizi pratici: Client-Server, Fetch API, React e Mock Server](#06-esercizi-pratici-client-server-fetch-api-react-e-mock-server) — Ricettario operativo d'esame su API REST, fetch/Promise, quiz teorici e componenti React.
7. [[07] Sviluppo server-side con Spring Boot](#07-sviluppo-server-side-con-spring-boot) — Architettura back-end Java, controller REST, servizi, persistenza e configurazione Spring Boot.

---

## [01] Uno sguardo di insieme alle applicazioni web

> **🎯 Idea Centrale:** Il Web è un servizio client/server su HTTP/TCP/IP che usa URL e DNS per scambiare risorse statiche o dinamiche, combinando esecuzione client-side (UI) e server-side (dati/API).

### 1. 🧭 Mappa & Flusso Logico

- **Indirizzamento Risorse (URL):** `protocol://hostname[:port]/path[?querystring][#fragment]`
  - `hostname` → risolto in IP dal **DNS** prima di inviare la richiesta HTTP
  - `port` → distingue più servizi sullo stesso host (default: 80 HTTP, 443 HTTPS)
  - `path` → distingue risorse/web service dietro lo stesso web server e stessa porta
- **Anatomia Transazione HTTP:**
  - `URL nel browser` → `Query DNS (host → IP)` → `Richiesta HTTP su IP:porta` → `Smistamento su porta` → `Web Server valuta path` → `Risorsa statica (file) / dinamica (calcolo) / 404` → `Risposta HTTP` → `Browser renderizza o scarica`
- **Ciclo del Browser & App Client-Side:**
  - `Riceve HTML` → `Scarica CSS/immagini/JS` → `Rendering iniziale` → `Esegue script JS` → `Attende eventi (utente / rete)` → `Richiesta HTTP non bloccante` → `Evento di rete attiva callback` → `Aggiorna DOM` → `Ri-rendering parziale`
- **Flusso Full Stack (es. React + Spring Boot):**
  - `Browser (React/Vite :5173)` → `GET/POST HTTP` → `Tomcat (:8080)` → `Spring Boot (Controller → Service → DB)` → `Risposta JSON` → `React aggiorna UI`
- **Architettura a Strati:**
  - `Front-end (UI, alto)` ↔ `Interfaccia (contratto input/output)` ↔ `Strati intermedi` ↔ `Back-end (persistenza/DB, basso)`
  - Vantaggi: modifica/rilascio indipendente + moduli alternativi intercambiabili
- *(Nota fonti: verificato slide per slide il deck Moodle 2026/27: stessi argomenti di Drive oltre alle slide 8–11 già integrate; fonte: Moodle, `01-TWeb-IntroTeoria-01-2627-ppt.pdf`, pp. 1–45)*

### 2. 📐 Formule, Complessità & Parametri Chiave

| Elemento | Valori / Sintassi | Ruolo / Note |
|---|---|---|
| **Start line richiesta** | `METODO DESTINAZIONE HTTP/ver` | GET (no body), POST (con body) |
| **Start line risposta** | `HTTP/ver STATUS_CODE STATUS_TEXT` | Es. `201 Created`, `404 Not Found` |
| **Header richiesta** | `Accept`, `Content-Type`, `User-Agent` | Impostati spesso dal programmatore |
| **Header risposta** | `Content-Type`, `Content-Length`, `Server`, `Date` | `Content-Length` in byte |
| **MIME comuni** | `text/html`, `text/css`, `application/json`, `application/x-www-form-urlencoded` | Forma `tipo/sottotipo` |
| **Status code** `[INT]` | `200`, `201`, `301/302`, `400`, `401`, `403`, `404`, `500` | 2xx ok, 3xx redirect, 4xx client, 5xx server |
| **Metodi HTTP** `[INT]` | Safe: `GET, HEAD, OPTIONS` · Idempotenti: Safe + `PUT, DELETE` | `POST` né safe né idempotente |
| **Porte comuni** | `80` HTTP, `443` HTTPS, `22` SSH, `25/587` SMTP, `5432` Postgres | Dev: `5173` Vite, `8080` Tomcat |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)

- **Web Server ≠ Web Service:** Web Server parla HTTP e serve file/API (Apache, Nginx, Tomcat); Web Service è funzionalità applicativa in rete (es. API REST) esposta *tramite* un web server.
- **Risorsa Statica ≠ Dinamica:** Statica = file già pronto; Dinamica = calcolata al momento da programma server-side (usando path, query, body, DB).
- **Front-end / Back-end ≠ Client-side / Server-side:** ⚡ I primi descrivono l'organizzazione **logica** (UI vs persistenza), i secondi quella **implementativa** (browser vs server).
- **SE** i dati sono già sul client e non riservati → **elabora client-side** (non carica il server); **SE** serve accesso al DB o privacy → **elabora server-side**.
- **Thread-per-richiesta vs Event Loop (Node.js)** `[INT]`: Thread = 1 thread/connessione (semplice, ma RAM/context-switch alti); Node.js = 1 thread JS + I/O asincrono (ottimo per I/O-bound, ma calcolo pesante blocca tutti).

### 4. 💡 Micro-Esempio Ancora

```http
POST /api/prodotti HTTP/1.1
Content-Type: application/json
Accept: application/json

{"nome": "Libro", "prezzo": 19.90}
```

### 5. ⚠️ Trappole d'Esame & Errori da Evitare

- ⚠️ **Errore CORS:** Un'**origine** è `protocollo + host + porta` (`:5173 ≠ :8080`); la Same-Origin Policy blocca la *lettura* da JS nel browser (non su `curl`) e si risolve **lato server** con `Access-Control-Allow-Origin` (preflight `OPTIONS` per JSON/PUT/DELETE) `[INT]`.
- ⚠️ **401 vs 403** `[INT]`: `401 Unauthorized` significa "non autenticato"; `403 Forbidden` significa "autenticato ma non autorizzato".
- ⚠️ **Browser single-thread:** Elaborazioni JS lunghe congelano la UI perché il ri-rendering avviene solo quando JS rilascia il thread; per questo le richieste HTTP sono **non bloccanti**.
- ⚠️ **Refuso slide:** Front-end ≈ client-side e Back-end ≈ server-side (una slide li inverte per refuso).

### 6. 🔗 Collegamenti

- **Prerequisiti:** Reti (TCP/IP, DNS, porte).
- **Si collega a:** [02] HTML/CSS (form GET/POST), [03] JS/Fetch (richieste asincrone, API), [06] Esercizi (quiz HTTP e REST), [07] Spring Boot (Tomcat, Controller/Service/DB).

---

## [02] La base dello sviluppo client-side: UI con HTML e CSS

> **🎯 Idea Centrale:** HTML annota la struttura semantica del documento e CSS ne governa stile e layout; insieme inizializzano vista e DOM nella sandbox isolata della scheda browser.

### 1. 🧭 Mappa & Flusso Logico

- **Ambiente Browser:**
  - `HTML + CSS` → inizializzano **Vista** + **DOM** (albero in memoria) dentro una **sandbox** per pagina
  - `Ricarica / chiusura pagina` → distrugge sandbox e DOM (memoria persa; storage locali condivisi solo su stessa origine)
- **HTML (Markup ≠ Programmazione):**
  - Struttura fissa: `<!DOCTYPE html>` → `<html lang="...">` → `<head>` (meta) + `<body>` (visibile)
  - Sintassi: `<TAG attr="val">contenuto</TAG>` · Attributi custom per JS: `data-*`
  - **Elementi strutturali:** `DIV` (generico), `SECTION`, `ARTICLE`, `NAV`, `HEADER` (`≠ HEAD`), `FOOTER`
  - **Link (`<a href="...">`):** esterno (altro dominio) | assoluto (parte da `/`) | relativo (alla pagina corrente)
  - **Form HTML puro:** `action` (URL) + `method` (`GET`/`POST`) → invia `nome1=val1&nome2=val2` (richiede `name` su ogni input + `type="submit"`)
- **CSS (Regole = Selettore + Dichiarazioni):**
  - Associazione: **esterno** (`<link>` in `head`) | **interno** (`<style>`) | **in linea** (`style="..."`)
  - Risoluzione conflitti `[INT]`: `1. !important` → `2. Specificità (ID-CLASSE-TIPO)` → `3. Cascata (ordine: vince l'ultima)`
  - **Layout:** dipende da albero HTML ("scatole cinesi") + `display` (`display-outside` + `display-inside`)

### 2. 📐 Formule, Complessità & Parametri Chiave

| Categoria | Costrutti / Proprietà | Regola / Comportamento |
|---|---|---|
| **Tabelle** | `TABLE, THEAD, TBODY, TFOOT, TR, TH(scope), TD` | `colspan` / `rowspan` (default 1); solo dati, mai layout |
| **Form input** | `text, checkbox, radio, submit, reset`, `SELECT/OPTION`, `LABEL for` | `radio`: stesso `name` per gruppo; `SELECT`: `name` su select, `value` su option |
| **Selettori semplici** | `tag`, `.classe`, `#id`, `[attr="v"]`, `:hover`, `*` | Compositi senza spazio = **AND** (`div.attivo`); virgola = **OR** |
| **Combinatori** | spazio (discendente), `>` (figlio), `~` (fratelli succ.), `+` (prossimo fratello) | `S comb A` seleziona `A` |
| **Specificità** `[INT]` | Tripla `ID - CLASSE - TIPO` | Confronto da sx a dx (`1-0-0 > 0-3-0`); `*` e combinatori = `0` |
| **Unità CSS** | Assolute: `px, pt, mm` · Relative: `rem` (su `html`), `%` (contenitore), `vw` | Scorciatoie: `margin: T R B L` o `V H` |
| **Flexbox** | `flex-direction`, `justify-content` (asse princ.), `align-items` (trasv.), `flex-wrap`, `flex-grow/shrink` | Ignora `display-outside` dei figli; `nowrap`/`wrap`/`wrap-reverse` |
| **CSS Grid** | `grid-template-rows/columns`, `repeat(4, 1fr)`, `grid-row/column-start/end`, `span N` | Ignora `display-outside` dei figli; `fr` = frazione proporzionale |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)

- **Block vs Inline (`flow`):** `block` occupa 100% larghezza e va a capo; `inline` scorre nel testo. ⚡ Mai mettere un `block` dentro un `inline`.
- **`flow` vs `flex` vs `grid` vs `none`:**
  - **SE** documento testuale → `flow` (`float: left/right` per far girare il testo attorno).
  - **SE** sequenza elastica in 1D (riga o colonna) → `flex`.
  - **SE** griglia 2D (righe e colonne insieme) → `grid`.
  - **SE** nascondere completamente dal flusso → `display: none`.
- **Form GET vs POST:** `GET` → dati in **query string** nella URL; `POST` → dati nel **body** (`application/x-www-form-urlencoded`).
- **Ereditarietà CSS** `[INT]`: ereditano le proprietà del **testo** (`color`, `font-*`, `line-height`); **non** ereditano quelle del **box** (`margin`, `padding`, `border`, `background`, `width`).
- **Bootstrap vs Tailwind vs SCSS:** SCSS pre-processa in CSS (variabili, annidamento); Bootstrap = componenti/classi pronte (veloce ma "stampino"); Tailwind = utility atomiche nell'HTML (riuso alto ma HTML verboso).

### 4. 💡 Micro-Esempio Ancora

```css
/* Specificità: 0-1-1 (vince su 0-0-1) | Grid 2D con frazioni */
.griglia > article {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

### 5. ⚠️ Trappole d'Esame & Errori da Evitare

- ⚠️ **Specificità non si somma** `[INT]`: 1 ID (`1-0-0`) batte qualsiasi numero di classi (`0-99-0`); lo stile inline batte ogni selettore (tranne `!important`).
- ⚠️ **`IMG` width/height:** Ridimensionano la visualizzazione, **non** risparmiano traffico (il browser scarica comunque il file originale).
- ⚠️ **Input senza `name`:** In un `<form>`, un campo senza attributo `name` **non viene inviato**; il `placeholder` non è un valore.
- ⚠️ **`HEADER` ≠ `HEAD`:** `HEAD` contiene metadati non visibili; `HEADER` è l'intestazione visibile nel `BODY`.

### 6. 🔗 Collegamenti

- **Prerequisiti:** [01] URL, HTTP GET/POST, MIME types.
- **Si collega a:** [03] DOM API (selettori CSS in `querySelector`, modifica `classList`), [04] Bootstrap (flexbox sotto il cofano, utility), [06] Esercizi (quiz Box Model).

---

## [03] Programmare lato client: JavaScript, DOM, Promise e TypeScript

> **🎯 Idea Centrale:** JavaScript rende le pagine vere applicazioni manipolando il DOM in un event loop single-thread asincrono (eventi, Promise, `fetch`), mentre TypeScript aggiunge tipizzazione statica compilata in JS.

### 1. 🧭 Mappa & Flusso Logico

- **Caratteristiche JS:** interpretato, debolmente e dinamicamente tipato, OO a prototipi, funzioni di prima classe (ES2015–ES2020).
  - Caricamento script: in fondo al `body` | attributo `defer` | `type="module"` (standard per app a moduli)
- **Scope & Closure:**
  - Ogni `{ ... }` crea uno scope · **Closure:** variabili di uno scope esterno sopravvivono finché una funzione interna le referenzia (liberate dal GC solo quando irraggiungibili)
- **Ciclo UI Vanilla JS (DOM API):**
  - `Trova nodi (DOM)` → `Registra listener (EventTarget)` → `Evento arriva` → `Modifica DOM / classList` → `Browser ri-renderizza`
- **Propagazione Eventi:**
  - `Capturing` (discesa da radice a target, `{capture: true}`) → `Target` → `Bubbling` (risalita fino a radice, default)
- **Event Loop Asincrono (Single-Thread):**
  - Eventi **esogeni** (utente → *listener*) + **endogeni** (rete/DB → *callback*) → coda → eseguiti 1 alla volta (*run-to-completion*)
  - `[INT]` Priorità code: svuota **tutte le microtask** (Promise `.then`) prima del prossimo **task** (`setTimeout`, DOM, rete)
- **Promise & `fetch`:**
  - `Promise<T>`: `pending` → `fulfilled` (`.then`) | `rejected` (`.catch`) · `.finally` sempre eseguito
  - `fetch(url, init)` → `Promise<Response>` → `response.json()` (legge `ReadableStream`) → `Promise<Data>`
  - `async/await`: zucchero sintattico su Promise (`async` ritorna sempre `Promise<T>`)
- **TypeScript & npm:**
  - `.ts` in `src/` → `npx tsc` (usa `tsconfig.json`) → `.js` in `scripts/` (`outDir`) · i tipi scompaiono a runtime
- *(Nota fonti: verificate slide 1–34 del deck Moodle 2026/27: stessi argomenti di Drive senza aggiunte mancanti; fonte: Moodle, `02-TWeb-JavascriptTypescriptTeoria-03-2627-ppt.pdf`, pp. 1–34)*

### 2. 📐 Formule, Complessità & Parametri Chiave

| Area | API / Costrutti Chiave | Comportamento / Dettagli |
|---|---|---|
| **Tipi & Uguaglianza** | `number, string, boolean, object, undefined, null, bigint, symbol` | Usare `===`/`!==` (no coercizione); `const` = riferimento fisso, oggetto mutabile |
| **Array dichiarativi** | `map`, `forEach`, `find`/`findIndex`, `every`, `some`, `reduce(acc, init)` | `slice` (nuovo array) ≠ `splice` (modifica in-place) |
| **DOM Navigazione** | `getElementById`, `getElementsByTagName/ClassName`, `querySelector(All)`, `closest` | `HTMLCollection`/`childNodes` = **live**; `querySelectorAll` = **statica** |
| **DOM Modifica** | `createElement`, `remove`, `insertAdjacentElement/HTML/Text(where, x)`, `classList` | `where`: `beforebegin`, `afterbegin`, `beforeend`, `afterend`; `.contains()` |
| **Eventi** | `addEventListener`, `event.target`, `event.currentTarget`, `stopPropagation`, `preventDefault` | `target` = sorgente; `currentTarget` = nodo con listener |
| **Prototipi & Oggetti** | `Object.create(proto)`, `Object.keys`, `hasOwnProperty`, `preventExtensions/seal/freeze` | Lettura risale `prototype chain`; scrittura fa **overriding** locale |
| **Combinatori Promise** | `Promise.all` (AND), `Promise.any` (OR), `Promise.race` (1ª a finire), `.then` (sequenza) | `any` fallisce con `AggregateError` solo se falliscono tutte |
| **JSON & API** | `JSON.stringify(obj)`, `JSON.parse(str)`, `res.json()` | Input server: **body** (POST), **query string**, **route parametrica** (`:id`) |
| **TypeScript** | `A \| B`, `[T1, T2]`, `(x: T) => U`, `readonly`, `?`, `!`, `interface`, `<T>`, `{[k: string]: T}` | `tsconfig.json`: `target: es2020`, `module: es2015`, `strict: true`, `outDir` |
| **npm** | `npm install [-D] [-g] pkg`, `package.json`, `package-lock.json`, `node_modules` | `-D` = devDependency (es. TS); `node_modules` escluso da Git |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)

- **`for...of` vs `for...in`:** `for...of` itera sui **valori** di un iterabile (array, string, Set, Map); `for...in` itera sui **nomi delle proprietà** (incluse quelle ereditate nella prototype chain).
- **Method (`function`) vs Arrow Function (`=>`) per `this`:**
  - **SE** definisci un metodo di oggetto → usa `function` o sintassi metodo (binding implicito di `this`).
  - **SE** scrivi una callback dentro un metodo → usa **arrow function** (eredita il `this` dello scope lessicale; `bind`/`call`/`apply` non lo cambiano).
- **`Promise.all` vs `any` vs `race` vs catena `.then`:**
  - **SE** servono tutti i risultati in parallelo → `Promise.all`.
  - **SE** basta il primo successo → `Promise.any`.
  - **SE** vince la prima che termina (anche in errore) → `Promise.race`.
  - **SE** l'op 2 dipende dal risultato dell'op 1 → catena `.then` o `await` sequenziali.
- **Object literal vs Classe su `interface` TS:** Object literal deve corrispondere **esattamente** (nessuna proprietà extra); istanza di classe può avere proprietà aggiuntive.

### 4. 💡 Micro-Esempio Ancora

```ts
async function carica(url: string): Promise<Data> {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status}`); // 404/500 non fanno reject!
  return await res.json(); // body è ReadableStream → 2° await obbligatorio
}
```

### 5. ⚠️ Trappole d'Esame & Errori da Evitare

- ⚠️ **`fetch` e 404/500** `[INT]`: `fetch` va in `rejected` **solo per errori di rete**, non per status 404 o 500 → controllare sempre `res.ok`.
- ⚠️ **Ordine di stampa asincrono:** Codice sincrono dopo `fetch(...).then(...)` esegue **sempre prima** dei `.then`; microtask (Promise) eseguono prima di `setTimeout(..., 0)` `[INT]`.
- ⚠️ **Recupero nel `.catch`:** Se `.catch` fa `return val` (senza `throw`), la Promise diventa **fulfilled** e i `.then` successivi vengono eseguiti.
- ⚠️ **Cast TS `as Promise<T>`** `[INT]`: Non effettua controlli a runtime; se il JSON del server ha forma diversa, l'errore emerge dopo.

### 6. 🔗 Collegamenti

- **Prerequisiti:** [01] HTTP e API, [02] HTML e selettori CSS.
- **Si collega a:** [05] React (componenti JS/TS, moduli, stato asincrono), [06] Esercizi (fetch con retry, quiz event loop e Promise).

---

## [04] Bootstrap: interfacce responsive con un framework CSS

> **🎯 Idea Centrale:** Bootstrap (v5.3) è un framework front-end (CSS + JS senza jQuery) che offre griglia responsive mobile-first a 12 colonne, utility e componenti interattivi pronti via classi HTML e attributi `data-bs-*`.

### 1. 🧭 Mappa & Flusso Logico

- **Architettura Bootstrap 5.3:**
  - `bootstrap.min.css` (Reboot, tipografia, container/grid/breakpoint, utility, componenti)
  - `bootstrap.bundle.min.js` (JS puro + **Popper** per posizionamento dropdown/tooltip; attiva `data-bs-*` senza scrivere JS)
  - Installazione: CDN (`<link>` in `head` **prima** del CSS proprio + `<script>` in fondo al `body`) | file locali | `npm install bootstrap` | sorgenti Sass
- **Principio Mobile-First & Breakpoint:**
  - Nessun infisso = da `0px` in su · Infisso (`sm`, `md`, `lg`, `xl`, `xxl`) = da quella larghezza **in su** (`@media (min-width: ...)`)
- **Gerarchia Obbligatoria Griglia (12 colonne, basata su Flexbox):**
  - `.container` (o `-fluid` / `-md`) → `.row` (solo colonne dentro!) → `.col-*` (contenuto dentro le colonne!)
  - Somma colonne > 12 → va a capo automaticamente · `.col` senza numero → divide in parti uguali
- **Personalizzazione (3 livelli crescenti):**
  - `1. CSS custom caricato dopo Bootstrap` → `2. Ridefinizione variabili CSS (--bs-*)` → `3. Ricompilazione sorgenti Sass ($primary, ...)`

### 2. 📐 Formule, Complessità & Parametri Chiave

| Categoria | Classi / Attributi | Valori / Significato |
|---|---|---|
| **Breakpoint** | *(none)*, `sm`, `md`, `lg`, `xl`, `xxl` | `0`, `576`, `768`, `992`, `1200`, `1400` px |
| **Griglia** | `col-{bp}-{1..12}`, `row-cols-{bp}-{n}`, `g-{0..5}`, `offset-*`, `order-*`, `col-auto` | Sotto il cofano: `.row` è `flex-wrap: wrap`; gutter = padding + margine negativo |
| **Spaziature** | `{m\|p}{t\|b\|s\|e\|x\|y}-{bp}-{0..5\|auto}` | `0`→0, `1`→.25rem, `2`→.5rem, `3`→1rem, `4`→1.5rem, `5`→3rem |
| **Display & Flex** | `d-none`, `d-md-block`, `d-flex`, `flex-column`, `justify-content-*`, `align-items-*`, `gap-3` | `d-none d-md-block` = nascosto su mobile, visibile da `md` |
| **Componenti** | `btn btn-primary`, `card` (`card-img-top/body/footer`), `navbar navbar-expand-lg`, `table table-striped`, `form-control/select/check` | Validazione form: `is-valid` / `is-invalid` + `invalid-feedback` |
| **Interattivi JS** | `data-bs-toggle="modal\|collapse\|dropdown"`, `data-bs-target="#id"`, `data-bs-dismiss="modal"` | Alternativa JS: `new bootstrap.Modal('#id').show()` |
| **Dark mode & Icone** | `data-bs-theme="dark"` (su `<html>` o componente), `<i class="bi bi-..."></i>` | Icone = font (ridimensionabili con `fs-*`, colorabili con `text-*`) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)

- **`.container` vs `.container-fluid` vs `.container-md`:** `.container` = max-width a scatti per breakpoint; `.container-fluid` = sempre 100%; `.container-md` = 100% sotto `md`, poi fisso.
- **Bootstrap Grid (Flexbox) vs CSS Grid:**
  - **SE** layout 1D per righe indipendenti e componenti standard → **Bootstrap Grid**.
  - **SE** layout 2D (elementi su più righe/aree nominate) → **CSS Grid** a mano combinato con utility Bootstrap.
- **Personalizzazione leggera vs profonda:**
  - **SE** cambi pochi stili/colori di un componente → **CSS dopo Bootstrap** o **variabili `--bs-*`**.
  - **SE** devi cambiare il tema globale (`$primary` propagato ovunque) → **ricompila Sass**.

### 4. 💡 Micro-Esempio Ancora

```html
<!-- 1 col su smartphone, 2 da md (768px), 4 da lg (992px) -->
<div class="container">
  <div class="row g-3">
    <div class="col-12 col-md-6 col-lg-3"><div class="card h-100">...</div></div>
  </div>
</div>
```

### 5. ⚠️ Trappole d'Esame & Errori da Evitare

- ⚠️ **Meta viewport mancante:** Senza `<meta name="viewport" content="width=device-width, initial-scale=1">`, lo smartphone simula ~980px e le regole responsive **non scattano**.
- ⚠️ **Ordine CSS:** Il proprio foglio `style.css` va caricato **dopo** `bootstrap.min.css`, altrimenti per la cascata vince Bootstrap.
- ⚠️ **Accessibilità non automatica:** Bootstrap gestisce contrasti base, focus tastiera e `visually-hidden`, ma restano a carico dello sviluppatore HTML semantico, `<label>` e `aria-label` su bottoni con sole icone.
- ⚠️ **Subresource Integrity (CDN)** `[INT]`: `integrity="sha384-..."` + `crossorigin="anonymous"` verificano che il file CDN non sia manomesso.

### 6. 🔗 Collegamenti

- **Prerequisiti:** [02] CSS (cascata, flexbox, grid, media query, form HTML).
- **Si collega a:** [05] React (installazione via `npm`), [06] Esercizi (form e card Bootstrap dentro componenti React).

---

## [05] Applicazioni client-side con React

> **🎯 Idea Centrale:** React è una libreria funzionale (non framework) per UI a componenti e SPA basata su MVVM: la vista è funzione pura di `props` e `state`, sincronizzata col DOM reale tramite Re-rendering, Reconciliation (Virtual DOM) e Commit.

### 1. 🧭 Mappa & Flusso Logico

- **Architettura a 3 Strati & 5 Flussi:**
  - `UI (client)` ↔ `Application Business Logic (client o server)` ↔ `Persistenza (server)`
  - Flussi: `1. retrieval + presentation` | `2a. solo UI` | `2b. non persistente (filtro)` | `2c. modifica persistente (UI → logic → DB → rilettura)` | `3. push esterno`
- **Pattern MVVM in React:**
  - `Modello (dati)` ↔ `View-Model (Componente React)` ↔ `View (DOM)`
  - **Property binding:** cambio di `props` o `state` → React riesegue la funzione di rendering
  - **Event binding:** callback (`onClick`, `onChange`) collegate agli elementi JSX
- **Ciclo di Aggiornamento in 3 Fasi (al cambio di `state`):**
  - `1. Re-rendering` (riesegue funzione componente e figli **in memoria**, costruisce nuovi `ReactElement`)
  - → `2. Reconciliation (Virtual DOM)` (diffing tra nuova e vecchia rappresentazione; usa `key` nelle liste)
  - → `3. Commit` (applica al **DOM reale** solo le differenze minime; se 0 diff → DOM intatto)
- **Flusso Dati & Delega (Lifting State Up):**
  - Dati scendono dal genitore al figlio via **props** · Eventi salgono dal figlio al genitore via **callback prop** (`onSelection`, `onAction`)
- **Form Controllati (Binding Bidirezionale):**
  - `state` per ogni input → `value={stateVar}` (property binding) + `onChange={e => setStateVar(e.target.value)}` (event binding)
- **`useEffect` (Effetti Collaterali):**
  - Eseguito **asincronamente a rendering finito** · `cleanup` invocata **prima** di rieseguire l'effetto e **prima** dell'unmount

### 2. 📐 Formule, Complessità & Parametri Chiave

| Costrutto | Sintassi / Regola | Comportamento / Note |
|---|---|---|
| **JSX / TSX** | Una sola radice (`<>...</>`), tag chiusi (`<img/>`), `className`, camelCase | Interpolazione `{expr}` in contenuto, testo o attributo |
| **Props** | `function Comp({ x }: MyProps): ReactElement` | Sola lettura; se cambia una prop → re-render |
| **`useState<T>`** | `const [val, setVal] = useState<T>(init)` | `setVal(nuovo)` o `setVal(prev => ...)`; solo in callback/effetti |
| **`useEffect`** | `useEffect(() => { ...; return cleanup; }, [deps])` | `[]` = solo 1° render; omesso = ogni render; `[a]` = al cambio di `a` |
| **Regola Hook** | Nomi `use*` (`useState`, `useEffect`, `useRef`, `useMemo`, `useContext`) | ⚡ Solo nello **scope principale** del componente (mai in `if`/`for`) |
| **Attributo `key`** | `<li key={item.id}>` | Univoca tra fratelli e **stabile** nel tempo (per Reconciliation) |
| **Form-like** | `Pannello di controllo` · `Modulo` · `Modal dialog` | Delega: continua (pannello), al conferma (modulo), conferma+annulla (modal) |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)

- **Libreria (React) vs Framework (Angular, Vue, Next.js):** React non altera JS/TS e copre solo la UI (router/altri moduli sono librerie esterne); un framework impone una "VM" e gestisce tutto.
- **Business Logic client-side vs server-side:**
  - **SE** app mono-utente molto interattiva (editor) → **prevalentemente client-side** (*serverless*).
  - **SE** app di business multi-utente/sicurezza (banca) → **prevalentemente server-side** (*source of truth*).
- **Show/Hide vs Mount/Unmount:**
  - **SE** appare/scompare spesso e velocemente → **show/hide** (classe CSS, resta nel DOM).
  - **SE** componente pesante usato di rado o dipendente da dati che cambiano → **mount/unmount**.
- **`key={index}` vs `key={item.id}`:** Indice OK solo per liste statiche o che crescono in coda; **SE** la lista si filtra/riordina/cancella → usa **`id` stabile**.

### 4. 💡 Micro-Esempio Ancora

```tsx
useEffect(() => {
  let valid = true;
  fetch(`/api/items/${id}`).then(r => r.json()).then(d => { if (valid) setData(d); });
  return () => { valid = false; }; // evita race condition e setState su smontato
}, [id]); // MAI mettere `data` nelle dipendenze!
```

### 5. ⚠️ Trappole d'Esame & Errori da Evitare

- ⚠️ **Loop infinito di rendering:** Chiamare `setState(...)` direttamente nel corpo del componente o inserire nello array dipendenze di `useEffect` lo stato aggiornato dall'effetto stesso provoca un loop infinito.
- ⚠️ **Variabili locali ≠ State:** Le variabili locali vengono ricreate a ogni esecuzione della funzione di rendering; solo `useState` sopravvive tra un render e l'altro.
- ⚠️ **Re-rendering ≠ riscrittura del DOM:** Il re-rendering ricrea oggetti `ReactElement` in memoria; solo il **Commit** tocca il DOM reale per i nodi effettivamente cambiati.
- ⚠️ **StrictMode in sviluppo:** React esegue ogni `useEffect` **due volte** per far emergere funzioni di cleanup mancanti.
- *(Nota: router solo accennato nel deck React a p. 21; Spring/JPA, sessioni e credenziali coperti nel cap. 07 — fonte: Moodle, `03-TWeb-ReactTeoria-04-2627-ppt.pdf`, p. 21; `04-TWeb-ServerSide-05-2627-ppt.pdf`, pp. 39–102)*

### 6. 🔗 Collegamenti

- **Prerequisiti:** [03] JS/TS (funzioni pure, destructuring, moduli, Promise, `fetch`).
- **Si collega a:** [06] Esercizi (pattern `useEffect` a 3 stati, lifting state up), [07] Spring Boot (back-end REST + CORS per SPA React).

---

## [06] Esercizi pratici: Client-Server, Fetch API, React e Mock Server

> **🎯 Idea Centrale:** Ricettario operativo d'esame per progettare/interrogare API REST (modello `lab-server`), risolvere quiz su HTTP/CSS/Event Loop/TS/React e scrivere funzioni `fetch` e componenti React tipizzati.

### 1. 🧭 Ricettario 1 — Analisi Endpoint REST (`lab-server` Express)

- **Tipo esercizio:** Progettare o leggere route REST e distinguere dove viaggiano gli input (`params`, `query`, `body`).
- **Procedura operativa:**
  1. Identifica risorsa gerarchica → **`req.params`** (es. `GET /books/:id`, `/bookshelf/:owner/collections`).
  2. Identifica filtri opzionali o azioni secondarie → **`req.query`** (es. `?collId=...`, `?action=approve`).
  3. Identifica payload strutturato per creazione/mutazione → **`req.body`** in `POST` (es. `{ issueId, from, to, dueDate }`).
  4. Associa status code coerenti: `200 OK` / `201 Created` / `404 Not Found` / `500`/`501`.
- **Verifica & Trappola:** ⚠️ Controlla sempre se il parametro è nel path (`:id`) o nella query (`?id=`); in `lab-server` non c'è autenticazione a sessione/token (identificazione solo via `:owner`).

### 2. 📐 Ricettario 2 — Fetch Asincrona con `async/await` e Retry Esponenziale (TS)

- **Tipo esercizio:** Scrivere `fetchWithRetry<T>(url, retries, delayMs): Promise<T>` o funzione `fetch` tipizzata.
- **Procedura operativa:**
  1. Dichiara firma generica `async function fetchWithRetry<T>(...): Promise<T>`.
  2. Ciclo `while (attempt <= retries)` con blocco `try { ... } catch (err) { ... }`.
  3. Dentro `try`: `const res = await fetch(url)` → controlla `if (!res.ok) throw new Error(...)` → `return (await res.json()) as T`.
  4. Dentro `catch`: se `attempt === retries` fai `throw err`; altrimenti incrementa `attempt`, attendi `await new Promise(r => setTimeout(r, currentDelay))`, poi `currentDelay *= 2`.
- **Verifica & Trappola:** ⚠️ Senza `if (!res.ok) throw ...`, un `404` o `500` **non** entra nel `catch` e non attiva il retry!

### 3. ⚖️ Ricettario 3 — Componente React con `fetch`, 3 Stati e Lifting State Up

- **Tipo esercizio:** Costruire schermata filtrabile (padre `BookshelfView` + figlio controllato `CollectionFilter`).
- **Procedura operativa:**
  1. **Figlio controllato (`CollectionFilter`):** riceve `{ collections, selectedId, onSelectCollection }` via props; `<select value={selectedId} onChange={e => onSelectCollection(e.target.value)}>` con `<option key={c.id} value={c.id}>`.
  2. **Padre (`BookshelfView`):** tiene gli stati `selectedColl`, `books`, `loading`, `error` (lifting state up).
  3. **`useEffect` con dipendenze `[owner, selectedColl]`:** dichiara `let active = true`, resetta `loading=true` ed `error=null`, lancia `fetch` (usando `encodeURIComponent(selectedColl)`), aggiorna stato solo `if (active)`, restituisce `() => { active = false; }`.
  4. **Rendering condizionale:** mostra spinner se `loading`, `alert-danger` se `error`, lista con `key={b.issueId}` se pronto.
- **Verifica & Trappola:** ⚠️ Non dimenticare `return () => { active = false; }` (evita race condition se l'utente cambia filtro velocemente) e `key` stabile sugli `<option>` e `<li>`.

### 4. 💡 Ricettario 4 — Quiz Rapidi ad Alta Frequenza `[STIMA]`

- **Box Model (`border-box`):** `width` dichiarata include `content + 2*padding + 2*border`.
  - Formula: `content = width - 2*padding - 2*border` · `spazio totale = width + 2*margin`.
  - Esempio: `width:300, pad:20, border:5, margin:15` → content = `250px`, totale = `330px`.
- **Ordine Event Loop:** `1. Codice sincrono` → `2. Microtask Queue (Promise.then)` → `3. Macrotask Queue (setTimeout)`.
  - Esempio: `log(1); setTimeout(log(2),0); Promise.resolve().then(log(3)); log(4)` → **`1, 4, 3, 2`**.
- **TS `interface` vs `type`:** `interface` supporta **declaration merging** (più dichiarazioni si fondono); `type` no (errore di duplicato). Entrambi esistono solo a compile-time.
- **Hook dentro `if`:** Viola la 1ª regola degli Hook → React usa l'ordine sequenziale delle chiamate per indicizzare lo stato interno → errore a runtime.

### 5. ⚠️ Trappole d'Esame & Checklist Finale

- ⚠️ **HTTP Idempotenza:** `GET` = safe + idempotente; `DELETE`/`PUT` = idempotenti ma non safe; `POST` = né safe né idempotente.
- ⚠️ **`fetch` + URL dinamica:** Usare `encodeURIComponent(...)` per valori inseriti in query string.
- ⚠️ **Hook condizionali:** Mai chiamare `useState`/`useEffect` dopo un `return` anticipato o dentro un `if`.

### 6. 🔗 Collegamenti

- **Prerequisiti:** [01] HTTP/REST, [02] Box Model, [03] Event Loop/Promise/TS, [04] Bootstrap, [05] React Hooks.
- **Si collega a:** [07] Spring Boot (costruzione del vero backend Java con PostgreSQL al posto del mock Express).

---

## [07] Sviluppo server-side con Spring Boot

> **🎯 Idea Centrale:** Spring Boot semplifica lo sviluppo back-end Java (REST API + persistenza ORM/JPA + sicurezza) grazie a IoC/Dependency Injection, auto-configurazione, starter Maven e Tomcat embedded.

### 1. 🧭 Mappa & Flusso Logico

- **Server HTTP, Concorrenza & Funzioni:**
  - Concorrenza: **Single-thread event loop** (Nginx, Node.js: I/O asincrono) vs **Multi-thread** (Apache, Tomcat: 1 thread/richiesta)
  - Funzioni Web Server: file statici/dinamici, logging, **Virtual Hosting** (header `Host`), caching, throttling, **Rewrite Engine** (essenziale per SPA React)
- **Flusso Richiesta nel Server & Spring Boot:**
  - `Richiesta HTTP` → `FilterChain (@Component @Order)` → `DispatcherServlet (Tomcat embedded)` → `@RestController` → `@Service (@Transactional)` → `@Repository (JpaRepository)` → `Hibernate/JDBC` → `PostgreSQL`
- **IoC & Dependency Injection (DI):**
  - IoC Container crea all'avvio i **Bean** (singleton; vietate dipendenze circolari) e li inietta via **costruttore**
- **Ciclo di Vita Entità JPA & Transazioni:**
  - `new` → `repo.save()` (`persist` se senza Id, `merge` se con Id) → **managed** (sincronizzata col DB) → fine transazione → **detached** → `repo.delete()` → **removed**
- **Autenticazione Didattica con Sessione & Filtri:**
  - `POST /login` → salva utente in `HttpSession` (cookie `HttpOnly`/`Secure`) → `Filter` controlla attributo in sessione su tutte le altre route (`401` se assente) → `/logout` chiama `session.invalidate()`

### 2. 📐 Formule, Complessità & Parametri Chiave

| Area | Annotazioni / API | Ruolo / Dettagli |
|---|---|---|
| **Bootstrap & Bean** | `@SpringBootApplication`, `@Component`, `@Configuration`, `@Bean` | `SpringApplication.run(...)` avvia Tomcat embedded |
| **Controller REST** | `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping` | Ritorna `ResponseEntity<T>` (serializzato in JSON dai **getter pubblici**) |
| **Input HTTP** | `@RequestParam` (query), `@PathVariable` (route), `@RequestBody` (JSON), `@RequestHeader` | Mappano direttamente l'HTTPRequest ai parametri Java |
| **Service & Repo** | `@Service`, `@Transactional`, `@Repository`, `JpaRepository<E, Id>` | CRUD built-in: `save`, `findAll`, `findById`, `deleteById` |
| **JPA Entity** | `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column(nullable, unique)` | **Costruttore di default obbligatorio** |
| **Relazioni JPA** | `@ManyToOne`, `@OneToMany(mappedBy="...")`, `@ManyToMany` (usa `Set`, `@JoinColumn` su owner) | Query derivate dal nome: `findByAuthorAndTitleContains...` |
| **Config PostgreSQL** | `spring.datasource.url`, `username`, `password`, `spring.jpa.hibernate.ddl-auto`, `show-sql` | `ddl-auto=create` ricrea lo schema a ogni avvio! |
| **CORS & Sessione** | `@CrossOrigin(origins="http://localhost:5173", allowCredentials="true")` | Client: `fetch(url, { credentials: "include" })`; `HttpSession` (`get/setAttribute`, `invalidate`) |
| **Filtri** | `@Component`, `@Order(N)`, `implements Filter`, `doFilter(req, res, chain)` | Prosegue: `chain.doFilter(req, res)` · Blocca: `res.sendError(401/403)` |

### 3. ⚖️ Bivi Decisionali & Confronti (X vs Y)

- **Web Container vs Embedded Server:** Nel modello classico Tomcat contiene l'app (Servlet/JSP); in Spring Boot / Node.js è **l'app che contiene il server embedded** (eseguibile standalone).
- **Entity JPA vs DTO (Data Transfer Object):**
  - **SE** devi esporre dati al front-end → usa **DTO** (convertiti via `DTOMapper` nel Controller) per nascondere campi sensibili (password), evitare grafi ciclici/profondi o aggregare entità.
- **`@Transactional` sul Service vs solo Repository:**
  - **SE** un'operazione coinvolge più query/salvataggi → metti **`@Transactional` sul `@Service`** (tutto atomico: commit o rollback unico); altrimenti ogni chiamata al repository è una transazione separata.
- **`@CrossOrigin` con vs senza credenziali:**
  - **SE** non usi cookie/sessione → basta `@CrossOrigin`.
  - **SE** usi cookie di sessione → client `{ credentials: "include" }` + server `origins = "http://localhost:5173"` + `allowCredentials = "true"`.

### 4. 💡 Micro-Esempio Ancora

```java
@RestController @RequestMapping("/api/libri")
@CrossOrigin(origins = "http://localhost:5173", allowCredentials = "true")
public class LibroController {
  private final LibroService service;
  public LibroController(LibroService service) { this.service = service; } // DI
  @GetMapping("/{id}")
  public ResponseEntity<LibroDTO> get(@PathVariable Long id) {
    return service.find(id).map(ResponseEntity::ok).orElse(ResponseEntity.notFound().build());
  }
}
```

### 5. ⚠️ Trappole d'Esame & Errori da Evitare

- ⚠️ **Wildcard `*` con credenziali CORS:** È **vietato** usare `origins = "*"` insieme a `allowCredentials = "true"` → il browser blocca la risposta.
- ⚠️ **`ddl-auto=create`:** Ricrea le tabelle da zero a ogni riavvio di Spring Boot, **cancellando tutti i dati** nel DB.
- ⚠️ **Getter pubblici per JSON:** Spring serializza in JSON tramite i **getter pubblici**; senza getter il JSON risultante è vuoto (`{}`).
- ⚠️ **Dipendenze circolari & Costruttore JPA:** I Bean non possono avere dipendenze circolari; ogni `@Entity` JPA deve avere un costruttore senza argomenti.

### 6. 🔗 Collegamenti

- **Prerequisiti:** [01] HTTP, porte, CORS, architettura a strati; [03] JSON e API server-side; [05] React SPA.
- **Si collega a:** [06] Esercizi (confronto tra mock Express e back-end reale Spring Boot).


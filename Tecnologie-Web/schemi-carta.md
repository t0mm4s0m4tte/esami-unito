# Schemi da Carta — Tecnologie Web

**Formato:** 1 capitolo = 1 scheda A4 da ricopiare su carta.
**Simboli:** `──▶` flusso / conseguenza | `≠` differenza critica | `⚡` punto chiave d'esame

## Indice

1. [01 — Architettura Web, HTTP, URL e Full Stack](#01-architettura-web-http-url-e-full-stack)
2. [02 — Client-Side Base: HTML e CSS](#02-client-side-base-html-e-css)
3. [03 — JavaScript, DOM, Event Loop, Promise e TypeScript](#03-javascript-dom-event-loop-promise-e-typescript)
4. [04 — Bootstrap 5.3 e Interfacce Responsive](#04-bootstrap-53-e-interfacce-responsive)
5. [05 — React: Componenti, MVVM, Virtual DOM e Hook](#05-react-componenti-mvvm-virtual-dom-e-hook)
6. [06 — Ricettario Operativo d'Esame (REST, Fetch, React, Quiz)](#06-ricettario-operativo-desame-rest-fetch-react-quiz)
7. [07 — Sviluppo Server-Side con Spring Boot](#07-sviluppo-server-side-con-spring-boot)

---

## 01 — Architettura Web, HTTP, URL e Full Stack

> **Tesi:** Il Web è un sistema client/server su HTTP/TCP/IP che usa URL e DNS per scambiare risorse statiche o dinamiche tra UI (client) e dati/API (server).

### 1. Mappa visiva

```text
URL: protocol://hostname[:port]/path[?querystring][#fragment]
     └── hostname ──▶ DNS (IP) | port (servizio: 80/443) | path (risorsa/API)

TRANSAZIONE HTTP
└── URL ──▶ DNS ──▶ Richiesta HTTP (IP:porta) ──▶ Web Server valuta path
    ──▶ Statica (file) / Dinamica (calcolo) / 404 ──▶ Risposta HTTP ──▶ Browser renderizza

CICLO BROWSER (Single-Thread)
└── Riceve HTML ──▶ Scarica CSS/JS/img ──▶ Rendering ──▶ Esegue JS ──▶ Attende eventi
    ──▶ HTTP non bloccante ──▶ Callback di rete ──▶ Aggiorna DOM ──▶ Ri-rendering parziale

FULL STACK & STRATI
└── Browser (React/Vite :5173) ──▶ HTTP ──▶ Tomcat (:8080) ──▶ Spring (Controller→Service→DB) ──▶ JSON
```

### 2. Riferimenti HTTP & Porte

| Elemento | Sintassi / Valori | Note |
|---|---|---|
| **Start line req/res** | `METODO PATH HTTP/1.1` · `HTTP/1.1 CODE TEXT` | GET (no body), POST (con body) |
| **Header chiave** | `Accept`, `Content-Type`, `Content-Length` | MIME: `text/html`, `application/json` |
| **Status code** | `200/201` (OK) · `301/302` (redir) · `400/401/403/404` · `500` | 2xx ok, 4xx client, 5xx server |
| **Metodi HTTP ⚡** | Safe: `GET, HEAD, OPTIONS` · Idempotenti: Safe + `PUT, DELETE` | `POST` né safe né idempotente |
| **Porte comuni** | `80` HTTP · `443` HTTPS · `5432` Postgres · `5173` Vite · `8080` Tomcat | Dev front/back su porte diverse → CORS |

### 3. Confronti & Trappole d'esame

- **Web Server ≠ Web Service:** il Web Server parla HTTP (Nginx, Tomcat); il Web Service è la logica API esposta tramite esso.
- **Front-end/Back-end ≠ Client-side/Server-side:** i primi sono logici (UI vs persistenza), i secondi implementativi (browser vs server).
- **CORS:** un'origine è `protocollo + host + porta` (`:5173 ≠ :8080`). La Same-Origin Policy blocca la *lettura* in JS (non su `curl`) e si risolve **lato server** con `Access-Control-Allow-Origin`.
- **401 ≠ 403:** `401` = non autenticato; `403` = autenticato ma non autorizzato.

---

## 02 — Client-Side Base: HTML e CSS

> **Tesi:** HTML definisce la struttura semantica del documento, CSS ne controlla stile e layout; insieme inizializzano vista e DOM dentro la sandbox isolata della scheda browser.

### 1. Mappa visiva

```text
BROWSER SANDBOX
└── HTML + CSS ──▶ Vista + DOM (albero in memoria) | Ricarica pagina ──▶ distrugge DOM

HTML (Markup ≠ Programmazione)
├── Struttura : <!DOCTYPE html> ──▶ <head> (meta) + <body> (visibile)
├── Tag chiave: DIV, SECTION, ARTICLE, NAV, HEADER (≠ HEAD), FOOTER · attributi data-*
└── Form      : action (URL) + method (GET in query string | POST in body) + name su ogni input

CSS (Selettore + Dichiarazioni)
├── Conflitti ⚡: 1. !important ──▶ 2. Specificità (ID-CLASSE-TIPO) ──▶ 3. Cascata (vince l'ultima)
├── Ereditarietà: Sì testo (color, font-*) | No box (margin, padding, border, width)
└── Layout      : flow (testo) · flex (1D riga/colonna) · grid (2D righe+colonne) · none (nascosto)
```

### 2. Costrutti HTML & CSS chiave

| Area | Sintassi / Proprietà | Regola |
|---|---|---|
| **Selettori** | `tag`, `.classe`, `#id`, `[attr="v"]`, `:hover` | Senza spazio = AND (`div.ok`); virgola = OR |
| **Combinatori** | spazio (discendente), `>` (figlio), `+` (fratello succ.), `~` (fratelli) | `S comb A` seleziona sempre `A` |
| **Specificità ⚡** | Tripla `ID - CLASSE - TIPO` | Confronto sx→dx (`1-0-0 > 0-99-0`); `*` = `0` |
| **Flexbox** | `flex-direction`, `justify-content` (princ.), `align-items` (trasv.), `flex-wrap` | Ignora `display-outside` dei figli |
| **CSS Grid** | `grid-template-columns: repeat(3, 1fr)`, `span N` | `fr` = frazione proporzionale |

### 3. Trappole d'esame

- **Block dentro Inline:** vietato mettere un elemento `block` dentro un `inline`.
- **Input senza `name`:** in un `<form>`, un campo senza `name` non viene inviato; `placeholder` non è un valore.
- **`IMG` width/height:** cambiano solo la resa visiva, non riducono i byte scaricati.
- **Specificità:** 1 ID batte qualsiasi numero di classi; stile inline batte ogni selettore (tranne `!important`).

---

## 03 — JavaScript, DOM, Event Loop, Promise e TypeScript

> **Tesi:** JS manipola il DOM su un event loop single-thread asincrono (eventi, Promise, `fetch`); TypeScript aggiunge tipi statici che scompaiono a runtime.

### 1. Mappa visiva

```text
JS & EVENT LOOP (Single-Thread, Run-to-Completion)
├── Closure     : Variabili di scope esterno sopravvivono finché referenziate da funzione interna
├── Eventi DOM  : Capturing (radice→target) ──▶ Target ──▶ Bubbling (target→radice, default)
└── Priorità ⚡ : 1. Codice sincrono ──▶ 2. Microtask (Promise .then) ──▶ 3. Macrotask (setTimeout, DOM)

PROMISE & FETCH
├── Stati       : pending ──▶ fulfilled (.then) | rejected (.catch) · .finally sempre
├── Combinatori : Promise.all (AND) · Promise.any (OR) · Promise.race (1ª a finire)
└── fetch(url)  : Promise<Response> ──▶ controlla res.ok! ──▶ res.json() ──▶ Promise<Data>

TYPESCRIPT & NPM
└── src/*.ts ──▶ npx tsc (tsconfig.json: strict, target, outDir) ──▶ scripts/*.js (tipi rimossi)
```

### 2. API & Confronti chiave

| Area | Costrutto | Differenza / Regola |
|---|---|---|
| **Uguaglianza & `const`** | `===` / `!==`, `const` | No coercizione; `const` blocca il riferimento, non l'oggetto |
| **Array** | `map`, `filter`, `reduce`, `slice` vs `splice` | `slice` = nuovo array; `splice` = muta in-place |
| **DOM** | `querySelectorAll` vs `getElementsByClassName` | `querySelectorAll` = statica; `HTMLCollection` = live |
| **Eventi** | `event.target` vs `event.currentTarget` | `target` = sorgente; `currentTarget` = nodo con listener |
| **Cicli** | `for...of` vs `for...in` | `of` = valori iterabile; `in` = nomi proprietà (anche ereditate) |
| **`this`** | `function` vs Arrow `=>` | Metodo oggetto → `function`; callback interna → `=>` (lessicale) |

### 3. Trappole d'esame

- **`fetch` su 404/500:** `fetch` va in `rejected` **solo per errori di rete**, mai per 404/500 → controlla sempre `if (!res.ok) throw ...`.
- **Ordine asincrono:** `sync` → `Promise.then` (microtask) → `setTimeout(..., 0)` (macrotask).
- **Recupero nel `.catch`:** se `.catch` fa `return val` senza `throw`, la catena torna `fulfilled` e i `.then` dopo girano.
- **Cast TS `as T`:** nessun controllo a runtime; se il JSON del server ha forma diversa, esplode dopo.

---

## 04 — Bootstrap 5.3 e Interfacce Responsive

> **Tesi:** Bootstrap 5.3 (CSS + JS senza jQuery) offre griglia mobile-first a 12 colonne su Flexbox, utility e componenti interattivi via attributi `data-bs-*`.

### 1. Mappa visiva

```text
STRUTTURA GRIGLIA (Mobile-First: infisso = "da quella larghezza in su")
└── .container (-fluid / -md) ──▶ .row (solo colonne!) ──▶ .col-{bp}-{1..12} (contenuto!)
    └── Somma > 12 va a capo · .col senza numero divide in parti uguali

PERSONALIZZAZIONE (3 livelli crescenti)
└── 1. CSS custom dopo Bootstrap ──▶ 2. Variabili CSS (--bs-*) ──▶ 3. Ricompilazione Sass ($primary)
```

### 2. Breakpoint, Utility & Componenti

| Categoria | Classi / Attributi | Valori |
|---|---|---|
| **Breakpoint** | *(none)*, `sm`, `md`, `lg`, `xl`, `xxl` | `0`, `576`, `768`, `992`, `1200`, `1400` px |
| **Spaziature** | `{m\|p}{t\|b\|s\|e\|x\|y}-{bp}-{0..5\|auto}` | `0`→0, `1`→.25rem, `2`→.5rem, `3`→1rem, `4`→1.5rem, `5`→3rem |
| **Display/Flex** | `d-none d-md-block`, `d-flex`, `justify-content-*`, `gap-3` | Nascosto su mobile, visibile da `md` |
| **Interattivi JS** | `data-bs-toggle="modal\|collapse\|dropdown"`, `data-bs-target="#id"` | Attivati da `bootstrap.bundle.min.js` (include Popper) |

### 3. Trappole d'esame

- **Meta viewport mancante:** senza `<meta name="viewport" content="width=device-width, initial-scale=1">`, lo smartphone simula ~980px e i breakpoint non scattano.
- **Ordine CSS:** il tuo `style.css` va caricato **dopo** `bootstrap.min.css` (altrimenti vince Bootstrap per cascata).
- **Accessibilità:** Bootstrap non rende accessibile la pagina da solo → servono HTML semantico, `<label>` e `aria-label` su bottoni-icona.

---

## 05 — React: Componenti, MVVM, Virtual DOM e Hook

> **Tesi:** React è una libreria funzionale per UI a componenti (MVVM): la vista è funzione pura di `props` e `state`, aggiornata tramite Re-rendering, Reconciliation e Commit.

### 1. Mappa visiva

```text
CICLO DI AGGIORNAMENTO (al cambio di props o state) ⚡
└── 1. Re-rendering (riesegue funzione in memoria ──▶ nuovi ReactElement)
    ──▶ 2. Reconciliation (diffing Virtual DOM usando le `key`)
    ──▶ 3. Commit (aggiorna nel DOM reale SOLO le differenze minime)

FLUSSO DATI (Lifting State Up)
├── Dati   : Padre ──(props, sola lettura)──▶ Figlio
└── Eventi : Figlio ──(callback prop: onSelect)──▶ Padre (aggiorna state)

FORM CONTROLLATO & useEffect
├── Input     : value={state} + onChange={e => setState(e.target.value)}
└── useEffect : gira asincrono DOPO il render · cleanup gira prima del prossimo effetto e dell'unmount
```

### 2. Hook & Regole chiave

| Costrutto | Sintassi | Regola |
|---|---|---|
| **JSX / TSX** | 1 sola radice (`<>...</>`), `className`, `{expr}` | Tag sempre chiusi (`<img/>`) |
| **`useState<T>`** | `const [v, setV] = useState<T>(init)` | Aggiorna solo in callback/effetti; `setV(prev => ...)` |
| **`useEffect`** | `useEffect(() => { ...; return cleanup; }, [deps])` | `[]` = 1° render; omesso = ogni render; `[a]` = al cambio di `a` |
| **Regola Hook ⚡** | Solo nello **scope principale** del componente | Mai dentro `if`, `for` o dopo `return` anticipato |
| **`key`** | `<li key={item.id}>` | Univoca e stabile (usa `index` solo su liste statiche) |

### 3. Trappole d'esame

- **Loop infinito:** chiamare `setState` nel corpo del componente o mettere nelle dipendenze di `useEffect` lo stato che l'effetto stesso aggiorna.
- **Variabili locali ≠ State:** le variabili locali si azzerano a ogni render; solo `useState` sopravvive.
- **Re-rendering ≠ riscrittura DOM:** il re-render è in memoria; il DOM reale cambia solo al Commit se c'è un diff.
- **StrictMode:** in dev esegue `useEffect` due volte per far emergere cleanup mancanti (es. `let valid = true; ... return () => { valid = false; }`).

---

## 06 — Ricettario Operativo d'Esame (REST, Fetch, React, Quiz)

> **Uso:** 4 procedure pronte per gli esercizi scritti più frequenti.

### 1. Endpoint REST (`params` vs `query` vs `body`)

```text
Risorsa gerarchica (/books/:id)   ──▶ req.params
Filtri / azioni (?collId=...)     ──▶ req.query  (usa encodeURIComponent sul client!)
Payload creazione/mutazione POST  ──▶ req.body   (JSON)
```

### 2. `fetchWithRetry<T>` in TypeScript

```ts
async function fetchWithRetry<T>(url: string, retries: number, delay: number): Promise<T> {
  let attempt = 0;
  while (attempt <= retries) {
    try {
      const res = await fetch(url);
      if (!res.ok) throw new Error(`HTTP ${res.status}`); // senza questo, 404/500 non fanno retry!
      return (await res.json()) as T;
    } catch (err) {
      if (attempt === retries) throw err;
      attempt++;
      await new Promise(r => setTimeout(r, delay));
      delay *= 2;
    }
  }
  throw new Error("Unreachable");
}
```

### 3. Componente React con `fetch` + 3 stati + Lifting State Up

1. **Figlio controllato:** riceve `{ items, selectedId, onSelect }` via props → `<select value={selectedId} onChange={e => onSelect(e.target.value)}>`.
2. **Padre:** tiene `selected`, `data`, `loading`, `error`.
3. **`useEffect([selected])`:** `let active = true` → reset `loading/error` → `fetch` → aggiorna stato solo `if (active)` → `return () => { active = false; }`.

### 4. Quiz rapidi ad alta frequenza

- **Box Model (`border-box`):** `content = width - 2*padding - 2*border`; `totale = width + 2*margin`.
- **Event Loop:** `log(1); setTimeout(log(2),0); Promise.resolve().then(log(3)); log(4)` → **`1, 4, 3, 2`**.
- **TS `interface` vs `type`:** `interface` supporta *declaration merging*; `type` no. Entrambi solo a compile-time.

---

## 07 — Sviluppo Server-Side con Spring Boot

> **Tesi:** Spring Boot realizza back-end Java (REST + JPA/PostgreSQL + sicurezza) tramite IoC/Dependency Injection, auto-configurazione e Tomcat embedded.

### 1. Mappa visiva

```text
FLUSSO RICHIESTA SPRING BOOT
└── HTTP ──▶ FilterChain (@Order) ──▶ DispatcherServlet (Tomcat embedded)
    ──▶ @RestController ──▶ @Service (@Transactional) ──▶ @Repository (JpaRepository) ──▶ PostgreSQL

CICLO DI VITA ENTITÀ JPA
└── new ──▶ repo.save() (persist/merge) ──▶ managed ──▶ fine transazione ──▶ detached ──▶ delete() ──▶ removed

AUTENTICAZIONE CON SESSIONE & FILTRI
└── POST /login ──▶ salva utente in HttpSession (cookie HttpOnly/Secure)
    ──▶ Filter verifica sessione su ogni route (401 se assente) ──▶ /logout: session.invalidate()
```

### 2. Annotazioni & API chiave

| Area | Annotazioni | Ruolo |
|---|---|---|
| **IoC / Bean** | `@SpringBootApplication`, `@Component`, `@Bean` | Singleton iniettati via **costruttore** |
| **Controller** | `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping` | Ritorna `ResponseEntity<T>` (JSON dai **getter pubblici**) |
| **Input HTTP** | `@PathVariable`, `@RequestParam`, `@RequestBody`, `@RequestHeader` | Mappano path, query, JSON, header |
| **Service/Repo** | `@Service`, `@Transactional`, `@Repository`, `JpaRepository<E, Id>` | `save`, `findAll`, `findById`, `deleteById` |
| **JPA Entity** | `@Entity`, `@Id`, `@GeneratedValue`, `@ManyToOne`, `@OneToMany(mappedBy=...)` | Costruttore di default obbligatorio |
| **CORS** | `@CrossOrigin(origins="http://localhost:5173", allowCredentials="true")` | Client: `fetch(url, { credentials: "include" })` |

### 3. Bivi & Trappole d'esame

- **Entity vs DTO:** esponi sempre **DTO** (mai Entity dirette) per nascondere password ed evitare grafi ciclici.
- **`@Transactional` sul `@Service`:** rende atomiche più query/salvataggi (commit o rollback unico).
- **Wildcard CORS vietata con credenziali:** `origins = "*"` + `allowCredentials = "true"` viene bloccato dal browser.
- **`ddl-auto=create`:** cancella e ricrea le tabelle a ogni riavvio.
- **Getter pubblici obbligatori:** senza getter pubblici, la serializzazione JSON produce `{}`.


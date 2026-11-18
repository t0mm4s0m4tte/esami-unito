# 06 - Esercizi pratici: Client-Server, Fetch API, React e Mock Server

Fonte: `lab-server.zip` (sezione 12 Moodle, mini-server Express di laboratorio) e lucidi ufficiali del corso (HTTP, DOM, JS/TS asincrono, React).

Questo file integra la dimensione applicativa pratica del corso:
1. **Anatomia del mini-server (`lab-server/index.js`)**: studio di un backend RESTful in Node.js/Express con persistenza in memoria, gestione degli status code e parsing dei parametri;
2. **Integrazione Client-Server**: pattern di chiamata asincrona con `fetch`, `async`/`await`, gestione degli errori e parsing JSON;
3. **Batteria di Quiz a Risposta Multipla e Domande Aperte di Codice `[STIMA]`**: simulazione dello scritto su HTTP, HTML/CSS, JS/TS/Promise e React (`useState`, `useEffect`, lifting state up).

Teoria di riferimento:
- [01 - Applicazioni Web e Protocollo HTTP](01-applicazioni-web-http.md) (metodi, header, codici di stato, REST);
- [02 - HTML e CSS](02-html-css.md) (semantica, form, box model, Flexbox/Grid);
- [03 - JavaScript, DOM e TypeScript](03-javascript-dom-typescript.md) (event loop, closure, Promise, fetch, async/await, interfacce TS);
- [04 - Bootstrap](04-bootstrap.md) (grid system e componenti);
- [05 - React](05-react.md) (JSX, componenti funzionali, props, useState, useEffect, controlled components).

> **Lacuna nota del materiale didattico (NON colmare a memoria)**: Mancano su Moodle le slide ufficiali su React Router, Spring Boot, Spring Data JPA, gestione Sessioni e Credenziali lato server. L'analisi del server è circoscritta all'implementazione reale presente in `lab-server/index.js`.

---

## Mappa del capitolo

- [1. Anatomia di lab-server (Node.js & Express)](#1-anatomia-di-lab-server-nodejs--express)
- [2. Integrazione lato client: Fetch API e React Hooks](#2-integrazione-lato-client-fetch-api-e-react-hooks)
- [3. Quiz a risposta multipla stile esame [STIMA]](#3-quiz-a-risposta-multipla-stile-esame-stima)
- [4. Esercizi di scrittura codice JS/TS e React [STIMA]](#4-esercizi-di-scrittura-codice-jsts-e-react-stima)
- [5. Soluzioni strutturate](#5-soluzioni-strutturate)
- [Esercizi svolti collegati](#esercizi-svolti-collegati)

---

## 1. Anatomia di lab-server (Node.js & Express)

Il backend fornito nel file `lab-server.zip` implementa un'API REST essenziale per la gestione di una libreria condivisa (*LendABook*), operando su porta 3000 con dati mantenuti in memoria.

### I modelli dati interni
1. **Catalogo Libri (`bookCatalogue`)**: elenco statico di oggetti libro contenenti `{ id, cover, title, author }`;
2. **Scaffale Utente (`Bookshelf`)**: classe associata a un utente (`owner`) che gestisce:
   - `books`: dizionario indicizzato per `issueId` con stato `{ issueId, status: "own" | "lent" | "borrowed", dueDate?, counterpart? }`;
   - `collections`: raggruppamenti personalizzati di volumi `{ id: "<owner>-<n>", name, books: [issueId, ...] }`;
3. **Gestore Prestiti (`theRequestManager`)**: gestisce lo stato di avanzamento delle richieste di prestito tra utenti (richiesta, approvazione, rifiuto).

### Tabella degli endpoint REST esposti

| Metodo | Path | Parametri | Status Code | Descrizione |
|---|---|---|---|---|
| `GET` | `/books/:id` | `req.params.id` (intero) | `200 OK` / `404 Not Found` | Ricerca libro per ID catalogo |
| `GET` | `/issues/:id` | `req.params.id` (stringa) | `200 OK` / `404 Not Found` | Ricerca copia per ID emissione |
| `GET` | `/bookshelf/:owner/collections` | `req.params.owner` | `200 OK` / `404 Not Found` | Restituisce l'elenco collezioni dell'utente |
| `POST` | `/bookshelf/:owner/collections` | `req.params.owner`, `req.body.name` | `200 OK` / `404 Not Found` | Crea una nuova collezione vuota |
| `GET` | `/bookshelf/:owner/books` | `req.params.owner`, `req.query.collId` | `200 OK` / `404 Not Found` | Restituisce i libri dello scaffale (filtrabili per collection) |
| `GET` | `/requests/loan` | `req.query.owner` | `200 OK` | Restituisce le richieste di prestito dell'utente |
| `GET` | `/requests/loan/:reqid` | `req.params.reqid`, `req.query.action` | `200 OK` | Approva (`action=approve`) o rifiuta (`action=reject`) il prestito |
| `POST` | `/requests/loan` | `req.body: { issueId, from, to, dueDate }` | `200 OK` / `501 Internal error` | Sottomette una nuova richiesta di prestito |

### Caratteristiche architetturali degne di nota
- **Uso combinato di `params`, `query` e `body`**:
  - `req.params`: per identificare le risorse nella gerarchia URI (`/bookshelf/:owner/collections`);
  - `req.query`: per filtrare o specificare azioni secondarie (`?collId=...`, `?action=approve`);
  - `req.body`: per il payload JSON nelle chiamate mutative `POST`.
- **Assenza di autenticazione a sessione/token**: il server identifica l'utente esclusivamente tramite il parametro URI `:owner` (modello stateless semplificato per laboratorio).

---

## 2. Integrazione lato client: Fetch API e React Hooks

Come interfacciarsi a questo backend da un'applicazione React senza bloccare il rendering e gestendo gli stati di caricamento ed errore.

### Pattern canonico con `fetch` e `async`/`await`
```typescript
interface Book {
  id: number;
  title: string;
  author: string;
  cover: string;
}

async function fetchBook(id: number): Promise<Book> {
  const response = await fetch(`http://localhost:3000/books/${id}`);
  if (!response.ok) {
    if (response.status === 404) {
      throw new Error(`Libro con ID ${id} non trovato`);
    }
    throw new Error(`Errore HTTP: ${response.status} ${response.statusText}`);
  }
  const data: Book = await response.json();
  return data;
}
```

### Pattern in React con `useEffect` e gestione a 3 stati
```tsx
import React, { useState, useEffect } from 'react';

export function BookDetail({ bookId }: { bookId: number }) {
  const [book, setBook] = useState<Book | null>(null);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let isMounted = true;
    setLoading(true);
    setError(null);

    fetchBook(bookId)
      .then((data) => {
        if (isMounted) {
          setBook(data);
          setLoading(false);
        }
      })
      .catch((err: Error) => {
        if (isMounted) {
          setError(err.message);
          setLoading(false);
        }
      });

    return () => {
      isMounted = false; // Cleanup per evitare aggiornamenti di stato su componente smontato
    };
  }, [bookId]); // Riesegue l'effetto se cambia bookId

  if (loading) return <div>Caricamento in corso...</div>;
  if (error) return <div className="alert alert-danger">{error}</div>;
  if (!book) return <div>Nessun dato disponibile</div>;

  return (
    <div className="card">
      <img src={book.cover} className="card-img-top" alt={book.title} />
      <div className="card-body">
        <h5 className="card-title">{book.title}</h5>
        <p className="card-text">{book.author}</p>
      </div>
    </div>
  );
}
```

---

## 3. Quiz a risposta multipla stile esame [STIMA]

### Domanda 1 (HTTP & REST)
Teoria: [01-applicazioni-web-http.md](01-applicazioni-web-http.md).

Quale delle seguenti affermazioni riguardo all'idempotenza e alla sicurezza dei metodi HTTP è corretta?
- A) `POST` è idempotente ma non sicuro, `PUT` non è né idempotente né sicuro.
- B) `GET` è sicuro e idempotente; `DELETE` è idempotente ma non sicuro; `POST` non è né sicuro né idempotente.
- C) `PUT` e `POST` sono entrambi metodi sicuri in quanto modificano solo risorse esistenti.
- D) `PATCH` è sempre idempotente per definizione dello standard RFC 5789.

### Domanda 2 (HTML/CSS & Box Model)
Teoria: [02-html-css.md](02-html-css.md).

Dato un elemento `<div>` con la regola CSS `box-sizing: border-box; width: 300px; padding: 20px; border: 5px solid black; margin: 15px;`, qual è la larghezza effettiva occupata dall'area del contenuto (*content box*) e lo spazio orizzontale totale occupato dall'elemento nel layout?
- A) Content box: $300\text{ px}$; Spazio totale: $350\text{ px}$.
- B) Content box: $250\text{ px}$; Spazio totale: $330\text{ px}$.
- C) Content box: $250\text{ px}$; Spazio totale: $300\text{ px}$.
- D) Content box: $270\text{ px}$; Spazio totale: $360\text{ px}$.

### Domanda 3 (JavaScript Event Loop & Microtask)
Teoria: [03-javascript-dom-typescript.md](03-javascript-dom-typescript.md).

Qual è l'output stampato sulla console dal seguente snippet di codice JavaScript?
```javascript
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
```
- A) `1`, `2`, `3`, `4`
- B) `1`, `4`, `2`, `3`
- C) `1`, `4`, `3`, `2`
- D) `3`, `1`, `4`, `2`

### Domanda 4 (TypeScript: Tipi e Interfacce)
Teoria: [03-javascript-dom-typescript.md](03-javascript-dom-typescript.md).

Qual è la differenza sostanziale tra una `interface` e un `type` alias in TypeScript?
- A) Le `interface` possono descrivere solo primitive, mentre i `type` descrivono solo oggetti.
- B) Le `interface` supportano la dichiarazione multipla con fusione automatica (*declaration merging*), mentre i `type` alias non possono essere riaperti per aggiungere nuove proprietà.
- C) I `type` sono valutati a runtime, mentre le `interface` esistono solo a compile-time.
- D) Non esiste alcuna differenza, sono sinonimi esatti in qualsiasi contesto.

### Domanda 5 (React Hooks: Regole e Ciclo di Vita)
Teoria: [05-react.md](05-react.md).

Cosa accade se in un componente React funzionale si invoca un hook all'interno di una clausola condizionale `if (condition)`?
- A) React esegue l'hook normalmente senza problemi se la condizione è verificata.
- B) Si viola la prima regola degli Hooks di React; React lancia un errore a runtime poiché l'ordine delle chiamate agli hook deve essere identico in ogni render per mantenere lo stato interno.
- C) L'hook viene automaticamente spostato in testa al componente dal compilatore Babel.
- D) Lo stato associato all'hook viene azzerato ad ogni re-render.

---

## 4. Esercizi di scrittura codice JS/TS e React [STIMA]

### Esercizio A: Funzione di Fetch con Retry esponenziale (TS)
Teoria: [03-javascript-dom-typescript.md](03-javascript-dom-typescript.md).

Scrivere in TypeScript una funzione asincrona `fetchWithRetry<T>(url: string, retries: number, delayMs: number): Promise<T>` che:
1. Effettui una richiesta HTTP con `fetch(url)`;
2. Se la risposta ha `response.ok === true`, restituisca il parsing del JSON tipizzato come `T`;
3. Se la richiesta fallisce (eccezione di rete o status non 2xx), attenda `delayMs` millisecondi e riprovi fino a un massimo di `retries` volte raddoppiando il tempo di attesa ad ogni tentativo (*exponential backoff*);
4. Se tutti i tentativi falliscono, sollevi l'ultimo errore riscontrato.

### Esercizio B: Componente React "Libreria Filtrabile con Lifting State Up"
Teoria: [05-react.md](05-react.md).

Si progetti in React (con TypeScript) una schermata per consultare i libri dello scaffale interfacciandosi con l'endpoint `GET /bookshelf/:owner/books?collId=...`:
1. **Componente `CollectionFilter`**: visualizza una `<select>` che consente di scegliere la collezione corrente tra una lista di collezioni passata via props (`{ id: string, name: string }[]`), invocando una callback `onSelectCollection(collId: string)` passata dal componente padre;
2. **Componente padre `BookshelfView`**:
   - Mantiene lo stato della collezione selezionata `selectedColl` (stringa vuota come default, per tutti i libri);
   - Mantiene l'elenco dei libri dello scaffale, lo stato di caricamento e gli eventuali messaggi di errore;
   - Al variare di `selectedColl`, invoca `fetch` verso `http://localhost:3000/bookshelf/alice/books?collId=${selectedColl}` e aggiorna l'interfaccia.

---

## 5. Soluzioni strutturate

### Soluzioni Quiz
- **Domanda 1: Risposta B**. `GET` è sicuro e idempotente (non muta lo stato del server); `DELETE` è idempotente (cancellare una risorsa una o più volte produce lo stesso stato finale); `POST` non è idempotente (più richieste creano risorse multiple).
- **Domanda 2: Risposta B**. Con `box-sizing: border-box`, la larghezza dichiarata di 300px comprende content + padding + border. La larghezza del content box è $300 - 2 \cdot 20\text{ (padding)} - 2 \cdot 5\text{ (border)} = 300 - 40 - 10 = \mathbf{250\text{ px}}$. Lo spazio totale occupato include i margini: $300 + 2 \cdot 15 = \mathbf{330\text{ px}}$.
- **Domanda 3: Risposta C**. Sequenza di esecuzione: `console.log('1')` (sincrono, stampa 1); `setTimeout` registra una macro-task nella Timer Queue; la micro-task della Promise risolta viene accodata nella Microtask Queue; `console.log('4')` (sincrono, stampa 4). Al termine dello stack sincrono, l'Event Loop svuota prima la Microtask Queue (stampa 3) e solo successivamente esegue la macro-task del timer (stampa 2). Output: `1`, `4`, `3`, `2`.
- **Domanda 4: Risposta B**. Le interfacce supportano il *declaration merging* (dichiarando più volte la stessa interfaccia nello stesso scope, i membri vengono fusi insieme), mentre i type alias sono immutabili e generano errore di identificatore duplicato se ridefiniti.
- **Domanda 5: Risposta B**. React associa lo stato interno dei componenti a una lista collegata unidirezionale indicizzata dall'ordine sequenziale di chiamata degli hook. Inserire un hook in una condizione altera l'indice di chiamata tra i diversi render, corrompendo la corrispondenza dello stato.

### Soluzione Esercizio A (TypeScript fetchWithRetry)
```typescript
export async function fetchWithRetry<T>(
  url: string,
  retries: number = 3,
  delayMs: number = 500
): Promise<T> {
  let attempt = 0;
  let currentDelay = delayMs;

  while (attempt <= retries) {
    try {
      const response = await fetch(url);
      if (!response.ok) {
        throw new Error(`HTTP Error: ${response.status} ${response.statusText}`);
      }
      const data: T = await response.json();
      return data;
    } catch (error) {
      if (attempt === retries) {
        throw error;
      }
      attempt++;
      await new Promise((resolve) => setTimeout(resolve, currentDelay));
      currentDelay *= 2; // Raddoppio esponenziale
    }
  }

  throw new Error('Chiamata fallita');
}
```

### Soluzione Esercizio B (React Component)
```tsx
import React, { useState, useEffect } from 'react';

interface Collection {
  id: string;
  name: string;
}

interface ShelfBook {
  issueId: string;
  status: 'own' | 'lent' | 'borrowed';
  dueDate?: string;
  counterpart?: string;
}

// 1. Componente Figlio: CollectionFilter
interface FilterProps {
  collections: Collection[];
  selectedId: string;
  onSelectCollection: (collId: string) => void;
}

export function CollectionFilter({ collections, selectedId, onSelectCollection }: FilterProps) {
  return (
    <div className="mb-3">
      <label htmlFor="coll-select" className="form-label">Filtra per Collezione:</label>
      <select
        id="coll-select"
        className="form-select"
        value={selectedId}
        onChange={(e) => onSelectCollection(e.target.value)}
      >
        <option value="">-- Tutti i libri dello scaffale --</option>
        {collections.map((c) => (
          <option key={c.id} value={c.id}>
            {c.name}
          </option>
        ))}
      </select>
    </div>
  );
}

// 2. Componente Padre: BookshelfView
export function BookshelfView({ owner }: { owner: string }) {
  const [collections, setCollections] = useState<Collection[]>([]);
  const [selectedColl, setSelectedColl] = useState<string>('');
  const [books, setBooks] = useState<ShelfBook[]>([]);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);

  // Caricamento iniziale collezioni
  useEffect(() => {
    fetch(`http://localhost:3000/bookshelf/${owner}/collections`)
      .then((res) => (res.ok ? res.json() : []))
      .then((data: Collection[]) => setCollections(data))
      .catch(() => setCollections([]));
  }, [owner]);

  // Caricamento libri al variare del filtro
  useEffect(() => {
    let active = true;
    setLoading(true);
    setError(null);

    const url = `http://localhost:3000/bookshelf/${owner}/books${
      selectedColl ? `?collId=${encodeURIComponent(selectedColl)}` : ''
    }`;

    fetch(url)
      .then((res) => {
        if (!res.ok) throw new Error(`Errore server: ${res.status}`);
        return res.json();
      })
      .then((data: ShelfBook[]) => {
        if (active) {
          setBooks(data);
          setLoading(false);
        }
      })
      .catch((err: Error) => {
        if (active) {
          setError(err.message);
          setLoading(false);
        }
      });

    return () => {
      active = false;
    };
  }, [owner, selectedColl]);

  return (
    <div className="container py-4">
      <h2>Scaffale di {owner}</h2>
      
      <CollectionFilter
        collections={collections}
        selectedId={selectedColl}
        onSelectCollection={(collId) => setSelectedColl(collId)}
      />

      {loading && <div className="spinner-border text-primary" role="status"><span className="visually-hidden">Caricamento...</span></div>}
      {error && <div className="alert alert-danger">{error}</div>}

      {!loading && !error && (
        <ul className="list-group">
          {books.length === 0 ? (
            <li className="list-group-item text-muted">Nessun libro trovato.</li>
          ) : (
            books.map((b) => (
              <li key={b.issueId} className="list-group-item d-flex justify-content-between align-items-center">
                <span>Emissione #{b.issueId}</span>
                <span className={`badge ${b.status === 'own' ? 'bg-success' : 'bg-warning'}`}>
                  {b.status.toUpperCase()}
                </span>
              </li>
            ))
          )}
        </ul>
      )}
    </div>
  );
}
```

---

## Esercizi svolti collegati

Questo eserciziario si collega direttamente ai capitoli teorici:
- [01 - Applicazioni Web e Protocollo HTTP](01-applicazioni-web-http.md) (Sezione 1: anatomia REST di lab-server, status code HTTP);
- [03 - JavaScript, DOM e TypeScript](03-javascript-dom-typescript.md) (Sezione 2: chiamate fetch asincrone, Promise, Sezione 4: esercizio TS retry);
- [05 - React](05-react.md) (Sezione 2 e Sezione 4: pattern hooks `useState`, `useEffect`, controlled select e lifting state up).

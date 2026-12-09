# Server-Side Development & Spring Boot (Slide 05 — Picardi, Mauro)

Fonte: `_moodle-raw/26-27-nuovi/Tecnologie-Web/04-TWeb-ServerSide-05-2627-ppt.pdf`.

## 1. Server HTTP vs Web Server e Modelli di Concorrenza
- **Server HTTP**: processo in ascolto su una porta TCP (default `80` HTTP, `443` HTTPS; in sviluppo `localhost` / `127.0.0.1` con porte dedicate) che riceve `HTTPRequest` e invia `HTTPResponse`.
- **HTTP Server vs Web Server**: un *Web Server* eroga risorse statiche/dinamiche per il WWW; un *Server HTTP* indica solo il protocollo (può esporre solo API JSON o fare da reverse proxy).
- **Modelli di gestione richieste**:
  1. **Single-thread con asynchronous event loop** (es. Nginx, Node.js): richieste prese sequenzialmente dal loop principale; I/O asincrono delegato al SO, task CPU-intensive su thread separati. Performance molto prevedibili sotto alto carico.
  2. **Multi-thread** (es. Apache Web, Apache Tomcat): un thread dedicato per ogni richiesta (può gestirla in modo sincrono).
- **Funzioni principali di un Web/HTTP Server**: erogazione contenuti statici/dinamici, logging, **Virtual Hosting** (più hostname sullo stesso IP disambiguati via header `Host` o reverse proxy), autenticazione vs autorizzazione (es. restrizione IP/VPN), **caching** (negoziato via header HTTP), **bandwidth throttling**, **Rewrite Engine** (URL clean → raw; essenziale per SPA con routing client-side come React).

## 2. Server-Side API, CRUD e Architettura con l'HTTP Server
- **Source of Truth**: l'app server-side gestisce il Data Model persistente su DB e valida le operazioni **CRUD** (Create, Read, Update, Delete).
- **Contratto API HTTP**:
  - *Endpoint*: combinazione `Method` (`GET` lettura, `POST` creazione/invio) + `Route/Pathname` (es. `/libri`, `/libri/{id}`).
  - *Input*: **Body** (JSON, in POST), **Query String** (`?min=5&max=100`), **Route parametrica** (`/libri/{id}`).
- **Relazione App ↔ Server HTTP**:
  - *(a) Server HTTP contiene l'app*: Web Container (es. Tomcat + JVM) avvia e gestisce le app tramite tabella di routing.
  - *(b) App contiene il Server HTTP*: l'app istanzia un server embedded e si mette in ascolto (es. Node.js, Spring Boot standalone).
- **Fasi di elaborazione**: `Middleware/Filtri` → `Routing & estrazione parametri/body` → `Elaborazione core` → `Output in streaming` (con status `4xx`/`5xx` in caso di errore).

## 3. Da Jakarta EE / Servlet a Spring e Spring Boot
- **Jakarta Web Profile (Tomcat)**: offre **Servlet** (`HttpServlet`, `@WebServlet`, `doGet`/`doPost`) e **JSP** (pagine HTML lato server, non usate nel corso perché usiamo SPA React + JSON).
- **Spring Framework**: elimina il boilerplate tramite **IoC Container** (Inversion of Control), **Dependency Injection (DI)** (iniezione dei bean via costruttore), **Spring MVC** (astrazione sopra `DispatcherServlet`) e accesso dati.
- **Spring Boot**: estensione "opinionated" di Spring che aggiunge:
  1. **Auto-Configuration** (contesto Spring, `DispatcherServlet`, serializzazione JSON automatica).
  2. **Starter Dependencies** (`pom.xml` con Maven, es. `spring-boot-starter-parent`, `spring-boot-starter-web`, `spring-boot-starter-data-jpa`).
  3. **Embedded Server** (Tomcat incorporato → app standalone avviabile da `@SpringBootApplication` + `SpringApplication.run(...)`).
- **Java Annotations**: metadati dichiarativi (`@Override`, `@Deprecated`, annotazioni runtime lette da Spring via Reflection API).

## 4. Pattern MVC, Bean e Componenti Spring Boot
- **Bean**: oggetti **singleton** creati e gestiti dall'IoC Container all'avvio (vietate dipendenze circolari). Dichiarabili con `@Component` (e derivati) oppure `@Configuration` + `@Bean`.
- **Suddivisione responsabilità**:
  - **`@RestController`** (View/API): gestisce HTTP con `@RequestMapping`, `@GetMapping`, `@PostMapping`; estrae input con `@RequestParam`, `@PathVariable`, `@RequestBody`, `@RequestHeader`; restituisce `ResponseEntity<T>` (serializzato in JSON dai **getter pubblici**, es. `ResponseEntity.ok(data)`, `ResponseEntity.notFound().build()`).
  - **`@Service`** (Business Logic): orchestrazione logica di dominio, tipicamente `@Transactional`; iniettato via costruttore nei controller o in altri service.
  - **`@Repository`** (Persistenza): interfaccia che estende `JpaRepository<E, Id>` (fornisce `save`, `saveAll`, `findAll`, `findById`, `deleteById`, `delete`).
- **DTO (Data Transfer Object)**: classi dedicate al trasferimento verso il front-end per nascondere campi sensibili (es. password), evitare grafi di relazioni troppo profondi o aggregare più entità (conversione tramite `DTOMapper` nel Controller).

## 5. Persistenza con ORM, JPA, Hibernate e PostgreSQL
- **ORM / JPA / Hibernate**: JPA è la specifica Jakarta per mappare classi Java su tabelle relazionali; **Hibernate** è il provider predefinito in `spring-boot-starter-data-jpa` (comunica con PostgreSQL via driver JDBC).
- **Annotazioni JPA**:
  - `@Entity`, `@Table(name="...")`, `@Id`, `@GeneratedValue(strategy = GenerationType.AUTO)`, `@Column(name, nullable, unique)`. Costruttore di default obbligatorio.
  - Relazioni: `@ManyToOne` / `@OneToMany(mappedBy="owner")`; `@ManyToMany` (preferibilmente `Set`, con `@JoinColumn` sull'owner e `mappedBy` sull'altro lato).
- **Configurazione PostgreSQL (`application.properties`)**: `spring.datasource.url=jdbc:postgresql://localhost:5432/tweb`, `username`, `password`, `spring.jpa.hibernate.ddl-auto=create` (attenzione: ricrea lo schema a ogni avvio perdendo i dati), `spring.jpa.show-sql=true`.
- **Query derivate**: generate dal nome del metodo nel repository (es. `findByAuthorAndTitleContainsOrderByTitleAsc`, `countDistinctByTitleStartsWith`).
- **Ciclo di vita entità & `@Transactional`**:
  - `new` → `repo.save()` (`persist` senza Id, `merge` con Id) → **managed** (modifiche sincronizzate col DB finché dura la transazione) → **detached** (a fine transazione) → `repo.delete()` → **removed**.
  - Senza `@Transactional`, la transazione dura solo il singolo metodo del repository. Con `@Transactional` sul `@Service` (invocato tramite DI), tutte le operazioni sono atomiche (`commit` o `rollback`).

## 6. CORS, Sessioni/Cookie, Filtri e Basic Auth
- **CORS (Cross-Origin Resource Sharing)**: per default il server applica `noCORS`. Per richieste cross-origin (es. React `:5173` → Spring `:8080`), il browser invia una **preflight request (`OPTIONS`)** con `Origin`, `Access-Control-Request-Method`, `Access-Control-Request-Headers`; il server risponde con `Access-Control-Allow-*`.
  - In sviluppo senza credenziali: `@CrossOrigin`.
  - **Con credenziali (cookie)**: client `fetch(..., { credentials: "include" })` + server `@CrossOrigin(origins = "http://localhost:5173", allowCredentials = "true")` (vietato wildcard `*` se `allowCredentials = "true"`).
- **Sessioni via Cookie (`HttpSession`)**: HTTP è stateless; il server imposta un cookie (`http-only=true`, `secure=true` in `application.properties`) e gestisce lo stato con `session.setAttribute()`, `getAttribute()`, `invalidate()`, `setMaxInactiveInterval()`.
- **Filtri (`FilterChain`)**: classe `@Component` + `@Order(N)` che implementa `Filter` (`doFilter(ServletRequest, ServletResponse, FilterChain)`). Inoltra con `filterChain.doFilter(req, res)` oppure blocca con `res.sendError(SC_UNAUTHORIZED/SC_FORBIDDEN)`.
- **Basic Auth didattica**: il filtro lascia passare `/login` e controlla l'attributo utente in sessione su tutte le altre route (`401 Unauthorized` se assente); `/logout` invoca `session.invalidate()`.

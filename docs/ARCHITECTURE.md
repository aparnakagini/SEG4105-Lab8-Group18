# System Architecture

## 1. Architectural Style

- Pattern: Client-Server Architecture.
- Rationale: Separates the browser client from
  the server-side application, providing a simple
  and maintainable structure.

## 2. Component Interaction Diagram (Mermaid)

```mermaid
flowchart LR
    Client[Web Browser] -->|HTTP GET| Server[Flask Server]
    Server --> Route[Home Route]
    Route --> Response[Group 18 Welcome Message]
    Response -->|HTTP Response| Client
```

## 3. Data Flow & Execution Lifecycle

1. Ingestion: The browser sends an HTTP GET
   request to the Flask server.
2. Processing: Flask routes the request to
   the home function.
3. Persistence & Response: No persistent storage
   is required. The server returns the Group 18
   welcome message to the browser.

## 4. Architecture Decision Records (ADRs)

- ADR-01 (Flask Framework): Flask was selected
  as a lightweight web framework to minimize
  application complexity and dependencies.
  The trade-off is that additional functionality
  may require extensions.

- ADR-02 (Stateless Architecture): The application
  does not use a database because persistent
  storage is unnecessary. The trade-off is that
  user information cannot be retained between
  requests.

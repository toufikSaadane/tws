# TWS Integration Refactoring Proposal

This document outlines a proposal to refactor the `spring-twsapi` application. The goal is to address critical architectural issues to ensure the application is robust, scalable, and maintainable, especially for use as a concurrent web service.

## 1. Core Architectural Problems

The current implementation has several design flaws that prevent it from being a reliable service:

1.  **Stateful, Non-Thread-Safe Service (`TwsConnectionService`):** The main service is a singleton that holds the state of the TWS connection. In a web server, multiple threads would access this single instance concurrently, leading to race conditions and unpredictable behavior.
2.  **Unmanaged Thread Creation (`new Thread()`):** The connection logic creates its own thread, bypassing Spring's managed thread pools. This makes lifecycle management, monitoring, and scaling difficult.
3.  **Impending "God Object" (`TwsWrapper`):** The `TwsWrapper` class implements the entire `EWrapper` interface. As more API features are added (market data, orders, account info), this class will become massive, violating the Single Responsibility Principle and making it very difficult to maintain.
4.  **Confusing Startup Logic (`TwsConnectionRunner`):** The `TwsConnectionRunner` is designed to run once on startup and then shut down the application with `System.exit(0)`. This is the behavior of a command-line tool, not a persistent web service.
5.  **Local JAR Dependency:** The project relies on a local JAR file (`lib/TwsApi.jar`) defined in the `pom.xml`. This is not a standard Maven practice and complicates the build process for other developers or CI/CD pipelines.

---

## 2. Proposed Refactoring Plan

I propose a significant redesign to adopt modern, service-oriented best practices.

### 2.1. Centralized and Safe Connection Management

-   **Introduce `TwsClientManager`:**
    -   A new singleton Spring `@Service` located at `com.toufik.tws.manager.TwsClientManager`.
    -   This class will be **solely responsible** for managing the lifecycle of the single `EClientSocket` connection.
    -   It will use `@PostConstruct` to connect on application startup and `@PreDestroy` to gracefully disconnect on shutdown.
    -   It will hold the `EClientSocket`, `EReader`, and the primary `TwsWrapper` instance.

### 2.2. Stateless Services

-   **Refactor `TwsConnectionService`:**
    -   This service will become **completely stateless**.
    -   It will no longer manage the connection. Instead, it will delegate to `TwsClientManager` to get the connection status or access the client socket.
    -   Its role will be to orchestrate business logic (e.g., fetching data).

### 2.3. Asynchronous Request-Response Handling

The TWS API is event-based (asynchronous). A web service is request-response based (synchronous). We need a bridge between these two models.

-   **Introduce `RequestManager`:**
    -   A new singleton `@Service` that manages pending requests.
    -   **Flow:**
        1.  A service (e.g., `TwsConnectionService`) needs data. It generates a unique `reqId`.
        2.  It creates a `CompletableFuture` and stores it in a map within the `RequestManager` using the `reqId` as the key (`Map<Integer, CompletableFuture>`).
        3.  It calls the TWS API function (e.g., `e.reqHistoricalData(reqId, ...)`).
        4.  The method returns the `CompletableFuture` to its caller (e.g., a REST Controller).
    -   **Response:**
        1.  When TWS sends the data back, the `TwsWrapper` callback is triggered (e.g., `historicalDataEnd`).
        2.  The wrapper calls the `RequestManager` with the `reqId` and the data.
        3.  The `RequestManager` retrieves the correct `CompletableFuture` and completes it with the result. The waiting web request is then fulfilled.

### 2.4. Deconstruct the `TwsWrapper`

-   **Introduce Handler/Delegate Pattern:**
    -   Create a new package: `com.toufik.tws.handler`.
    -   The main `TwsWrapper` will be simplified to a dispatcher. It will remain the direct implementation of `EWrapper`.
    -   For each area of functionality (e.g., historical data, errors, orders), we create a dedicated handler class (e.g., `HistoricalDataHandler`, `ErrorHandler`).
    -   When a callback is fired in `TwsWrapper` (e.g., `historicalData`), it will delegate the call to the corresponding handler. This handler will contain the business logic and interact with the `RequestManager`.

### 2.5. Spring-Managed Threading

-   **Replace `new Thread()`:**
    -   The message processing loop inside `TwsClientManager` will be executed by a Spring-managed `TaskExecutor` for proper lifecycle control and resource management.

### 2.6. Clean Up and Testing

-   **Remove `TwsConnectionRunner`:** This class will be deleted. Its purpose is better served by proper integration tests.
-   **Add Integration Tests:** Create tests using `@SpringBootTest` to validate the connection and data retrieval logic in a controlled environment.

---

## 3. Proposed Project Structure (Changes)

```
src/main/java/com/toufik/tws/
├── config/
│   └── TwsProperties.java
├── dto/
│   └── ...
├── handler/                  // <-- NEW: For wrapper delegates
│   ├── HistoricalDataHandler.java
│   └── ErrorHandler.java
├── manager/                  // <-- NEW: For managing state/lifecycle
│   ├── TwsClientManager.java     // Manages the actual connection
│   └── RequestManager.java       // Manages async request/response
├── service/
│   └── TwsConnectionService.java // Refactored to be stateless
└── wrapper/
    └── TwsWrapper.java         // Refactored to be a simple dispatcher
```

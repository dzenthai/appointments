## **Quick start**

**Clone the repository**

   ```bash
   git clone https://github.com/dzenthai/appointments.git
   cd appointments
   ```

**Set up the environment for the API**

1. Copy the environment
   ```bash
   cp .envrc.example .envrc
   ```
2. Replace the placeholders with your own API key and sender
   ```
   export RESEND_API_KEY='api_key'
   export RESEND_SENDER='sender'
   ```
3. Load the environment automatically
   ```bash 
   direnv allow
   ```

**Docker compose**

   ```bash
   docker compose up -d 
   ```

or run it using "make"

   ```bash
   make docker/compose
   ```

**Healthcheck**

   ```bash 
   curl localhost:4000/v1/healthcheck
   ```

---

## **Architecture**

### Layer responsibilities

**Middleware**

- request logging;
- panic recovery;
- rate limiting;
- CORS;
- authentication;

**Handler**

- writing JSON;
- reading JSON;
- input data validation;
- calling domain logic;
- converting an error into an HTTP response;

**Domain**

- business logic;
- constructors;
- models;

**Infrastructure**

- PostgreSQL;
- Resend (outbound email API);
- configuration;
- logging.

---

### Middleware chain architecture

Request path (outermost first):

`logRequest → recoverPanic → rateLimiter → enableCORS → authenticate → mux → handler`

Middleware are nested wrappers: the outermost one runs first on the way in and last on the way out, so the response
travels back through them in reverse order.

1. **logRequest** located at the very beginning of the chain—logs every user request.

2. **recoverPanic** sets `defer` to catch panic errors that occur in any underlying middleware or handler.

3. **rateLimiter** limits the number of requests per IP address; a request is counted before any potentially critical
   code is executed, so even requests that result in a panic are counted toward the limit.

4. **enableCORS** headers for browsers. It is placed after the rate limiter as a compromise between protection and the
   ease of troubleshooting browser clients.

5. **authenticate** performs the most resource-intensive processing: it retrieves and validates the token, loads the
   user, and saves the user in the context before passing control to the handler.

---

## **Solutions Logbook**

1. A "404 Not Found" response is returned instead of
   "403 Forbidden" to prevent resource enumeration.
2. A "400 Bad Request" response is used instead of
   "422 Unprocessable Content" to simplify client error handling and maintain consistent error responses.
3. Using interfaces in handlers to simplify testing (interfaces are defined close to the consumer).
4. Separating audit and tidy Makefile targets.
5. Running make audit as part of the CI pipeline.
6. Mocks over testcontainers for the storage layer: tests stay fast and need no Docker, at the cost of leaving SQL
   behavior untested — partial unique indexes, ON CONFLICT, CHECK constraints and joins are exercised only manually.
7. Alpine over scratch provides common system utilities and libraries out of the box, making debugging and
   troubleshooting easier.
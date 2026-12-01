# API Testing and REST Assured

## HTTP and API concepts

### What HTTP methods do you commonly test?
`GET` reads; `POST` creates or submits an operation; `PUT` replaces a resource; `PATCH` partially updates; `DELETE` removes. `HEAD` requests headers and `OPTIONS` describes supported operations. Verify the service's contract and idempotency rather than assuming every API follows convention perfectly.

### Common status codes?
`200` success, `201` created, `202` accepted for asynchronous processing, `204` success with no body; `400` invalid request, `401` missing/invalid authentication, `403` authenticated but not allowed, `404` not found, `409` conflict, `422` semantic validation error in some APIs, `429` rate limit; `5xx` server-side failure. Expected codes depend on the API contract.

### `401` versus `403`?
`401 Unauthorized` indicates authentication is absent or invalid (despite the historical label); `403 Forbidden` indicates the caller is authenticated but lacks permission. Check the service's documented behavior and ensure error responses do not leak sensitive details.

### Path versus query parameters?
A path parameter identifies a resource, such as `/users/42`; a query parameter filters or modifies retrieval, such as `/users?status=active`. Validate missing, malformed, boundary, and encoded values in both.

### How do you set headers and parameters in REST Assured?
Set common headers in a reusable request specification and pass query/path parameters explicitly for each request. Keep authentication, content type, correlation IDs, and environment base URI centralized; never log tokens.

### How do you validate status, headers, and body?
Assert the contract at multiple levels: expected status, relevant headers/content type, schema/required fields, values and business invariants. Also validate negative responses and ensure failed operations did not create unwanted side effects.

```java
given()
    .baseUri(baseUri)
    .header("Authorization", "Bearer " + token)
    .contentType(ContentType.JSON)
    .body(request)
.when()
    .post("/orders")
.then()
    .statusCode(201)
    .body("status", equalTo("CREATED"))
    .body("id", notNullValue());
```

### How do you send a JSON POST request?
Create a typed request object or JSON fixture, set `Content-Type: application/json`, call `post`, and assert status, response contract, and persisted behavior where appropriate. Avoid brittle assertions on generated IDs or timestamps.

### How do you validate JSON schema?
Use a maintained schema validator/plugin or validate against a version-controlled JSON Schema, and assert required fields, types, formats, and allowed values. Schema checks complement—not replace—business-rule assertions.

### What do `path()` and `jsonPath()` do?
`jsonPath()` exposes JSON-path-based extraction/assertions from a response. `path()` is a convenience accessor that can resolve data from response content and may infer the parser; use explicit JSON-path handling when the response is JSON and clear intent matters. Confirm behavior against the REST Assured version in use.

### How do you chain API requests?
Create a resource, extract its ID/token from the response, then use that value in the next request and finally clean up if the test created persistent data. Keep requests linked only when validating a real workflow; otherwise independent tests are easier to diagnose and parallelize.

### How do you handle OAuth2 or token authentication?
Use a test identity/provider or a short-lived token obtained through the approved flow, store it securely, and add it to request specifications. Test missing, expired, malformed, and insufficient-scope credentials without printing token values in logs.

### Does REST Assured provide dependency injection?
REST Assured is an HTTP testing library, not a dependency-injection container. A framework can inject request specifications, configuration, or clients using a DI tool (such as Spring or a Cucumber object factory), which improves reuse and test isolation; keep dependencies explicit and avoid global mutable request state.

### How do you upload a ZIP file?
Use the API contract's multipart or binary upload endpoint, send the file with the expected part name/content type, and assert validation and resulting resource state. Test corrupt archives, size/type limits, missing parts, authorization, and cleanup.

### How do you test an upload feature?
Cover valid and invalid file types, empty/large/corrupt files, filename/path handling, authorization, duplicate uploads, asynchronous processing, and retrieval/content integrity. Verify safe error behavior and do not trust a client-supplied filename or MIME type as proof of file content.

### How do you test SSL certificates in API automation?
Validate that production-like clients trust the expected chain and hostname, and test expired/untrusted/mismatched certificates in controlled environments where feasible. Disabling TLS validation may be useful for a local test fixture but is not a certificate test and must never become a production default.

### Common REST Assured challenges?
Common issues include test-data collisions, unstable environments, asynchronous processing, brittle assertions, token expiry, noisy logs, and misunderstanding contract versus implementation. Use unique data, bounded polling for documented async behavior, clear ownership/cleanup, and sanitize diagnostics.

### How do you combine API and UI tests?
Test business logic and edge cases mainly through fast API/component checks; reserve UI tests for critical user journeys and browser behavior. Seed data by API only when setup is not the behavior under test, and keep an end-to-end assertion through the intended UI path.

# 1️⃣ Standard HTTP Client (Production Ready)

Replaced old `HttpURLConnection`.

- Supports HTTP/2 → multiplexed connections
- Fully async via `CompletableFuture`
- Built-in WebSocket

```java
 HttpClient client = HttpClient.newHttpClient();

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://example.com"))
        .GET()
        .build();

client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
      .thenApply(HttpResponse::body)
      .thenAccept(System.out::println);
```
Senior insight → Non-blocking I/O + integrates naturally with [[Async Pipelines|async pipelines]].
## 2️⃣ String API Enhancements
- `isBlank()` → whitespace-only check
- `strip()` → Unicode-aware trim
- `lines()` → Stream<String,>
- `repeat(int)` → repeat content

```java
"  hi  ".isBlank();
"  hi  ".strip();
"ha".repeat(3);
"text\nmore".lines().forEach(System.out::println);
```

Interview trap → `strip()` handles Unicode; `trim()` does not.

## 3️⃣ var in Lambda Parameters
Improves readability + enables [[Annotations|annotations]].

`(var a, var b) -> a + b`

Rule → If one uses `var`, all must use `var`.

Useful for annotated lambdas.

## 4️⃣ Files API Improvements
Cleaner file handling.
```java
String content = Files.readString(Path.of("file.txt"));
Files.writeString(Path.of("file.txt"), "Hello");
```
Removes manual stream boilerplate.

## 5️⃣ Optional Enhancements
- `isEmpty()` → inverse of `isPresent()`
- `or(Supplier)` → lazy fallback

`opt.or(() -> Optional.of("fallback"));`

Small API polish for chaining.
## 6️⃣ Flight Recorder (JFR) Open Sourced
Low-overhead JVM event recorder.

Used for:
- GC analysis
- Thread contention detection
- Allocation profiling
- CPU hotspot tracking

Senior insight → Safe for production profiling unlike heavy profilers.

## 7️⃣ ZGC (Experimental in 11)
Low-latency GC.

- Pause times < 10ms target
- Region-based heap
- Designed for very large heaps

Important for high-QPS backend systems.
## 8️⃣ Removed / Deprecated
Major cleanup release.

- Java EE modules removed (JAXB, CORBA, etc.)
- Nashorn deprecated
- Pack200 removed

Impact → Required dependency migration in enterprise apps.
## 🔥 Senior Interview Angles

Why is Java 11 important?
→ LTS + HTTP client + JFR + modular cleanup.

[[Java 8]] vs 11 backend difference?
→ Standard HTTP client, better GC options, production profiling support.

Why remove Java EE modules?
→ Reduce JDK size + push ecosystem to external dependencies.

Should backend systems upgrade to 11?
→ Yes for security patches, performance, and long-term support.

# Multi-Threaded HTTP Proxy Server

A simple, educational HTTP proxy written in C that handles multiple clients concurrently. The project includes two variants:

- **With caching** — `proxy_server_with_cache.c`
- **Without caching** — `proxy_server_without_cache.c`

Request parsing is factored out in `proxy_parse.c/.h`, and a `Makefile` is provided to build everything.

> Goal: learn-by-building networking fundamentals (sockets, concurrency with threads) and HTTP request handling.

---

## ✨ Features

- **Multi-threaded**: serves multiple clients at once (one worker per connection).
- **HTTP proxying**: forwards client HTTP requests to origin servers and relays responses back.
- **Clean parsing layer**: request parsing separated into `proxy_parse.c/.h` for clarity and reusability.
- **Optional caching**: build the caching version to reduce repeated network trips (see below).
- **Minimal dependencies**: standard C + pthreads + POSIX sockets.

> Note: This proxy is intended for HTTP traffic. Full HTTPS interception/MITM is out of scope; CONNECT tunneling may be limited or not implemented depending on the build.

---

## 🧰 Build

You’ll need a POSIX toolchain (Linux/macOS/WSL).

```bash
# Clone
git clone https://github.com/devansh9725/Multi-Threaded-HTTP-Proxy-Server.git
cd Multi-Threaded-HTTP-Proxy-Server

# Build (uses the provided Makefile)
make
```

Expected outputs (names follow the source files):

- `proxy_with_cache` (or similarly named) — built from `proxy_server_with_cache.c`
- `proxy_without_cache` — built from `proxy_server_without_cache.c`

If your `Makefile` names differ, use `make help` or open it to see the exact target names.

---

## ▶️ Run

Basic form (listening on a local port):

```bash
./proxy_without_cache <listen_port>
# or
./proxy_with_cache <listen_port>
```

Examples:

```bash
./proxy_without_cache 8080
./proxy_with_cache 8080
```

If the caching build supports extra flags (e.g., cache size, eviction policy, directory), pass them here — check the top of `proxy_server_with_cache.c` for supported CLI options/macros.

---

## 🧪 Quick Testing

**With curl (recommended):**

```bash
# Single request through the proxy
curl -x http://127.0.0.1:8080 http://example.com/

# Using environment variables
export http_proxy=http://127.0.0.1:8080
curl http://example.com/
```

**With a browser (optional):**

- Point your browser’s HTTP proxy to `127.0.0.1` and the chosen port (e.g., 8080).
- Visit `http://example.com/` and watch the proxy logs.

---

## 🧱 Project Structure

```
Multi-Threaded-HTTP-Proxy-Server/
├── Makefile
├── proxy_parse.c
├── proxy_parse.h
├── proxy_server_with_cache.c
├── proxy_server_without_cache.c
└── pics/           # screenshots/diagrams if you add them
```

---

## 🧠 Design Overview

- **Concurrency model**: main thread accepts connections; each client is handled in a separate worker thread (pthreads). This avoids blocking on slow clients or origin servers.
- **Parsing**: `proxy_parse.c/.h` isolates HTTP request parsing (method, target host/port, path, headers).
- **Forwarding**:
  1. Read client request, parse destination.
  2. Connect to origin server (TCP).
  3. Forward request; relay response back to client (stream copy).
- **Caching (variant)**:
  - The caching build adds a response cache to avoid re-fetching identical content.
  - Typical flow: check cache → if hit, serve cached response; if miss, fetch from origin and store.
  - Eviction policy and limits depend on defines/structures in `proxy_server_with_cache.c` (inspect the file header for details).

---

## 🔒 Security & Ethics

This proxy is for learning/testing on traffic you own or are authorized to proxy.

- Do **not** use it to intercept third-party private data.
- No TLS interception (MITM) is performed.
- Add access controls and logging redaction if you plan to deploy anywhere public.

---

## 📏 Limitations

- Focused on basic **HTTP/1.x** behavior.
- Request methods: primarily `GET` (others may be pass-through; verify in code).
- Header normalization and edge-case compliance are minimal by design.
- Large payload streaming/back-pressure is simple and may need tuning for production use.
- HTTPS CONNECT tunneling may be limited/not supported.

---

## ⚙️ Configuration Tips

Depending on compile-time macros and any command-line flags in your code:

- **Thread count**: Some versions set one thread per connection; a fixed-size pool can be added if needed.
- **Cache size/TTL**: Check for `#define` or CLI flags in `proxy_server_with_cache.c`.
- **Buffer sizes**: Tune read/write buffers for your network (e.g., 8–64 KB).

---

## 📊 (Optional) Benchmarking

Use `ab` (ApacheBench) or `wrk` against an HTTP endpoint while routing via the proxy:

```bash
# Against a simple HTTP server
ab -n 200 -c 20 -X 127.0.0.1:8080 http://example.com/
# or
wrk -t4 -c64 -d30s http://example.com/   --latency --timeout 10s --header "Proxy-Connection: keep-alive"
```

Compare cached vs. non-cached builds to see latency/throughput deltas.

---

## 🧪 Testing & Debugging

- Run with non-privileged ports (e.g., 8080).
- Use `strace -f -e trace=network,read,write -p <pid>` (Linux) to observe syscalls.
- Add `printf` or conditional logging around:
  - accept/connect lifecycle
  - request parse results
  - cache hits/misses
  - thread start/exit

---

## 📦 Dependencies

- POSIX sockets
- `pthread` (link with `-lpthread`)
- Standard C library

Your `Makefile` already wires these up; adjust for your platform if needed.

---

## 🛣️ Roadmap Ideas

- Thread pool with bounded queue (avoid unbounded thread spawn).
- LRU cache with byte/entry limits and configurable TTL.
- Persistent (disk) cache and cache revalidation (ETag/If-Modified-Since).
- Streaming with splice/sendfile where available.
- Basic access control list (ACL) and request allowlist/denylist.
- Graceful shutdown & metrics endpoint (Prometheus/text).
- HTTP/1.1 keep-alive and pipelining improvements.

---

## 🧾 License

MIT (or your preferred license). Create a `LICENSE` file if you want explicit terms.

---

## 🙌 Acknowledgements

Built by **Devansh Wadhvana** as a hands-on exploration of networking, concurrency, and HTTP.

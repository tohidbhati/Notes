# Node.js: Complete Notes (Beginner → Production)

> A structured guide covering core concepts, async programming, Express, databases, security, testing, performance, and deployment.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Setup & First Program](#2-setup--first-program)
3. [Modules System](#3-modules-system)
4. [npm & Package Management](#4-npm--package-management)
5. [Core Modules](#5-core-modules)
6. [Asynchronous Programming](#6-asynchronous-programming)
7. [Event Loop Deep Dive](#7-event-loop-deep-dive)
8. [Events & EventEmitter](#8-events--eventemitter)
9. [File System, Streams & Buffers](#9-file-system-streams--buffers)
10. [HTTP Server (Raw)](#10-http-server-raw)
11. [Express.js](#11-expressjs)
12. [REST API Design](#12-rest-api-design)
13. [Databases](#13-databases)
14. [Authentication & Authorization](#14-authentication--authorization)
15. [Validation & Error Handling](#15-validation--error-handling)
16. [Project Structure & Architecture](#16-project-structure--architecture)
17. [Configuration & Environment](#17-configuration--environment)
18. [Logging & Monitoring](#18-logging--monitoring)
19. [Testing](#19-testing)
20. [Security Best Practices](#20-security-best-practices)
21. [Performance & Scaling](#21-performance--scaling)
22. [Advanced Topics](#22-advanced-topics)
23. [TypeScript with Node.js](#23-typescript-with-nodejs)
24. [Deployment & DevOps](#24-deployment--devops)
25. [Production Checklist](#25-production-checklist)
26. [Interview Quick Reference](#26-interview-quick-reference)
27. [Learning Roadmap](#27-learning-roadmap)

---

## 1. Introduction

### What is Node.js?
Node.js is an **open-source, cross-platform JavaScript runtime** built on Chrome's **V8 engine**. It lets you run JavaScript outside the browser: servers, CLIs, scripts, tooling.

### Key Characteristics
| Feature | Explanation |
|---|---|
| Single-threaded (JS execution) | Your JS code runs on one main thread |
| Non-blocking I/O | I/O operations are delegated to the OS / thread pool |
| Event-driven | Callbacks/promises fire when events complete |
| Cross-platform | Windows, macOS, Linux |
| npm ecosystem | Largest package registry in the world |

### Architecture

```
Your JS Code
     │
   V8 Engine  (compiles JS → machine code)
     │
 Node.js Bindings / APIs  (fs, http, crypto...)
     │
    libuv  (event loop, thread pool, async I/O)
     │
 Operating System
```

- **V8**: executes JavaScript.
- **libuv**: C library providing the event loop, thread pool (default 4 threads), and async I/O (files, DNS, network).

### When to Use Node.js
**Good fit:** REST/GraphQL APIs, real-time apps (chat, notifications), microservices, streaming, CLIs, SSR, I/O-heavy workloads.

**Poor fit:** Heavy CPU-bound tasks (video encoding, ML training) unless offloaded to worker threads / separate services.

### Node.js vs Browser JS
| Browser | Node.js |
|---|---|
| `window`, `document`, DOM | `global`, `process`, no DOM |
| ES Modules native | CommonJS + ES Modules |
| Sandboxed | Full OS access (fs, network, processes) |

### Versions
- Use **LTS (Long Term Support)** versions in production (even-numbered releases, e.g., 20, 22).
- Check with `node -v`. Manage multiple versions using **nvm** / **fnm** / **volta**.

---

## 2. Setup & First Program

### Install
- Download from nodejs.org, or use a version manager:
```bash
# nvm (macOS/Linux)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
nvm install --lts
nvm use --lts
node -v && npm -v
```

### Hello World
```js
// hello.js
console.log("Hello, Node.js!");
```
```bash
node hello.js
```

### REPL
Run `node` with no args for an interactive shell. Useful commands: `.help`, `.exit`, `.save`, `.load`.

### Globals
```js
console.log(__dirname);   // directory of current file (CommonJS)
console.log(__filename);  // full path of current file (CommonJS)
console.log(process.argv);    // CLI args
console.log(process.env.PATH);// env vars
console.log(process.platform, process.version);
process.exit(0);              // exit with code
```
Other globals: `setTimeout`, `setInterval`, `setImmediate`, `queueMicrotask`, `structuredClone`, `fetch` (Node 18+), `AbortController`, `URL`, `TextEncoder`.

### The `process` Object
```js
process.cwd();                 // current working dir
process.memoryUsage();         // heap, rss...
process.uptime();
process.on("exit", code => {});
process.on("uncaughtException", err => {});
process.on("unhandledRejection", (reason, p) => {});
process.on("SIGTERM", () => {});  // graceful shutdown
process.nextTick(() => {});       // runs before other async queues
```

---

## 3. Modules System

### CommonJS (default in `.js` unless `"type": "module"`)
```js
// math.js
const add = (a, b) => a + b;
module.exports = { add };           // or exports.add = add

// app.js
const { add } = require("./math");
```
- `require` is **synchronous**, results are **cached** (`require.cache`).
- `module.exports` vs `exports`: `exports` is a reference to `module.exports`; reassigning `exports = ...` breaks it.

### ES Modules (ESM)
Enable via `"type": "module"` in `package.json` or `.mjs` extension.
```js
// math.mjs
export const add = (a, b) => a + b;
export default function sub(a, b) { return a - b; }

// app.mjs
import sub, { add } from "./math.mjs";
```
Differences:
| CommonJS | ESM |
|---|---|
| `require()` | `import` |
| Synchronous | Asynchronous, static analysis |
| `__dirname` available | Use `import.meta.url` / `import.meta.dirname` (Node 20.11+) |
| Top-level await ✗ | Top-level await ✓ |

```js
import { fileURLToPath } from "node:url";
import path from "node:path";
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```

### Module Resolution
1. Core module (`fs`, `node:fs`)
2. Relative/absolute path (`./file`)
3. `node_modules` lookup walking up directories

> Tip: Prefix core modules with `node:` (`import fs from "node:fs"`) for clarity and safety.

---

## 4. npm & Package Management

### package.json
```bash
npm init -y
```
Key fields: `name`, `version`, `main`, `type`, `scripts`, `dependencies`, `devDependencies`, `engines`.

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "type": "module",
  "engines": { "node": ">=20" },
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test",
    "lint": "eslint ."
  }
}
```

### Common Commands
```bash
npm install express          # add dependency
npm install -D nodemon       # dev dependency
npm install -g pm2           # global
npm uninstall express
npm update
npm outdated
npm ci                       # clean install from lockfile (use in CI/production)
npm audit / npm audit fix    # vulnerability scan
npm run <script>
npx <pkg>                    # run package binary without installing
```

### Semantic Versioning
`MAJOR.MINOR.PATCH`: `^1.2.3` allows minor+patch updates, `~1.2.3` allows patch only, exact `1.2.3` pins.

### Lockfiles
Commit `package-lock.json` (or `pnpm-lock.yaml`, `yarn.lock`). Guarantees reproducible installs.

### Alternatives
**pnpm** (fast, disk-efficient), **yarn**, **bun**.

---

## 5. Core Modules

### `path`
```js
import path from "node:path";
path.join("/a", "b", "c.txt");   // /a/b/c.txt
path.resolve("src", "index.js"); // absolute path
path.basename("/a/b/c.txt");     // c.txt
path.extname("c.txt");           // .txt
path.parse("/a/b/c.txt");
```

### `os`
```js
import os from "node:os";
os.cpus().length; os.totalmem(); os.freemem(); os.platform(); os.hostname();
```

### `url`
```js
const u = new URL("https://x.com/a?b=1&c=2");
u.searchParams.get("b"); // "1"
```

### `crypto`
```js
import crypto from "node:crypto";
crypto.randomUUID();
crypto.randomBytes(32).toString("hex");
crypto.createHash("sha256").update("data").digest("hex");
crypto.createHmac("sha256", "secret").update("data").digest("hex");
// password hashing: use scrypt / bcrypt / argon2
crypto.scryptSync("password", salt, 64);
```

### `util`
```js
import util from "node:util";
const readFile = util.promisify(fs.readFile);
util.inspect(obj, { depth: null, colors: true });
util.types.isPromise(x);
```

### `child_process`
```js
import { exec, spawn, fork } from "node:child_process";
exec("ls -la", (err, stdout) => console.log(stdout));
const p = spawn("node", ["script.js"]);
p.stdout.on("data", d => console.log(d.toString()));
```
> Never pass unsanitized user input to `exec`. Command injection risk. Prefer `execFile`/`spawn` with arg arrays.

### `worker_threads`, `cluster`, `stream`, `zlib`, `readline`, `assert`, `perf_hooks`, `http`, `https`, `net`, `dns`, `events`, `fs`
Covered in later sections.

---

## 6. Asynchronous Programming

### 6.1 Callbacks
```js
fs.readFile("a.txt", "utf8", (err, data) => {
  if (err) return console.error(err);   // error-first convention
  console.log(data);
});
```
**Callback hell**: deeply nested callbacks. Solved by Promises/async-await.

### 6.2 Promises
```js
const wait = ms => new Promise(res => setTimeout(res, ms));

wait(1000)
  .then(() => "done")
  .catch(err => console.error(err))
  .finally(() => console.log("cleanup"));
```
Combinators:
```js
await Promise.all([a(), b()]);          // all succeed or first rejection
await Promise.allSettled([a(), b()]);   // always resolves with statuses
await Promise.race([a(), b()]);         // first to settle
await Promise.any([a(), b()]);          // first to fulfil
```

### 6.3 async/await
```js
async function main() {
  try {
    const data = await fs.promises.readFile("a.txt", "utf8");
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
```
**Parallel vs sequential:**
```js
// Sequential (slow)
const a = await getA();
const b = await getB();

// Parallel (fast)
const [a, b] = await Promise.all([getA(), getB()]);
```

### 6.4 Common Pitfalls
- `await` inside `forEach` doesn't wait. Use `for...of` or `Promise.all(arr.map(...))`.
- Always handle rejections; unhandled rejections crash Node 15+.
- Don't mix callbacks and promises carelessly. Use `util.promisify`.

### 6.5 Controlling Concurrency
Use `p-limit` or manual batching to avoid overwhelming DBs/APIs:
```js
import pLimit from "p-limit";
const limit = pLimit(5);
await Promise.all(urls.map(u => limit(() => fetch(u))));
```

### 6.6 AbortController (cancellation / timeouts)
```js
const ac = new AbortController();
setTimeout(() => ac.abort(), 3000);
const res = await fetch(url, { signal: ac.signal });
// or: AbortSignal.timeout(3000)
```

---

## 7. Event Loop Deep Dive

### Phases (libuv)
```
   ┌───────────────────────────┐
┌─>│         timers            │  setTimeout, setInterval
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  deferred I/O callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  internal
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │  retrieve new I/O events
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  setImmediate
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │  socket.on('close')
   └───────────────────────────┘
```

### Microtasks vs Macrotasks
Between each phase (and after each callback), Node drains:
1. `process.nextTick` queue (highest priority)
2. Promise microtask queue

```js
setTimeout(() => console.log("timeout"), 0);
setImmediate(() => console.log("immediate"));
Promise.resolve().then(() => console.log("promise"));
process.nextTick(() => console.log("nextTick"));
console.log("sync");
// Order: sync → nextTick → promise → timeout/immediate (timeout vs immediate order varies in main module)
```

### Blocking the Event Loop
CPU-heavy sync code freezes **all** requests:
```js
app.get("/bad", (req, res) => {
  while (true) {}        // blocks everyone
});
```
Solutions: worker threads, child processes, chunking work with `setImmediate`, offloading to queue/microservice.

### Thread Pool
libuv's pool (default 4, `UV_THREADPOOL_SIZE` up to 1024) handles: `fs`, `crypto` (pbkdf2, scrypt), `zlib`, `dns.lookup`. Network I/O uses OS async mechanisms (epoll/kqueue/IOCP), not the pool.

---

## 8. Events & EventEmitter

```js
import { EventEmitter } from "node:events";

class Order extends EventEmitter {}
const order = new Order();

order.on("created", (id) => console.log("Created", id));
order.once("paid", () => console.log("Paid (once)"));
order.emit("created", 42);

order.off("created", handler);
```
- Always attach an `"error"` listener, since an unhandled `"error"` event throws.
- `emitter.setMaxListeners(n)` to avoid memory-leak warnings.
- `events.once(emitter, "ready")` returns a promise.
- Many core APIs (streams, http servers, process) are EventEmitters.

---

## 9. File System, Streams & Buffers

### fs (prefer promises API)
```js
import fs from "node:fs/promises";

await fs.writeFile("a.txt", "hello");
await fs.appendFile("a.txt", "\nworld");
const txt = await fs.readFile("a.txt", "utf8");
await fs.mkdir("dir/sub", { recursive: true });
await fs.readdir("dir", { withFileTypes: true });
await fs.stat("a.txt");
await fs.rename("a.txt", "b.txt");
await fs.rm("dir", { recursive: true, force: true });
await fs.access("a.txt");  // throws if not accessible
```
- Avoid `*Sync` methods in servers (they block). Fine for startup scripts/CLIs.

### Buffers
Raw binary data outside V8 heap.
```js
const b = Buffer.from("héllo", "utf8");
b.toString("hex"); b.toString("base64");
Buffer.alloc(10);          // zero-filled
Buffer.concat([b1, b2]);
```

### Streams
Process data in chunks: memory-efficient for large files.

Four types: **Readable, Writable, Duplex, Transform**.

```js
import { createReadStream, createWriteStream } from "node:fs";
import { pipeline } from "node:stream/promises";
import zlib from "node:zlib";

await pipeline(
  createReadStream("big.log"),
  zlib.createGzip(),
  createWriteStream("big.log.gz")
);
```
- Always use `pipeline` (handles errors + cleanup) instead of `.pipe()`.
- **Backpressure**: when writable's buffer is full, `write()` returns `false`; wait for `"drain"`. `pipeline` handles this.

Custom Transform:
```js
import { Transform } from "node:stream";
const upper = new Transform({
  transform(chunk, enc, cb) { cb(null, chunk.toString().toUpperCase()); }
});
```

Async iteration:
```js
for await (const chunk of createReadStream("a.txt")) { ... }
```

Web Streams API (`ReadableStream`) is also available globally in modern Node.

---

## 10. HTTP Server (Raw)

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  if (req.method === "GET" && req.url === "/") {
    res.writeHead(200, { "Content-Type": "application/json" });
    return res.end(JSON.stringify({ message: "Hello" }));
  }
  res.writeHead(404).end("Not found");
});

server.listen(3000, () => console.log("http://localhost:3000"));
```

Reading a request body:
```js
let body = "";
req.on("data", c => body += c);
req.on("end", () => { const json = JSON.parse(body); });
```
Raw `http` is verbose → use a framework (Express, Fastify, Koa, NestJS, Hono).

### HTTP Making Requests
```js
const res = await fetch("https://api.example.com/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "A" }),
});
const data = await res.json();
```
Other clients: `axios`, `undici` (what powers `fetch`), `got`.

---

## 11. Express.js

### Setup
```bash
npm i express
```
```js
import express from "express";
const app = express();

app.use(express.json());                    // parse JSON bodies
app.use(express.urlencoded({ extended: true }));

app.get("/", (req, res) => res.send("Hello"));

app.listen(3000, () => console.log("Listening on 3000"));
```

### Request / Response
```js
req.params   // /users/:id
req.query    // ?page=2
req.body     // parsed body
req.headers, req.cookies (cookie-parser), req.ip, req.method

res.status(201).json({ ok: true });
res.send("text"); res.redirect("/x"); res.sendFile(path);
res.set("X-Header", "v"); res.cookie("k", "v", { httpOnly: true });
```

### Routing
```js
app.get("/users/:id", handler);
app.post("/users", handler);
app.put("/users/:id", handler);
app.patch("/users/:id", handler);
app.delete("/users/:id", handler);
```
Modular routers:
```js
// routes/users.js
import { Router } from "express";
const router = Router();
router.get("/", list);
router.post("/", create);
export default router;

// app.js
app.use("/api/v1/users", usersRouter);
```

### Middleware
Functions with `(req, res, next)`. Executed in order.
```js
const logger = (req, res, next) => {
  console.log(req.method, req.url);
  next();
};
app.use(logger);
```
Types: application-level, router-level, built-in, third-party, **error-handling** (4 args).

Common third-party: `helmet`, `cors`, `morgan`, `compression`, `cookie-parser`, `express-rate-limit`, `multer` (uploads).

```js
import cors from "cors";
import helmet from "helmet";
import compression from "compression";
app.use(helmet());
app.use(cors({ origin: ["https://myapp.com"], credentials: true }));
app.use(compression());
```

### Async Error Handling
Express 5 forwards rejected promises automatically. In Express 4 wrap handlers:
```js
const asyncHandler = fn => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);
app.get("/x", asyncHandler(async (req, res) => { ... }));
```

### Centralized Error Handler (must be last)
```js
class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true;
  }
}

app.use((req, res, next) => next(new AppError("Route not found", 404)));

app.use((err, req, res, next) => {
  const status = err.statusCode || 500;
  if (status >= 500) logger.error(err);
  res.status(status).json({
    status: "error",
    message: status === 500 && process.env.NODE_ENV === "production"
      ? "Internal server error" : err.message,
  });
});
```

### File Uploads (multer)
```js
import multer from "multer";
const upload = multer({ dest: "uploads/", limits: { fileSize: 5 * 1024 * 1024 } });
app.post("/avatar", upload.single("file"), (req, res) => res.json(req.file));
```
In production, stream uploads to S3/GCS, validate MIME type & size, and scan for malware.

### Static Files & Templating
```js
app.use(express.static("public"));
app.set("view engine", "ejs");  // or pug, handlebars
```

### Alternatives
| Framework | Notes |
|---|---|
| **Fastify** | Faster, schema-based validation, plugin system |
| **NestJS** | Opinionated, TypeScript, DI, enterprise-scale |
| **Koa** | Minimal, async-first |
| **Hono** | Ultra-light, edge-friendly |

---

## 12. REST API Design

### Principles
- Resources as nouns: `/users`, `/users/42/orders`
- HTTP verbs for actions: GET, POST, PUT (replace), PATCH (partial), DELETE
- Stateless requests
- Versioning: `/api/v1/...`
- Consistent JSON response shape

### Status Codes
| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request / validation |
| 401 | Unauthenticated |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Entity |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502/503/504 | Gateway/Unavailable/Timeout |

### Pagination, Filtering, Sorting
```
GET /products?page=2&limit=20&sort=-price&category=books
```
- **Offset pagination**: simple, slower on huge tables.
- **Cursor pagination**: `?cursor=abc&limit=20`, better for large/real-time data.

### Idempotency
GET, PUT, DELETE are idempotent. For POST payments etc., support an `Idempotency-Key` header.

### Response Envelope Example
```json
{
  "data": [...],
  "meta": { "page": 1, "limit": 20, "total": 134 }
}
```

### Documentation
Use **OpenAPI/Swagger** (`swagger-ui-express`, `@fastify/swagger`).

### Other API Styles
- **GraphQL** (Apollo Server, Mercurius)
- **gRPC** (`@grpc/grpc-js`)
- **WebSockets** (`ws`, Socket.IO) for real-time
- **Server-Sent Events** for one-way streams

---

## 13. Databases

### 13.1 MongoDB (NoSQL) with Mongoose
```bash
npm i mongoose
```
```js
import mongoose from "mongoose";
await mongoose.connect(process.env.MONGO_URI);

const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true, lowercase: true },
  password: { type: String, required: true, select: false },
  role: { type: String, enum: ["user", "admin"], default: "user" },
}, { timestamps: true });

userSchema.index({ email: 1 });
export const User = mongoose.model("User", userSchema);

// CRUD
await User.create({ name: "A", email: "a@x.com", password: hash });
await User.find({ role: "user" }).select("name email").limit(10).lean();
await User.findByIdAndUpdate(id, { name: "B" }, { new: true, runValidators: true });
await User.findByIdAndDelete(id);
```
Concepts: schemas, indexes, populate (refs), aggregation pipeline, transactions (replica set), `.lean()` for performance.

### 13.2 SQL (PostgreSQL / MySQL)
**Raw driver (`pg`)** with connection pool:
```js
import pg from "pg";
const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL, max: 20 });

const { rows } = await pool.query("SELECT * FROM users WHERE id = $1", [id]); // parameterized!
```
> **Always use parameterized queries** to prevent SQL injection.

**Transactions:**
```js
const client = await pool.connect();
try {
  await client.query("BEGIN");
  await client.query("UPDATE accounts SET bal = bal - $1 WHERE id=$2", [100, 1]);
  await client.query("UPDATE accounts SET bal = bal + $1 WHERE id=$2", [100, 2]);
  await client.query("COMMIT");
} catch (e) { await client.query("ROLLBACK"); throw e; }
finally { client.release(); }
```

### 13.3 ORMs / Query Builders
| Tool | Notes |
|---|---|
| **Prisma** | Type-safe, schema file, migrations, great DX |
| **Drizzle** | Lightweight, SQL-like, TypeScript-first |
| **Sequelize** | Mature, Active Record style |
| **TypeORM** | Decorators, TS |
| **Knex** | Query builder + migrations |

Prisma example:
```prisma
model User {
  id    Int    @id @default(autoincrement())
  email String @unique
  posts Post[]
}
```
```js
const user = await prisma.user.findUnique({ where: { id }, include: { posts: true } });
```
Run migrations: `npx prisma migrate dev` (dev), `npx prisma migrate deploy` (prod).

### 13.4 Redis (cache, sessions, queues, rate limit)
```js
import { createClient } from "redis";
const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

await redis.set("user:1", JSON.stringify(user), { EX: 3600 });
const cached = await redis.get("user:1");
```
**Cache-aside pattern:** check cache → miss → query DB → store in cache with TTL → return. Invalidate on writes.

### 13.5 Database Best Practices
- Use connection pooling; never open a connection per request.
- Add indexes for frequent filters/joins; inspect with `EXPLAIN`.
- Avoid N+1 queries (use joins/`populate`/`include`/DataLoader).
- Use migrations; never hand-edit prod schemas.
- Set query timeouts; handle reconnects.
- Backups + restore drills.

---

## 14. Authentication & Authorization

### 14.1 Password Hashing
```js
import bcrypt from "bcrypt";      // or argon2 (preferred)
const hash = await bcrypt.hash(password, 12);
const ok = await bcrypt.compare(password, hash);
```
Never store plain passwords; never use MD5/SHA1 alone.

### 14.2 JWT (JSON Web Tokens)
```js
import jwt from "jsonwebtoken";

const accessToken = jwt.sign({ sub: user.id, role: user.role }, process.env.JWT_SECRET, { expiresIn: "15m" });
const refreshToken = jwt.sign({ sub: user.id }, process.env.JWT_REFRESH_SECRET, { expiresIn: "7d" });

// middleware
const auth = (req, res, next) => {
  const token = req.headers.authorization?.split(" ")[1];
  if (!token) return res.status(401).json({ message: "Unauthorized" });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch { res.status(401).json({ message: "Invalid token" }); }
};

const authorize = (...roles) => (req, res, next) =>
  roles.includes(req.user.role) ? next() : res.status(403).json({ message: "Forbidden" });

app.delete("/users/:id", auth, authorize("admin"), deleteUser);
```
**Best practices**
- Short-lived access tokens + rotating refresh tokens.
- Store refresh token in **httpOnly, Secure, SameSite** cookie; keep a server-side allowlist/denylist to support revocation.
- Use strong secrets (or RS256/ES256 key pairs); never put sensitive data in the payload (it's only base64-encoded, not encrypted).

### 14.3 Sessions
`express-session` + Redis store; cookie `httpOnly`, `secure`, `sameSite`. Good for server-rendered apps.

### 14.4 OAuth 2.0 / OIDC / SSO
`passport` (Google, GitHub strategies), `openid-client`, or managed providers (Auth0, Clerk, Cognito, Keycloak).

### 14.5 Other
- 2FA/MFA (TOTP via `otplib`), email verification, password reset tokens (hashed, single-use, short expiry).
- RBAC (roles) / ABAC / permissions.
- Rate-limit login endpoints; lock out after repeated failures.

---

## 15. Validation & Error Handling

### Input Validation
Never trust client input. Validate body, params, query, headers.
```js
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
  password: z.string().min(8),
  age: z.number().int().min(18).optional(),
});

const validate = schema => (req, res, next) => {
  const result = schema.safeParse(req.body);
  if (!result.success) return res.status(400).json({ errors: result.error.flatten() });
  req.body = result.data;
  next();
};
app.post("/users", validate(createUserSchema), createUser);
```
Alternatives: Joi, express-validator, Yup, Ajv (JSON Schema; used by Fastify).

### Error Categories
| Operational | Programmer |
|---|---|
| Invalid input, DB down, timeout, 404 | Bugs: TypeError, undefined access |
| Handle gracefully, respond | Log + crash + restart (let process manager restart) |

### Process-Level Handlers
```js
process.on("unhandledRejection", (err) => { logger.fatal(err); shutdown(1); });
process.on("uncaughtException", (err) => { logger.fatal(err); shutdown(1); });
```
After `uncaughtException` the process state is unreliable: log, close gracefully, exit; let PM2/Docker/K8s restart it.

---

## 16. Project Structure & Architecture

### Recommended Layout
```
project/
├── src/
│   ├── config/          # env, db, redis, logger config
│   ├── modules/
│   │   └── users/
│   │       ├── user.routes.js
│   │       ├── user.controller.js   # HTTP layer
│   │       ├── user.service.js      # business logic
│   │       ├── user.repository.js   # data access
│   │       ├── user.model.js
│   │       └── user.validation.js
│   ├── middlewares/     # auth, error, rate-limit
│   ├── utils/           # helpers, AppError
│   ├── jobs/            # queues/workers/cron
│   ├── app.js           # express app (no listen)
│   └── server.js        # listen + graceful shutdown
├── tests/
├── .env.example
├── Dockerfile
├── package.json
└── README.md
```
Separate `app.js` from `server.js` so tests can import `app` without opening a port.

### Layered Architecture
**Route → Controller → Service → Repository → DB**
- Controllers: parse request, call service, shape response.
- Services: business rules, transactions, no `req/res`.
- Repositories: DB queries only.

### Principles & Patterns
- SOLID, DRY, separation of concerns
- Dependency Injection (manual, or `awilix`/NestJS)
- Repository pattern, Factory, Singleton (module cache), Observer (events)
- 12-Factor App methodology

### Monolith vs Microservices
Start with a **modular monolith**; split into services when scale/team boundaries demand. Communicate via REST, gRPC, or message brokers (RabbitMQ, Kafka, SQS, NATS).

---

## 17. Configuration & Environment

### Environment Variables
```bash
# .env  (NEVER commit)
NODE_ENV=production
PORT=3000
DATABASE_URL=postgres://...
JWT_SECRET=change-me
```
```js
// Node 20.6+: node --env-file=.env app.js
// or: import "dotenv/config";
```
### Validate Config at Startup (fail fast)
```js
import { z } from "zod";
const env = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
}).parse(process.env);
export default env;
```
- Commit `.env.example`, not `.env`.
- Production secrets: AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault, Doppler, or platform env settings, not in the repo or image.
- `NODE_ENV=production` enables Express/library optimizations (caching templates, less verbose errors).

---

## 18. Logging & Monitoring

### Logging
- `console.log` is fine for dev; use a structured logger in prod: **pino** (fastest) or **winston**.
```js
import pino from "pino";
export const logger = pino({
  level: process.env.LOG_LEVEL || "info",
  redact: ["req.headers.authorization", "password"],
});
logger.info({ userId: 1 }, "User logged in");
```
- Log as **JSON** to stdout; let the platform (Docker/K8s/CloudWatch/Datadog/ELK/Loki) collect it.
- Use log levels: `fatal, error, warn, info, debug, trace`.
- Add **request/correlation IDs** (`pino-http`, `AsyncLocalStorage`) to trace a request across logs/services.
- Never log secrets, tokens, full card numbers, or PII.

### HTTP Request Logging
`morgan` (simple) or `pino-http` (structured).

### Health Checks
```js
app.get("/healthz", (req, res) => res.json({ status: "ok" }));          // liveness
app.get("/readyz", async (req, res) => {                                // readiness
  try { await db.ping(); res.json({ status: "ready" }); }
  catch { res.status(503).json({ status: "not ready" }); }
});
```

### Monitoring & Observability
- **Metrics**: Prometheus (`prom-client`) + Grafana: request rate, latency (p50/p95/p99), error rate, event-loop lag, heap usage, GC.
- **Tracing**: OpenTelemetry (`@opentelemetry/sdk-node`), Jaeger/Tempo/Datadog.
- **Error tracking**: Sentry.
- **APM**: Datadog, New Relic, Elastic APM.
- **Alerts** on error rate, latency, saturation, restarts.

---

## 19. Testing

### Types
Unit → Integration → End-to-End; follow the testing pyramid (many unit, fewer integration, few E2E).

### Built-in Test Runner (Node 18+)
```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("adds", () => assert.equal(1 + 1, 2));
// run: node --test
```

### Jest / Vitest
```js
describe("UserService", () => {
  it("creates a user", async () => {
    const repo = { create: vi.fn().mockResolvedValue({ id: 1 }) };
    const svc = new UserService(repo);
    expect(await svc.create({ name: "A" })).toEqual({ id: 1 });
    expect(repo.create).toHaveBeenCalledTimes(1);
  });
});
```

### API Testing (Supertest)
```js
import request from "supertest";
import app from "../src/app.js";

it("GET /health", async () => {
  const res = await request(app).get("/healthz");
  expect(res.status).toBe(200);
});
```

### Practices
- Use a separate test DB (or Testcontainers for real Postgres/Redis in Docker).
- Mock external services (`nock`, `msw`).
- Seed/reset data between tests.
- Measure coverage (`c8`, `jest --coverage`) but don't chase 100%.
- Run tests, lint, type-check, and audit in CI on every PR.

---

## 20. Security Best Practices

### Checklist (OWASP-aligned)
| Threat | Mitigation |
|---|---|
| Injection (SQL/NoSQL/command) | Parameterized queries, validate/sanitize input, avoid `eval`, `exec` with user input |
| Broken auth | Strong hashing, short-lived JWT, MFA, rate limiting |
| XSS | Escape output, CSP header, `helmet`, sanitize HTML (`DOMPurify`/`sanitize-html`) |
| CSRF | SameSite cookies, CSRF tokens for cookie-based auth |
| NoSQL injection | `express-mongo-sanitize`, validate types (reject objects like `{ "$gt": "" }`) |
| Sensitive data exposure | HTTPS/TLS everywhere, encrypt at rest, don't leak stack traces |
| Mass assignment | Whitelist fields (validation schemas), never `User.create(req.body)` blindly |
| Brute force / DoS | `express-rate-limit`, request size limits, timeouts |
| Insecure dependencies | `npm audit`, Dependabot/Renovate, Snyk, lockfile, minimal deps |
| Prototype pollution | Validate JSON keys, avoid deep-merge of untrusted input, `Object.create(null)` |
| ReDoS | Avoid catastrophic regexes; use `safe-regex` / RE2 |
| SSRF | Allowlist outbound hosts; block internal IP ranges |
| Path traversal | `path.resolve` + verify prefix; never join raw user input into file paths |
| Secrets leakage | Env/secret manager, `.gitignore`, secret scanning (gitleaks) |

### Essential Middleware
```js
import helmet from "helmet";
import rateLimit from "express-rate-limit";

app.use(helmet());
app.use(express.json({ limit: "10kb" }));
app.use(rateLimit({ windowMs: 15 * 60 * 1000, limit: 100, standardHeaders: true }));
app.disable("x-powered-by");
app.set("trust proxy", 1);   // when behind a reverse proxy/load balancer
```

### Other
- Run as **non-root** in containers.
- Use HTTPS (terminate TLS at Nginx/ALB/Cloudflare); HSTS.
- Strict CORS allowlist, never `*` with credentials.
- Principle of least privilege for DB users & cloud IAM.
- Node.js Permission Model (`--permission`) and keep Node patched.
- Pin/verify dependencies; consider `npm ci --ignore-scripts` where feasible; enable 2FA on npm.

---

## 21. Performance & Scaling

### Measure First
- `node --prof`, `node --inspect` + Chrome DevTools, `clinic.js` (doctor/flame/bubbleprof), `0x`, `autocannon`/`k6`/`wrk` for load tests.
- Track event-loop lag (`perf_hooks.monitorEventLoopDelay`).

### Code-Level Tips
- Never block the event loop (no sync fs/crypto/JSON.parse on huge payloads in handlers).
- Use streams for large data.
- Cache aggressively (in-memory LRU, Redis, HTTP caching headers, CDN).
- Batch & parallelize independent I/O with `Promise.all` (with concurrency limits).
- Use `.lean()`/projections/`select` to fetch less data; paginate.
- Enable **gzip/brotli** compression (or at reverse proxy).
- Reuse connections (HTTP keep-alive agents, DB pools).
- Avoid memory leaks: unbounded caches, lingering listeners/timers, global arrays, closures holding big objects.
- Consider faster frameworks (Fastify) or JSON serialization (`fast-json-stringify`).

### Memory
```bash
node --max-old-space-size=2048 app.js    # set heap limit (MB)
node --inspect app.js                    # take heap snapshots in DevTools
```
Set container memory limits and align `--max-old-space-size` (~75% of limit).

### Using Multiple CPU Cores
**Cluster module** (one worker per core):
```js
import cluster from "node:cluster";
import os from "node:os";

if (cluster.isPrimary) {
  for (let i = 0; i < os.availableParallelism(); i++) cluster.fork();
  cluster.on("exit", () => cluster.fork());   // respawn
} else {
  import("./server.js");
}
```
In practice, use **PM2 cluster mode** or run **multiple container replicas** behind a load balancer (Kubernetes/ECS).

**Worker threads** (CPU-bound tasks, shared memory):
```js
import { Worker, isMainThread, parentPort, workerData } from "node:worker_threads";

if (isMainThread) {
  const w = new Worker(new URL(import.meta.url), { workerData: 40 });
  w.on("message", r => console.log("fib:", r));
} else {
  const fib = n => n < 2 ? n : fib(n - 1) + fib(n - 2);
  parentPort.postMessage(fib(workerData));
}
```
Use a pool (`piscina`) for repeated tasks.

### Horizontal Scaling Requirements
- **Stateless** services: no in-memory sessions; use Redis/DB.
- Shared storage for files (S3).
- Sticky sessions only if absolutely needed (WebSockets: use Redis adapter for Socket.IO).
- Load balancer (Nginx, HAProxy, ALB) + auto-scaling.

### Caching Layers
Browser cache → CDN → reverse proxy → app cache (Redis) → DB (query cache/read replicas).

### Database Scaling
Indexes → query optimization → read replicas → partitioning/sharding → caching.

---

## 22. Advanced Topics

### 22.1 Background Jobs & Queues
**BullMQ** (Redis-based):
```js
import { Queue, Worker } from "bullmq";
const connection = { host: "localhost", port: 6379 };

const emailQueue = new Queue("email", { connection });
await emailQueue.add("welcome", { to: "a@x.com" }, { attempts: 3, backoff: { type: "exponential", delay: 1000 } });

new Worker("email", async job => sendEmail(job.data), { connection, concurrency: 5 });
```
Use for emails, image processing, reports, webhooks. Make jobs **idempotent**; add retries, DLQ, and monitoring (Bull Board).

Scheduled tasks: `node-cron`, BullMQ repeatable jobs, or platform cron (K8s CronJob).

### 22.2 WebSockets & Real-Time
```js
import { Server } from "socket.io";
const io = new Server(httpServer, { cors: { origin: "https://myapp.com" } });
io.on("connection", socket => {
  socket.join("room1");
  socket.on("message", msg => io.to("room1").emit("message", msg));
});
```
Scale with `@socket.io/redis-adapter`. Authenticate on handshake.

### 22.3 GraphQL
Apollo Server / GraphQL Yoga + DataLoader (batching, avoids N+1), depth/complexity limiting, persisted queries.

### 22.4 Message Brokers & Event-Driven Design
RabbitMQ (routing, work queues), Kafka (event log, high throughput), SQS/SNS, NATS. Patterns: pub/sub, outbox, saga, CQRS, event sourcing.

### 22.5 AsyncLocalStorage (request context)
```js
import { AsyncLocalStorage } from "node:async_hooks";
const als = new AsyncLocalStorage();
app.use((req, res, next) => als.run({ reqId: crypto.randomUUID() }, next));
const getReqId = () => als.getStore()?.reqId;
```

### 22.6 Resilience Patterns
- **Timeouts** on every outbound call.
- **Retries** with exponential backoff + jitter (only for idempotent ops).
- **Circuit breaker** (`opossum`).
- **Bulkheads**, **rate limiting**, **graceful degradation**, **fallbacks**.

### 22.7 Graceful Shutdown
```js
const server = app.listen(PORT);

async function shutdown(signal) {
  logger.info(`${signal} received, shutting down`);
  server.close(async () => {          // stop accepting new connections, finish in-flight
    await db.end(); await redis.quit();
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 10_000).unref();  // force exit
}
process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT",  () => shutdown("SIGINT"));
```
Critical on Kubernetes/Docker, which send `SIGTERM` before killing. Also fail readiness probe during shutdown.

### 22.8 Native Addons & WASM
N-API / `node-addon-api`, `napi-rs` (Rust), WebAssembly for CPU-heavy portable code.

### 22.9 CLI Tools
`commander`, `yargs`, `inquirer`, `chalk`; `#!/usr/bin/env node` shebang + `"bin"` in package.json.

### 22.10 Diagnostics
`--inspect`, heap snapshots, CPU profiles, `process.report`, `node --trace-warnings`, `--trace-gc`, `diagnostics_channel`.

### 22.11 Modern Node Features (stay current)
Built-in `fetch`, `node:test`, `--watch`, `--env-file`, permission model, single-executable apps (SEA), `require(esm)` support in recent versions, built-in WebSocket client, type stripping for TS in latest releases. Check release notes for your version.

---

## 23. TypeScript with Node.js

```bash
npm i -D typescript tsx @types/node
npx tsc --init
```
`tsconfig.json` essentials:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "sourceMap": true
  }
}
```
Scripts:
```json
"dev": "tsx watch src/server.ts",
"build": "tsc",
"start": "node dist/server.js"
```
- Develop with `tsx`/`ts-node`; **ship compiled JS** in production.
- Type your Express handlers: `Request<Params, ResBody, ReqBody, Query>`.
- Derive types from validators: `type CreateUser = z.infer<typeof createUserSchema>`.
- Consider NestJS for large TS codebases.

---

## 24. Deployment & DevOps

### 24.1 Process Managers
**PM2**
```bash
npm i -g pm2
pm2 start dist/server.js -i max --name api   # cluster mode
pm2 logs; pm2 monit; pm2 reload api          # zero-downtime reload
pm2 startup && pm2 save                      # survive reboots
```
`ecosystem.config.js` for declarative config. In containerized setups, let the orchestrator handle restarts instead.

### 24.2 Docker (production-grade, multi-stage)
```dockerfile
# ---- build stage ----
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

# ---- runtime stage ----
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --from=build --chown=node:node /app/package.json ./
USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/healthz || exit 1
CMD ["node", "dist/server.js"]
```
`.dockerignore`:
```
node_modules
.git
.env
dist
npm-debug.log
```
Tips: pin base image versions, use slim/alpine/distroless, run as non-root, use `tini`/`--init` for signal handling, scan images (Trivy), keep one process per container, don't bake secrets into images.

### 24.3 docker-compose (local dev)
```yaml
services:
  api:
    build: .
    ports: ["3000:3000"]
    env_file: .env
    depends_on: [db, redis]
  db:
    image: postgres:16
    environment: { POSTGRES_PASSWORD: pass }
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:
    image: redis:7
volumes:
  pgdata:
```

### 24.4 Reverse Proxy (Nginx)
```nginx
server {
  listen 443 ssl http2;
  server_name api.example.com;

  ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;       # WebSockets
    proxy_set_header Connection "upgrade";
  }
}
```
Benefits: TLS termination, gzip, static file serving, load balancing, rate limiting, buffering slow clients. Free certs via Let's Encrypt (certbot).

### 24.5 Where to Deploy
| Option | Use when |
|---|---|
| VPS (EC2, DigitalOcean) + PM2/Nginx | Full control, small/medium |
| PaaS (Render, Railway, Fly.io, Heroku) | Fast, minimal ops |
| Containers (ECS/Fargate, Cloud Run, AKS, GKE, EKS) | Scalable, production standard |
| Kubernetes | Large-scale, many services |
| Serverless (Lambda, Cloud Functions, Vercel/Netlify functions) | Spiky traffic, event-driven; watch cold starts & connection limits |
| Edge (Cloudflare Workers, Deno Deploy) | Ultra-low latency (not full Node API) |

### 24.6 CI/CD (GitHub Actions example)
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: pass }
        ports: ["5432:5432"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm audit --audit-level=high
      - run: npm run build
```
Pipeline: lint → test → build → security scan → build image → push to registry → deploy (staging → prod) with rollbacks. Use blue/green or rolling/canary deployments for zero downtime.

### 24.7 Kubernetes Essentials
- `Deployment` (replicas, rolling update), `Service`, `Ingress`
- `livenessProbe` / `readinessProbe` → `/healthz`, `/readyz`
- Resource `requests`/`limits`, HPA autoscaling
- `ConfigMap` / `Secret`
- Handle `SIGTERM` + `terminationGracePeriodSeconds`

---

## 25. Production Checklist

**Code & Config**
- [ ] `NODE_ENV=production`, LTS Node version pinned (`engines`, `.nvmrc`, Docker tag)
- [ ] Config validated at startup; secrets from a secret manager
- [ ] Lockfile committed; `npm ci` for installs
- [ ] Compiled output (TS) deployed; devDependencies excluded

**Reliability**
- [ ] Global error handler + `unhandledRejection`/`uncaughtException` handlers
- [ ] Graceful shutdown on SIGTERM/SIGINT
- [ ] Health/readiness endpoints
- [ ] Timeouts, retries, circuit breakers on external calls
- [ ] DB connection pooling, migrations automated
- [ ] Process manager / orchestrator restarts crashed processes
- [ ] Idempotent background jobs with retries

**Security**
- [ ] HTTPS/TLS, HSTS, `helmet`, strict CORS
- [ ] Input validation everywhere, output encoding
- [ ] Rate limiting, body size limits
- [ ] Passwords hashed (argon2/bcrypt); secure JWT/session handling
- [ ] `npm audit` / Dependabot / image scanning in CI
- [ ] Non-root container, least-privilege IAM/DB users
- [ ] No secrets in repo, logs, or images

**Observability**
- [ ] Structured JSON logs with request IDs, PII redacted
- [ ] Metrics (RED/USE), dashboards, alerts
- [ ] Distributed tracing, error tracking (Sentry)
- [ ] Log retention & centralization

**Performance & Scale**
- [ ] Load tested; p95/p99 targets known
- [ ] Caching (Redis/CDN/HTTP headers), compression
- [ ] Multiple instances behind a load balancer; stateless app
- [ ] Indexes verified; slow query monitoring
- [ ] Memory/CPU limits set; heap usage monitored

**Operations**
- [ ] CI/CD with automated tests and rollback strategy
- [ ] Database backups + tested restores
- [ ] Runbooks, on-call alerts, incident process
- [ ] API docs (OpenAPI) and versioning policy

---

## 26. Interview Quick Reference

| Question | Short Answer |
|---|---|
| Is Node.js single-threaded? | JS runs on one thread, but libuv uses a thread pool + OS async I/O under the hood |
| `process.nextTick` vs `setImmediate`? | `nextTick` runs before the event loop continues (microtask-like, highest priority); `setImmediate` runs in the check phase |
| `require` vs `import`? | CJS sync/dynamic vs ESM async/static with top-level await |
| What is middleware? | Function in the request pipeline with access to `req`, `res`, `next` |
| Cluster vs worker threads? | Cluster = multiple processes sharing a port (scale I/O across cores); workers = threads in a process for CPU-heavy tasks |
| What is backpressure? | Mechanism preventing a fast producer from overwhelming a slow consumer in streams |
| How to avoid callback hell? | Promises, async/await, modularization |
| `spawn` vs `exec` vs `fork`? | `spawn` streams output; `exec` buffers output via shell; `fork` spawns a Node process with IPC channel |
| How do you handle uncaught errors? | Centralized handler, process-level handlers, log, graceful shutdown, auto-restart |
| How to scale a Node app? | Stateless design, clustering/replicas, load balancer, caching, queues, DB scaling |
| JWT vs sessions? | JWT stateless/self-contained (harder to revoke); sessions stateful server-side (easy revoke) |
| Why not store JWT in localStorage? | XSS can steal it; prefer httpOnly cookies |
| What blocks the event loop? | Sync I/O, heavy loops, large JSON parse, catastrophic regex, sync crypto |
| What is libuv? | C library giving Node its event loop, async I/O, thread pool |
| Stream types? | Readable, Writable, Duplex, Transform |

---

## 27. Learning Roadmap

**Phase 1: Foundations (1–2 weeks)**
JS fundamentals (ES6+, closures, promises), Node basics, modules, npm, `fs`, `path`, `http`.

**Phase 2: Backend Core (2–4 weeks)**
Express, REST APIs, middleware, MongoDB/PostgreSQL, validation, JWT auth, error handling, Postman. *Project: Todo/Blog REST API with auth.*

**Phase 3: Intermediate (3–4 weeks)**
Streams, events, file uploads, Redis caching, testing (Jest/Supertest), logging, Docker basics, TypeScript, Prisma. *Project: E-commerce API with roles, pagination, uploads.*

**Phase 4: Advanced (4–6 weeks)**
Event loop internals, worker threads/cluster, queues (BullMQ), WebSockets, security hardening, performance profiling, CI/CD. *Project: Real-time chat or job-processing system.*

**Phase 5: Production & Architecture (ongoing)**
Kubernetes, observability stack, microservices, message brokers, DDD, load testing, cloud (AWS/GCP), infrastructure as code (Terraform). *Project: Deploy a multi-service app with monitoring and CI/CD.*

### Recommended Resources
- Official docs: nodejs.org/docs, nodejs.org/learn
- Node.js Best Practices: github.com/goldbergyoni/nodebestpractices
- Express docs: expressjs.com
- OWASP Cheat Sheet Series & Node.js Security guidelines
- "Node.js Design Patterns" (Casciaro & Mammino)
- 12factor.net

---

*End of notes. Keep practicing by building projects: that's where the concepts stick.*

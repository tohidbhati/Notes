# Node.js Basics: Notes for Beginners

A simple, practical guide. No advanced topics. Every section has small examples you can run yourself.

---

## Table of Contents

1. [What is Node.js?](#1-what-is-nodejs)
2. [Installing Node.js](#2-installing-nodejs)
3. [Your First Program](#3-your-first-program)
4. [JavaScript Refresher](#4-javascript-refresher)
5. [Modules](#5-modules)
6. [npm and package.json](#6-npm-and-packagejson)
7. [Built-in Modules](#7-built-in-modules)
8. [Working with Files (fs)](#8-working-with-files-fs)
9. [Asynchronous Code](#9-asynchronous-code)
10. [Events](#10-events)
11. [Building a Simple Web Server](#11-building-a-simple-web-server)
12. [Intro to Express](#12-intro-to-express)
13. [Environment Variables](#13-environment-variables)
14. [Common Errors and Fixes](#14-common-errors-and-fixes)
15. [Mini Project: To-Do List API](#15-mini-project-to-do-list-api)
16. [Cheat Sheet](#16-cheat-sheet)
17. [What to Learn Next](#17-what-to-learn-next)

---

## 1. What is Node.js?

- **Node.js** lets you run **JavaScript outside the browser** (on your computer or a server).
- It is built on Chrome's **V8 JavaScript engine**.
- It is **not** a language or a framework. It is a **runtime environment**.

### What can you build with it?
- Web servers and REST APIs
- Command-line tools
- Real-time apps (chat, notifications)
- Scripts to automate tasks

### Why people like it
| Feature | Meaning |
|---|---|
| Same language everywhere | Use JavaScript for both frontend and backend |
| Fast | V8 engine compiles JS to machine code |
| Non-blocking (async) | Can handle many requests without waiting for slow tasks |
| Huge ecosystem | npm has over a million packages |

### Browser JS vs Node.js
| Browser | Node.js |
|---|---|
| Has `window`, `document` (DOM) | No DOM. Has `process`, `global` |
| Used for web pages | Used for servers and tools |
| Cannot read your files | Can read and write files |

---

## 2. Installing Node.js

1. Go to [nodejs.org](https://nodejs.org).
2. Download the **LTS** version (Long Term Support, the stable one).
3. Install with default options.

### Check installation
Open a terminal (Command Prompt, PowerShell or Terminal):

```bash
node -v      # shows Node version, e.g. v22.x.x
npm -v       # shows npm version
```

### Recommended editor
**VS Code** (free) from [code.visualstudio.com](https://code.visualstudio.com).

### The REPL (try code instantly)
Type `node` in the terminal:

```bash
$ node
> 2 + 3
5
> console.log("Hi")
Hi
> .exit
```

---

## 3. Your First Program

1. Make a folder: `mkdir my-first-app` then `cd my-first-app`
2. Create a file `hello.js`:

```js
console.log("Hello, Node.js!");
```

3. Run it:

```bash
node hello.js
```

Output:
```text
Hello, Node.js!
```

---

## 4. JavaScript Refresher

You need only these basics to start with Node.

### Variables
```js
let name = "Asha";       // can change
const age = 20;          // cannot be reassigned
// avoid "var" (old style)
```

### Data types
```js
let text = "hello";          // string
let num = 42;                // number
let isOk = true;             // boolean
let nothing = null;          // null
let notSet;                  // undefined
let list = [1, 2, 3];        // array
let user = { name: "Ravi", age: 25 };  // object
```

### Functions
```js
function add(a, b) {
  return a + b;
}

// Arrow function (shorter)
const multiply = (a, b) => a * b;

console.log(add(2, 3));       // 5
console.log(multiply(2, 3));  // 6
```

### Template strings
```js
const name = "Asha";
console.log(`Hello, ${name}!`);
```

### Arrays and loops
```js
const fruits = ["apple", "banana", "mango"];

fruits.forEach(f => console.log(f));

const upper = fruits.map(f => f.toUpperCase());
const long = fruits.filter(f => f.length > 5);
```

### Objects
```js
const user = { name: "Ravi", age: 25 };
console.log(user.name);
user.city = "Jaipur";

const { name, age } = user;   // destructuring
```

### Conditions
```js
if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

---

## 5. Modules

A **module** is just a file with code you can reuse in other files.

### 5.1 CommonJS (classic Node style)

**math.js**
```js
function add(a, b) {
  return a + b;
}
function subtract(a, b) {
  return a - b;
}

module.exports = { add, subtract };
```

**app.js**
```js
const { add, subtract } = require("./math");

console.log(add(5, 3));       // 8
console.log(subtract(5, 3));  // 2
```

### 5.2 ES Modules (modern style)

Either name your files `.mjs`, or add this to `package.json`:
```json
{ "type": "module" }
```

**math.js**
```js
export function add(a, b) {
  return a + b;
}
export default function greet(name) {
  return `Hi ${name}`;
}
```

**app.js**
```js
import greet, { add } from "./math.js";

console.log(add(2, 3));
console.log(greet("Asha"));
```

### Quick comparison
| | CommonJS | ES Modules |
|---|---|---|
| Import | `require()` | `import ... from` |
| Export | `module.exports` | `export` / `export default` |
| File extension in import | Optional | Required (`./math.js`) |

> Pick **one** style per project and stay consistent. These notes use CommonJS for most examples because it works with no setup.

---

## 6. npm and package.json

**npm** (Node Package Manager) installs and manages libraries (called *packages*).

### Start a project
```bash
npm init -y
```
This creates `package.json`, the file that describes your project.

```json
{
  "name": "my-first-app",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {}
}
```

### Installing packages
```bash
npm install express           # add a package to this project
npm install nodemon --save-dev   # only needed during development
npm install -g nodemon        # install globally (available everywhere)
npm uninstall express         # remove
npm install                   # install everything listed in package.json
```

### What gets created
| Item | Purpose |
|---|---|
| `node_modules/` | Downloaded packages (never upload this to Git) |
| `package-lock.json` | Locks exact versions |
| `.gitignore` | Add `node_modules` to this file |

### npm scripts
In `package.json`:
```json
"scripts": {
  "start": "node index.js",
  "dev": "nodemon index.js"
}
```
Run them:
```bash
npm start          # "start" can be run without "run"
npm run dev        # other scripts need "run"
```

> **nodemon** restarts your app automatically whenever you save a file. Very handy.

### Using a package
```js
const chalk = require("chalk");   // after: npm install chalk@4
console.log(chalk.green("Success!"));
```

---

## 7. Built-in Modules

These come with Node. No installation needed.

| Module | Use |
|---|---|
| `fs` | Read and write files |
| `path` | Work with file paths |
| `os` | Info about your computer |
| `http` | Create web servers |
| `events` | Event handling |
| `crypto` | Hashing and encryption |

### path
```js
const path = require("path");

console.log(path.join("folder", "file.txt"));   // folder/file.txt
console.log(path.basename("/a/b/notes.txt"));   // notes.txt
console.log(path.extname("notes.txt"));         // .txt
console.log(__dirname);   // folder of current file (CommonJS)
console.log(__filename);  // full path of current file
```

### os
```js
const os = require("os");

console.log(os.platform());           // win32, linux, darwin
console.log(os.totalmem() / 1e9, "GB");
console.log(os.cpus().length, "CPU cores");
console.log(os.homedir());
```

### process (global, no require needed)
```js
console.log(process.argv);          // command-line arguments
console.log(process.cwd());         // current working directory
console.log(process.env.PATH);      // environment variables
process.exit(0);                    // stop the program
```

Example with arguments:
```bash
node app.js Asha
```
```js
const name = process.argv[2];   // "Asha"
console.log(`Hello ${name}`);
```

---

## 8. Working with Files (fs)

### Read a file
```js
const fs = require("fs");

// Asynchronous (preferred)
fs.readFile("notes.txt", "utf8", (err, data) => {
  if (err) {
    console.error("Error:", err.message);
    return;
  }
  console.log(data);
});

// Synchronous (blocks the program, fine for small scripts)
const data = fs.readFileSync("notes.txt", "utf8");
```

### Write a file
```js
fs.writeFile("output.txt", "Hello file!", (err) => {
  if (err) throw err;
  console.log("File saved");
});
```
`writeFile` **overwrites** the file. Use `appendFile` to add to the end:
```js
fs.appendFile("output.txt", "\nNew line", (err) => {
  if (err) throw err;
});
```

### Other common operations
```js
fs.existsSync("notes.txt");            // true or false
fs.unlink("old.txt", cb);              // delete file
fs.mkdir("newFolder", cb);             // create folder
fs.readdir(".", (err, files) => {      // list files in a folder
  console.log(files);
});
fs.rename("a.txt", "b.txt", cb);       // rename
```

### Modern way: promises
```js
const fs = require("fs/promises");

async function main() {
  const data = await fs.readFile("notes.txt", "utf8");
  console.log(data);
}
main();
```

### Working with JSON files
```js
const fs = require("fs");

const users = [{ name: "Asha" }, { name: "Ravi" }];

// Save
fs.writeFileSync("users.json", JSON.stringify(users, null, 2));

// Load
const loaded = JSON.parse(fs.readFileSync("users.json", "utf8"));
console.log(loaded[0].name);   // Asha
```

---

## 9. Asynchronous Code

This is the most important idea in Node.

### Sync vs Async
- **Synchronous:** one task at a time. Each line waits for the previous one.
- **Asynchronous:** start a slow task (file read, network call), keep running other code, and handle the result when it is ready.

```js
console.log("1. Start");

setTimeout(() => {
  console.log("2. Inside timeout (after 2 sec)");
}, 2000);

console.log("3. End");
```
Output order:
```text
1. Start
3. End
2. Inside timeout (after 2 sec)
```

### Three ways to handle async code

**1. Callbacks (oldest)**
```js
fs.readFile("a.txt", "utf8", (err, data) => {
  if (err) return console.error(err);
  console.log(data);
});
```
Too many nested callbacks create messy "callback hell", which is why we have the next two.

**2. Promises**
```js
const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

wait(1000)
  .then(() => console.log("Done waiting"))
  .catch((err) => console.error(err));
```

**3. async / await (best, easiest to read)**
```js
async function run() {
  try {
    console.log("Waiting...");
    await wait(1000);
    console.log("Done!");
  } catch (err) {
    console.error("Something failed:", err.message);
  }
}
run();
```

### Rules for async/await
- `await` only works inside an `async` function (or at the top level of ES modules).
- An `async` function always returns a **Promise**.
- Wrap in `try...catch` to handle errors.

### Fetching data from the internet (Node 18+)
```js
async function getTodo() {
  const res = await fetch("https://jsonplaceholder.typicode.com/todos/1");
  const data = await res.json();
  console.log(data);
}
getTodo();
```

### The Event Loop (simple idea)
Node runs your JavaScript on **one thread**. Slow tasks (files, network) are handed to the system, and when they finish, their callbacks are queued and run when your code is free. That is why Node can handle many users at once without freezing, as long as you do not block it with heavy calculations.

---

## 10. Events

Node uses an event-driven style: *"when X happens, do Y."*

```js
const EventEmitter = require("events");
const emitter = new EventEmitter();

// Listen for an event
emitter.on("greet", (name) => {
  console.log(`Hello, ${name}!`);
});

// Trigger the event
emitter.emit("greet", "Asha");
```

Real-life examples: a web server emits a `request` event for every visitor; a stream emits `data` when a chunk arrives.

---

## 11. Building a Simple Web Server

Using only Node's built-in `http` module.

**server.js**
```js
const http = require("http");

const server = http.createServer((req, res) => {
  if (req.url === "/") {
    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end("Welcome to the home page");
  } else if (req.url === "/about") {
    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end("About page");
  } else if (req.url === "/api/user") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ name: "Asha", age: 20 }));
  } else {
    res.writeHead(404, { "Content-Type": "text/plain" });
    res.end("Page not found");
  }
});

server.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

Run `node server.js` and open `http://localhost:3000` in your browser.

### Common HTTP status codes
| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad request (client error) |
| 401 | Unauthorized |
| 404 | Not found |
| 500 | Server error |

### HTTP methods
| Method | Usual purpose |
|---|---|
| GET | Read data |
| POST | Create data |
| PUT / PATCH | Update data |
| DELETE | Remove data |

Writing everything by hand gets tedious, so most people use **Express**.

---

## 12. Intro to Express

**Express** is the most popular web framework for Node. It makes servers much shorter and cleaner.

### Setup
```bash
mkdir express-demo
cd express-demo
npm init -y
npm install express
```

### Hello Express
**index.js**
```js
const express = require("express");
const app = express();
const PORT = 3000;

app.get("/", (req, res) => {
  res.send("Hello from Express!");
});

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

### Routes
```js
app.get("/about", (req, res) => {
  res.send("About page");
});

// Send JSON
app.get("/api/user", (req, res) => {
  res.json({ name: "Asha", age: 20 });
});

// URL parameters:  /users/5
app.get("/users/:id", (req, res) => {
  res.json({ userId: req.params.id });
});

// Query string:  /search?q=node
app.get("/search", (req, res) => {
  res.json({ searchedFor: req.query.q });
});
```

### Reading data sent by the client (POST)
```js
app.use(express.json());   // middleware: lets Express read JSON bodies

app.post("/api/users", (req, res) => {
  const { name, age } = req.body;
  res.status(201).json({ message: "User created", name, age });
});
```

### Middleware
A **middleware** is a function that runs *between* the request and your route.
```js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();   // pass control to the next function
});
```
Put it **before** your routes. If you forget `next()`, the request hangs.

### Serving static files (HTML, CSS, images)
```js
app.use(express.static("public"));
```
Anything inside the `public` folder is now available in the browser.

### Testing APIs
- **Browser** for GET requests
- **Postman**, **Thunder Client** (VS Code extension) or **curl** for POST, PUT and DELETE:
```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Asha","age":20}'
```

---

## 13. Environment Variables

Store settings and secrets (ports, API keys, passwords) **outside your code**.

### Using a .env file
```bash
npm install dotenv
```

**.env**
```text
PORT=4000
API_KEY=abc123secret
```

**index.js**
```js
require("dotenv").config();

const PORT = process.env.PORT || 3000;
console.log(process.env.API_KEY);
```

> **Important:** add `.env` to `.gitignore` so secrets never reach GitHub.

Node 20.6+ can also load it without a package: `node --env-file=.env index.js`

---

## 14. Common Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| `'node' is not recognized` | Node not installed or not in PATH | Reinstall Node, restart terminal |
| `Cannot find module 'xyz'` | Package not installed or wrong path | `npm install xyz`, or check `./` in your path |
| `EADDRINUSE: port 3000` | Something else is using the port | Stop the other app or change the port |
| `ENOENT: no such file or directory` | File path is wrong | Check name, folder and use `path.join(__dirname, ...)` |
| `SyntaxError: Cannot use import statement outside a module` | Using `import` in CommonJS | Add `"type": "module"` to package.json, or use `require` |
| `ReferenceError: require is not defined` | Using `require` in an ES module | Switch to `import` |
| `UnhandledPromiseRejection` | A promise failed with no `catch` | Add `try/catch` or `.catch()` |
| `Cannot set headers after they are sent` | Sending two responses in one route | Make sure only one `res.send/json` runs (use `return`) |
| `undefined` for `req.body` | Missing JSON middleware | Add `app.use(express.json())` |

### Debugging tips
- Use `console.log()` to inspect values.
- Read the error message **from the top**. It tells the file name and line number.
- In VS Code, press **F5** to debug with breakpoints.

---

## 15. Mini Project: To-Do List API

A small REST API that stores tasks in memory. It puts together everything above.

### Setup
```bash
mkdir todo-api
cd todo-api
npm init -y
npm install express
```

### index.js
```js
const express = require("express");
const app = express();
app.use(express.json());

let todos = [
  { id: 1, task: "Learn Node.js", done: false },
  { id: 2, task: "Build an API", done: false },
];
let nextId = 3;

// GET all todos
app.get("/todos", (req, res) => {
  res.json(todos);
});

// GET one todo
app.get("/todos/:id", (req, res) => {
  const todo = todos.find((t) => t.id === Number(req.params.id));
  if (!todo) return res.status(404).json({ error: "Todo not found" });
  res.json(todo);
});

// POST create a todo
app.post("/todos", (req, res) => {
  const { task } = req.body;
  if (!task) return res.status(400).json({ error: "Task is required" });

  const newTodo = { id: nextId++, task, done: false };
  todos.push(newTodo);
  res.status(201).json(newTodo);
});

// PUT update a todo
app.put("/todos/:id", (req, res) => {
  const todo = todos.find((t) => t.id === Number(req.params.id));
  if (!todo) return res.status(404).json({ error: "Todo not found" });

  if (req.body.task !== undefined) todo.task = req.body.task;
  if (req.body.done !== undefined) todo.done = req.body.done;
  res.json(todo);
});

// DELETE a todo
app.delete("/todos/:id", (req, res) => {
  const index = todos.findIndex((t) => t.id === Number(req.params.id));
  if (index === -1) return res.status(404).json({ error: "Todo not found" });

  const removed = todos.splice(index, 1);
  res.json(removed[0]);
});

app.listen(3000, () => console.log("API running on http://localhost:3000"));
```

### Try it
```bash
node index.js

curl http://localhost:3000/todos
curl -X POST http://localhost:3000/todos -H "Content-Type: application/json" -d '{"task":"Drink water"}'
curl -X PUT http://localhost:3000/todos/1 -H "Content-Type: application/json" -d '{"done":true}'
curl -X DELETE http://localhost:3000/todos/2
```

### Challenges to improve it
1. Save todos to a `todos.json` file using `fs` so data survives restarts.
2. Add a `GET /todos?done=true` filter.
3. Add a simple HTML page in `public/` that shows the list.
4. Later: replace the file with a real database (MongoDB or SQLite).

---

## 16. Cheat Sheet

### Terminal
```bash
node file.js           # run a file
node                   # open REPL
npm init -y            # create package.json
npm install <pkg>      # install package
npm install -D <pkg>   # install as dev dependency
npm uninstall <pkg>    # remove package
npm start              # run "start" script
npm run <name>         # run any script
npx nodemon file.js    # run with auto-restart (no global install)
```

### Core snippets
```js
// Import / export (CommonJS)
const x = require("./x");
module.exports = { a, b };

// Read file
const fs = require("fs/promises");
const text = await fs.readFile("a.txt", "utf8");

// Express minimal
const app = require("express")();
app.get("/", (req, res) => res.send("Hi"));
app.listen(3000);

// async / await
async function f() {
  try { const r = await somePromise(); }
  catch (e) { console.error(e); }
}
```

### Express request/response quick reference
| Item | Meaning |
|---|---|
| `req.params.id` | URL part `/users/:id` |
| `req.query.q` | Query string `?q=...` |
| `req.body` | JSON sent by client (needs `express.json()`) |
| `res.send()` | Send text/HTML |
| `res.json()` | Send JSON |
| `res.status(404)` | Set status code (chain with `.json()`) |

### Good habits
- Use `const` by default, `let` when value changes.
- Always handle errors (`try/catch`, `if (err)`).
- Never commit `node_modules` or `.env`.
- Keep code in small files and modules.
- Use `nodemon` while developing.

---

## 17. What to Learn Next

| Step | Topic |
|---|---|
| 1 | Practice the To-Do API and add file saving |
| 2 | Project structure: `routes/`, `controllers/`, `middleware/` |
| 3 | Databases: MongoDB (with Mongoose) or SQL (PostgreSQL, SQLite) |
| 4 | Authentication: password hashing (bcrypt), JWT tokens |
| 5 | Validation and error handling in Express |
| 6 | Testing (Jest), then deployment (Render, Railway, VPS) |
| 7 | Learn a frontend (React) and connect it to your API |

### Free resources
- Official docs: [nodejs.org/docs](https://nodejs.org/docs)
- Express docs: [expressjs.com](https://expressjs.com)
- MDN JavaScript guide: [developer.mozilla.org](https://developer.mozilla.org)

---
*Practice tip: type every example yourself instead of copy-pasting, and then change things to see what breaks. That is the fastest way to learn.*

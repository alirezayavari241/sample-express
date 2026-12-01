# sample-express — Exercise 2: Extend Express.js with Modern JavaScript

A small Node.js web server built with Express.js and refactored to use modern JavaScript (ES.Next).
This is the solution to **Exercise 2, Chapter 2** of *The Complete Developer* (No Starch Press), which builds on the "Hello World" server from Exercise 1 (Chapter 1).

## Goal

Take the basic Express.js server from Chapter 1 and rewrite it with modern JavaScript features:

- ES.Next modules (`import` / `export`) instead of `require`
- Named exports to split the routes into their own module
- Arrow functions (including the concise-body form)
- `async` / `await` with `try...catch` for asynchronous code
- Template literals and `array.map` to build the output

## Project structure

```
sample-express/
├── index.js        # Express server: creates the app and registers the endpoints
├── routes.js       # Route logic, exported as named exports
├── package.json    # Project metadata and dependencies
└── .gitignore      # Keeps node_modules out of the repository
```

## Requirements

- Node.js (LTS version recommended) and npm — check with `node -v` and `npm -v`

## How to run

```bash
npm install
npm start        # same as: node index.js
```

The terminal should print `Listening on 3000`.

| URL | Response |
|-----|----------|
| http://localhost:3000/hello | `Hello World!` |
| http://localhost:3000/api/names | A list of user IDs and names, fetched from a remote API |

The `/api/names` endpoint calls `https://www.usemodernfullstack.dev/api/v1/users`, so it needs an internet connection.

## How it works

### `package.json`

- `"type": "module"` tells Node.js that the project uses native ES modules. Without it, `import` / `export` throw an error.
- Dependencies: `express` (the server framework) and `node-fetch` (to make HTTP requests from Node.js).
- `npm start` was added as a convenience script.

### `routes.js`

- `routeHello` is an arrow function with a concise body. It returns `"Hello World!"` with an implicit `return`.
- `routeAPINames` is an `async` arrow function. It:
  1. Declares `data` before the `try` block, because `let` and `const` are block-scoped and the variable is needed after the block.
  2. Uses `await fetch(url)` and `await response.json()` inside `try...catch`. With `async/await` there is no automatic reject handler, so errors must be caught manually.
  3. Uses `array.map` with a template literal to turn each user into a string like `id: 1, name: Olivia Smith`, without mutating the original array.
  4. Joins the strings with `<br>` so the browser shows one user per row.
- Both functions are exported with **named exports**: `export { routeHello, routeAPINames };`. Named exports give the module a clear interface and are the recommended default when a module exports more than one item.

### `index.js`

- `import { routeHello, routeAPINames } from "./routes.js";` imports the named exports. The curly brackets are required for named imports.
- `import express from "express";` replaces `const express = require("express")`.
- The `/hello` handler calls `routeHello` and sends the result.
- The `/api/names` handler is declared `async` so it can `await routeAPINames`, wrapped in `try...catch`.
- `server.listen(port, ...)` starts the server on port 3000.

## What changed compared to Exercise 1

| Exercise 1 | Exercise 2 |
|------------|-----------|
| `require('express')` | `import express from "express"` |
| All code in `index.js` | Route logic split into `routes.js` |
| One synchronous route | Plus an asynchronous route (`/api/names`) |
| Plain `function` callbacks | Arrow functions in the route module |
| Only `express` as dependency | Adds `node-fetch` and `"type": "module"` |

## Concepts practiced

ES modules, named exports/imports, `let`/`const` block scope, arrow functions, template literals, `async`/`await`, `try...catch`, `array.map`, Express.js routing.

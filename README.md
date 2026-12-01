# Backend Foundations

My practice work and mini-projects from learning backend development with **Node.js**, **Express** and **EJS**. Each folder is one lesson, numbered in the order I worked through them, and most include a starter `index.js` and a reference `solution.js`.

## What's Inside

### Node.js Basics (2.x)

| Folder | Topic |
| --- | --- |
| `2.1 Using Node` | Running JavaScript with Node (empty starter file) |
| `2.2 Native Modules` | Reading and writing files with the built-in `fs` module |
| `2.3 NPM` | Installing and using npm packages (`sillyname`, `superheroes`) |
| `2.4 QR Code Project` | CLI tool: asks for a URL with `inquirer`, generates a QR image with `qr-image` and saves the URL to a text file with `fs` |

### Express Servers (3.x)

| Folder | Topic |
| --- | --- |
| `3.1 Express Server` | A minimal Express server listening on port 3000 |
| `3.2 HTTP Requests` | GET routes for `/`, `/about` and `/contact` |
| `3.3 Postman` | POST, PUT, PATCH and DELETE routes with status codes, tested in Postman |
| `3.4 Middleware` | Body parsing, serving HTML with `sendFile`, custom middleware and request logging with `morgan` (four exercises, `index1`–`index4`) |
| `3.5 Secrets Project` | A password-protected page built with custom middleware and a form POST |

### Templating with EJS (4.x)

| Folder | Topic |
| --- | --- |
| `4.0 EJS` | Rendering a view with data (a weekday/weekend message) |
| `4.1 EJS Tags` | EJS tags: output, escaped vs unescaped HTML, loops and conditionals (starter template with a footer partial) |
| `4.2 Passing Data` | Handling form data with `body-parser`, counting the letters in a submitted name and passing the result to a view |
| `4.3 EJS Partials` | Reusable header and footer partials, plus static CSS and images |
| `4.4 Band Generator Project` | A band name generator that picks a random adjective and noun and renders it with partials and a dynamic footer year |

### Test

`Test/` is a small Express app that uses the `superheroes` package. I used it to practise Git and GitHub.

## Tech Stack

Node.js (ES modules) · Express 4 · EJS · body-parser · morgan · inquirer · qr-image · Postman · Git and GitHub

## Running a Project

You need [Node.js](https://nodejs.org/) installed (a recent LTS version is fine). Folder names contain spaces and `+` characters, so quote the path.

```bash
git clone https://github.com/sneha080106/backend-foundations.git
cd backend-foundations/"3.2+HTTP+Requests/3.2 HTTP Requests"
npm install
node index.js
```

Then open <http://localhost:3000>. To restart the server automatically when files change, run it with `npx nodemon index.js` instead.

A few notes:

- **Install per folder.** Each lesson has its own `package.json`, so run `npm install` inside the lesson folder before starting it.
- **Solutions.** Run `node solution.js` to see the finished version of a lesson, and `node index.js` for the starter.
- **Secrets Project.** The solution's password is `ILoveProgramming`.
- **Folders without a `package.json`:** `2.1`, `2.2`, `2.3` and `3.1` don't have one. `2.1` and `2.2` need nothing installed. For `2.3` and `3.1`, run `npm init -y` and then `npm install sillyname superheroes` (2.3) or `npm install express` (3.1), and add `"type": "module"` to the generated `package.json` because they use `import`.
- **Native modules (2.2):** `solution.js` uses `require`, so it runs as-is with `node solution.js` because the folder has no `"type": "module"` setting.
- **Duplicate folder:** `3.4 Middleware (1)` is an identical copy of `3.4 Middleware`. You can delete one of them.

## Concepts Covered

- How Node.js runs JavaScript outside the browser, plus CommonJS and ES module syntax
- Built-in modules (`fs`) and third-party packages from npm
- Creating a server with Express and defining routes
- HTTP methods and status codes (GET, POST, PUT, PATCH, DELETE), tested with Postman
- Middleware: `body-parser`, custom functions, `next()` and logging
- Serving static files and HTML
- Server-side rendering with EJS: data, tags, partials and layouts

## Roadmap

- Databases (SQL and MongoDB)
- Building and consuming REST APIs
- Authentication and sessions
- Environment variables and deployment
- A full-stack project that connects this to my [frontend-foundations](https://github.com/sneha080106/frontend-foundations) work

  In progress ...

## About

Built by [Sneha](https://github.com/sneha080106) while learning backend development step by step.

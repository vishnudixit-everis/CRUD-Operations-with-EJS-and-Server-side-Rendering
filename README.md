# CRUD Operations with EJS and server-side rendering

A Node.js web-development project exploring server-rendered pages and create, read, update and delete workflows with EJS.

## Project structure

| File | Purpose |
| --- | --- |
| [app.js](./app.js) | Application entry point |
| [models/](./models/) | Data model definitions |
| [index.ejs](./index.ejs) | Main view |
| [read.ejs](./read.ejs) | Read view |
| [edit.ejs](./edit.ejs) | Edit view |
| [Stylesheets](./public/stylesheets/) | UI styling |

```mermaid
flowchart LR
    B[Browser] <--> A[Node.js application]
    A <--> M[Data models]
    A --> V[EJS templates]
    V --> B
```

## Explore locally

Review the imports, database configuration and routes in app.js before installing the required dependencies and starting the server. The repository does not currently include a root dependency manifest, so a reproducible install command or hosted demo has not been verified.

This project demonstrates server-side rendering and CRUD application structure.

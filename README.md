# NMQEngine – Named Query Engine

A lightweight Node.js/TypeScript service that turns SQL queries defined in XML into JSON REST endpoints.

![Node.js](https://img.shields.io/badge/Node.js-Express%204-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-mysql2-4479A1?logo=mysql&logoColor=white)

## Overview

NMQEngine (2024) is a small prototype of a *named query* engine: instead of writing a controller per
report, you register SQL statements under an id in `src/queries.xml` and call them over HTTP with
`/api/query?queryId=<id>`. Placeholders such as `{customerId}` are filled from the remaining query-string
parameters, and the result set is returned as JSON. It is a quick way to expose read-only data from a
MySQL database (the sample queries target the Northwind schema) to a frontend or a reporting tool.

## Features

- Queries are configuration, not code: add a `<query queryId="...">` element to `queries.xml`.
- `{paramName}` placeholders are replaced from request parameters; array parameters are joined
  with commas (useful for `IN (...)` lists).
- Asynchronous MySQL access with `mysql2/promise`.
- JSON responses, `404` for an unknown `queryId`, `500` on SQL errors.
- CORS enabled, so a browser app can call it directly.
- `npm run dev` hot-reloads with nodemon.

## Tech Stack

| Layer      | Technology                       |
| ---------- | -------------------------------- |
| Runtime    | Node.js, ts-node, nodemon        |
| Language   | TypeScript 5 (strict)            |
| Web        | Express 4, cors, body-parser     |
| Database   | MySQL via mysql2                 |
| Config     | dotenv, xml2js                   |

## How It Works

```mermaid
sequenceDiagram
    participant C as Client
    participant S as NMQEngine (Express)
    participant X as queries.xml
    participant D as MySQL
    S->>X: parse on startup (xml2js)
    C->>S: GET /api/query?queryId=q1&customerId=5&orderId=10
    S->>S: look up SQL by queryId, fill {placeholders}
    S->>D: execute query
    D-->>S: rows
    S-->>C: 200 JSON rows
```

## Project Structure

```
src/
  server.ts      Express server, XML loading, placeholder substitution, query execution
  queries.xml    Named SQL queries (sample: Northwind tables)
.env             Database connection settings
```

## Getting Started

**Prerequisites:** Node.js and npm, a MySQL server (for the sample queries, a `Northwind` database).

1. Configure the connection in `.env`:

   ```
   DB_HOST=localhost
   DB_USER=your_username
   DB_PASSWORD=your_password
   DB_DATABASE=Northwind
   ```

2. Install and run:

   ```bash
   npm install
   npm start        # ts-node ./src/server.ts
   # or
   npm run dev      # nodemon, restarts on change
   ```

The server listens on `http://localhost:3000`.

## Defining Queries

```xml
<queries>
    <query queryId="Customers">SELECT * FROM Customers;</query>
    <query queryId="lastname">select * from Employees e where e.LastName like '%{pattern}%';</query>
    <query queryId="q1">select * from Orders o where o.CustomerID = {customerId} and OrderID={orderId};</query>
</queries>
```

## API

| Method | Endpoint      | Parameters                                            | Description                       |
| ------ | ------------- | ----------------------------------------------------- | --------------------------------- |
| GET    | `/api/query`  | `queryId` (required), plus any placeholder parameters | Runs the named query, returns rows as JSON |

```bash
curl "http://localhost:3000/api/query?queryId=Customers"
curl "http://localhost:3000/api/query?queryId=lastname&pattern=Dav"
```

## Notes and Next Steps

This is a prototype. Placeholders are substituted as plain text, so it should only be used with
trusted callers on a local or internal network. Natural next steps would be binding parameters with
`mysql2` prepared statements, validating parameter types per query, and adding pagination.

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)

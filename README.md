# Panel-Administrador

An admin panel for a user with administrator permissions to create, update and delete services or products. It is an Angular front end that consumes a REST API.

**Category:** Personal · Side project
**Status:** Completed
**Stack:** Angular 16 · TypeScript · SCSS · ngx-bootstrap

## Features

- Login and user registration against the API (`/login`, `/signup`).
- Services/products list loaded from the API, with a service layer that also supports lookups by category, name or slug.
- Create and edit form for a service (name, category, price, description, information), and delete.
- Auth guard (currently disabled on the admin route) and a 404 page.

## Getting started

Requirements: Node.js, the Angular CLI 16 and the companion REST API running locally. The API base URL is `apiLocal` in `src/environments/environment.ts` (default `http://localhost:3000/api/v1`).

```bash
npm install
npm start          # ng serve, http://localhost:4200
npm run build      # production build into dist/
```

## Routes

| Path | Screen |
| --- | --- |
| `/login` | Login |
| `/register` | User registration |
| `/admin` | Services/products list |
| `/formulario` | New service |
| `/formulario/:id` | Edit service |

# Web de Cursos en Angular

Aplicación web en Angular para visualizar, registrar y consultar cursos (con almacenamiento en `localStorage`) acompañada de una API REST local en Express.

## Tecnologías

- Frontend: Angular 18 (`^18.0.0`), TypeScript `~5.4.2`, RxJS `~7.8.0`
- Backend API: Node.js, Express `^4.21.1`, CORS `^2.8.5`

## Estructura

- `web_cursos_angular/src/app/components/`: vistas `home`, `courses`, `add-courses` y `contact`.
- `web_cursos_angular/src/app/services/Course/`: servicio con lista inicial y almacenamiento en `localStorage`.
- `web_cursos_angular/src/app/services/courseApi/`: cliente HTTP hacia `http://localhost:3000/api/courses`.
- `web_cursos_angular/my-api/server.js`: API REST en memoria (GET, POST, DELETE e información adicional de cursos).

## Cómo ejecutarlo

API local (puerto `3000`):

```bash
cd web_cursos_angular/my-api
npm install
node server.js
```

Frontend:

```bash
cd web_cursos_angular
npm install
npm start
```

Disponible en `http://localhost:4200/`.

## Estado / notas

Práctica académica sin mantenimiento. La carpeta `web_cursos_angular/my-api/node_modules/` está versionada en Git y debería ignorarse.

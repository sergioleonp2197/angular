# Medium Clone - Angular

## Descripcion del proyecto

Este proyecto es una SPA desarrollada con Angular que replica el flujo base de una plataforma tipo Medium. Su objetivo es demostrar la construccion de una aplicacion frontend moderna con enrutamiento, componentes standalone, formularios, persistencia local y una separacion clara entre vistas, componentes y servicios.

Desde la perspectiva de portafolio, el proyecto muestra como estructurar una aplicacion Angular orientada a contenido: listado de articulos, detalle, autenticacion simple, creacion y edicion de posts, likes y comentarios.

## Que resuelve y que hace

- Renderiza un feed principal de articulos con datos iniciales.
- Permite buscar articulos por titulo, autor o etiquetas.
- Navega a un detalle por ruta dinamica (`/post/:id`).
- Permite crear nuevos articulos desde un formulario.
- Permite editar y eliminar articulos existentes.
- Registra likes por publicacion.
- Permite comentar en cada articulo.
- Simula inicio de sesion guardando el nombre del usuario activo.
- Conserva posts, comentarios y sesion entre recargas del navegador.

## Como funciona tecnicamente

La aplicacion esta construida con Angular 20 usando `bootstrapApplication`, por lo que no depende de un `AppModule` clasico. El arranque se realiza desde `src/main.ts` y la configuracion global vive en `src/app/app.config.ts`.

El enrutamiento se define en `src/app/app.routes.ts` con las siguientes vistas principales:

- `/`: home con listado, buscador y sidebar de articulos recientes.
- `/post/:id`: detalle del articulo con likes, comentarios y acciones de edicion.
- `/write`: formulario para crear una publicacion.
- `/edit/:id`: formulario para actualizar una publicacion existente.
- `/login`: acceso simple mediante nombre de usuario.

La persistencia se resuelve completamente en cliente:

- `src/app/services/auth.service.ts` guarda la sesion en `localStorage` con la clave `medium_user`.
- `src/app/services/post.service.ts` administra el CRUD de publicaciones y si no hay datos previos carga posts semilla por defecto.
- `src/app/services/comment.service.ts` persiste los comentarios por articulo.

En UI se usa Bootstrap 5 como base visual y formularios template-driven de Angular para captura y actualizacion de datos.

## Arquitectura y organizacion

La estructura esta separada por responsabilidad:

- `src/app/pages`: pantallas principales del producto (`home`, `post-detail`, `write`, `edit`, `login`).
- `src/app/components`: componentes reutilizables de presentacion.
- `src/app/services`: logica de negocio y persistencia local.
- `src/app/models`: contratos TypeScript para posts y comentarios.

Esto facilita escalar el proyecto hacia una API real en el futuro, porque la capa de acceso a datos ya esta abstraida en servicios.

## Stack tecnico

- Angular 20
- TypeScript 5
- Angular Router
- Angular Forms
- Bootstrap 5
- SCSS
- Jasmine + Karma para la base de pruebas unitarias

## Flujo funcional

1. El usuario entra al home y visualiza publicaciones precargadas o persistidas previamente.
2. Puede filtrar contenido por texto o por etiquetas.
3. Desde el login registra un nombre de usuario que queda almacenado en el navegador.
4. Ya autenticado, puede crear una nueva publicacion.
5. Cada post puede abrirse en detalle, recibir likes, mostrar comentarios y editarse o eliminarse.
6. Toda la informacion permanece disponible mientras exista `localStorage` en ese navegador.

## Como correrlo localmente

### Requisitos

- Node.js y npm instalados.
- En esta revision se valido correctamente con Node `v22.21.0`.

### Instalacion

```bash
npm install
```

### Entorno de desarrollo

```bash
npm start
```

Luego abrir:

```text
http://localhost:4200/
```

### Build de produccion

```bash
npm run build
```

El resultado se genera en:

```text
dist/medium-clone
```

### Pruebas

```bash
npm test
```

## Estado actual y alcance

Es un frontend funcional pensado como demo tecnica o pieza de portafolio. No depende de backend ni base de datos externa: toda la informacion se guarda en `localStorage`. Eso lo hace ideal para demostrar arquitectura frontend, navegacion, manejo de estado ligero y experiencia de usuario sin necesidad de infraestructura adicional.

## Puntos tecnicos a destacar para reclutamiento

- Uso de Angular moderno con componentes standalone.
- Separacion clara entre presentacion, paginas, modelos y servicios.
- CRUD completo de publicaciones en cliente.
- Persistencia local que permite demostrar un flujo end-to-end sin API externa.
- Base facil de evolucionar hacia autenticacion real y consumo de servicios REST o GraphQL.
- Build de produccion verificado correctamente en el entorno local.

## Mejoras naturales para una siguiente iteracion

- Conectar `AuthService`, `PostService` y `CommentService` a una API real.
- Incorporar guards de rutas para proteger escritura y edicion.
- Anadir validaciones mas estrictas y manejo formal de errores.
- Optimizar el peso del bundle inicial.
- Completar cobertura de pruebas unitarias y e2e.

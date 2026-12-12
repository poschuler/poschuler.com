---
type: 'post'
title: 'Global error handler en Node.js'
description: 'Cómo manejar los errores de una API REST en Node.js desde un solo lugar, con un global error handler en Express y en Fastify.'
tags: ['nodejs', 'typescript', 'error-handling', 'backend']
publishedAt: '2026-12-12'
repository: 'https://github.com/poschuler/nodejs-global-error-handler'
draft: true
---

Un global error handler es un patrón que nos permite capturar de forma centralizada las excepciones que la aplicación arroja y que no se manejaron en otra parte del código. Este patrón es agnóstico al lenguaje o al tipo de aplicación, pero aquí nos enfocaremos en implementarlo en una API REST utilizando Express y Fastify. Es importante tener en cuenta que no todo error es necesariamente una excepción. Un email ya registrado o un nombre vacío son errores conocidos, y la aplicación debería manejarlos de otra forma, por ejemplo con el Result pattern. Aun así, el cliente debería recibir estos errores en el mismo formato que las excepciones; por eso, en este post ambos se construyen en una misma función.

El global error handler se encarga de transformar las excepciones de la aplicación en un formato común que el cliente puede entender, para que pueda reaccionar ante cualquier problema. Además, cuando una excepción es un problema real de la aplicación, el global error handler puede encargarse de registrarla en algún log o sistema externo que monitoree la aplicación, para notificar o tomar alguna acción según sea necesario.

Puedes encontrar el código en el siguiente [repositorio](https://github.com/poschuler/nodejs-global-error-handler).

## Tres tipos de errores

En la API que implementaremos, separaremos los errores en tres tipos, según cómo se manejan y quién responde:

| Error         | Ejemplo                             | Cómo se maneja             | Quién responde |
| ------------- | ----------------------------------- | -------------------------- | -------------- |
| Conocido      | Email repetido, usuario inexistente | Se devuelve en un `Result` | La ruta        |
| Inesperado    | Base de datos caída                 | Se lanza                   | El handler     |
| Del framework | JSON malformado                     | Lo produce el framework    | El handler     |

Un `Result` es un objeto que lleva el valor o el error: `{ ok: true, value }` o `{ ok: false, error }`. Quien lo recibe revisa `ok`, y TypeScript no le deja leer el valor sin pasar por esa revisión.

La ruta y el handler responden tipos distintos, pero los tres terminan en la misma función, la que construye la respuesta.

## Problem Details para todos los errores

Para que todos los errores lleguen al cliente con el mismo formato, usaremos Problem Details, definido en el RFC 9457. Esto le simplifica el trabajo al cliente, ya que solo necesita una forma de leer un error.

Así se ve la respuesta a un email repetido, con el content type `application/problem+json`:

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "A user with email ana@example.com already exists.",
  "instance": "/users",
  "code": "User.emailTaken",
  "requestId": "7790edf6-6f3b-49c6-b5f6-b499ba8080a8"
}
```

Los cinco primeros campos vienen del estándar. `type` puede apuntar a una URI que documente el error; `about:blank` indica que no la hay y que el status basta para entenderlo. Los dos últimos son extensiones nuestras, que el formato permite agregar.

Con `code`, el cliente sabe exactamente qué error ocurrió, algo que el status no siempre le dice. Por ejemplo, esta API tiene dos 404: `Http.routeNotFound`, cuando ninguna ruta coincide, y `User.notFound`, cuando la ruta existe pero el usuario no. `requestId` identifica la petición; si el error quedó en el log, permite encontrarlo.

## Del error a la respuesta

En esta API, un error es un objeto simple con dos campos: `code`, que lo identifica, y `detail`, el texto que recibe el cliente.

```typescript
export type ApplicationError<C extends string> = {
  readonly code: C;
  readonly detail: string;
};

export function applicationError<C extends string>(
  code: C,
  detail: string,
): ApplicationError<C> {
  return { code, detail };
}
```

Cada módulo declara sus errores en un catálogo, donde cada código va junto a su descripción. Por ejemplo, este es el de usuarios:

```typescript
export const UserErrors = {
  emailTaken: (email: string) =>
    applicationError(
      "User.emailTaken",
      `A user with email ${email} already exists.`,
    ),
  notFound: (id: string) =>
    applicationError("User.notFound", `User ${id} was not found.`),
  invalidEmail: () =>
    applicationError(
      "User.invalidEmail",
      "Email must look like name@domain.tld.",
    ),
  invalidName: () =>
    applicationError("User.invalidName", "Name must not be blank."),
} as const;

export type UserError = ApplicationError<
  "User.invalidEmail" | "User.emailTaken" | "User.notFound" | "User.invalidName"
>;
```

Los errores no llevan un status HTTP. El status de cada código se define en un solo lugar, junto a la función que construye la respuesta:

```typescript
export type AnyError = HttpError | ValidationError | UserError;

const RESPONSE_BY_CODE: Record<
  AnyError["code"],
  { readonly status: number; readonly title: string }
> = {
  "Http.malformedJson": { status: 400, title: "Bad Request" },
  "Http.routeNotFound": { status: 404, title: "Not Found" },
  "Http.unexpected": { status: 500, title: "Internal Server Error" },
  "Validation.invalidBody": { status: 422, title: "Unprocessable Content" },
  "User.emailTaken": { status: 409, title: "Conflict" },
  "User.notFound": { status: 404, title: "Not Found" },
  "User.invalidEmail": { status: 422, title: "Unprocessable Content" },
  "User.invalidName": { status: 422, title: "Unprocessable Content" },
};

export function toProblem(
  error: AnyError,
  { instance, requestId }: ProblemContext,
): ProblemDetails {
  const { status, title } = RESPONSE_BY_CODE[error.code];

  return {
    type: "about:blank",
    title,
    status,
    detail: error.detail,
    instance,
    code: error.code,
    requestId,
    ...("errors" in error ? { errors: error.errors } : {}),
  };
}
```

`Validation.invalidBody` es el único error que lleva algo más: una lista `errors` con cada campo inválido y su mensaje. La última línea de `toProblem()` la agrega a la respuesta solo cuando el error la tiene.

También, como `RESPONSE_BY_CODE` es un `Record` sobre todos los códigos, si agregamos un código a un tipo de error y olvidamos asignarle un status, TypeScript no compila:

```
src/http/problem-details.ts:30:7 - error TS2741: Property '"User.suspended"' is missing in type '{ ... }' but required in type 'Record<...>'.

30 const RESPONSE_BY_CODE: Record<
         ~~~~~~~~~~~~~~~~
```

Esta revisión se hace sobre el tipo `UserError`, no sobre el catálogo. Si agregamos un error solo a `UserErrors`, el proyecto compila, pero en cuanto un caso de uso intenta devolverlo, TypeScript lo rechaza porque no es un `UserError`. Y al agregarlo al tipo, aparece el error de arriba.

## La ruta responde los errores conocidos

El caso de uso que registra un usuario devuelve un `Result`, y su firma dice qué errores puede traer:

```typescript
public execute(body: unknown): Result<User, ValidationError | UserError> {
```

En Express, la ruta revisa `ok` y, si falló, le pasa el error a `sendProblem()`:

```typescript
app.post("/users", (req, res) => {
  const result = registerUser.execute(req.body);

  if (!result.ok) {
    return sendProblem(req, res, result.error);
  }

  res.status(201).json(result.value);
});
```

`sendProblem()` construye la respuesta con `toProblem()` y la envía con el framework. Es el único lugar que llama a `toProblem()`:

```typescript
export function sendProblem(
  req: Request,
  res: Response,
  error: AnyError,
): void {
  const problem = toProblem(error, { instance: req.path, requestId: req.id });
  res.status(problem.status).type("application/problem+json").json(problem);
}
```

La ruta solo menciona el 201, su status de éxito. No necesita conocer los errores: `User.invalidEmail` se produce en `Email` y `User.invalidName` en `User`, y ambos llegan al mismo `if` sin que la ruta sepa que existen.

## El handler en Express

En Express, los middlewares y las rutas se ejecutan en el orden en que se registran. Hay dos tipos de funciones: las normales, que reciben `(req, res, next)`, y las de errores, que reciben un argumento más al inicio: `(error, req, res, next)`.

Cuando una función llama a `next()`, Express pasa a la siguiente función normal. Cuando llama a `next(error)`, salta directo a la siguiente función de errores. Por eso importa el orden:

```typescript
app.use((req, _res, next) => {
  req.id = randomUUID();
  next();
});
app.use(express.json());

// routes

app.use(notFoundHandler);
app.use(errorHandler);
```

El `requestId` se genera primero, para que incluso una petición con un body malformado tenga uno. Si ninguna ruta coincide, la petición llega a `notFoundHandler`:

```typescript
export const notFoundHandler: RequestHandler = (req, res) =>
  sendProblem(req, res, HttpErrors.routeNotFound(req.method, req.path));
```

Si algo lanza un error o llama a `next(error)`, la petición llega a `errorHandler`, nuestra función de errores:

```typescript
export const errorHandler: ErrorRequestHandler = (
  error: unknown,
  req,
  res,
  next,
) => {
  if (res.headersSent) {
    return next(error);
  }

  if (isMalformedJson(error)) {
    return sendProblem(req, res, HttpErrors.malformedJson());
  }

  logError(req.id, error);
  return sendProblem(req, res, HttpErrors.unexpected());
};

function isMalformedJson(error: unknown): boolean {
  return (
    error instanceof SyntaxError &&
    "type" in error &&
    error.type === "entity.parse.failed"
  );
}
```

`errorHandler` revisa tres casos, en este orden:

- Si la respuesta ya empezó a enviarse (`res.headersSent`), no se puede enviar otra, así que se lo dejamos al handler por defecto de Express, que cierra la conexión. Es un caso poco común: ninguna ruta de este ejemplo llega ahí, y en producción registraríamos el error antes de delegarlo.
- Si el body es un JSON malformado, `express.json()` llama a `next(error)`. Express salta las rutas y `notFoundHandler`, y por eso el cliente recibe un 400 y no un 404.
- Cualquier otro error es inesperado: se registra en el log y el cliente recibe un 500 genérico.

Para que un error lanzado llegue hasta aquí, no hace falta escribir nada. En Express 5, si una ruta async lanza un error, Express lo pasa solo al handler; en Express 4 hacía falta un wrapper o un `try/catch`:

```typescript
app.get("/boom", async () => {
  throw new Error("database connection refused");
});
```

## El handler en Fastify

En Fastify, los handlers no son middlewares: cada uno se registra con su propio método de la instancia:

```typescript
app.setErrorHandler(errorHandler);
app.setNotFoundHandler(notFoundHandler);
```

El handler sigue la misma idea, pero sin `next` y con dos casos en vez de tres:

```typescript
export function errorHandler(
  error: unknown,
  request: FastifyRequest,
  reply: FastifyReply,
): FastifyReply {
  if (isMalformedJson(error)) {
    return sendProblem(request, reply, HttpErrors.malformedJson());
  }

  logError(request.id, error);
  return sendProblem(request, reply, HttpErrors.unexpected());
}

function isMalformedJson(error: unknown): boolean {
  return (
    error instanceof errorCodes.FST_ERR_CTP_INVALID_JSON_BODY ||
    error instanceof errorCodes.FST_ERR_CTP_EMPTY_JSON_BODY
  );
}
```

- Si el body es un JSON malformado o vacío, el parser de Fastify lanza uno de sus propios errores, y el cliente recibe un 400.
- Cualquier otro error es inesperado: se registra en el log y el cliente recibe un 500 genérico.

No hace falta revisar `headersSent`, porque si la respuesta ya se envió, Fastify no llama al handler. Solo lo reporta en su propio logger, si está activado.

Fuera del handler, las diferencias son pocas. Fastify genera el id de cada petición con su opción `genReqId`, en lugar de un middleware, y las rutas tienen la misma estructura, con `request` y `reply` en lugar de `req` y `res`. Los errores, `toProblem()` y los casos de uso no saben en qué framework están corriendo.

## Lo que ve el cliente y lo que queda en el log

En un 500, el cliente no debería ver los detalles del error. Por eso `HttpErrors.unexpected()` no recibe argumentos: no hay forma de pasarle el error original.

```typescript
unexpected: () =>
  applicationError("Http.unexpected", "An unexpected error occurred."),
```

Esto es lo que responde `GET /boom`:

```json
{
  "type": "about:blank",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "An unexpected error occurred.",
  "instance": "/boom",
  "code": "Http.unexpected",
  "requestId": "a1ba1185-a069-4111-967b-d36900f9d52a"
}
```

Y esto es lo que queda en el log, con el mismo `requestId`:

```
{
  requestId: 'a1ba1185-a069-4111-967b-d36900f9d52a',
  error: Error: database connection refused
      at <anonymous> (src/express/app.ts:57:11)
      ...
}
```

Si un cliente nos reporta ese id, podemos buscarlo en el log y ver el error original, con su stack trace.

## Ambas APIs, lado a lado

El repositorio incluye una demo (`pnpm demo`) que levanta las dos aplicaciones, envía las mismas peticiones a ambas y compara las respuestas. El `requestId` queda fuera de la comparación porque es aleatorio.

```
                          express  fastify  code
POST /users               201 ✓    201 ✓    —
POST /users (again)       409 ✓    409 ✓    User.emailTaken
GET /users/1              200 ✓    200 ✓    —
GET /users/999            404 ✓    404 ✓    User.notFound
POST /users (bad JSON)    400 ✓    400 ✓    Http.malformedJson
POST /users (no name)     422 ✓    422 ✓    Validation.invalidBody
POST /users (blank name)  422 ✓    422 ✓    User.invalidName
POST /users (bad email)   422 ✓    422 ✓    User.invalidEmail
GET /boom                 500 ✓    500 ✓    Http.unexpected
GET /nope                 404 ✓    404 ✓    Http.routeNotFound

All 10 cases match: same status, code and body on both frameworks.
```

## Hasta dónde llega este handler

La demo cubre 10 casos, y en todos los dos frameworks responden lo mismo. Fuera de ellos hay diferencias:

- Un body vacío es un 422 en Express y un 400 en Fastify.
- `/users/1/` responde 200 en Express y 404 en Fastify.

Y hay errores que el handler no traduce bien:

- `GET /users/%E0` en Fastify recibe un 400 del propio framework, sin Problem Details, porque nunca llega al handler.
- Un body demasiado grande termina en un 500 en los dos frameworks, en lugar de un 413.
- Un media type no soportado, como `application/xml`, es un 500 en Fastify, en lugar de un 415. Express ignora el body y responde 422.

Los errores que ocurren fuera de una petición, como `unhandledRejection` o `uncaughtException`, tampoco llegan al handler: pertenecen al proceso y se manejan aparte.

Más allá de estos casos, cada decisión tiene un solo lugar. Los errores conocidos se devuelven y la ruta los responde; los inesperados se lanzan y el handler los registra; y todos salen por `toProblem()`.

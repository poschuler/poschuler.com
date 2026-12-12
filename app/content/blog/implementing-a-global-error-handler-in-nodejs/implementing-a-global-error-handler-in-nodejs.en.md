---
type: 'post'
title: 'Implementing a global error handler in Node.js'
description: 'How to handle the errors of a Node.js REST API from a single place, with a global error handler in Express and in Fastify.'
tags: ['nodejs', 'typescript', 'error-handling', 'backend']
publishedAt: '2026-12-12'
repository: 'https://github.com/poschuler/nodejs-global-error-handler'
draft: true
---

A global error handler is a pattern that lets us catch, in one central place, the exceptions an application throws and that were not handled anywhere else in the code. The pattern does not depend on the language or the kind of application, but here we will focus on implementing it in a REST API with Express and Fastify. Keep in mind that not every error is an exception. An email that is already registered or a blank name are known errors, and the application should handle them another way, for example with the Result pattern. Even so, the client should receive these errors in the same format as exceptions, which is why in this post both are built by the same function.

The global error handler turns the application's exceptions into a common format the client can understand, so that it can react to any problem. And when an exception is a real problem in the application, the global error handler can also record it in a log or in an external system that monitors the application, to notify someone or take action as needed.

The full code is in the [repository](https://github.com/poschuler/nodejs-global-error-handler).

## Three kinds of errors

In the API we are going to build, we will split errors into three kinds, based on how they are handled and who responds to them:

| Error              | Example                            | How it is handled         | Who responds |
| ------------------ | ---------------------------------- | ------------------------- | ------------ |
| Known              | Duplicate email, nonexistent user  | Returned in a `Result`    | The route    |
| Unexpected         | Database down                      | Thrown                    | The handler  |
| From the framework | Malformed JSON                     | Produced by the framework | The handler  |

A `Result` is an object that carries either the value or the error: `{ ok: true, value }` or `{ ok: false, error }`. Whoever receives it checks `ok`, and TypeScript does not let them read the value without going through that check.

The route and the handler respond to different kinds, but all three end up in the same function: the one that builds the response.

## Problem Details for every error

So that every error reaches the client in the same format, we will use Problem Details, defined in RFC 9457. This makes the client's job simpler, since it only needs one way to read an error.

This is the response to a duplicate email, with the `application/problem+json` content type:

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

The first five fields come from the standard. `type` can point to a URI that documents the error; `about:blank` means there is none, and that the status is enough to understand it. The last two are our own extensions, which the format allows us to add.

With `code`, the client knows exactly which error happened, something the status does not always tell it. For example, this API has two 404s: `Http.routeNotFound`, when no route matches, and `User.notFound`, when the route exists but the user does not. `requestId` identifies the request; if the error made it into the log, it lets us find it there.

## From error to response

In this API, an error is a plain object with two fields: `code`, which identifies it, and `detail`, the text the client receives.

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

Each module declares its errors in a catalog, where every code sits next to its description. This is the one for users:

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

Errors do not carry an HTTP status. The status for each code is defined in one place, next to the function that builds the response:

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

`Validation.invalidBody` is the only error that carries something extra: an `errors` list with each invalid field and its message. The last line of `toProblem()` adds it to the response only when the error has one.

And because `RESPONSE_BY_CODE` is a `Record` over every code, if we add a code to an error type and forget to give it a status, the project no longer compiles:

```
src/http/problem-details.ts:30:7 - error TS2741: Property '"User.suspended"' is missing in type '{ ... }' but required in type 'Record<...>'.

30 const RESPONSE_BY_CODE: Record<
         ~~~~~~~~~~~~~~~~
```

This check works on the `UserError` type, not on the catalog. If we add an error only to `UserErrors`, the project still compiles, but as soon as a use case tries to return it, TypeScript rejects it because it is not a `UserError`. And once we add it to the type, the error above shows up.

## The route responds to known errors

The use case that registers a user returns a `Result`, and its signature says which errors it can carry:

```typescript
public execute(body: unknown): Result<User, ValidationError | UserError> {
```

In Express, the route checks `ok` and, if it failed, hands the error to `sendProblem()`:

```typescript
app.post("/users", (req, res) => {
  const result = registerUser.execute(req.body);

  if (!result.ok) {
    return sendProblem(req, res, result.error);
  }

  res.status(201).json(result.value);
});
```

`sendProblem()` builds the response with `toProblem()` and sends it through the framework. It is the only place that calls `toProblem()`:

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

The only status the route mentions is 201, its success status. It does not need to know about the errors: `User.invalidEmail` is produced in `Email` and `User.invalidName` in `User`, and both reach the same `if` without the route knowing they exist.

## The handler in Express

In Express, middleware and routes run in the order they are registered. There are two kinds of functions: regular ones, which take `(req, res, next)`, and error-handling ones, which take an extra argument at the start: `(error, req, res, next)`.

When a function calls `next()`, Express moves on to the next regular function. When it calls `next(error)`, Express jumps straight to the next error-handling function. That is why the order matters:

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

The `requestId` is generated first, so that even a request with a malformed body gets one. If no route matches, the request reaches `notFoundHandler`:

```typescript
export const notFoundHandler: RequestHandler = (req, res) =>
  sendProblem(req, res, HttpErrors.routeNotFound(req.method, req.path));
```

If something throws an error or calls `next(error)`, the request reaches `errorHandler`, our error-handling function:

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

`errorHandler` checks three cases, in this order:

- If the response has already started going out (`res.headersSent`), another one cannot be sent, so we leave the error to Express's default handler, which closes the connection. This is an uncommon case: no route in this example gets there, and in production we would log the error before handing it off.
- If the body is malformed JSON, `express.json()` calls `next(error)`. Express skips the routes and `notFoundHandler`, which is why the client gets a 400 and not a 404.
- Any other error is unexpected: it is logged, and the client gets a generic 500.

For a thrown error to get here, we do not have to write anything. In Express 5, if an async route throws an error, Express passes it to the handler on its own; Express 4 needed a wrapper or a `try/catch`:

```typescript
app.get("/boom", async () => {
  throw new Error("database connection refused");
});
```

## The handler in Fastify

In Fastify, the handlers are not middleware: each one is registered with its own method on the instance:

```typescript
app.setErrorHandler(errorHandler);
app.setNotFoundHandler(notFoundHandler);
```

The handler follows the same idea, but without `next` and with two cases instead of three:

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

- If the body is malformed or empty JSON, Fastify's parser throws one of its own errors, and the client gets a 400.
- Any other error is unexpected: it is logged, and the client gets a generic 500.

There is no need to check `headersSent`, because if the response has already been sent, Fastify does not call the handler. It only reports the error through its own logger, if the logger is enabled.

Outside the handler, the differences are few. Fastify generates the id of each request with its `genReqId` option instead of a middleware, and the routes have the same structure, with `request` and `reply` in place of `req` and `res`. The errors, `toProblem()` and the use cases do not know which framework they are running on.

## What the client sees and what stays in the log

On a 500, the client should not see the details of the error. That is why `HttpErrors.unexpected()` takes no arguments: there is no way to pass it the original error.

```typescript
unexpected: () =>
  applicationError("Http.unexpected", "An unexpected error occurred."),
```

This is what `GET /boom` returns:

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

And this is what stays in the log, with the same `requestId`:

```
{
  requestId: 'a1ba1185-a069-4111-967b-d36900f9d52a',
  error: Error: database connection refused
      at <anonymous> (src/express/app.ts:57:11)
      ...
}
```

If a client reports that id to us, we can search for it in the log and see the original error, with its stack trace.

## Both APIs, side by side

The repository includes a demo (`pnpm demo`) that starts both applications, sends the same requests to each one and compares the responses. The `requestId` is left out of the comparison because it is random.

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

## How far this handler goes

The demo covers 10 cases, and in every one of them both frameworks respond the same way. Outside those cases, there are differences:

- An empty body is a 422 in Express and a 400 in Fastify.
- `/users/1/` returns 200 in Express and 404 in Fastify.

And there are errors the handler does not translate well:

- `GET /users/%E0` in Fastify gets a 400 from the framework itself, without Problem Details, because it never reaches the handler.
- A body that is too large ends in a 500 on both frameworks, instead of a 413.
- An unsupported media type, such as `application/xml`, is a 500 in Fastify instead of a 415. Express ignores the body and responds with a 422.

Errors that happen outside a request, such as `unhandledRejection` or `uncaughtException`, do not reach the handler either: they belong to the process and are handled separately.

Beyond these cases, each decision lives in a single place. Known errors are returned and the route responds to them; unexpected ones are thrown and the handler logs them; and all of them go out through `toProblem()`.

This section will cover Express middlewares, their concept and
how they work.

### Concept

Middleware functions, in Express, are functions that have access
to the request and response objects and the next middleware function
(usually denoted as `next`) in the app's request-response cycle.
Yes, you guessed it: the function we wrote to respond with `Hello World!`
earlier is a middleware. Middleware functions can:

* Execute any given code
* Modify request/response objects
* End the request/response cycle (by usually responding)
* Call the next middleware function in the stack

> Note: if you do not end the cycle within your middleware,
you must invoke the next middleware function by calling `next`,
else the request will be left hanging.

In Express, there are five types of middleware that can be used:
* [Application-level middleware](#application-level-middleware)
* [Router-level middleware](#router-level-middleware)
* [Error-handling middleware](#error-handling-middleware)
* [Built-in middleware](#built-in-middleware)
* [Third-party middleware](#third-party-middleware)

### Application-level middleware

Application-level middlewares are the most common middlewares
used in Express applications. They are bound to the application
by using either `app.use()` or `app.METHOD()` functions, where
`METHOD` is the given HTTP method that the middleware should handle
(e.g. `GET`, `POST`, `PUT`).

Examples:

```javascript
app.use((req, res, next) => {
  console.log('Received any request, will pass to next middleware...');
  next();
});

app.use('/', (req, res, next) => {
  console.log(`Received ${req.method} request on '/', going on...`);
  next();
});

app.get('/', (req, res) => {
  console.log('Received a GET request pointing to \'/\', responding now and ending req/res cycle...');
  res.send('Hello World!');
});

app.use((req, res) => {
  console.log('This was not a valid request, ending it here...');
  res.send('Wello Horld!');
})
```

Middleware functions are called in order of binding. This means
that, if you send a `GET /` request to this app, it will print
the following to your console:

```
Received any request, will pass to next middleware...
Received GET request on '/', going on...
Received a GET request pointing to '/', responding now and ending req/res cycle...
```

If you send a `POST /` request instead, you would see the following:

```
Received any request, will pass to next middleware...
Received POST request on '/', going on...
This was not a valid request, ending it here...
```

And you would receive `Wello Horld!` as response.

You can also pass multiple middleware functions to `app.use()`
or `app.METHOD()` in the same line. The functions will execute
in the order they are passed.

### Router-level middleware

This is basically the same as an application-level middleware,
except it's bound to a router instead. A router is an isolated
connection to routes and middlewares that's later attached to
your app. You can see a router as a mini-application with its
own set of business rules that's later coupled to the main app.

To create a router, you have to declare an instance of `express.Router()`.

```javascript
const router = express.Router();
```

Once you have instantiated the router, you can declare routes
and middlewares the same way you would directly in the `app` object.

```javascript
const router = express.Router();

router.use((req, res, next) => {
  console.log('Received any request, will pass to next middleware...');
  next();
});

router.use('/hello-world', (req, res, next) => {
  console.log(`Received ${req.method} request on '/', going on...`);
  next();
});

router.get('/hello-world', (req, res) => {
  console.log('Received a GET request pointing to \'/api/hello-world\', responding now and ending req/res cycle...');
  res.send('Hello World from /api Router!');
});

router.use((req, res) => {
  console.log('This was not a valid request, ending it here...');
  res.send('Wello Horld from /api Router!');
});

app.use('/api', router);
```

Notice that most of the code written for the router is exactly
the same as the one we wrote for the app previously, except
we had to attach the router to the app via `app.use()`. Also
notice we actually associated the router to a given route
while calling `app.use()`: while entirely optional, this allows
you to add a prefix to all the routes declared in your router.
In this case, you would get responses from this router by calling
`/api/hello-world`.

### Error-handling middleware

Error-handling middlewares are declared the exact same way as
any other middleware, except they always have the following
signature: `(err, req, res, next)`. Failing to provide a function
with this signature, even if you don't actually use the `next`
object, the middleware will not qualify as an error handler
and will be interpreted as a regular middleware.

```javascript
app.use((err, req, res, next) => {
  console.log('Something broke!');
  console.error(err.stack);
  res.status(500).send('Internal Server Error');
});
```

Error-handling middlewares must always be declared with `app.use()`
and must be declared last in the stack, after all other router and
`app.use()` calls. You can define several error-handling middlewares
if you would like, as long as they are declared last.

```javascript
// General logging error-handling middleware
app.use((err, req, res, next) => {
  if (err.stack) {
    console.error(err.stack);
  }
  next(err);
});

// This will respond if it's a XHR
app.use((err, req, res, next) => {
  if (req.xhr) {
    return res.status(500).send('Something broke!');
  }
  
  next(err);
});

// Catch-all error handler
app.use((err, req, res, next) => {
  res.status(500).send('Internal Server Error');
});
```

If you pass anything to the `next` function (except the string
`'route'` - check the Express documentation on that), Express
will regard the request as an error and skip every other
non-error handling middleware functions directly to the first
error-handling middleware in the stack.

### Built-in middlewares

Built-in middlewares are middleware functions that come bundled
with Express. As of v4.16.0, Express has the following built-in
middleware functions:

* `express.static`: serves static assets such as HTML/CSS/JS
files, images and so on
* `express.json`: parses incoming requests with JSON payloads
* `express.urlencoded`: parses incoming requests with URL-encoded
payloads.

### Third-party middlewares

You can also use third-party middleware functions to increment
your Express apps. Install the package for the required functionality
and load it into your app at the application level or at the
router level.

```bash
npm install morgan
```

```javascript
const express = require('express');
const morgan = require('morgan');

const app = express();

// Load request logging middleware
app.use(morgan('combined'));
```

### Section Summary

This section has covered:

* the concept of middleware functions
* the types of middleware functions
* routers and how they work
* error handling in Express

**>> Next step:** [Database Connection](/ultimagriever/noders/wiki/Database-Connection)

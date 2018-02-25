Since we now have two subsets of routes (routes that will
require authentication and routes that won't), we will fare
better if we split the app into two routers: the public router,
without authentication middlewares, and the private router, which
will have the JWT authentication middleware function before all
routes. This approach is also a good practice to scale an app,
the code is better organized and self-documenting.

### Creating the `User` controller

Before we do the actual splitting, however, we're going to create
the `User` controller object, which will contain all the middleware
functions pertaining to the `User` model-related endpoints.

In your project root, create a folder called `controllers` and
a `UserController.js` file inside it.

```bash
mkdir controllers
nano controllers/UserController.js
```

```javascript
const jwt = require('jwt-simple');
const User = require('../models/User');

function encodeJwt(user) {
  const timestamp = (new Date()).getTime();

  return jwt.encode({
    sub: user._id,
    iat: timestamp
  }, process.env.JWT_SECRET_KEY);
}

module.exports = {
  async signup(req, res, next) {
    try {
      const { email, password } = req.body;

      if (!(email && password)) {
        return next({ status: 422, message: 'E-mail and password are required!' });
      }

      const existingUser = User.findOne({ email });

      if (existingUser) {
        return next({ status: 422, message: 'E-mail address already in use' });
      }

      const newUser = new User({ email, password });

      await newUser.save();

      res.status(201).json({ success: true, token: encodeJwt(newUser) });
    } catch(err) {
      next(err);
    }
  },
  async signin(req, res, next) {
    res.status(200).json({ token: encodeJwt(req.user) });
  },
  async find(req, res, next) {
    res.status(200).json(req.user);
  }
};
```

> 422 is the HTTP status code for "Unprocessable Entity".
This means that the information provided in the request is
invalid or insufficient to fulfill it. 

Notice that the logic implemented here is a lot like the one we
did in the `index.js` endpoints, except here we didn't do any
actual authentication weight-lifting and we're just assuming
the user is already authenticated. Also, when the user is signing
up, we're already giving them back an access token, meaning
they're authenticated from the get-go.

### Splitting the app into routers

We're going to split the routes into public routes (without
the JWT auth middleware and with a `/public` prefix) and private
routes (with the JWT auth middleware fronting all routes and
with a `/private` prefix). We're also removing all of the endpoints
declared in `index.js` and refactoring the error-handling middleware
functions to accept the error object format we have used in
`UserController`.

In your project root, create a `routes` folder and three files
inside it: an `index.js` file, a `private.js` file and a `public.js`
file.

```bash
mkdir routes
nano routes/index.js
```

```javascript
// routes/index.js
require('../services/passport');

const privateRoutes = require('./private');
const publicRoutes = require('./public');

module.exports = app => {
  app.use('/public', publicRoutes);
  app.use('/private', privateRoutes);
};
```

```bash
nano routes/public.js
```

```javascript
// routes/public.js
const express = require('express');
const passport = require('passport');
const UserController = require('../controllers/UserController');

const router = express.Router();

const localAuth = passport.authenticate('local', { session: false });

router.post('/signup', UserController.signup);
router.post('/signin', localAuth, UserController.signin);

module.exports = router;
```

```bash
nano routes/private.js
```

```javascript
// routes/private.js
const express = require('express');
const passport = require('passport');
const UserController = require('../controllers/UserController');

const router = express.Router();

const jwtAuth = passport.authenticate('jwt', { session: false });

router.use(jwtAuth);
router.get('/user', UserController.find);

module.exports = router;
```

Now, refactor your `index.js` file to accomodate these changes.

```bash
nano index.js
```

```javascript
// index.js - rewrite it from scratch

// include this line AFTER the dotenv.config line
const routes = require('./routes');

// ...

app.get('/', (req, res) => res.send('Hello World!'));

// Replace the rest of the routes with this line
routes(app);

// Replace the error-handling middlewares with these
app.use((err, req, res, next) => {
  if (err.stack) {
    console.error(err.stack);
  }
  next(err);
});

// Status-specific error handler
app.use((err, req, res, next) => {
  if (err.status) {
    return res.status(err.status).send(err.message);
  } else {
    next(err);
  }
});

// Catch-all error-handler
app.use((err, req, res, next) => {
  res.status(500).send('Internal Server Error');
});
```

Run the app.

When you create a new user or when you log in, instead of
getting a message, now you get a token - the JWT that now
represents your identity in the API. To perform requests
against the private routes, you have to include an `Authorization`
header with a `Bearer` token, in this case the JWT you now
have. A sample request would be:

```bash
curl -H "Authorization: Bearer <insert your JWT here>" http://localhost:8080/private/user
``` 

If you don't, or the JWT is no longer valid, you'll get a
`401 Unauthorized` response from the Passport middleware
functions.

### Section Summary

This section has covered:
* Separation of routes into public/private
* Encapsulation of business logic in controller objects
* HTTP header authentication

**>> Next step:** [Create a To-Do app](/ultimagriever/noders/wiki/Create-a-To-Do-app)

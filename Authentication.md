This section will cover API-level authentication and authorization
via [JSON Web Tokens](https://jwt.io). Authentication and authorization
are important when you have a public-facing API, but you need some
of the routes to be protected for authenticated users, such as
confidential, restricted information.

### Passport

The authentication library we're using is [Passport.js](http://www.passportjs.org/),
a set of authentication middleware functions that are easily
injected into Express (remember [third-party middlewares](/ultimagriever/noders/wiki/Introduction-to-Middlewares#third-party-middlewares)?).

Authentication methods can be tailored to your business logic
through the instantiation of *strategies*: for each authentication
method, there's a different set of business logic involved to
do the actual authentication (i.e. Facebook authentication is
leagues different from local e-mail/password authentication).

Since we're requesting e-mail/password in order to authenticate
users, we're doing *local* authentication at some point. But
public APIs are stateless: they don't have the concept of sessions
like a regular web application has, so how are we going to solve
this issue? We can't possibly ask the user to log in every time
they perform a request to the server. So what do we do in order
to authenticate the user every time they want to make a request,
but without asking for their credentials every time?

The answer is to ask the user to provide a token that contains
the information necessary to verify the user's identity, which
is sometimes called an *access token*. The access token, in this
example, will be a JSON Web Token, an open method to securely
represent a claim between two parties (the client and the server).
This means we will also have a JWT authentication strategy,
to protect the routes that require the user to be logged in.

### Implementing Passport strategies

Before we actually do implement the authentication strategies,
we need to install the necessary packages.

```bash
npm install passport passport-local passport-jwt jwt-simple
```

Then, in your project root, create a new folder called `services`
and a `passport.js` file inside it.

```bash
mkdir services
nano services/passport.js
```

```javascript
const passport = require('passport');
const { Strategy, ExtractJwt } = require('passport-jwt');
const LocalStrategy = require('passport-local');
const User = require('../models/User');

// Local strategy - authenticate via email/password
const localLogin = new LocalStrategy({ usernameField: 'email' }, async (email, password, done) => {
  try {
    const user = await User.findOne({ email });

    if (!user) return done(null, false);

    user.comparePassword(password, (err, match) => {
      if (err) return done(err, false);
      if (!match) return done(null, false);

      done(null, user);
    });
  } catch (err) {
    done(err, false);
  }
});

// JWT strategy - extract the JWT from the request header, decode and verify
const jwtOptions = {
  jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
  secretOrKey: process.env.JWT_SECRET_KEY
};

const jwtLogin = new Strategy(jwtOptions, async (payload, done) => {
  try {
    const user = await User.findById(payload.sub);

    return user ? done(null, user) : done(null, false);
  } catch (err) {
    return done(err, false);
  }
});

passport.use(localLogin);
passport.use(jwtLogin);
```

Notice two things: we have added a new env variable in `JWT_SECRET_KEY`;
and we haven't actually defined an export in this file. This means
that, when we do require it anywhere in our code, we do not need
to assign the require to any variable because it returns void.

The value of `JWT_SECRET_KEY` can be anything you want it to,
it's just a salt for the token generation. Add it to your
`.env` file and update your `.env.example` file to reflect it.

```bash
nano .env
```

```dotenv
# ...
JWT_SECRET_KEY="keyboard cat"
```

> Hint: [this gist](https://gist.github.com/ultimagriever/d9a48538feb878c7ce8b65ca7aab597a)
contains a nice random string generating algorithm if you don't
feel comfortable bashing your keyboard.

We're going to implement the actual authentication in the next
section.

### Section Summary

This section has covered:

* The Passport authentication library
* Passport authentication strategies

**>> Next step:** [Controllers and Routes](/ultimagriever/noders/wiki/Controllers-and-Routes)

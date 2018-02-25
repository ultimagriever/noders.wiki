This section will cover how we do [BDD-style](https://en.wikipedia.org/wiki/Behavior-driven_development)
automated unit/API-level tests in Node.js. In this example,
we're using the [Mocha](https://mochajs.org) testing framework,
the [Chai](http://chaijs.com/) assertion library and the
[Supertest](https://github.com/visionmedia/supertest) HTTP
assertion library.

### Installing testing packages

```bash
npm install mocha chai supertest nodemon faker --save-dev
```

The `--save-dev` flag is there to add the packages installed to
`devDependencies` instead of `dependencies`, therefore preventing
these libraries from being installed in production. This is
useful when you want to install testing and linter (code quality)
libraries, which have no use in production.

`nodemon` is a command that restarts whatever it is running
upon changing any files that are being executed within it. We're
doing it because it might come in handy while developing new
features or working on existing ones: we'll run our tests
with `nodemon` so that every time we change a file in the
source code, `nodemon` runs the tests again.

### Creating NPM custom commands

You can also create custom commands with NPM via declaring them
in `package.json`. These commands are executed by running `npm
run <command>` in the console. When creating these commands,
you can refer to any executable within `node_modules/.bin` without
the path to it, since NPM adds it to the `PATH` environment variable
automatically when running commands via `npm run`. Let's add
our testing commands to `package.json` then. All scripts reside
within the `scripts` section and NPM might already have added a
`test` script when bootstrapping.

```bash
nano package.json
```

```json
{
  // ...
  "scripts": {
    "test": "NODE_ENV=test mocha --recursive --bail",
    "test:watch": "nodemon --exec \"npm run test\""
  },
  // ...
}
```

### Create the testing cases

Mocha test cases reside within a `test` directory. When running
the `mocha` command, it runs all files matching `test/*.js`. However,
we're going to split the tests within directories within `test` for
code organization purposes. Therefore, we added a `--recursive` flag
so that `mocha` scours all subdirectories within `test` for files
as well. In the `test` command, we have also added a `--bail`
flag, which means `mocha` will exit at the first failed test.
This is to prevent overuse of CI server processing, which we'll
cover in the next section.

Before creating the test cases, we need to tweak our code a bit
by making `app` importable for our tests, and to enable the use
of another `.env` file, so we can run the tests locally.

```bash
nano app.js
```

```javascript
const express = require('express');
const path = require('path');

// Import .env vars here - check for NODE_ENV when importing
if (process.env.NODE_ENV !== 'test') {
  require('dotenv').config({ silent: true });
}

const routes = require('./routes');

const app = express();

app.use(express.json());

app.get('/', (req, res) => res.send('Hello World!'));

routes(app);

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

module.exports = app;
```

```bash
nano index.js
```

```javascript
const mongoose = require('mongoose');
const app = require('./app');

mongoose.connect(process.env.MONGODB_URI)
  .then(() => {
    console.log('Successfully connected to MongoDB.');
    app.listen(8080, () => console.log('Express server listening on port 8080...'));
  })
  .catch(err => {
    console.error(err.stack);
    process.exit(1);
  });
```

This decoupling is made necessary because we're going to simulate
requests made to our API with the `supertest` library without
necessarily starting the app, and we have to pass `app` to the
`supertest` method in order to do that. Check if it works, then
let's hop onto the next step.

```bash
nano .env.testing
```

```dotenv
MONGODB_URI=<your MongoDB testing database URI>
JWT_SECRET_KEY=<keyboard cat>
```

```bash
mkdir test
nano test/index.js
```

```javascript
const mongoose = require('mongoose');
const path = require('path');

require('dotenv').config({
  path: path.resolve(process.cwd(), '.env.testing'),
  silent: true
});

before(async () => {
  await mongoose.connect(process.env.MONGODB_URI);

  const collections = Object.keys(mongoose.connection.collections);

  collections.forEach(async collection => {
    await mongoose.connection.collections[collection].drop();
  });
});
```

Mocha has a few hook functions: `before`, `beforeEach`, `after`
and `afterEach`. These functions receive middleware functions
that are executed prior to or after a batch of tests or each
testing case. When placing one of these hooks outside a block
of tests (called `describe` blocks), they will run before, or after,
every single `describe` block. Here, before we begin any tests,
we're cleaning up the testing database by dropping every collection
so that, when running the tests again, we work on a clean slate
and avoid failing further tests because the database is dirty.

### Testing the `User` model

```bash
mkdir test/user
nano test/user/index.js
```

```javascript
const request = require('supertest');
const { expect } = require('chai');
const faker = require('faker');
const app = require('../../app');

describe('User-related endpoints', () => {

  const rightUser = {
    email: faker.internet.email(),
    password: faker.internet.password()
  };

  let token;

  it('creates a new user', async () => {
    request(app)
      .post('/public/signup')
      .send(rightUser)
      .expect(201)
      .end((err, response) => {
        expect(response.body).to.have.keys('token');
      });
  });

  it('should not create a user if there\'s no email and/or password', async () => {
    request(app)
      .post('/public/signup')
      .send({
        email: faker.internet.email()
      })
      .expect(422)
      .end((err, response) => expect(response.body).to.equal('E-mail and password are required!'));

    request(app)
      .post('/public/signup')
      .send({
        password: faker.internet.password()
      })
      .expect(422)
      .end((err, response) => expect(response.body).to.equal('E-mail and password are required!'));
  });

  it('should not create another user with the same email', async () => {
    request(app)
      .post('/public/signup')
      .send(rightUser)
      .expect(422)
      .end((err, response) => {
        expect(response.body).to.equal('E-mail address already in use');
      });
  });

  it('authenticates a user', async () => {
    request(app)
      .post('/public/signin')
      .send(rightUser)
      .expect(200)
      .end((err, response) => {
        expect(response.body).to.have.keys('token');

        token = response.body.token;
      });
  });

  it('denies access to non-existent user', async () => {
    request(app)
      .post('/public/signin')
      .send({
        email: faker.internet.email(),
        password: faker.internet.password()
      })
      .expect(401)
      .end((err, response) => expect(response.body).to.equal('Unauthorized'));
  });

  it('retrieves logged-in user information', async () => {
    request(app)
      .get('/private/user')
      .set('Authorization', `Bearer ${token}`)
      .expect(200)
      .end((err, response) => {
        const { email } = response.body;

        expect(email).to.be.equal(rightUser.email);
      });
  });
});
```

When you run `npm run test` (or `npm run test:watch` if testing
locally - it makes it easier to re-run tests when still writing
code), you'll get a test report that looks like this:

```
  User-related endpoints
    √ creates a new user
    √ should not create a user if there's no email and/or password
    √ should not create another user with the same email
    √ authenticates a user
    √ denies access to non-existent user
    √ retrieves logged-in user information
  6 passing (2s)
```

### Testing the `Todo` model

```bash
mkdir test/todo
nano test/todo/index.js
```

```javascript
const request = require('supertest');
const { expect } = require('chai');
const faker = require('faker');
const app = require('../../app');

describe('Todo-related endpoints', () => {
  let rightToken;
  let wrongToken;

  function generateUser(cb) {
    request(app)
      .post('/public/signup')
      .set({
        email: faker.internet.email(),
        password: faker.internet.password()
      })
      .expect(201)
      .end(cb);
  }

  function generateTodos(token, cb) {
    request(app)
      .post('/private/todos')
      .send({ title: faker.lorem.words() })
      .set('Authorization', `Bearer ${token}`)
      .expect(201)
      .end(cb);
  }

  before(async () => {
    generateUser((err, response) => rightToken = response.body.token);
    generateUser((err, response) => wrongToken = response.body.token)
  });

  it('should create a new todo', async () => {
    generateTodos(rightToken, (err, response) => {
      const todo = response.body;

      expect(todo.status).to.be.equal('todo');
    });
  });

  it('should retrieve the todo if it belongs to the user', async () => {
    generateTodos(rightToken, (err, response) => {
      const todo = response.body;

      request(app)
        .get(`/private/todos/${todo._id}`)
        .set('Authorization', `Bearer ${rightToken}`)
        .expect(200)
        .end((err, response) => expect(response.body).to.eql(todo));

      request(app)
        .get(`/private/todos/${todo._id}`)
        .set('Authorization', `Bearer ${wrongToken}`)
        .expect(401)
        .end((err, response) => expect(response.body).to.equal('Unauthorized'));
    });
  });

  it('should only list todos belonging to the logged-in user', async () => {
    generateTodos(rightToken, (err, response) => {
      const todoRightToken = response.body;

      generateTodos(wrongToken, (err, response) => {
        const todoWrongToken = response.body;

        request(app)
          .get('/private/todos')
          .set('Authorization', `Bearer ${rightToken}`)
          .expect(200)
          .end((err, response) => {
            expect(response.body).to.include(todoRightToken);
            expect(response.body).to.not.include(todoWrongToken);
          });
      });
    });
  });

  it('should update the todo if it belongs to the user', async () => {
    generateTodos(rightToken, (err, response) => {
      const todo = response.body;
      request(app)
        .put(`/private/todos/${todo._id}`)
        .send({ status: 'doing' })
        .set('Authorization', `Bearer ${rightToken}`)
        .expect(200)
        .end((err, response) => expect(response.body.status).to.equal('doing'));

      request(app)
        .put(`/private/todos/${todo._id}`)
        .send({ status: 'doing' })
        .set('Authorization', `Bearer ${wrongToken}`)
        .expect(401)
        .end((err, response) => expect(response.body).to.equal('Unauthorized'));
    });
  });

  it('should delete the todo if it belongs to the user', async () => {
    generateTodos(rightToken, (err, response) => {
      const todo = response.body;
      request(app)
        .delete(`/private/todos/${todo._id}`)
        .set('Authorization', `Bearer ${rightToken}`)
        .expect(200)
        .end((err, response) => expect(response.body.success).to.be.true);
    });

    generateTodos(rightToken, (err, response) => {
      const todo = response.body;

      request(app)
        .delete(`/private/todos/${todo._id}`)
        .set('Authorization', `Bearer ${wrongToken}`)
        .expect(401)
        .end((err, response) => expect(response.body).to.equal('Unauthorized'));
    });
  })
});
```

> Refer to the [Chai BDD API documentation](http://chaijs.com/api/bdd)
for how BDD-style Chai assertions work.

### Section Summary

This section has covered:

* BDD-style testing with Mocha and Chai
* API-level testing with Supertest

**>> Next step:** [Continuous Integration](/ultimagriever/noders/wiki/Continuous-Integration)

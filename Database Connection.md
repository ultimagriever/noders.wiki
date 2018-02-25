This section will cover how we connect to a MongoDB database
through Mongoose, a promise-based ORM for MongoDB.

### Installing Mongoose

```bash
npm install mongoose dotenv
```

> **Important:** we're going to use environment variables to store
sensitive information such as database access credentials, external
API keys, environment-specific settings and so on. To achieve
that, we're leveraging the [dotenv](https://github.com/motdotla/dotenv)
library to store our config into a `.env` file that said lib
parses and exports to the process env vars. This file *must not*
be committed to source control for obvious security-related issues.
Instead, commit to source control an `.env.example` file with
the variable names with empty values. For more info on why we're
using this approach, read the [Twelve-Factor App](https://12factor.net)
tenets.

### Installing MongoDB

For the purposes of this tutorial, I've created a free cluster
in [MongoDB Atlas](https://www.mongodb.com/cloud/atlas), MongoDB's
official database-as-a-service. Optionally, you can install MongoDB
locally by following the instructions at the MongoDB website:

* [Windows](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/)
* [Mac OS](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/)
* [Linux](https://docs.mongodb.com/manual/administration/install-on-linux/)

### Connecting to the MongoDB database

Add the connection string to your `.env` file. If there is no
`.env` file in your project root, create one.

```bash
nano .env
```

```dotenv
MONGODB_URI=mongodb://localhost:27017/noders
```

If you're using MongoDB Atlas, like me, paste the cluster's
connection string to the `MONGODB_URI` variable.

Then, inside your `index.js` file, load your `.env` file via
the `dotenv` library and connect to the database using the 
`mongoose` library and the connection string declared in the
`.env` file.

```bash
nano index.js
```

```javascript
const express = require('express');
const mongoose = require('mongoose');

require('dotenv').config({ silent: true });

const app = express();

mongoose.connect(process.env.MONGODB_URI)
  .then(() => {
    console.log('Successfully connected to MongoDB.');
    app.listen(8080, () => console.log('Express server listening on port 8080...'));
  })
  .catch(err => {
    console.error(err.stack);
    process.exit(1);
  });

app.get('/', (req, res) => res.send('Hello World!'));
```

##### Promises

Promises are a design pattern in JavaScript that represent a
value that will be available, or an error that might occur,
at some time in the future. They are used with asynchronous
workloads, like an HTTP request, a database connection/query
or an I/O operation. To get access to the value or the error
represented by the promise, you have to attach callback functions
to these promises, as per the following example:

```javascript
somePromise
  .then(value => {
    // Successful operation, value(s) are returned
  })
  .catch(error => {
    // Failed operation, error(s) are returned
  });
```

You can also create new promises by using the native `Promise`
class. The `Promise` constructor receives two arguments: a `resolve`
function, which represents a successful operation, and a `reject`
function, which represents a failed operation. Here's an example
of a new promise:

```javascript
const promise = new Promise((resolve, reject) => {
  // Do asynchronous workload here....
  
  // Call resolve for a successful operation - any values
  // passed to the resolve function will be available at the
  // .then() callback handler
  resolve(result);
  
  // Call reject for a failed operation - if there was an
  // exception caught in a try/catch block, for example,
  // pass it to the reject function and it will be available
  // at the .catch() callback handler
  reject(error);
});
```

##### Asynchronous functions

Starting in v8.0+, Node.js now supports asynchronous functions,
meaning functions that perform asynchronous workload without
having to resort to callbacks or `Promise.then()`/`Promise.catch()`
and that always return a promise. Asynchronous functions are declared
as `async function () {}` (or, optionally, `async () => {}`).
Inside asynchronous functions, you can immediately get another
promise's value by using the keyword `await`. `await` waits for
the promise to be fulfilled and returns the value it represents.

Here's an example of an asynchronous function and the promise
syntax it represents:

```javascript
// Promise syntax
function performRequest(uri) {
  return request.get(uri)
    .then(response => {
      // Do something with response...
    })
    .catch(err => {
      // Handle error...
    });
}

// Asynchronous function syntax
async function asyncPerformRequest(uri) {
  try {
    const response = await request.get(uri);
    // Do something with response...
  } catch(err) {
    // Handle error...
  }
}
```

Most of the examples that involve promises in this tutorial
will use the asynchronous function syntax instead of the
traditional promise syntax to avoid [callback hell](http://callbackhell.com/).

### Section Summary 

This section has covered:
* installation of MongoDB
* MongoDB Atlas
* connection to a MongoDB database
* promises
* async functions

**>> Next step:** [Mongoose Models](/ultimagriever/noders/wiki/Mongoose-Models)

Now that we know how to write a Node.js console app, we're going
to get into the web app realm.

[Express](https://expressjs.com) is a popular lightweight Node.js
web application framework that supports a series of view engines
(EJS, Jade, Pug, Haml et al), as well as the creation of web services
in the form of REST (or REST-like) APIs. This is the option we're
going to pick while creating this app.

### Installing Express

To install Express, as well as every other third-party dependency
mentioned in this tutorial, we're going to add it to our project
via NPM.

Open your project root in your terminal of choice and run the
following:

```bash
# With npm >= 5, the --save flag is optional
npm install express
```

You will notice that a `node_modules` folder was created at your
project root with a handful of folders inside it, a `dependencies`
section was added to your `package.json` file with `express`
and the version that was checked out at the moment of installation,
and a `package-lock.json` file was also generated containing
more granular metadata on the dependency installed, as well as
setting in stone the version that was actually installed. This
helps prevent version inconsistency when deploying the app to
other environments and when working on the project as a team.

**IMPORTANT!**: the `node_modules` folder **must not** be committed
to source control. This is because the `node_modules` folder can get
enormous as the app grows and you can redownload your dependencies
at any given time, since they're already described in the `package.json`
file and the versions are locked in the lockfile. To reinstall
the dependencies should you deploy the app or reinstall it in a
different location, simply run

```bash
npm install
```

This will regenerate the `node_modules` folder with all of its
contents inside.

### Respond with Hello World

Since, in the last section, we printed `Hello World!` to the
console, here we're going to respond `Hello World!` to an API
call using Express.

```bash
nano index.js
```

```javascript
// index.js
const express = require('express');

const app = express();

app.get('/', (req, res) => res.send('Hello World!'));

app.listen(8080, () => console.log('Express server listening on port 8080'));
```

When you run this code, you'll get a message saying the app
is listening to calls on port 8080. Notice that, this time, the process
did not stop running like last time. This is because we omitted the
`process.exit()` line - and we don't want the process to exit,
else the app won't listen to calls at all!

To actually get the `Hello World!` message, we need to perform
a request to `http://localhost:8080`.

```bash
curl http://localhost:8080
```

You should see `Hello World!` printed on your screen.

##### Arrow functions

In JavaScript, anonymous functions have two possible syntaxes:
`function() {}` and `() => {}`, the latter called a *fat arrow function*
or just arrow function, in short. Arrow functions have the advantage
of having shorter declaration, therefore saving on file size,
and they can be used as shorthands when you have a function
that returns a value immediately.

This means that a function written like this:

```javascript
function (a, b) {
  return a + b;
}
```

can also be written like this:

```javascript
(a, b) => a + b
```

This is useful when passing anonymous functions as arguments
to other functions, such as when we declare Express middlewares
(described in the next section). All of the examples given in
this tutorial will use arrow functions.

### Section Summary

So far, we've seen:

* how to install third-party dependencies with NPM
* that `node_modules` should always be ignored by source control
* how to listen to HTTP connections
* how to create a route and listen on it
* arrow function syntax

**>> Next step:** [Introduction to Middlewares](/ultimagriever/noders/wiki/Introduction-to-Middlewares)

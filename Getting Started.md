In this section, we're going to cover how to create a Node.js
app from scratch, without fancy generators (looking at you,
[express-generator](https://expressjs.com/en/starter/generator.html)
and [WebStorm](https://www.jetbrains.com/webstorm/)).

For starters, create a folder in any location within your filesystem,
which is going to be your *project root* (we're going to mention
it a lot from now on) and open it in your terminal of choice.

```bash
mkdir noders
cd noders
```

Inside your project root, init the NPM configuration:

```bash
npm init
```

This will prompt you to a series of informations, most of which
can be simply skipped through. At the end of this process, a
`package.json` file will be generated with the info you supplied.
The `package.json` file describes your project keywords, repository,
author, licensing and third-party dependencies needed to run
your application.

### Hello World

Most of the first applications developed in any given language
have us write `Hello World!` to the screen. Why not do so here?
We can even use the file we will create in this step as the
entry point for the entire application that will be developed
throughout this tutorial.

Create an `index.js` file in your project root.

```bash
nano index.js
```

```javascript
console.log('Hello World!');
process.exit();
```

To execute the application, run `node <path/to/file>` in your
terminal.

```bash
node index.js
```

And it's done! Without any shenanigans involved.

### Section Summary

So far, we've seen in this section:
* How to init a Node.js project
* How to print data to the standard output (`stdout`)
* How to run Node.js apps

**>> Next step:** [Introduction to Express](/ultimagriever/noders/wiki/Introduction-to-Express)

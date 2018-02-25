Now that we know the basics of model, controller, routes and
authentication/authorization in Node.js APIs, we're going to
put it into practice with a basic To-Do list app, where the user
can create new To-Dos, update them and delete them as they like.
This section will also cover relationships in MongoDB and how
different they are from regular RDBMS table relationship.

### Create the To-Do model

Inside your `models` folder, create a `Todo.js` file that will
contain the `Todo` model.

```bash
nano models/Todo.js
```

```javascript
const mongoose = require('mongoose');
const { Schema } = mongoose;

const TodoSchema = new Schema({
  title: String,
  status: {
    type: String,
    required: true,
    enum: ['todo', 'doing', 'done'],
    default: 'todo'
  },
  owner: {
    type: Schema.Types.ObjectId,
    ref: 'user'
  }
});

const Todo = mongoose.model('todo', TodoSchema);

module.exports = Todo;
```

To include a reference to another model in a said schema,
you have to declare the field type as `ObjectId`, the
MongoDB ID type, and specify the reference model where that
ID exists, not unlike how you declare foreign keys in RDBMSes.
The difference is that, in many-to-many relationships, you don't
have to create an intermediary collection to store the references:
you just declare the reference field as an *array of IDs*. Then,
when querying against the collection and applying population,
the reference field will return an array of matching documents
from the collection it refers to. Since this is a one-to-many
relationship, meaning a `Todo` belongs to only one `User`,
we can declare the reference in the `Todo` model instead of
adding an array of `Todo`s in the `User` model.

Also, we included a validation rule to the `status` field
that it can be only one of three given values: `todo`,
`doing` and `done`. Anything else will throw a validation
exception.

### Create the To-Do controller

The `Todo` items can only be seen by their owner. This means
that we need authentication on all the routes and we also need
to ensure that the user updating/deleting a `Todo` item is that
item's owner.

```bash
nano controllers/TodoController.js
```

```javascript
const Todo = require('../models/Todo');

module.exports = {
  async list(req, res, next) {
    try {
      const todos = await Todo.find({ owner: req.user._id });

      res.status(200).json(todos);
    } catch (err) {
      next(err);
    }
  },
  async find(req, res, next) {
   try {
     const todo = await Todo.findById(req.params.id);

     res.status(200).json(todo);
   } catch (err) {
     next(err);
   }
  },
  async create(req, res, next) {
    try {
      const params = Object.assign({}, req.body, { owner: req.user._id });

      const newTodo = await Todo.create(params);

      res.status(201).json(newTodo);
    } catch (err) {
      next(err);
    }
  },
  async update(req, res, next) {
    try {
      const updatedTodo = await Todo.findByIdAndUpdate(req.params.id, req.body, { new: true });

      res.status(200).json(updatedTodo);
    } catch (err) {
      next(err);
    }
  },
  async delete(req, res, next) {
    try {
      await Todo.findByIdAndRemove(req.params.id);

      res.status(200).json({success: true});
    } catch (err) {
      next(err);
    }
  },
  async authenticate(req, res, next) {
    try {
      const todo = await Todo.findOne({ _id: req.params.id, owner: req.user._id });

      if (!todo) {
        return next({ status: 403, message: "Forbidden" });
      }

      next();
    } catch (err) {
      next(err);
    }
  }
};
```

Now, set up the routes in your private router (the one that
has the authentication wall set up).

```bash
nano routes/private.js
```

```javascript
// ...
const TodoController = require('../controllers/TodoController');

// ...
router.get('/todos', TodoController.list);
router.post('/todos', TodoController.create);
router.get('/todos/:id', TodoController.authenticate, TodoController.find);
router.put('/todos/:id/edit', TodoController.authenticate, TodoController.update);
router.delete('/todos/:id/delete', TodoController.authenticate, TodoController.delete);
// ...
```

The standard in APIs is that `GET` endpoints are for retrieval
of data, `POST` is for insertion, `PUT/PATCH` is for updates
and `DELETE` is for, well, deletion.

You will notice, as you are testing, that you will be unable
to edit/delete/retrieve a `Todo` that does not belong to the
user represented in your JWT. This is because we have set up
a middleware function blocking us from doing so for security
reasons.

Now that our application has become a little more intricate
with more than just a simple CRUD (we have to check the user
if they own that item prior to letting them write to it), it
will be more complex to test and prone to bugs if not tested
correctly. This is where automated testing comes in, and what
we're going to cover in the next section.

### Section Summary

This section has covered:
* creating a CRUD of a model
* setting up different middleware functions for different routes

**>> Next step:** [Automated Testing](/ultimagriever/noders/wiki/Automated-Testing)

In this section, we're going to create the `User` model and add
some logic to it.

### Create the `User` model

Mongoose models always represent a MongoDB collection of documents.
They contain a schema representing the document structure and,
optionally, hooks that run in response to read/write events and
custom methods. The `User` model, for instance, will have a
write hook that will encrypt the user's password prior to
writing it to the database and a method that does the actual
encrypted password comparison. The encryption lib used will be
`bcrypt-nodejs`, so install it via NPM.

```bash
npm install bcrypt-nodejs
```

After that, create a `models` folder, which will store all
of our Mongoose models, and, inside it, a `User.js` file where
we will declare our model.

```bash
mkdir models
nano models/User.js
```

```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcrypt-nodejs');

const { Schema } = mongoose;

const UserSchema = new Schema({
  email: {
    type: String,
    unique: true,
    lowercase: true
  },
  password: {
    type: String,
    required: true
  }
}, { timestamps: true });

// Encrypt the password before saving
// Arrow functions cannot be used here due to scope issues
UserSchema.pre('save', function(next) {
  const user = this; // this = the document that's going to be saved
  
  bcrypt.genSalt(10, function(err, salt) {
    if (err) return next(err);
    
    bcrypt.hash(user.password, salt, null, function(err, hash) {
      if (err) return next(err);
      
      user.password = hash;
      next();
    });
  });
});

// Method to compare the plain text password provided by the user
// and the encrypted password in the database
UserSchema.methods.comparePassword = function (candidatePassword, callback) {
  bcrypt.compare(candidatePassword, this.password, function (err, isMatch) {
    if (err) return callback(err);
    
    callback(null, isMatch);
  });
}

const User = mongoose.model('user', UserSchema);

module.exports = User;
```

> For more information on Mongoose hooks, check the Mongoose
[documentation on middleware](http://mongoosejs.com/docs/middleware.html).

In this case, the `User` collection expects to have an email
and a password *and* the email must be unique. Also, when saving
to the database, all characters will be converted to lowercase.

Now let's put the `User` model to use.

### Creating a new `User` document and checking email/password

Now that we have our `User` model declared, let's attempt to
create a new user and try to "log in" with said user.

Add the following routes to the `index.js` file and test them
using your HTTP client of choice (although I highly recommend
[Postman](https://www.getpostman.com/)).

```bash
nano index.js
```

```javascript
// ...imports
const User = require('./models/User');
// ...
app.use(express.json());


app.post('/user/create', async (req, res, next) => {
  try {
    const newUser = new User();
    newUser.email = req.body.email;
    newUser.password = req.body.password;
    await newUser.save();
    res.json({ success: true, email: newUser.email });
  } catch (err) {
    next(err);
  }
});

app.post('/user/login', async (req, res, next) => {
  const existingUser = await User.findOne({ email: req.body.email });

  if (!existingUser) {
    req.err = 'auth';
    return next({ error: 'User does not exist' });
  }

  existingUser.comparePassword(req.body.password, function (err, isMatch) {
    if (err) {
      return next(err);
    }

    if (!isMatch) {
      req.err = 'auth';
      return next({ error: 'Incorrect password' });
    }

    res.json({ login: true });
  });

});

app.use((err, req, res, next) => {
  console.error(err, err.stack);
  next(err);
});

// Authentication error handler
app.use((err, req, res, next) => {
  if (req.err = 'auth') {
    res.status(401).send('Unauthorized');
  } else {
    next(err);
  }
});

// Catch-all error handler
app.use((err, req, res, next) => {
  res.status(500).send('Internal Server Error');
});
```

Run the application, then try creating a few users,
for instance:

```json
{
  "email": "test@test.com",
  "password": "test123"
}
```

Then, after creating the user via `POST /user/create`, try
checking if the email and password match via `POST /user/login`.

### Section Summary

In this section, we've learned:

* How to create a Mongoose model
* Mongoose middlewares and hooks
* String encryption and comparison between plain and encrypted
text
* Read/writes to MongoDB

**>> Next step:** [Authentication](/ultimagriever/noders/wiki/Authentication)

The final section of this tutorial covers deployment of Node.js
apps on [Heroku](https://heroku.com) and Continuous Deployment
as well. To proceed, you will need a Heroku account and a valid
credit card that accepts charges in USD. Don't worry, though,
you will not be charged anything by doing this section.

### Installing the Heroku CLI

Install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
by following the instructions detailed in the documentation and
log in to your account.

```bash
heroku login
```

Once you're logged in, head to your project root and create a
Heroku app inside it. It will create a `heroku` remote on your
Git repo.

```bash
heroku create
```

> Optionally, you can supply a name to `heroku create`, e.g.
`heroku create noders-tutorial`. If you do, the name has to be
unique. If you don't, Heroku will generate a name for your app.

The app you just created can also be visible from the
[Heroku dashboard](https://dashboard.heroku.com), and you can
create a new app via the dashboard, too. It's just easier to do
everything from the CLI.

Once the app is created, install to your app an add-on called
[mLab MongoDB](https://elements.heroku.com/addons/mongolab).
It automatically sets up the `MONGODB_URI` variable once it
finished installing, and this is why you need to add a credit
card to your account. But we're using the free (sandbox) tier,
so, again, no charges will be made against your card.

```bash
heroku addons:create mongolab:sandbox
```

After that, set the `JWT_SECRET_KEY` variable to your app's
env variables.

```bash
heroku config:set JWT_SECRET_KEY=<keyboard cat>

# Optionally, if you're running a Bash console and have lots
# of variables to set up, you can do
# the following:
cat .env.production | xargs heroku config:set
```

Once you set `JWT_SECRET_KEY`, you have to define how Heroku
will serve your app. Heroku will assign a random port for your
app in the `PORT` env variable, so update your code to reflect
that.

```bash
nano index.js
```

```javascript
// ...
const server = app.listen(process.env.PORT || 8080, () => {
  const { address, port } = server.address(); 
  console.log(`Express server listening on https://${address}:${port}`)
});
// ...
```

To tell Heroku how to execute your app, you have to add a file
called `Procfile` to your project root with the commands to run
your processes, or [dynos](https://www.heroku.com/dynos). You
can have up to one `web` dyno and up to one `worker` dyno running
for free: if you need more than that, consult the [pricing](https://www.heroku.com/pricing)
page for more information. For more information on `Procfile`-based
apps, check out the [Foreman manual](http://ddollar.github.io/foreman/).

```bash
nano Procfile
```

```
web: node index.js
```

Now, commit your changes and push to the `heroku` remote.

```bash
git add .
git commit -am "Add Procfile and update the app's port"
git push heroku master
```

Your app has been successfully deployed to Heroku and is now
public. To test whether the app is indeed running, run the
following:

```bash
heroku open
```

### Continuous Deployment

To add Continuous Deployment to your app, head to your
Codeship project and, under the `Deploy` tab of your project
settings, add a new pipeline to the `master` branch.

![Continuous Deployment 1](https://s3.amazonaws.com/noders-tutorial/deploy.png)

Then, select Heroku from the available options, add your app's
name and your Heroku API key, which you will find in your Account
tab in the Heroku dashboard. The Codeship form should indicate
where you will find the key. Once you save your options,
the next pushes you perform to the `master` branch will be
automatically deployed to Heroku if the build/tests are
successful.

### Section Summary

This section has covered:
* Deployment using Heroku
* Continuous Deployment

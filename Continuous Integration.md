This section will cover Continuous Integration, the process of
automating tests and builds every time a developer commits code
to source control. For this step, you will need to create a
[Codeship](https://codeship.com) account and to push the code
you developed to a remote Git repository (either GitHub,
[Bitbucket](https://bitbucket.org) or [GitLab](https://gitlab.com)).

### Create a Codeship project

To create a project, you first need an organization. To create
an organization, click the dropdown right next to the Codeship
logo and create a new organization. The organization name must
be unique.

![New Organization](https://s3.amazonaws.com/noders-tutorial/neworg.png)

Then, inside the organization, create a new project. You'll be
prompted to pick a source code manager (SCM), pick the one that
you pushed your code to and provide the link to it (HTTPS or SSH).

![New Project 1](https://s3.amazonaws.com/noders-tutorial/newproject1.png)
![New Project 2](https://s3.amazonaws.com/noders-tutorial/newproject2.png)

In the next step, you'll be prompted to add the commands necessary
to run your project tests/builds. Codeship has `nvm` installed by
default, so we'll use that to pick the right Node.js version and
install MongoDB locally (or, if you want to use Atlas as I did,
skip installing MongoDB and use the Atlas endpoint instead).

```bash
nvm install 8.9.3
npm install
curl -sSL https://raw.githubusercontent.com/codeship/scripts/master/packages/mongodb.sh | bash -s
```

Below that, you'll get a test pipeline, a thread where your tests
will run. Simply add there your testing command.

```bash
npm run test
```

The screen should look like this:

![Test Commands](https://s3.amazonaws.com/noders-tutorial/newproject3.png)

Next, you should set your environment variables. We don't do it
with a `.env` file here (and that is the reason why we set up
`dotenv.config()` to fail silently). In the Environment tab,
you'll see a prompt for a key and a value and you can keep adding
key-value pairs.

![Environment Variables](https://s3.amazonaws.com/noders-tutorial/newproject4.png)

After setting up your environment variables, simply commit something
to your repo (an empty commit, for instance) and push it to your
remote repo. Once the push is done, Codeship will automatically
run your setup commands and your testing pipelines. That applies
for any branch you push commits to.

```bash
git init
git remote add origin <remote-repo-endpoint>
git add .
git commit -m "Run on Codeship"
git push
```

Optionally, you can add a badge to your repository's `README.md`
that is updated every time Codeship runs a build/test of your
code. You can find the link to that badge under the General tab
on Project Settings.

### Section Summary

This section has covered:
* How to set up Continuous Integration on Codeship

**>> Next step:** [Deployment](/ultimagriever/noders/wiki/Deployment)

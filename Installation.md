Node.js apps require that [Node.js](https://nodejs.org/en/) is
installed in your machine. Follow the steps below to get your
workstation up and running with Node.js installed.

### Windows
Download the latest binary package with LTS support (currently
8.9.4) and follow the instructions on the wizard.

### *nix-based OSes (Debian/Ubuntu, OSX, Fedora/CentOS/RHEL)
The recommended way to install Node.js on *nix-based environments
is to install [nvm](https://github.com/creationix/nvm). nvm is
a Node version manager that allows you to easily install any
given Node.js version in your machine and even have multiple
versions available for testing purposes.

To install nvm, run the following in your terminal:

```bash
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
command -v nvm
```

If, after running these commands, nvm does not appear as a valid
command, troubleshoot at the [nvm repo](https://github.com/creationix/nvm).

##### Installing a Node.js version with nvm

To install a version with nvm, simply run

```bash
nvm install <version>
```

If a given version is already installed and you just want to
switch to it, run

```bash
nvm use <version>
```

### NPM

Node.js comes with NPM bundled by default. NPM is Node.js's
default package manager and what we're going to use in this
example. Later on, we're going to cite [Yarn](https://yarnpkg.org),
a popular package manager that was created by Facebook to address
issues with previous versions of NPM which have been largely
addressed with NPM 5.x. Even then, some people prefer to stick
with Yarn for performance and lockfile readability reasons.
To keep it simple, however, we're going to use only NPM: if
you wish, you can use Yarn as you go through the examples.

**>> Next step:** [Getting Started](/ultimagriever/noders/wiki/Getting-Started)

In order to use **ceramic**, you need to install the `ceramic` tool command.

### Prerequisite: install Haxe

[Download and install latest version from haxe.org](https://haxe.org/download/version/4.0.0-rc.5/)

ℹ️ Ceramic comes with its own haxe binaries, but Haxe still needs to be installed on your machine to ensure IDE (Visual Studio Code) will work as expected. Installing latest version will ensure you get newest code completion features with your code editor.

## Install ceramic via haxelib (recommended)

Follow the instructions on [ceramic haxelib page](https://lib.haxe.org/p/ceramic/).

```
haxelib install ceramic
```

## Install development version from Git

Do this only if you want to modify ceramic. Otherwise, installing ceramic via haxelib instead is recommended.

### Install node.js

 * [Download and install node v10.16.3](https://nodejs.org/dist/v10.16.3/)

ℹ️ be sure to use this exact version of node (v10.16.3) to install ceramic. Ceramic may not work as expected otherwise.
This is only required during installation however.

### Install Git if needed

 * If not already available on your machine, [install Git from git-scm.com](https://git-scm.com/downloads)

### Install ceramic from git

* Open a **Terminal** (Unix) or **Powershell** (Windows) and paste:

```bash
git clone --recursive https://github.com/ceramic-engine/ceramic.git
cd ceramic/tools
npm install
./npm install
./npm audit fix
./ceramic link
cd ../runner
../tools/npm install
cd ..
ceramic
```

You should now be able to run **ceramic** command from anywhere:

```
ceramic
```

---

Next: [Your First Project](Your-First-Project)

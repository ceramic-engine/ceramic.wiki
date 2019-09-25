In order to use **ceramic**, you need to install the `ceramic` tool command.

⚠️ At the moment, **ceramic** tool is only mostly tested on Mac OS X. Support is partial on Windows and Linux but should be complete soon, thanks to using [Node.js](https://nodejs.org) and [Haxe](http://haxe.org/) which are two cross platform tools.

### Prerequisite: install Haxe

[Download and install latest version from haxe.org](https://haxe.org/download/version/4.0.0-rc.5/)

ℹ️ ceramic comes with its own haxe binaries, but Haxe still needs to be installed on your machine to ensure IDE (Visual Studio Code) will work as expected. Installing latest version will ensure you get newest code completion features with your code editor.

## Mac

⚠️ The release below is a test release, you are advised to install the development version for now by following **[Dev version from Git](#install-ceramic-from-git)** install instructions.

* Open a **Terminal** and paste:

```bash
curl -L https://github.com/ceramic-engine/ceramic/releases/download/dev01/ceramic-mac.zip -o ceramic.zip
unzip ceramic.zip
rm ceramic.zip
cd ceramic/tools
./ceramic link
cd ../..
ceramic
```

You should now be able to run **ceramic** command from anywhere:

```
ceramic
```

## Linux

* Follow **[Dev version from Git](#install-ceramic-from-git)** install instructions for now

## Windows

* Follow **[Dev version from Git](#install-ceramic-from-git)** install instructions for now

## Dev version from Git

### Install node.js

 * [Download and install latest version from nodejs.org](https://nodejs.org/en/download/)

### Install Git if needed

 * If not already available on your machine, [install Git from git-scm.com](https://git-scm.com/downloads)

### Install ceramic from git

* Open a **Terminal** (Unix) or **Powershell** (Windows) and paste:

```bash
git clone --recursive https://github.com/ceramic-engine/ceramic.git
cd ceramic/tools
npm install
./ceramic link
cd ../..
ceramic
```

You should now be able to run **ceramic** command from anywhere:

```
ceramic
```

---

Next: [Your First Project](Your-First-Project)

In order to use **ceramic**, you need to install the `ceramic` tool command.

⚠️ At the moment, **ceramic** tool is only supported on Mac OS X but it will sonn be usable on Windows and Linux, thanks to using [Node.js](https://nodejs.org) and [Haxe](http://haxe.org/) which are two cross platform tools.

### Prerequisite: install Haxe

[Download and install latest version from haxe.org](https://haxe.org/download/version/4.0.0-rc.5/)

ℹ️ ceramic comes with its own haxe binaries, but Haxe still needs to be installed on your machine to ensure IDE (Visual Studio Code) will work as expected. Installing latest version will ensure you get newest code completion features with your code editor.

## Mac

Open a **Terminal** and paste:

```bash
curl -L https://github.com/ceramic-engine/ceramic/releases/download/dev01/ceramic-mac.zip -o ceramic.zip
unzip ceramic.zip
rm ceramic.zip
cd ceramic/tools
./ceramic link
cd ../..
ceramic
```

You should now be able to run **ceramic** from any directory in **Terminal**:

```
ceramic
```

## Linux

Soon

## Windows

Soon

---

Next: [Your First Project](Your-First-Project)

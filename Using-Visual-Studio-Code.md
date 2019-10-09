## Install Visual Studio Code

The code editor of choice for **ceramic** projects is **Visual Studio Code**.

[Visual Studio Code](https://code.visualstudio.com/) is a cross-platform code editor that supports the [Haxe](http://haxe.org) programming language thanks to its [Haxe extension](https://marketplace.visualstudio.com/items?itemName=nadako.vshaxe).

* Download and install [Visual Studio Code](https://code.visualstudio.com/) on your computer.

## Install required VS Code extensions

* Install [Haxe](https://marketplace.visualstudio.com/items?itemName=nadako.vshaxe) extension.
* Install [Tasks chooser](https://marketplace.visualstudio.com/items?itemName=jeremyfa.tasks-chooser) extension.

Can be done from Visual Studio Code, then launch VS Code Quick Open (CMD+P / CTRL+P) and type:

```
ext install vshaxe
```

```
ext install tasks-chooser
```

Alternatively, do it by browsing the [Extension Marketplace](https://code.visualstudio.com/docs/editor/extension-gallery) within VS Code.

## Open the project you created from Terminal

* Drag your `hello` app onto _Visual Studio Code_ icon or type:

```bash
code hello
```

You should now have your project ready to be worked on through _Visual Studio Code_

* Press (CMD+Shift+B / CTRL+Shift+B) to compile and run the project. **It should work!**

Thanks to the [Tasks chooser](https://marketplace.visualstudio.com/items?itemName=jeremyfa.tasks-chooser) extension, you can choose which target to run by selecting it in the status bar.

--- 

Next: [Platform Setup](Platform-Setup)
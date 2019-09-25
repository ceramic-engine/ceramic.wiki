## Install Visual Studio Code

The code editor of choice for **ceramic** projects is **Visual Studio Code**.

[Visual Studio Code](https://code.visualstudio.com/) is a cross-platform code editor that supports the [Haxe](http://haxe.org) programming language thanks to its [Haxe extension](https://marketplace.visualstudio.com/items?itemName=nadako.vshaxe).

Download and install [Visual Studio Code](https://code.visualstudio.com/) on your computer.

## Install required VS Code extensions

You need to install [Haxe](https://marketplace.visualstudio.com/items?itemName=nadako.vshaxe) and [Tasks chooser](https://marketplace.visualstudio.com/items?itemName=jeremyfa.tasks-chooser) extensions.

To do so, open Visual Studio Code, then launch VS Code Quick Open (CMD+P / CTRL+P) and type:

```
ext install vshaxe
```

Then launch VS Code Quick Open again an type:

```
ext install tasks-chooser
```

You can also install these by browsing the [Extension Marketplace](https://code.visualstudio.com/docs/editor/extension-gallery) within VS Code.

## Open the project you created from Terminal

Drag you `hello` app onto _Visual Studio Code_ icon or type:

```bash
code hello
```

You should now have you project ready to be worked on through _Visual Studio Code_

Press (CMD+Shift+B / CTRL+Shift+B) to compile and run the project. **It should work!**

Thanks to the [Tasks chooser](https://marketplace.visualstudio.com/items?itemName=jeremyfa.tasks-chooser) extension, you can choose which target to run by selecting it in the status bar.

--- 

Next: [Native Setup](Native-Setup)
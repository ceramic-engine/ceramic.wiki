# Your First Project

Almost everything in ceramic can be done with command line.

### Create your first ceramic project from Terminal

```bash
ceramic init --name hello --vscode --backend luxe
```

This will initialize a project with `luxe` backend and add **Visual Studio Code** configuration files.

### Run your project

You can quickly test your app using the `web` target:

```bash
cd hello
ceramic luxe run web
```

--- 

Next: [Using Visual Studio Code](UsingVSCode)
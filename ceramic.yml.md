This page explains how ceramic project files work and which options are available.

⚠️ This page is still under redaction and is providing incomplete information at the moment. Working on fixing that, thank you for your patience 🙏.

# Project file: ceramic.yml

Project files in **ceramic** are written in [YAML markup language](http://yaml.org/).
Here is a minimal example of a **ceramic** app project file:

```yaml
app:
    package: mycompany.mygame
    name: MyGame
    displayName: My Game
    author: My Company
    version: '1.0'
```

It is typically located in your **ceramic** project root directory.

# Reference

## Haxe libraries

You can add haxe library dependencies with the `libs:` options.

```yaml
app:

    # ...

    libs:
        - lib1 
        - lib2: 1.0.0 # An explicit version can be provided
```

Specified libs can be installed by **ceramic** by running in your project directory:

```bash
ceramic libs
```

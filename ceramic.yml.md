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

## Paths

Add additional source paths:

```yaml
app:

    # ...

    paths:
        - some/directory
```

## Defines

You can add defines that may affect how you project is built.
These defines will be applied to generated haxe build file as well (HXML)

```yaml
app:

    # ...

    defines:
        - some_define # This is equivalent to adding -D some_define to some HXML file
        - some_other_define: 'my value' # A define with an explicit value
```

## Custom HXML

You can add custom raw HXML using `hxml:` property.

```yaml
app:

    # ...

    hxml: |
        --macro some.Macro.init()
```

## Conditional compilation

We can create settings that will only be applied on some conditions.
The example below adds some HXML and defines only when building for ios.

```yaml
app:

    # ...

    if ios:
        +hxml: |
            --macro some.Macro.runForIos()
        +defines:
            - some_flag_only_on_ios

    if web:
        +defines:
            - js-source-map
```

Note: the `+` character before `hxml` and `defines` specifies that we _append_ content to the existing settings. This means `some_flag_only_on_ios` will be added to the current list of defines, and that `--macro some.Macro.runForIos()` will be concatenated to the existing hxml string. If you don't use the `+` character, it will simply replace the previous values entirely.

You can also use `-` to do the opposite: remove content from the previous values.

## Adding plugins

Your ceramic project can be extended with plugins. Use `plugins` to add plugins

```yaml
app:

    # ...

    plugins:
        - arcade # enable arcade physics
        - spine # enable spine animations (you need a valid Spine license if you want to use that one)
```

Ceramic's built-in plugins are located here: https://github.com/ceramic-engine/ceramic/tree/master/plugins

You can also create your own plugins and put these inside a local `plugins/` folder at the root of your project.

## Hooks

Execute custom scripts using build hooks

```yaml
app:

    # ...

    +hooks:
        - when: end build
          command: some/custom/command
          args: []
```

Available hooks:
- begin clean, end clean
- begin build, end build
- begin run, end run
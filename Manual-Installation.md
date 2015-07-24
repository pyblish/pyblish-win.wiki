This guide will walk you through installing Pyblish without automatically altering any environment variables.

<br>
<br>
<br>


## Introduction

When passing the `--global` flag to `install`, the installer will automatically mend your local environment for it to work with Pyblish. This is great for getting started quickly and for testing things out locally, but Pyblish is ultimately designed to run in a distributed studio environment.

<br>
<br>
<br>

## Installation

This is how you can install into your current directory, without making any modifications to your environment.

```bash
$ git clone https://github.com/pyblish/pyblish-win.git
$ cd pyblish-win
$ install
# Test
$ cd bin
$ pyblish-qml
```

<br>
<br>
<br>

## Environment

The Python packages shipped with Pyblish for Windows are all located within a single directory. You will need to expose these packages to Python. For example, you can add the directory to your `PYTHONPATH` environment variable, or append it to your `sys.path` at run-time.

```bash
# The Python packages directory
pyblish-win/pythonpath
```

<br>
<br>
<br>

## Integrations

Each integration is included in this distribution, but must be set-up individually.

If you have control over how applications are started, you can add the following environment variables to integrate Pyblish from the outside. Add each **Path** to the corresponding **Environment Variable** *before* launching the application.

Each path is prefixed with `pyblish-win/lib/pyblish-x/integrations`.

| Integration | Path       | Environment Variable
|-------------|------------|---------------------
| **Maya**    | `/maya`    | `PYTHONPATH`
| **Nuke**    | `/nuke`    | `NUKE_PATH`
| **Houdini** | `/houdini` | `HOUDINI_PATH`

For example, to install Pyblish into Autodesk Maya, you can.

```bash
$ set PYTHONPATH=c:/path/to/pyblish-win/lib/pyblish-x/integrations/maya
```

If you would rather integrate from within an application, see [[Integrations]] for advanced options.

<br>
<br>
<br>

**See also**

- [[Convenience Wrappers]]
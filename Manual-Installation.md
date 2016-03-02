This guide will walk you through installing Pyblish the manual way.

Make sure you have the prerequisites.

- Git
- Python 2.7
- PyQt5.4+

<br>
<br>
<br>

## Installation

This is how you can install into your current directory, without making any modifications to your environment.

```bash
$ git clone https://github.com/pyblish/pyblish.git
$ set PYTHONPATH=%CD%\pyblish\pythonpath
$ python -m pyblish_qml --debug
```

This should launch Pyblish QML in debug mode. You can close the window and we will have a look at installing it into your environment.

<br>
<br>
<br>

## Integrations

Each integration is included in this distribution, but must be set-up individually.

If you have control over how applications are started, you can add the following environment variables to integrate Pyblish from the outside. Add each **Path** to the corresponding **Environment Variable** *before* launching the application.

Each path is prefixed with `pyblish/integrations`.

| Integration | Path       | Environment Variable
|-------------|------------|---------------------
| **Maya**    | `/maya`    | `PYTHONPATH`
| **Nuke**    | `/nuke`    | `NUKE_PATH`
| **Houdini** | `/houdini` | `HOUDINI_PATH`
| **Hiero**   | `/hiero`   | `HIERO_PLUGIN_PATH`

For example, to install Pyblish into Autodesk Maya, you can.

```bash
$ set PYTHONPATH=c:/path/to/pyblish/integrations/maya
```

See [[Integrations]] for advanced options.
This page will walk you through integrating Pyblish with Autodesk Maya.

<br>
<br>
<br>

### Introduction

The integration comes in the form of a menu-item called *"Publish"*, located directly under `File`.

![image](https://cloud.githubusercontent.com/assets/2152766/7269248/0b9d7b06-e8ca-11e4-87b6-9f0cefde04c3.png)

Once clicked, it will display a [Pyblish graphical user interface][qml].

[qml]: https://github.com/pyblish/pyblish-qml

<br>
<br>
<br>

### Installation

Ensure Pyblish for Windows is on your PYTHONPATH (see [[Manual Installation]] for more information) and run this within Maya.

```python
import pyblish_maya
pyblish_maya.setup()
```

A few things will happen.

- Pyblish Endpoint will start in the background, listening for graphical user interfaces.
- Pyblish QML will preload, awaiting a request to be shown.

You can then show the Pyblish graphical user interface by calling `show()`.

```python
pyblish_maya.show()
```

<br>
<br>
<br>

### Persistence

It is recommended that you allow Pyblish to load upon launching Maya. For this, you have two options.

1. Add `pyblish_maya.setup()` to your `userSetup.py`
2. Add the `pyblish_maya/pythonpath` directory to your `PYTHONPATH`

(2) You can find your `pythonpath` directory here:

```bash
pyblish-win/lib/pyblish-suite/pyblish-maya/pyblish_maya/pythonpath
```

As you will find, this directory contains a `userSetup.py` with the exact same command. Maya will run this upon startup, along with any other `userSetup.py` available.
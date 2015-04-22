This page will walk you through integrating Pyblish with The Foundry Nuke.

<br>
<br>
<br>

### Introduction

The integration comes in the form of a menu-item called *"Publish"*, located directly under `File`.

![image](https://cloud.githubusercontent.com/assets/2152766/7269936/f64c8cc8-e8cf-11e4-9550-6d3c70ce6b02.png)

Once clicked, it will display a [Pyblish graphical user interface][qml].

[qml]: https://github.com/pyblish/pyblish-qml

<br>
<br>
<br>

### Installation

Ensure Pyblish for Windows is on your PYTHONPATH (see [[Manual Installation]] for more information) and run this within Nuke.

```python
import pyblish_nuke
pyblish_nuke.setup()
```

A few things will happen.

- Pyblish Endpoint will start in the background, listening for graphical user interfaces.
- Pyblish QML will preload, awaiting a request to be shown.

You can then show the Pyblish graphical user interface by calling `show()`.

```python
pyblish_nuke.show()
```

<br>
<br>
<br>

### Persistence

It is recommended that you allow Pyblish to load upon launching Nuke. For this, you have two options.

1. Add `pyblish_nuke.setup()` to your `%HOMEPATH%/.nuke/menu.py`
2. Add the `pyblish_nuke/nuke_path` directory to your `NUKE_PATH` environment variable

(2) You can find your `nuke_path` directory here:

```bash
pyblish-win/lib/pyblish-suite/pyblish-nuke/pyblish_nuke/nuke_path
```

As you will find, this directory contains a `menu.py` with the exact same command. Nuke will run this upon startup, along with any other `menu.py` available.
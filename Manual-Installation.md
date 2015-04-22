This guide will walk you through installing Pyblish without automatically altering any environment variables.

<br>
<br>
<br>


### Introduction

When passing the `--global` flag to `install`, the installer will automatically append the Pyblish libraries along with all currently available integrations onto your local environment. This is great for getting started quickly and local testing, but Pyblish is ultimately designed to run in a distributed studio environment.

<br>
<br>
<br>

### Installation

This is how you can install into your current directory, without making any modifications to your environment.

```bash
$ git clone https://github.com/pyblish/pyblish-win.git
$ cd pyblish-win
$ install
```

Once done, the environment of the currently running console will have been augmented with the Pyblish libraries and integrations. Here is how you can test things out.

```bash
$ # From the same terminal
$ bin/pyblish-qml
```

<br>
<br>
<br>

### Environment

The following paths were added to your `PYTHONPATH` by the installer.

```bash
pyblish-win/python
pyblish-win/lib/pyblish-suite/pyblish-maya/pyblish_maya/pythonpath
pyblish-win/lib/pyblish-suite/pyblish-nuke/pyblish_nuke/nuke_path
```

For Pyblish to run outside of the currently running terminal, you will need to expose these directories to the `PYTHONPATH` of each client.

<br>
<br>
<br>

### Convenience wrappers

Pyblish for Windows provides some additional wrapper packages so as to concatenate the amount of paths added to your environment. These wrapper packages act similar to symlinks and once imported will implicitly re-direct Python to the actual libraries, located within the internal `pyblish-suite` directory of `pyblish-win`.

```bash
pyblish-win/
  python/
    pyblish
    pyblish_maya
    pyblish_nuke
    ...
```

The wrapper packages also handles OS-specific dependencies such as Python, PyQt and Qt binaries. If these wrappers cause trouble, feel free to [let us know](https://gitter.im/pyblish/pyblish) and we'll provide you with alternatives.

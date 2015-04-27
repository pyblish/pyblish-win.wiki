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
# This may take a moment
$ pyblish-win\install
# Test
$ pyblish-win\bin\pyblish-qml
```

<br>
<br>
<br>

## Environment

Add the following path to your `PYTHONPATH` environment variable.

```bash
pyblish-win/python
```

<br>
<br>
<br>

## Integrations

Each integration is included in this distribution, but must be setup individually. From the following table, add each **Path** to the corresponding **Environment Variable**. Each path is prefixed with `pyblish-win/python/integrations`.

| Integration | Path    | Environment Variable
|-------------|---------|---------------------
| **Maya**    | `/maya` | `PYTHONPATH`
| **Nuke**    | `/nuke` | `NUKE_PATH`

For example, to install Pyblish into Autodesk Maya, you can.

```bash
$ set PYTHONPATH=c:\path\to\pyblish-win\python\integrations\maya
```

See the Integrations page for more information.

- [[Integrations]]

<br>
<br>
<br>

**See also**

- [[Convenience Wrappers]]
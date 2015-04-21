This guide will take you through getting started with Pyblish for Windows.

<br>
<br>
<br>

# Introduction

Pyblish for Windows is a fully self-contained distribution of Pyblish. This installation requires Git, so make sure you have it available via your command-line before proceeding.

- [Git](http://git-scm.com/downloads)

**To install**

```bash
$ git clone https://github.com/pyblish/pyblish-win.git
$ cd pyblish-win
$ install --global
```

The `--global` flag tells the installer to permanently append relevant libraries to your `PYTHONPATH` environment variable. If you choose to not pass this flag, the libraries will instead be added to your currently running terminal.

- See [[Installer]] for more information about options.

Once the installation is complete you may choose to remove Python and Git from your system, but it is recommended that you keep them as they are used once more when time comes to update Pyblish to a newer version.

- See [[Updating]]

<br>
<br>
<br>

# Test

Once finished, try running the Pyblish graphical user interface.

```bash
$ cd pyblish-win
$ bin/pyblish-qml
```

If you installed globally, you will also notice an additional member of your `File` menu in the following integrations.

- Pyblish for Maya
- Pyblish for Nuke

Launch either of these and look for a `Publish` menu item in your file-menu.

- See [[Integrations]]

**Test-suite**

You may also choose to run the Pyblish test-suite so as to make sure all is well.

```bash
$ cd pyblish-win
$ test
```

<br>
<br>
<br>

# Summary

Congratulations, you've done it!

If you have any issues, feel free to ask on [Gitter](https://gitter.im/pyblish/pyblish), submit an issue in [the tracker](../issues) or [contact a developer directly](mailto:contact@abstractfactory.io).

For further instructions on how to get up and running with Pyblish in your studio, head on to [[Studio Installation]].

- See also [[Studio Installation]]
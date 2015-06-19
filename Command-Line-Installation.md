This guide will take you through getting started with Pyblish for Windows via the command-line.

<br>
<br>
<br>

## Installation

The benefit of this approach over using [an installer][release] is the live link between your installation and the Pyblish for Windows GitHub repository. This means you can update and make modifications to the source code for Pyblish, without the need to re-install.

If you are looking to install Pyblish in a distributed environment - such as production studio - see [[Manual Installation]].

```bash
$ git clone https://github.com/pyblish/pyblish-win.git
$ pyblish-win\install --global
```

> Requires [Git][] and 1 GB of free disk space.

![untitled](https://cloud.githubusercontent.com/assets/2152766/7273674/080ce822-e8ee-11e4-8d61-b7b904d4e89d.gif)

[release]: ../../releases
[Git]: http://git-scm.com/downloads

<br>
<br>
<br>

## Usage

Once finished, an additional member of your `File` menu has been added in the following integrations.

- [[Pyblish for Maya]]
- [[Pyblish for Nuke]]
- [[Pyblish for Houdini]]

Launch either of these and look for `Publish` in your file-menu.

- See [[Integrations]]

<br>
<br>
<br>

## Summary

If you have any issues, feel free to ask on [Gitter](https://gitter.im/pyblish/pyblish), submit an issue in [the tracker](../issues) or [contact a developer directly](mailto:contact@abstractfactory.io).

For more advanced use, see [[Manual Installation]].

<br>
<br>
<br>

## References

- [[Manual Installation]]
- [[Integrations]]
- [[Installer]]
- [[Updating]]
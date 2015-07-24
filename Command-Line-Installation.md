This guide will take you through getting started with Pyblish for Windows via the command-line.

<br>
<br>
<br>

## Installation

The benefit of this approach over using [an installer][release] is the live link between your installation and the Pyblish for Windows GitHub repository. This means you can update and make modifications to the source code for Pyblish, without the need to re-install.

If you are looking to install Pyblish in a distributed environment - such as production studio - see [[Manual Installation]].

> Requires [Git][] and 1 GB of free disk space.

```bash
$ git clone https://github.com/pyblish/pyblish-win.git
$ cd pyblish-win
$ install
```

![untitled](https://cloud.githubusercontent.com/assets/2152766/8879082/55f0ed1a-322f-11e5-9322-b0947a68067e.gif)

**More options**

Pass `--help` for more options.

![image](https://cloud.githubusercontent.com/assets/2152766/8878674/bc7f1276-322c-11e5-8273-0b544f9afec2.png)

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

If you have any issues, feel free to ask on [the forums](http://forums.pyblish.com).

For more advanced use, see [[Manual Installation]].

<br>
<br>
<br>

## References

- [[Manual Installation]]
- [[Integrations]]
- [[Installer]]
- [[Updating]]
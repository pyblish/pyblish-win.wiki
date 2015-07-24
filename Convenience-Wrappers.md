Simplified deployment with convenience wrappers.

<br>
<br>
<br>

## Introduction

The contents of `pyblish-win/pythonpath` are wrapper packages for the actual libraries bundled with Pyblish for Windows.

Technically, they act similar to symbolic links. Once imported, they implicitly re-direct the interpreter to the actual libraries, located within the distribution. They also inject operating system-specific libraries where needed, which is why these are recommended over appending the libraries manually.

If you experience any trouble with these wrappers, [let us know](https://gitter.im/pyblish/pyblish) so we can find a better alternative.

<br>
<br>
<br>

## Known Issues

> from ... import ...

Using the `from` keyword with packages within Pyblish for Windows may cause undefined behaviour, specifically when importing the `util` module from `pyblish`.

See [#2](https://github.com/pyblish/pyblish-win/issues/2) for details.
> WindowsError: file D:\Program Files\Autodesk\Maya2013.5\bin\python26.zip\subprocess.py line 855: 2 #

This error occurred once in a virtual machine and we never quite got to the bottom of what caused it, but it seems related to a broken install of either Maya or Windows.

This should reproduce the error.

```python
import subprocess
subprocess.Popen(["python"])
```

**Related**

- [StackOverflow Question](http://stackoverflow.com/questions/20330385/cannot-find-the-file-specified-when-using-subprocess-calldir-shell-true-in)
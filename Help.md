### When I press `Publish`, nothing happens!

First make sure you can import pyblish within your host.

```python
import pyblish
```

If Pyblish cannot be found, ensure you have the `/python` directory available on your `PYTHONPATH`.

- See [[Manual Installation]]

If you *can* import Pyblish, you can try enabling the Pyblish QML console which may provide you with some hints at to what is going wrong.

**Enabling the Pyblish QML console**

- Add `PYBLISH_QML_CONSOLE=1` to your environment before launching your host.

If this still doesn't provide you with any useful information, we can test whether the supplied PyQt5 distribution is intact.

**Testing PyQt5**

1. From within your host
2. Run the following.

  ```python
import subprocess
import pyblish_qml
subprocess.Popen(["python"])
```
3. A new console window will appear.
4. Type the following

  ```python
>>> import sys
>>> from PyQt5 import QtWidgets
>>> app = QtWidgets.QApplication(sys.argv)
>>> button = QtWidgets.QPushButton("Hello")
>>> button.setFixedSize(400, 400)
>>> button.show()
```
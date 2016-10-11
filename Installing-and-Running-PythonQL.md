The easiest way to install PythonQL is through Python's standard package manager.
Just run ```pip install pythonql``` and you're set to go.

Once you have PythonQL installed, you can try running a simple query:
```
#coding: pythonql

print([ select y for x in [1,2,3] let y = x**2 ])
```
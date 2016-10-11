The easiest way to install PythonQL is through Python's standard package manager.
Just run ```pip install pythonql``` and you're set to go.

Once you have PythonQL installed, you can try running a simple query. Create a regular
python script file ```test.py```:

```
#coding: pythonql

print([ select y for x in [1,2,3] let y = x**2 ])
```

And now simply run it as you would run a regular python script:

```python test.py```
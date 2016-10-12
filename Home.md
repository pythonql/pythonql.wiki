# Welcome to PythonQL

## 1. Installing and running PythonQL

The easiest way to install PythonQL is through Python's standard package manager.
Just run ```pip install pythonql``` and you're set to go.

Once you have PythonQL installed, you can try running a simple query. Create a regular
python script file ```test.py```:

```python
#coding: pythonql

print([ select y for x in [1,2,3] let y = x**2 ])
```

And now simply run it as you would run a regular python script:

```python test.py```

You should get an answer with squares of 1, 2, 3 :

``` [1,4,9] ```


## 2. First queries

## 3. The Query expression

## 3.1. Simple queries
## 3.2. Joins
## 3.3. Grouping
## 3.4. Sorting

## 4. Nesting

## 5. Constructing results

## 6. Using windows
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

Okay, once you got it all running, lets start making some queries. In PythonQL we took Python's comprehensions and extended them to do full-scale queries over whatever you give them. Let's do a recap on Python's comprehensions. The most common is the list comprehension and it goes something like this:

```python
 [ f(x,y) for x in gen_1 for y in gen_2 if cond_1 ]
```

In this comprehension variable <i>x</i> iterates over some iterable <i>gen_1</i>, and for each value of <i>x</i>, <i>y</i> iterates over <i>gen_2</i>. Then the pairs of values of <i>x</i> and <i>y</i> are filtered with <i>cond_i</i> and whatever remains is fed into a function <i>f(x,y)</i>. The results of this function, applied to the <i>x,y</i> pairs is returned as a list to the used.

So let's build a list of tuples <i>(x,y)</i>, where <i>x</i> is an even number from 1 to 8, <i>y</i> is an odd number from 1 to 7 and <i>x>y</i>:

```python
result = [ (x,y) 
           for x in range(1,8) 
           for y in range(1,7) 
           if x % 2 == 0 and 
              y % 2 != 0 and 
              x > y ]
```

So this is a common Python comprehension. What we have done with PythonQL is we extended this concept with a number of powerful and convenient constructs that turn comprehensions into a full scale query language. 

## 3. The Query expression

## 3.1. Simple queries
## 3.2. Joins
## 3.3. Grouping
## 3.4. Sorting

## 4. Nesting

## 5. Constructing results

## 6. Using windows
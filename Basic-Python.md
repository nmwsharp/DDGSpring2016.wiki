## Program basics
To run a python program, execute `python program-name.py`. Many programs will take arguments, which are given after the program name `python program-name.py arg1 arg2 arg3`. In this class, you will never have to write programs from scratch.

Python programs can import code from external packages with `import packageName`, you will often see lines like this at the top of our programs. All of the functions from that package will then be available as `packageName.functionName()`. Sometimes we will give the package a shorter name with `import packageName as p` so we can call `p.functionName()`. Again, in this class this will all be managed for you.

Comments in python are given by the `#` character. Don't forget that whitespace is significant.

## Printing

The simplest way to see what your program is doing is to print information to the terminal/command prompt. Python has several options for printing formatted information (see the [docs](https://docs.python.org/2/tutorial/inputoutput.html)), but the simplest method is to just concatenate string with `+`. Surrounding any non-string data (numbers, lists, objects) with `str()` will yield a string representation of that data.

```python
print("Hello world")
print(str(7))
print("This is the number pi: " + str(3.14) + ". Isn't it great?")
l = [1, 1, 2, 3, 5, 8, 13] # create a list
print("For my next trick, I'll print a list: " + str(l))
```
This prints:
```
Hello world
7
This is the number pi: 3.14. Isn't it great?
For my next trick, I'll print a list: [1, 1, 2, 3, 5, 8, 13]
```

## Loops and case statements


## Lists and iterators


## Sets and dictionaries


## Functions


## Objects-oriented Python

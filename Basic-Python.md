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

## Cases and loops
Here's a simple example of if statements.
```python
x = 5.0
# Basic if-statement
if x > 3.0:
  print("x is bigger than 3!")

# Use 'and' and 'or' to create complex conditions
y = 10.0
if y > 5.0 or y < 20.0:
  print("y is medium sized")

# Use if-elif-else to create multi-stage conditions
z = 35
if (z % 3 == 0) and (z % 5 == 0):
  print("z is divisible by 3 and 5!")
elif (z % 3 == 0):
  print("z is only divisible by 3")
elif (z % 5 == 0):
  print("z is only divisible by 5")
else:
  print("z isn't very divisible...")
```
This prints:
```
x is bigger than 3!
y is medium sized
z is only divisible by 5
```


For-loops in Python use a simpler syntax than many other languages. In our code we will often use iterators, rather than indexed loops (as explained in the section below). While-loops work like they do in most languages.
```python
# A simple for-loop over i=0,1,2
for i in range(3):
  print("Iteration i = " + str(i))

# A while-loop
x = 3
while x >= 0:
  print("x is now: " + str(x))
  x = x - 1
```
prints
```
Iteration i = 0
Iteration i = 1
Iteration i = 2
x is now: 3
x is now: 2
x is now: 1
x is now: 0
```

## Lists and iterators


## Sets and dictionaries


## Functions


## Objects-oriented Python

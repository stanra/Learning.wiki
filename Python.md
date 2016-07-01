*NOTE : I already know a bit of python when I start this, so it is not really beginner.


# Misc

## access attributes based on name given as string
Simply need to use `getattr` and `setattr`. It even works for methods! 
Remark : These are not  class functiona, but global. First argument is the object, the attribute name[, then value]

## Decoration

A decorator is a function that takes another function, or a class, as its argument, and returns a modified function or class.

def decorate(func):
    def decorated(*a, **kw):
        # Do something right before every call to func
        return func(*a, **kw)
        # Do something right after every call to func
    return decorated

def foo(*a, **kw):
    # do something

foo = decorate(foo)

Python has syntactic sugar to call decorators in-line, just prefix the decorator with an @ and put it above the def:
```
def decorate(func):
    def decorated(*a, **kw):
        # Do something right before every call to func
        return func(*a, **kw)
        # Do something right after every call to func
    return decorated

@decorate
def foo(*a, **kw):
    # do something
```

When creating decorators in Python, remember to use functools.wraps to preserve the function name. (ie the wrapping function should be @wrap to avoid changing name and doc of the functions

Class decorators are similar; they take a class and return a modified class.

# Tools 

https://www.youtube.com/watch?v=nmBbR97Vsv8&index=10&list=PLQ176FUIyIUZ1mwB-uImQE-gmkwzjNLjP

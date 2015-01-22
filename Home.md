Thoughts
========

The following are a collection of thoughts for different ADT concepts.


Automatically deriving type classes
-----------------------------------

There are two simple syntaxes that could be interesting for adding functionality to a class. The first is a decorator called `@deriving`, and the second is using mixins. The real requirement for this is being able to inspect a function declaration, which seems to be possible using the `inspect` module. However, since type constructors are just functions creating a type (not a subclass), it might be awkward to propagate the decorator to the relevant constructors.

### Decorator Syntax

This is my personal favourite syntax.

```python
@deriving(Show, Eq)
class SomeClass(object):
    pass
    # Plus whatever extra code the programmer wants.
```

### Mixin Syntax

Mixins would be interesting. They seem to suffer the inheritance problem from the metaclasses idea.

```python
class SomeClass(object, DerivingShow, DerivingEq):
    pass
    # Plus whatever extra code the programmer wants.
```

### Metaclass syntax

This one also seems like overkill because the derived functionality is inherited by subclasses, which does not seem to be possible in a general manner. For example, if a parent class implements the equals functionality, this does not mean that the subclass should have the same equals function; the subclass might take in another field that would not be evaluated by the equality function.

```python
class SomeClass(object, metaclass = DerivingShow):
    pass
    # Plus extra stuff.
```

Another potential problem here is that I think the metaclass keyword argument only takes in one class, so it would not be possible to write the following

```python
class SomeClass(object, metaclass = (DerivingShow, DerivingEq)):
    pass
    # Plus extra stuff.
```

### Hy syntax

This syntax seems nicest in terms of metaprogramming, as quoting is quite easy in Lisp.

```hy
(defclass-deriving SomeClass [object] :deriving [Show, Eq]
  ; do block
)
```

Resources
=========

A basic presentation on metaprogramming can be found here: http://www.dabeaz.com/py3meta/Py3Meta.pdf. Note that the video is on youtube somewhere.
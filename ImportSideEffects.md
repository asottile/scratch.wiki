## Import Side-effects

Importing a package does not mean that the sub-packages/sub-modules are imported (though sometimes it may look like that!)

Consider the following:
```
$ tree
.
└── pkg
    ├── __init__.py
    ├── mod2.py
    └── mod.py
 
1 directory, 3 files
```
```
$ tail -n 999 pkg/*
==> pkg/__init__.py <==
 
==> pkg/mod2.py <==
import pkg.mod
x = 2
 
==> pkg/mod.py <==
hi = 1
```

```python
>>> import pkg
# Doesn't work!
>>> pkg.mod
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'module' object has no attribute 'mod'
# But if we import some module that has a side-effect of importing that module
>>> import pkg.mod2
# Suddenly it works!
# DON'T EVER DEPEND ON THIS BEHAVIOUR!
>>> pkg.mod
<module 'pkg.mod' from 'pkg/mod.py'>
```
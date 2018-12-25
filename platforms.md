### script

```python
# -c '
import os
import platform
import sys

class NA(object):
    def __repr__(self):
        return "<<not available>>"

def peval(s):
    try:
        r = eval(s)
    except AttributeError:
        r = NA()
    print("- **`{}`**: `{!r}`".format(s, r))


peval("sys.version")
peval("os.name")
peval("sys.platform")
peval("platform.system()")
peval("platform.python_implementation()")
peval("sys.implementation.name")
# '
```

### linux ubuntu

#### cpython 2.x

- **`sys.version`**: `'2.7.15rc1 (default, Nov 12 2018, 14:31:15) \n[GCC 7.3.0]'`
- **`os.name`**: `'posix'`
- **`sys.platform`**: `'linux2'`
- **`platform.system()`**: `'Linux'`
- **`platform.python_implementation()`**: `'CPython'`
- **`sys.implementation.name`**: `<<not available>>`

#### cpython 3.x

- **`sys.version`**: `'3.6.7 (default, Oct 22 2018, 11:32:17) \n[GCC 8.2.0]'`
- **`os.name`**: `'posix'`
- **`sys.platform`**: `'linux'`
- **`platform.system()`**: `'Linux'`
- **`platform.python_implementation()`**: `'CPython'`
- **`sys.implementation.name`**: `'cpython'`

#### pypy 2.x

- **`sys.version`**: `'2.7.13 (ab0b9caf307d, Apr 24 2018, 18:04:42)\n[PyPy 6.0.0 with GCC 6.2.0 20160901]'`
- **`os.name`**: `'posix'`
- **`sys.platform`**: `'linux2'`
- **`platform.system()`**: `'Linux'`
- **`platform.python_implementation()`**: `'PyPy'`
- **`sys.implementation.name`**: `'<<not available>>`

#### pypy 3.x

- **`sys.version`**: `'3.5.3 (fdd60ed87e94, Apr 24 2018, 06:10:04)\n[PyPy 6.0.0 with GCC 6.2.0 20160901]'`
- **`os.name`**: `'posix'`
- **`sys.platform`**: `'linux'`
- **`platform.system()`**: `'Linux'`
- **`platform.python_implementation()`**: `'PyPy'`
- **`sys.implementation.name`**: `'pypy'`

### macos mojave

#### cpython 2.x

- **`sys.version`**: `'2.7.10 (default, Aug 17 2018, 19:45:58) \n[GCC 4.2.1 Compatible Apple LLVM 10.0.0 (clang-1000.0.42)]'`
- **`os.name`**: `'posix'`
- **`sys.platform`**: `'darwin'`
- **`platform.system()`**: `'Darwin'`
- **`platform.python_implementation()`**: `'CPython'`
- **`sys.implementation.name`**: `<<not available>>`

#### cpython 3.x

- **`sys.version`**: `'3.7.0 (default, Jul  2 2018, 08:57:29) \n[Clang 9.1.0 (clang-902.0.39.2)]'`
- **`os.name`**: `'posix'`
- **`sys.platform`**: `'darwin'`
- **`platform.system()`**: `'Darwin'`
- **`platform.python_implementation()`**: `'CPython'`
- **`sys.implementation.name`**: `'cpython'`

### windows 7

#### cpython 2.x (32 bit)

- **`sys.version`**: `'2.7.14 (v2.7.14:84471935ed, Sep 16 2017, 20:19:30) [MSC v
.1500 32 bit (Intel)]'`
- **`os.name`**: `'nt'`
- **`sys.platform`**: `'win32'`
- **`platform.system()`**: `'Windows'`
- **`platform.python_implementation()`**: `'CPython'`
- **`sys.implementation.name`**: `<<not available>>`

#### cpython 3.x (32 bit)

- **`sys.version`**: `'3.6.4 (v3.6.4:d48eceb, Dec 19 2017, 06:04:45) [MSC v.1900
 32 bit (Intel)]'`
- **`os.name`**: `'nt'`
- **`sys.platform`**: `'win32'`
- **`platform.system()`**: `'Windows'`
- **`platform.python_implementation()`**: `'CPython'`
- **`sys.implementation.name`**: `'cpython'`

#### cygwin cpython 2.x (32 bit)

- **`sys.version`**: `'2.7.14 (default, Oct 31 2017, 21:15:21) \n[GCC 6.4.0]'`
- **`os.name`**: `'posix'`
- **`sys.platform`**: `'cygwin'`
- **`platform.system()`**: `'CYGWIN_NT-6.1'`
- **`platform.python_implementation()`**: `'CPython'`
- **`sys.implementation.name`**: `<<not available>>`

#### cygwin cpython 3.x (32 bit)

- **`sys.version`**: `'3.6.4 (default, Jan  7 2018, 17:45:56) \n[GCC 6.4.0]'`
- **`os.name`**: `'posix'`
- **`sys.platform`**: `'cygwin'`
- **`platform.system()`**: `'CYGWIN_NT-6.1'`
- **`platform.python_implementation()`**: `'CPython'`
- **`sys.implementation.name`**: `'cpython'`

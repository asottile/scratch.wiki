
- It installs the "new" module names in python2 (has some negative
  compatibility with libraries that poorly detect python2 / python3).
- Introduces `newbytes` and `newstr` whick leak out of modules into code which
  doesn't understand how to handle their types (often leads to errors in
  python 2 where `str(x)` causes `"b'...'"`).
- [yelp-clog failures](https://github.com/Yelp/yelp_clog/pull/18#issue-143837308)
- [configparser backport breakage](https://github.com/jaraco/configparser/issues/30)
- [pytest pyfakefs breakage](https://github.com/pytest-dev/pytest/pull/4074)
- [virtualenv breakage](https://github.com/PythonCharmers/python-future/issues/148)

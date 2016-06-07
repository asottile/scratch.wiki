# Tab Completion
## stdlib pdb

In [~/.pdbrc](https://github.com/asottile/scratch/blob/master/.pdbrc):

```python
import rlcompleter
import pdb
pdb.Pdb.complete = rlcompleter.Completer(locals()).complete
```

## In python

In [~/.pythonrc.py](https://github.com/asottile/scratch/blob/master/.pythonrc.py):

```python
import readline
import rlcompleter  # noqa
readline.parse_and_bind('tab: complete')
```

In ~/.bash_profile
```sh
export PYTHONSTARTUP=~/.pythonrc.py
```
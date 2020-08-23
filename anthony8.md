ideas for a flake8 plugin

### unnecessary `nonlocal` / `global`

if the reference is not assigned in scope

### `vars(x)['y']` => `x.y`

Maybe also `vars(x).get('y')` => `getattr(x, 'y', None)`

### `if subprocess.check_call(`

probably want `.call`

### `if bool(...)` / `if not bool(...)`

TODO: ast parser for this

### `open(..., 'r')` => `open(...)`

TODO: ast parser for this

### useless `**`

```console
$ ./venv2/bin/python test.py f.py; venv3/bin/python test.py f.py
f.py:1:4: Rewrite **{"k": v} as k=v
f.py:1:4: Rewrite **{"k": v} as k=v
```

#### sample input

```python
f(**{'foo': 'bar'})
# ok
f(**{'not-an-identifier': 'bar'})
```

#### code for lint

```python
if str is bytes:
    def _get_kwargs(node):
        return [node.kwargs]
else:
    def _get_kwargs(node):
        return [k.value for k in node.keywords if k.arg is None]


is_id = re.compile('^[a-zA-Z_][a-zA-Z0-9_]*$').match


class Visitor(ast.NodeVisitor):
    def __init__(self, filename):
        self.filename = filename

    def visit_Call(self, node):
        for kws in _get_kwargs(node):
            if (
                    isinstance(kws, ast.Dict) and
                    all(isinstance(k, ast.Str) for k in kws.keys) and
                    all(is_id(k.s) for k in kws.keys)
            ):
                print(('{}:{}:{}: Rewrite **{{"k": v}} as k=v'.format(
                    self.filename, kws.lineno, kws.col_offset,
                )))
        self.generic_visit(node)
```

#### automatically rewritable?

shouldn't be too difficult with tokenize-rt

## auto raw strings

for example

```python
f'\\\\?\\{wat}'  # fr'\\?\{wat}'
```

## prefer os.replace to os.rename
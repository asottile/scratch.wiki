run this once

```bash
mkdir prefix
./configure --prefix=$PWD/prefix
```

then iterate by doing:

```bash
make -j4 install
```

And then set up a virtualenv with

```bash
virtualenv venv -p ~/workspace/cpython/prefix/bin/python3
# virtualenv venv -p ~/workspace/cpython/prefix/bin/python for python 2.x
```
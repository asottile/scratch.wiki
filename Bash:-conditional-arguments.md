A common pitfall in bash is to use a variable as a conditional argument as follows:

```bash
if [ -n "${NAME}" ]; then
    arg="--hello=${NAME}"
else
    arg=""
fi

python -c 'import sys; print(sys.argv[1:])' $arg
```

I'm only using python here to show how the arguments are interpolated

This works fine where `NAME` doesn't contain spaces:

```console
$ NAME= bash test.sh
[]
$ NAME=Anthony bash test.sh
['--hello=Anthony']
```

But as soon as you have spaces:

```console
$ NAME='Anthony Sottile' bash test.sh
['--hello=Anthony', 'Sottile']
```

The correct fix for this in bash is to use an array:

```bash
args=()

if [ -n "${NAME}" ]; then
    args+=("--hello=${NAME}")
fi

python -c 'import sys; print(sys.argv[1:])' "${args[@]}"
```

Success!

```console
$ NAME= bash test.sh
[]
$ NAME=Anthony bash test.sh
['--hello=Anthony']
$ NAME='Anthony Sottile' bash test.sh
['--hello=Anthony Sottile']
```
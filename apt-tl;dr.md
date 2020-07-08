the few `apt` (and related) commands I use

### in docker

install should always look like this:

```dockerfile
RUN : \
    && apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        pkg1 \
        pkg2 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

### interactively

[this is now available in video form](https://www.youtube.com/watch?v=ctGpRWCi8QU)

- `apt update` - update the package metadata (this is necessary to see latest packages and should be done before installing)
- `apt install $pkg` - install a package
- `apt purge $x` - remove a package and its configuration (by default the configuration is left behind)
- `apt autoremove --purge` - remove any packages which are no longer depended on (usually useful after `apt purge`)
- `dpkg -l` - list all currently installed packages
- `dpkg -L $pkg` - list the files installed by a particular package
- `dpkg -S path/to/file` - find which package provides this file (for instance `dpkg -S "$(which dc)"`)
- `aptitude why $pkg` - tell me why a particular package is installed
Occasionally a docker build will fail and it's not obvious why!

Here's how to poke around.

We're going to use the following example Dockerfile while investigating this.  It's a silly example but will demonstrate the concepts we're looking for

```dockerfile
FROM ubuntu:bionic
RUN echo success > /f
RUN echo hi > /log && oops
```

### build

How you build doesn't really matter -- but for the sake of example, we're going to use `docker build -t test .`:

```console
$ docker build -t test .
Sending build context to Docker daemon  2.048kB
Step 1/3 : FROM ubuntu:bionic
 ---> ea4c82dcd15a
Step 2/3 : RUN echo success > /f
 ---> Running in fa7a895d10ea
Removing intermediate container fa7a895d10ea
 ---> 9e1e6793a584
Step 3/3 : RUN echo hi > /log && oops
 ---> Running in b7a592c289de
/bin/sh: 1: oops: not found
The command '/bin/sh -c echo hi > /log && oops' returned a non-zero code: 127
```

### inspect _before_ it failed (failure reproduction)

In the output above, the ` -->` line indicates an intermediate image that is created.  From that, you can grab the image from the operation directly before the failed step.  In this case, it's `9e1e6793a584`.  From that, you can run that image and attempt the step manually:

```console
$ docker run --rm -ti 9e1e6793a584 bash
root@63465951d055:/# echo hi > /log && oops
bash: oops: command not found
root@63465951d055:/# cat /log
hi
```

### inspect _after_ it failed (postmortem debugging)

Say you're running a command which hides its error log in some file, this is simulated by the third line in our toy `Dockerfile`: `RUN echo hi > /log && oops`

In this case, the failed docker step will be the last _anonymous_ container that ran.  You can query for that using `docker ps -a`.  Here's an example:

```console
$ docker ps -a | head -2
CONTAINER ID        IMAGE           COMMAND                  CREATED             STATUS                           PORTS               NAMES
b7a592c289de        9e1e6793a584    "/bin/sh -c 'echo hi…"   3 minutes ago       Exited (127) 3 minutes ago                           quirky_spence
```

From that, you can commit that dead container to an image via `docker commit` -- pick the `CONTAINER ID` when doing this:

```console
$ docker commit b7a592c289de testimg
sha256:3dbd40ba6b74a0bb4de23edf2a06c0cdbb495784123e124b84f39720eeade8ca
```

Then you can run that image and poke around:

```console
$ docker run --rm -ti testimg bash
root@8b4d43d336ce:/# cat /log
hi
```
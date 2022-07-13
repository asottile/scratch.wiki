I needed this to recover a key that was only set in github actions and nowhere else

I couldn't figure out how to get this working with ed25519 keys for whatever reason


### enc.sh

this uses an rsa public key that's configured with github

```bash
#!/usr/bin/env bash
set -euo pipefail

uname="$1"
nkey="$2"

curl --silent "https://github.com/${uname}.keys" |
    sed -n "${nkey}p" |
    ssh-keygen -f /dev/stdin -e -m PKCS8 |
    openssl pkeyutl -encrypt -pubin -inkey /dev/stdin -in <(echo "$*") -out /dev/stdout |
    base64
```

first check github's public keys for your account: https://github.com/asottile.keys (for example mine) to find what line number the key you want is on.  for me I am using line number 1

the usage of the script is then `./enc.sh asottile 1 HELLO WORLD`

here's an example output:

```console
$ ./enc.sh asottile 1 HELLO WORLD
xOT1F5JOvJnZeEK64nqBpe9Y/SpymfadD5r1pgeP6T7J67MbBEls09g1Hw6Y/5OX54GSCWFHEMOH
IPbbW3AcarrBqWx+7ykkIMY42srrPJKVl2Fh8GRmueKw2fJO57ZxX5ka1DGdXHwpsQeePpHyq+Wy
7KzRXQidgckBDBJxI/yOvZaTBlAIJNuhtV4zEAEb2+rCPAmqUgUCESZf5E2i5tep28Jb9qVH7DHG
vm/PXZ8trYwwnu5C//g1f5392huoQKDZWtOgI90Kp/A+BG2GBs19MS7idwmN3jBxDgU+S5yz8fkm
FgdZzg3+f8a4Uyh7fTHqZLN46nS6igaMdccD5A==
```

### dec.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

base64 -d "$1" |
    openssl pkeyutl -decrypt -inkey ~/.ssh/id_rsa -in /dev/stdin -out /dev/stdout
```

next is the decryption side.  I couldn't figure out how to make this work purely from stdin so you have to save your base64 to a file

example usage from above:

```console
$ bash dec.sh t.txt 
Enter pass phrase for /home/asottile/.ssh/id_rsa:
asottile 1 HELLO WORLD
```

### usage in github actions

make a PR with `enc.sh` and then run it!

```yaml
    - run: ./enc.sh asottile 1 "$USERNAME" "$PASSWORD"
      env:
        USERNAME: ${{ secrets.WHATEVER_USERNAME }}
        PASSWORD: ${{ secrets.WHATEVER_PASSWORD }}
```
- [html docs](https://git.github.io/htmldocs/SubmittingPatches.html) (including commit message constructs)
-  Make sure to `git commit -s` (not `-S`!)
- `git format-patch HEAD^`
- `PATH=$PWD/prefix/bin:$PATH git send-email --to=... *.patch`
    - first use `--dry-run`
    - then send with `--to=...` yourself
    - then `--to=git@vger.kernel.org`

Some example patches I've sent [0](https://marc.info/?l=git&m=150283014132406&w=2) [1](https://marc.info/?l=git&m=152814440730807&w=2)
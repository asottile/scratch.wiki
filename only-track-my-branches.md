sometimes you work on a repo with a lot of other people and `git branch -r` can be pretty noisy

here's how I configure a repo to only track the main branch and my branches (prefixed with `$USER-`):

```bash
git fetch --all --prune
branch="$(git rev-parse --abbrev-ref origin/HEAD | cut -d/ -f2-)"
git config remote.origin.fetch "+refs/heads/${branch}:refs/remotes/origin/$branch"
git config --add remote.origin.fetch "+refs/heads/$USER-*:refs/remotes/origin/$USER-*"
git for-each-ref | awk '{print $3}' | grep -Ev "^(refs/heads/|refs/remotes/origin/(HEAD$|${branch}$|${USER}-))" | xargs -n1 git update-ref -d
```

then after this:

```console
$ git branch -r
  origin/HEAD -> origin/main
  origin/asottile-test-plz-ignore
  origin/main
```

if you ever need to fetch someone else's branch you can do so manually:

```bash
git fetch origin BRANCH_NAME_HERE
git checkout FETCH_HEAD -b BRANCH_NAME_HERE
```

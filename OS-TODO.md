Things I want to work on, in a rough prioritization order

- [tox aliases plugin](https://github.com/tox-dev/tox/issues/647)
- anthonywritescode all about docker volumes
- investigate enabling optimizations in deadsnakes (PGO)
- personal puppet
- flake8 plugin for unused imports + `# type: ...` comments
- pre-commit-mirror-maker: `types`
- pre-commit `repo: meta` [1](https://github.com/pre-commit/pre-commit/issues/405), [2](https://github.com/pre-commit/pre-commit/issues/582), [3](https://github.com/pre-commit/pre-commit-hooks/issues/63)
- pre-commit `default_stages` -- probably necessary to work with `commit-msg` + `pre-commit` unless the default is already sane (`stages: [commit]`)
- pre-commit `default_languages` -- nice to have so you don't have to repeat `language_version: 2.1.5` / `language_version: python3.6`
- OS depends (powered by all-repos)
- OS migration-status (powered by all-repos)
- github interdiff bot
- pip-custom-platform: [python3.7](https://github.com/asottile/pip-custom-platform/issues/14)
- upstream `pip install --prune`
- upstream `pip install --platform` and `pip wheel --platform`
- docker-push-if-changed
- docker-build-with-volumes
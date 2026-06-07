# RaBe Ansible EE

[Ansible](https://www.ansible.com) Execution Environment for RaBe. Based on [RaBe S2I Python Minimal](https://github.com/radiorabe/container-image-rabe-s2i-python-minimal).

## Usage

The image contains a full ansible-core installation and ansible-runner, run it like any Ansible EE.

## Release Management

The CI/CD setup uses semantic commit messages following the [conventional commits standard](https://www.conventionalcommits.org/en/v1.0.0/).
There is a GitHub Action in [.github/workflows/semantic-release.yaml](./.github/workflows/semantic-release.yaml)
that uses [go-semantic-commit](https://go-semantic-release.xyz/) to create new
releases.

The commit message should be structured as follows:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

The commit contains the following structural elements, to communicate intent to the consumers of your library:

1. **fix:** a commit of the type `fix` patches gets released with a PATCH version bump
1. **feat:** a commit of the type `feat` gets released as a MINOR version bump
1. **BREAKING CHANGE:** a commit that has a footer `BREAKING CHANGE:` gets released as a MAJOR version bump
1. types other than `fix:` and `feat:` are allowed and don't trigger a release

If a commit does not contain a conventional commit style message you can fix
it during the squash and merge operation on the PR.

## Build Process

The CI/CD setup uses [Docker build-push Action](https://github.com/docker/build-push-action)
to publish container images. The workflow is based on the [RaBe shared actions](https://radiorabe.github.io/actions/)
and it uses [ansible-builder](https://ansible.readthedocs.io/projects/builder/).

## License

This application is free software: you can redistribute it and/or modify it under
the terms of the GNU Affero General Public License as published by the Free
Software Foundation, version 3 of the License.

## Copyright

Copyright (c) 2026 [Radio Bern RaBe](http://www.rabe.ch)

<div align="center">

# asdf-pipectl [![Build](https://github.com/pipe-cd/asdf-pipectl/actions/workflows/build.yml/badge.svg)](https://github.com/pipe-cd//asdf-pipectl/actions/workflows/build.yml) [![Lint](https://github.com/pipe-cd/asdf-pipectl/actions/workflows/lint.yml/badge.svg)](https://github.com/pipe-cd/asdf-pipectl/actions/workflows/lint.yml)

[pipectl](https://github.com/pipe-cd/pipecd) plugin for the [asdf version manager](https://asdf-vm.com).

</div>

# Contents

- [Dependencies](#dependencies)
- [Install](#install)
- [Contributing](#contributing)
- [License](#license)

# Dependencies

The plugin uses Bash, Git and curl to list releases and download the pipectl binary.

# Install

With [asdf 0.16 or later](https://asdf-vm.com/guide/upgrading-to-v0-16.html), add the plugin:

```sh
asdf plugin add pipectl
# or
asdf plugin add pipectl https://github.com/pipe-cd/asdf-pipectl.git
```

Install pipectl and set the default version for your user:

```sh
# List available versions
asdf list all pipectl

# Install the latest stable release
asdf install pipectl latest

# Write the version to ~/.tool-versions
asdf set -u pipectl latest

pipectl --help
```

Please check [asdf](https://github.com/asdf-vm/asdf#readme) for more instructions on how to
install and manage versions.

# Contributing

Contributions of any kind welcome! See the [contributing guide](contributing.md).

[Thanks goes to these contributors](https://github.com/pipe-cd/asdf-pipectl/graphs/contributors)!

# License

See [LICENSE](LICENSE) © [pipe-cd](https://github.com/pipe-cd/)

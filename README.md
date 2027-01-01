<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# `asdf-yamllint`

An [asdf] plugin for [yamllint].

[asdf]: https://asdf-vm.com
[yamllint]: https://github.com/adrienverge/yamllint

## Installation

```sh
asdf plugin add yamllint
```

or

```sh
asdf plugin add yamllint https://github.com/ericcornelissen/asdf-yamllint
```

## Usage

```sh
asdf install yamllint 1.29.0
```

## Prerequisites

To be able to use this plugin you need at least the following:

- `bash`
- `curl`
- `jq`
- Either `python3` or `python`
- Either `shasum` or `sha256sum`
- Unix utilities: `awk`, `chmod`, `command`, `cp`, `dirname`, `mkdir`, `rm`,
  `sed`, `sort`, `tar` and `xargs`

## License

This source code is available under the MIT license, see [LICENSE] for the full
license text. The documentation contents are available under the [CC BY 4.0]
license.

[cc by 4.0]: https://creativecommons.org/licenses/by/4.0/
[license]: ./LICENSE

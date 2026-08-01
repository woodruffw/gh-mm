# gh-mm

A milestone migrator.

## Installation

```shell
gh extension install woodruffw/gh-mm
```

## Usage

Move all open issues and PRs from `1.2.3` to `1.2.4`, and close `1.2.3`:

```shell
gh mm 1.2.3 1.2.4
```

`gh mm` will create the destination milestone if it doesn't exist.

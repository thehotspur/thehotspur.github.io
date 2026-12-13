---
title = "Installation"
order = 1
slug = "installation"
description = "Install the hotspur command-line tool and add Hotspur to an app."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Hotspur has two parts: the `hotspur` package your app depends on, from Hex,
and the `hotspur` command-line tool that creates, serves and builds apps.

## Requirements

- Erlang/OTP 29.
- [Pooka](https://pooka.run), which builds your app:
  `curl -fsSL https://pooka.run/install.sh | sh`.

## The command-line tool

On macOS or Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/thehotspur/hotspur/main/install.sh | sh
```

The script downloads the latest release, checks it against the published
SHA-256 checksum, puts `hotspur` in `~/.local/bin`, and adds that folder to
your `PATH` if it is not there yet. Nothing is installed if the checksum
does not match. It accepts a few settings:

| Variable | Effect |
| --- | --- |
| `HOTSPUR_VERSION=v0.1.0` | Install that release instead of the latest |
| `HOTSPUR_INSTALL_DIR=/some/bin` | Install there instead of `~/.local/bin` |
| `HOTSPUR_NO_MODIFY_PATH=1` | Never edit shell startup files |

On Windows, download `hotspur` from the
[releases](https://github.com/thehotspur/hotspur/releases) and run it with
`escript hotspur`.

## Updating

Run the install script again. `hotspur version` prints the version you have
and says when a newer release is out; it asks GitHub at most once a day.
Set `HOTSPUR_NO_UPDATE_CHECK=1` to turn that check off. It is also off when
`CI` is set.

## The package

`hotspur new` writes the dependency for you. To add Hotspur to an existing
Pooka project:

```sh
pooka add hotspur
```

Releases are `0.x.0` for now, and any minor release may change the API;
the CHANGELOG says how. New projects ask for any release from the one that
made them up to 1.0, such as `hotspur = ">= 0.2.0 and < 1.0.0"`, and
`pooka.lock` keeps the version you have until you update it.

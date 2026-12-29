# CLeanux with Homebrew

[CLeanux](https://cleanux.pages.dev/?r=brew) shows what fills your computer, and cleans it only after a preview.

```sh
brew install --cask mimmocrazy/tap/cleanux
```

This is the way in on Bluefin, Silverblue, Bazzite and the other systems whose `/usr` is read-only. On Ubuntu, Debian and Fedora the [packages on the website](https://cleanux.pages.dev/?r=brew) also bring updates with those of the system.

It needs Linux on a 64-bit Intel or AMD processor.

## What it installs

| | |
| --- | --- |
| `~/Applications/CLeanux.AppImage` | The app, which runs as you |
| `/usr/local/libexec/cleanux/cleanux-helper` | The part that runs as administrator, for the few actions that need it |
| `/etc/polkit-1/actions/org.cleanux.helper.local.policy` | The rule that asks for your password before each of them |

The last two are why Homebrew asks for your password. They belong to root, so no other program can replace them.

## Update and remove

```sh
brew upgrade --cask cleanux
brew uninstall --cask cleanux
```

Removing takes away all three. `brew uninstall --zap --cask cleanux` also deletes its settings.

The cask is written by a workflow at each release, from [the one in the source code](https://github.com/mimmocrazy/CLeanux/tree/main/packaging/homebrew). Problems go to [CLeanux's issues](https://github.com/mimmocrazy/CLeanux/issues).

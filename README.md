# dotfiles

## Procedure

- Ubuntu 24.04 AMD x64

```bash
git clone https://github.com/melanmeg/dotfiles.git
```

```bash
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
git config --global credential.helper store
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
```

```bash
$ wget -O ./.bin/dotsrepl https://github.com/melanmeg/dotsrepl/releases/download/v1.0/dotsrepl-1.0-x86_64-unknown-linux-musl
$ chmod +x ./.bin/dotsrepl
$ ./.bin/dotsrepl -h
Rust CLI for Dotfiles.

Usage: dotsrepl [OPTIONS] --path <PATH>

Options:
  -p, --path <PATH>       Path to dotfiles
  -f, --force             Force overwrite
  -b, --backup            Backup dotfiles
  -l, --link              Link to homedir
  -g, --gitconfig-shared  git config (.gitconfig_shared)
  -h, --help              Print help
  -V, --version           Print version
```

```bash
$ ./.bin/dotsrepl -p . -bg
```

- swgprof
```bash
PACKAGE_NAME=swgprof
sudo curl -Lo "$HOME/.local/bin/$PACKAGE_NAME" https://github.com/melanmeg/swgprof/releases/download/v1.0/swgprof-1.0-x86_64-unknown-linux-musl
sudo chown "$USER:$USER" "$HOME/.local/bin/$PACKAGE_NAME"
sudo chmod +x "$HOME/.local/bin/$PACKAGE_NAME"
```

- mise
```bash
$ mise self-update
$ mise plugin up
$ mise up
$ mise cache c
$ mise cache p
$ mise prune
```

## font
- 0xProto: https://github.com/0xType/0xProto/blob/main/fonts/0xProto-Regular.ttf
- source-han-code-jp: https://github.com/adobe-fonts/source-han-code-jp/releases/download/2.012R/SourceHanCodeJP.ttc

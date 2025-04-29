# System information

- OS: ubuntu 24.04.2

# SSH Keygen

```
ssh-keygen -t ed25519 -C "machine name"
```

# Setup for japanese input

```
sudo apt-get install ibus-mozc
```

Add mozc to input source

![](http://i.gyazo.com/20c614a438d7bf0a1b92626a85d7238a.png)

## Replace Caps lock to Ctrl

<https://wiki.ubuntulinux.jp/UbuntuTips/Desktop/HowToSetCapsLockAsCtrl>

# Set locale

```
sudo locale-gen ja_JP.UTF-8
```

# Install packages

```
sudo apt-get install software-properties-common git tig p7zip-full
```

## neovim

```
sudo snap install nvim --classic
```

## zsh

```
sudo apt-get install zsh
chsh # set for /usr/bin/zsh
```

## mise

```bash
curl https://mise.run | sh
```

## ruby, rbenv

```
sudo snap install --classic
```

```
gem install bundle
```

## golang, peco

```
sudo snap install peco
```

## ghq

```
mise install ghq
mise use ghq
```

# dotfiles

<https://github.com/tyage/dotfiles>

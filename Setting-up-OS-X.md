## System information

- OS: OS X Yosemite 10.10.3

## SSH Keygen

```
ssh-keygen -t rsa -C "machine name"
```

## Install homebrew

<http://brew.sh/>

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## Install packages

```
brew install git tig vim wireshark p7zip node wget nginx peco zsh
```

### zsh

```
chsh # set for /bin/zsh
```

### ruby, rbenv

```
brew install rbenv ruby-build
rbenv install -l
rbenv install 2.2.2
rbenv global 2.2.2
```

```
gem install bundle
```

### brew cask

```
brew install caskroom/cask/brew-cask
brew cask install gyazo skype dropbox slack dash night-owl virtualbox atom tunnelblick firefox
```

## dotfiles

```
https://github.com/tyage/dotfiles
```

## Japanese input

```
brew cask install google-japanese-ime
```

### Replace Caps Lock to Ctrl

![](http://i.gyazo.com/badaaaae661ae7135a83b236a4dbc1da.png)

## Misc

### Google Chrome

https://www.google.co.jp/chrome

### Atom editor

<https://github.com/tyage/dotfiles/wiki/Settings-for-Atom-editor>

### Fonts

```
brew tap caskroom/fonts
brew cask install font-source-code-pro
```

## System information

- OS: OS X Yosemite 10.10.3

## SSH Keygen

```
ssh-keygen -t rsa -C "machine name"
```

## Install homebrew

<http://brew.sh/>

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## Install packages

```
brew install git tig vim wireshark p7zip node wget
```

### zsh

```
brew install zsh
```

iTerm.app -> Preferences -> Profiles -> General -> Command -> Click on "Login shell"

and change the shell to /usr/local/bin/zsh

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
brew cask install gyazo skype dropbox slack dash night-owl
```

## dotfiles

```
https://github.com/tyage/dotfiles
```

## Misc

### Google Chrome

https://www.google.co.jp/chrome

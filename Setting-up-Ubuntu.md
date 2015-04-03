# System information

- OS: ubuntu 14.04.2

# SSH Keygen

```
ssh-keygen -t RSA -c "machine name"
```

# Setup for appearance

![](http://i.gyazo.com/b72f31632bd0be5776221c43687afe84.png)

# Setup for japanese input

```
sudo apt-get install ibus-mozc
```

Add mozc to input source

![](http://i.gyazo.com/20c614a438d7bf0a1b92626a85d7238a.png)

## Replace Caps lock to Ctrl

<https://wiki.ubuntulinux.jp/UbuntuTips/Desktop/HowToSetCapsLockAsCtrl>

# Install packages

```
sudo apt-get install git tig vim p7zip-full wireshark
```

## nginx, apache2

```
sudo apt-get install nginx apache2
```

### Stop auto start

```
sudo update-rc.d -f nginx disable
sudo update-rc.d -f apache2 disable
```

## zsh

```
sudo apt-get install zsh
chsh # set for /usr/bin/zsh
```

## ruby, rbenv

```
sudo apt-get install build-essential libssl-dev ruby rbenv
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
rbenv install -l
rbenv install 2.1.5
rbenv global 2.1.5
```

```
gem install bundle
```

# dotfiles

<https://github.com/tyage/dotfiles>

# Other things

## Google Chrome

<https://www.google.co.jp/chrome>

## Gyazo

<https://github.com/gyazo/Gyazo-for-Linux>

## Mikutter

```
git clone git://toshia.dip.jp/mikutter.git
bundle install --path=vendor/bundle
```

### mikutter.desktop

```
wget https://gist.githubusercontent.com/tyage/52b8b65e6c4cc0adf1fd/raw/mikutter.desktop
chmod +x mikutter.desktop
```

### plugin

```
cd ~/.mikutter/plugin
git clone https://github.com/toshia/mikustore.git
git clone git://github.com/toshia/mikutter-sub-parts-client.git
git clone git://github.com/toshia/toshi_a_store.git
git clone https://github.com/moguno/mikutter-subparts-image.git
ln -s mikutter-subparts-image/for_3.2 sub_parts_image
```

## Atom editor

<https://atom.io/>

```
apm install emmet file-icons video-player vim-mode color-picker linter
```

## Dropbox

<https://www.dropbox.com/install>

```
sudo apt-get install python-gpgme
```
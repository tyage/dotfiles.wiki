# System information

- OS: ubuntu 16.04.2

# SSH Keygen

```
ssh-keygen -t rsa -C "machine name"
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
sudo apt-get install software-properties-common git tig p7zip-full wireshark libreadline-dev
```

## neovim

```
sudo add-apt-repository ppa:neovim-ppa/stable
sudo apt update
sudo apt install neovim
sudo apt install python3-pip
pip3 install neovim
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
rbenv install 2.1.6
rbenv global 2.1.6
```

```
gem install bundle
```

## golang, peco

```
mkdir bin
cd bin
wget https://github.com/peco/peco/releases/download/v0.5.0/peco_linux_amd64.tar.gz
tar zxvf peco_linux_amd64.tar.gz
mv peco_linux_amd64/peco ./
rm -rf peco_linux_amd64
rm peco_linux_amd64.tar.gz
```

# dotfiles

<https://github.com/tyage/dotfiles>

# Misc

## Google Chrome

<https://www.google.co.jp/chrome>

## Gyazo

<https://github.com/gyazo/Gyazo-for-Linux>

## Mikutter

```
sudo apt install libidn11-dev
gem install gtk2
git clone git://toshia.dip.jp/mikutter.git
bundle install --path=vendor/bundle
```

### mikutter.desktop

```
wget https://gist.githubusercontent.com/tyage/52b8b65e6c4cc0adf1fd/raw/mikutter.desktop
chmod +x mikutter.desktop
mv mikutter.desktop ~/.local/share/applications
```

### plugin

```
cd ~/.mikutter/plugin
git clone https://github.com/toshia/mikustore.git
git clone git://github.com/toshia/mikutter-sub-parts-client.git
git clone git://github.com/toshia/toshi_a_store.git
git clone https://github.com/moguno/mikutter-subparts-image.git
git clone https://github.com/toshia/twitter_api_keys # edit CS/CK
mkdir -p ~/.mikutter/plugin; touch ~/.mikutter/plugin/display_requirements.rb
```

### setting

edit ~/.mikutter/settings/setting

```
UserConfig::shortcutkey_keybinds:
  1:
    :key: Return
    :name: "投稿する"
    :slug: :post_it
  2:
    :key: Tab
    :name: "投稿ボックスにフォーカス"
    :slug: :focus_to_postbox
  3:
    :key: c
    :name: "本文をコピー"
    :slug: :copy_description
  4:
    :key: a
    :name: "全員に返信"
    :slug: :reply_all
  5:
    :key: r
    :name: "リツイート"
    :slug: :retweet
  6:
    :key: s
    :name: "ふぁぼふぁぼする"
    :slug: :favorite
  7:
    :key: k
    :name: "一つ上のメッセージを選択"
    :slug: :select_prev
  8:
    :key: j
    :name: "一つ下のメッセージを選択"
    :slug: :select_next
  9:
    :key: u
    :name: "ユーザについて"
    :slug: :aboutuser
  10:
    :key: g
    :name: "会話スレッドを表示"
    :slug: :smartthread
  11:
    :key: Shift + G
    :name: "タイムラインの一番上にジャーンプ！"
    :slug: :timeline_scroll_to_top
  12:
    :key: l
    :name: "右のペインを選択"
    :slug: :focus_right_pane
  13:
    :key: h
    :name: "左のペインを選択"
    :slug: :focus_left_pane
```

```
UserConfig::extract_tabs:
- :name: ego
  :sexp:
  - :or
  - - :include?
    - :body
    - "ちゃげ"
  - - :include?
    - :body
    - "チャゲ"
  :id: 1398793599
  :slug: :extract_1398793599
  :sources:
  - :appear
  - :update
  - :posted
  - :mention
  :sound: 
  :popup: 
  :icon: 
- :name: "ゆ"
  :sexp:
  - :or
  - - :include?
    - :body
    - "ゆゆ"
  - - :include?
    - :body
    - yuyushiki
  :id: 1399124597
  :slug: :extract_1399124597
  :sources:
  - :appear
  - :mention
  - :posted
  - :update
  :sound: 
  :popup: 
  :icon: 
- :name: kuis
  :sexp: 
  :id: 1416286531
  :slug: :extract_1416286531
  :sources:
  - :tyage_list_68951716
  :sound: 
  :popup: 
  :icon: 
- :name: kmc
  :sexp: 
  :id: 1416286548
  :slug: :extract_1416286548
  :sources:
  - :t_uda_list_12961825
  :sound: 
  :popup: 
  :icon: 
```

## Atom editor

<https://github.com/tyage/dotfiles/wiki/Settings-for-Atom-editor>

## Dropbox

<https://www.dropbox.com/install>

```
sudo apt-get install python-gpgme
```
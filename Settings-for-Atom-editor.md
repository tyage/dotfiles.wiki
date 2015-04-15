# Settings for Atom editor

<https://atom.io/>

## Install packages

```
apm install emmet file-icons video-player vim-mode color-picker linter
```

## edit keymap

~/.atom/keymap.cson

```
'atom-text-editor[data-grammar="text html erb"]:not([mini])':
    'tab': 'emmet:expand-abbreviation-with-tab'
```
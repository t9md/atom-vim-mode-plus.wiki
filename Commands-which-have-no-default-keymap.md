# Commands which have no default keymap

Many of vim-mode-plus's commands have no default keymap.  
The main reason is for compatibility to pure Vim.  
But I myself make heavy use of those command in daily programming(vmp development for now :smile:).  
So I put short notes and keymap example for those commands.  

Some commands which is not so useful(I commented in bellow) might be deleted in future.  

# Summary

## Operator

| Keymap | Command | Description |
|:-------|:--------|:------------|
|  | `select-latest-change` | Select latest yanked or changed range |
|  | `split-by-character` |  |
|  | `snake-case` | CamelCase -> camel_case |
|  | `title-case` | CamelCase -> Camel Case |
|  | `encode-uri-component` | URI encode string |
|  | `decode-uri-component` | Decode URL encoded string |
|  | `transform-string-by-select-list` | Transform string by specified oprator selected from select-list |
|  | `transform-word-by-select-list` | Transform string by specified oprator selected from select-list |
|  | `transform-smart-word-by-select-list` | Transform InnerSmartWord by `transform-string-by-select-list` |
|  | `replace-with-register` | Replace target with specified register value |
|  | `swap-with-register` | Swap register value with target |
|  | `surround` | Surround target by specified character like `(`, `[`, `"` |
|  | `surround-word` | Surround **word** |
|  | `surround-smart-word` | Surround **smart-word** |
|  | `map-surround` | Surround each word(`/w+/`) within target |
|  | `delete-surround` | Delete specified surround character like `(`, `[`, `"` |
|  | `delete-surround-any-pair` | Delete surround character by auto-detect paired char from cursor enclosed pair |
|  | `delete-surround-any-pair-allow-forwarding` | Delete surround character by auto-detect paired char from cursor enclosed pair and forwarding pair within same line |
|  | `change-surround` | Change surround character, specify both from and to pair char |
|  | `change-surround-any-pair` | Change surround character, from char is auto-detected |
|  | `change-surround-any-pair-allow-forwarding` | Change surround character, from char is auto-detected from enclosed and forwarding area |
|  | `yank-to-last-character-of-line` |  |
|  | `join-by-input` | Transform multi-line to single-line by with specified separator character |
|  | `join-by-input-with-keeping-space` | Join lines without padding space between each line |
|  | `split-string` | Split single-line into multi-line by splitting specified separator chars |
|  | `reverse` | Reverse lines(e.g reverse selected three line) |
|  | `put-before-and-select` | Paste before then select |
|  | `put-after-and-select` | Paste after then select |
|  | `add-selection` |  |
|  | `set-cursors-to-start-of-target` |  |
|  | `set-cursors-to-start-of-marked-range` |  |
|  | `mark-range` |  |
|  | `insert-at-start-of-target` |  |
|  | `insert-at-end-of-target` |  |
|  | `insert-at-head-of-target` |  |
|  | `insert-at-tail-of-target` |  |
|  | `insert-at-previous-fold-start` | Move to previous fold start then enter insert-mode |
|  | `insert-at-next-fold-start` | Move to next fold start then enter insert-mode |

## Motion

| Keymap | Command | Description |
|:-------|:--------|:------------|
|  | `move-up-to-edge` | Move cursor up to **edge** char at same-column |
|  | `move-down-to-edge` | Move cursor down to **edge** char at same-column |
|  | `move-to-next-alphanumeric-word` | Move to next alphanumeric(`/w+/`) word |
|  | `move-to-previous-alphanumeric-word` | Move to previous alphanumeric(`/w+/`) word |
|  | `move-to-end-of-alphanumeric-word` | Move to end of alphanumeric(`/w+/`) word |
|  | `move-to-next-smart-word` | Move to next smart word (`/[w-]+/`) word |
|  | `move-to-previous-smart-word` | Move to previous smart word (`/[w-]+/`) word |
|  | `move-to-end-of-smart-word` | Move to end of smart word (`/[w-]+/`) word |
|  | `move-to-mark` |  |
|  | `move-to-mark-line` |  |
|  | `move-to-previous-fold-start` | Move to previous fold start |
|  | `move-to-next-fold-start` | Move to next fold start |
|  | `move-to-previous-fold-start-with-same-indent` | Move to previous same-indented fold start |
|  | `move-to-next-fold-start-with-same-indent` | Move to next same-indented fold start |
|  | `move-to-previous-fold-end` | Move to previous fold end |
|  | `move-to-next-fold-end` | Move to next fold end |
|  | `move-to-previous-function` | Move to previous function |
|  | `move-to-next-function` | Move to next function |
|  | `move-to-previous-string` | Move to previous string(searched by `string.begin` scope) |
|  | `move-to-next-string` | Move to next string(searched by `string.begin` scope) |
|  | `move-to-previous-number` | Move to previous number(searched by `constant.numeric` scope) |
|  | `move-to-next-number` | Move to next number(searched by `constant.numeric` scope) |

## TextObject

| Keymap | Command | Description |
|:-------|:--------|:------------|
|  | `a-smart-word` | A word that consists of alphanumeric chars(`/[A-Za-z0-9_]/`) and hyphen `-` |
|  | `inner-smart-word` | Currently No diff from `a-smart-word` |
|  | `a-any-pair-allow-forwarding` | Range surrounded by auto-detected paired chars from enclosed and forwarding area |
|  | `inner-any-pair-allow-forwarding` | Range surrounded by auto-detected paired chars from enclosed and forwarding area |
|  | `a-curly-bracket-allow-forwarding` |  |
|  | `inner-curly-bracket-allow-forwarding` |  |
|  | `a-square-bracket-allow-forwarding` |  |
|  | `inner-square-bracket-allow-forwarding` |  |
|  | `a-parenthesis-allow-forwarding` |  |
|  | `inner-parenthesis-allow-forwarding` |  |
|  | `a-angle-bracket-allow-forwarding` |  |
|  | `inner-angle-bracket-allow-forwarding` |  |

## InsertMode

| Keymap | Command | Description |
|:-------|:--------|:------------|
|  | `insert-last-inserted` | Insert text inserted in latest insert-mode.<br/>Equivalent to *i_CTRL-A* of pure Vim |
|  | `copy-from-line-below` | Insert character of same-column of above line.<br/>Equivalent to *i_CTRL-E* of pure Vim |


# Normal mode

- `vim-mode-plus:select-latest-change`:
After `yank`, `paste` or any other changing operation, you can re-select the changed area.

- `vim-mode-plus:maximize-pane`:
As known as **Zen** mode. hide tab, hide other pane to maximize current pane, any pane splitting operation reset maximized state.

- `vim-mode-plus:insert-at-previous-fold-start`:
- `vim-mode-plus:insert-at-next-fold-start`:

Corresponding to `move-to-previous-fold-start` and `next` commands. Diff of this command is enter insert-mode after move.  
I map `{`, `}` to those commands since I mapped `move-to-previous-fold-start` and `next` to `[`, `]`.  
This is easy to remember seince `shift-` combination become insert-mode like `i` and `I` corresponding.  
Ooops `{`, `}` are mapped to `move-to-previous-paragraph`  and `next`! but I'm OK I don't use paragraph motion. Instead I use `move-up-to-edge` and `down`.  

- `vim-mode-plus:surround`:
- `vim-mode-plus:surround-word`:
- `vim-mode-plus:map-surround`:
Map surround apply surround to each word within selection.  
You can surround every word with parenthesis by `ms(ip` if you map `ms` to this command

- `vim-mode-plus:delete-surround`: I don't use this, instead I use surround-any-pair.
- `vim-mode-plus:delete-surround-any-pair`: Works most of case for me. and you don't have to carefully specify pair char like `delete-surround`.
- `vim-mode-plus:change-surround`: I don't use this, instead I use change-surround-any-pair.
- `vim-mode-plus:change-surround-any-pair`: Works most of case for me. and you don't have to carefully specify pair char like `change-surround`.

#### keymap example

```coffeescript
'atom-text-editor.vim-mode-plus.normal-mode':
  'g c':    'vim-mode-plus:select-latest-change'

  'ctrl-w z': 'vim-mode-plus:maximize-pane'
  # or
  # 'cmd-enter': 'vim-mode-plus:maximize-pane'

  'g [': 'vim-mode-plus:insert-at-previous-fold-start'
  'g ]': 'vim-mode-plus:insert-at-next-fold-start'

  # Surround family
  'y s': 'vim-mode-plus:surround'
  'y s w': 'vim-mode-plus:surround-word'
  'y m s':  'vim-mode-plus:map-surround'
  # 'd s': 'vim-mode-plus:delete-surround'
  'd s': 'vim-mode-plus:delete-surround-any-pair'
  # 'c s': 'vim-mode-plus:change-surround'
  'c s': 'vim-mode-plus:change-surround-any-pair'
```

# Except insert-mode

- `vim-mode-plus:snake-case`:
  Corresponding to
   - `vim-mode-plus:dash-case`: (`g-`)
   - `vim-mode-plus:camel-case`: (`gc`)
but disabled since `g_` is mapped to useless `vim-mode-plus:move-to-last-nonblank-character-of-line-and-down`.

- `vim-mode-plus:replace-with-register`: Very useful, I mapped `_`.
- `vim-mode-plus:reverse`: I recommend map `gr` for this, useful especially when I write test spec and make test for assertion for reversed order of something.
- `vim-mode-plus:move-up-to-non-blank`: Not much useful when compared to `move-up-to-edge`.
- `vim-mode-plus:move-down-to-non-blank`: Not much useful when compared to `move-up-to-edge`.
- `vim-mode-plus:move-up-to-edge`:
- `vim-mode-plus:move-down-to-edge`:
Very useful, I use `ctrl-cmd-k`, `ctrl-cmd-j`  
Move up and down and stop only on **edge** column. try it.  

- `vim-mode-plus:move-to-previous-fold-start`:
- `vim-mode-plus:move-to-next-fold-start`:
Very useful I use `[`, `]`.

- `vim-mode-plus:move-to-previous-fold-start-with-same-indent`:
- `vim-mode-plus:move-to-next-fold-start-with-same-indent`:
Not useful might be deleted in future.  

- `vim-mode-plus:move-to-previous-fold-end`:
- `vim-mode-plus:move-to-next-fold-end`:
Might useful for someone but I'm happy with only `fold-start` version.

- `vim-mode-plus:move-to-previous-function`:
- `vim-mode-plus:move-to-next-function`:

I used to map `(`, `)` for those command and was useful.
But I now use `move-to-symbols` command, `vim-mode-plus:move-to-symbols` package provides.  

- `vim-mode-plus:move-to-previous-string`:
- `vim-mode-plus:move-to-next-string`:
Very useful I agressively map `'` and `"` for these commands.  
Yes I overrite, `move-to-mark-line` mappping and `set-register-name` commands.  
I'm OK I want to assign no-modifier keymap to commands I freequently use.

- `vim-mode-plus:move-to-previous-number`:
- `vim-mode-plus:move-to-next-number`:
Sometime useful I man `gn`, `gN`.

#### keymap example

```coffeescript
'atom-text-editor.vim-mode-plus:not(.insert-mode)':
  'g _': 'vim-mode-plus:snake-case'
  '_': 'vim-mode-plus:replace-with-register'
  'g r':   'vim-mode-plus:reverse'

  # 'g k': 'vim-mode-plus:move-up-to-non-blank'
  # 'g j': 'vim-mode-plus:move-down-to-non-blank'

  'ctrl-cmd-k': 'vim-mode-plus:move-up-to-edge'
  'ctrl-cmd-j': 'vim-mode-plus:move-down-to-edge'

  '[ [': 'vim-mode-plus:move-to-previous-fold-start'
  '] [': 'vim-mode-plus:move-to-next-fold-start'

  # '(': 'vim-mode-plus:move-to-previous-fold-start-with-same-indent'
  # ')': 'vim-mode-plus:move-to-next-fold-start-with-same-indent'

  '[ ]': 'vim-mode-plus:move-to-previous-fold-end'
  '] ]': 'vim-mode-plus:move-to-next-fold-end'

  '(': 'vim-mode-plus:move-to-previous-function'
  ')': 'vim-mode-plus:move-to-next-function'

  'g s': 'vim-mode-plus:move-to-next-string'
  'g S': 'vim-mode-plus:move-to-previous-string'

  'g n': 'vim-mode-plus:move-to-next-number'
  'g N': 'vim-mode-plus:move-to-previous-number'
```

# visual-mode

- `vim-mode-plus:move-line-up`:
- `vim-mode-plus:move-line-down`:

Performance effective version of Atom's nantive editor:move-line-up/down
and not like Atom's one this command dones't auto-indent(I want indent explicitly after move).

#### keymap example

```coffeescript
'atom-text-editor.vim-mode-plus.visual-mode':
  'ctrl-k': 'vim-mode-plus:move-line-up'
  'ctrl-j': 'vim-mode-plus:move-line-down'
```

# I have no idea for default keymap, I use those command mainly form command-palette.

- `vim-mode-plus:join-by-input`: Join selected lines with user-input-string.
- `vim-mode-plus:join-by-input-with-keeping-space`: Join selected lines with user-input-string without trimnig white space.
- `vim-mode-plus:split-string`: Split selected text with the string user-input.

### insert-mode

- `vim-mode-plus:insert-last-inserted`: ctrl-a feature of pure Vim
- `vim-mode-plus:copy-from-line-below`: ctrl-e feature of pure Vim(was exists since vim-mode).

#### keymap example

```coffeescript
'atom-text-editor.vim-mode-plus.insert-mode':
  'ctrl-a': 'vim-mode-plus:insert-last-inserted'
  'ctrl-e': 'vim-mode-plus:copy-from-line-below'
```

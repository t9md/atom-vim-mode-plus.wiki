**WIP**

# Maiximize curent pane

- `vim-mode-plus:maximize-pane`: `cmd-enter` in macOS. Other os have no default keymap.

# IncrementalSearch

- Enable it from setting-view. The `/` and `?` become incremental-seach.
- `tab`, `shift-tab` allow you visit matching keyword without confirming.
- `ctrl-r ctrl-w` to insert cursor-word to search-input.
- Your input is treated as reglar expression. By starting space(` `), you can match input as-is(no regex match).
- Following special feature relating to [[OccurrenceModifier]] is available.
  - `ctrl-cmd-c`: change matching pattern in-bulk.
  - `cmd-d`: select matching keyword at once.
  - `cmd-o`: add preset-occurrence for matching keyword.

# Smooth Scroll for scroll motion

- Enable it from setting-view.
- You can enable/disable independently for full and half scroll.

# Super granular keymap scope

- When some opeation is waiting for user input, typically in `operator-pending`.
- You can have specific keymap only effective in this condition(specific operator is waitiing for user input).
- If using general `operator-pending` scope conflicts other keymap, use this granular scope.

```coffeescript
# yank/delete paragraph by `y p`, `d p`
'atom-text-editor.vim-mode-plus.yank-pending, atom-text-editor.vim-mode-plus.delete-pending':
  'p': 'vim-mode-plus:inner-paragraph'
  '/': 'vim-mode-plus:inner-comment'

# So that Ican toggle comment for paragpraph by `g / /`
'atom-text-editor.vim-mode-plus.toggle-line-comments-pending':
  '/': 'vim-mode-plus:inner-paragraph'
```

# `I` and `A` is available in all visual mode.

- `I`: Start insert at start of selection.
- `A`: Start inset at end of selection.

You know this behavior well as visual-blockwise mode spefic key in puer Vim.  
In vmp, you can use `I` and `A` in all visual-mode's submode(`characterwise`, `linewise` and `blockwise`).  
This is useful especially with `cmd-d`(`find-and-replace:select-next`) combination.   
`cmd-d` to select multiple instance of keyword, `I` to directly insert at start of selection to add prefix.  
You don't have to enter `visual-blockwise` just for insert at start of selection. Just `I` or `A` works.  

# Motions
- MoveUpToEdge, MoveDownToEdge: `[`, `]` is mapped by default(aggerssive decision).

# Operator

- Surround: is bundled. No defult keymap.
  - ChangeSurround
  - DeleteSurround
- TransformString: is [parent of many string transformation operator](https://github.com/t9md/atom-vim-mode-plus/wiki/Operations#transformstring--operator)
  - Some don't have default keymap, and remembering all keymap is impossible?
  - `transform-string-by-select-list`: is for you, it allows transformation operator from select-list.
    - No default keymap, I map it from `ctrl-s`. So flow is like below.
    
      1. Place cursor to `camel-case`.
      2. `ctrl-s` show menu, choose string transformation operator like Camelize.
      3. `i w`: to target `inner-word`
      4. `inner-word` is transformed to `CamelCase`

  - ReplaceWithRegister: No default keymap. but I use very-very frequntly.
    - With combination of preset-occurrence and persistent-selection. You can intuitively replace keyword with text in register.
  - Sort: No default keymap. I map it `g s`
  - Reverse: No default keymap. I map it `g r`
  - ToggleLineComments:
    - `g /` is default keymap.
    - `g / i p` to comment out paragraph.
    - You can remove comment by `g / i /` regardless of cursor position. The `i /` is comment text-object, which select commentd row only.

# TextObject

- Function: `i f`(body only exclude parameters part) and `a f`(whole function).
- Indentation: `i i`(same-or-deeper indent level) and `a i`(blank-row or same-or-deeper).
- CurrentLine: `i l`(line text exclude trailing/reading white space), `a l`(whole line).
- VisibleArea: `i v`(visible screen area), `a v`(same as `i v`).
- Entire: `i e`(Whole buffer), `a e`(same as `i e`).
- Fold: `i z`(fold body excluding fold start row), `a z`(include start row of fold).
- Comment: `i /`(commented area), `a /`(same as `i /`).

# Persistent Selection

- In visual-mode, `enter` make current selection **persistent-selection**
- `escape` to clear persistent-selection
- By default `persistent-selection` is treated as part of selection.
- So all operator apply it's mutation to `persistent-selection` if it exists.
- Use `autoSelectPersistentSelectionOnOperate` config option to disable this.
- Since Atom's `cmd-d` is not good at skipping multiple instances, making selection peristent by `enter` is easier.

# Narrow mode in visual-mode

- When selection was multi-lines `is-narrowed` is automatically set.
- In this mode some special shortcut is available
- `cmd-d`: to select cursor word intersecting selection.
- `ctrl-cmd-c`: to change cursor-word intersecting selection in-bulk.

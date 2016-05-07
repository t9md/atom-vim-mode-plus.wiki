## Hide indent-guide on last buffer row.

vim-mode-plus prevents move cursor on Atom's last buffer row.  
When you have enabled `editor.showIndentGuide`, it shows indent-guide on **last buffer row** where vmp don't allow to move.  

This is very counter intuitive.  

By setting following style on you `styles.less` you can hide indent-guide on last buffer row.

```less
atom-text-editor::shadow div.lines div:last-child .line:last-child {
  .indent-guide {
    box-shadow: none;
  }
}
```

## Define command for multiple keystroke.

Backgraund:

[#265](https://github.com/t9md/atom-vim-mode-plus/issues/265)
[#266](https://github.com/t9md/atom-vim-mode-plus/issues/266)

Put following code in your `init.coffee`.  
Ctrl, cmd combination keystroke is not supported in following code, extend it if you need.

```coffeescript
KeymapManager = null
buildKeydownEvent = (key, options) ->
  KeymapManager ?= atom.keymaps.constructor
  KeymapManager.buildKeydownEvent(key, options)

keydown = (key, target) ->
  options = {target}
  options.shift = true if key.match(/[A-Z]/)

  event = buildKeydownEvent(key, options)
  atom.keymaps.handleKeyboardEvent(event)

keystroke = (keys) ->
  editor = atom.workspace.getActiveTextEditor()
  target = atom.views.getView(editor)

  # Without this DUMMY keystroke, first char in keystroke will fail to match.
  # because when first keyboardEvent was fired, invoking key is still not
  # released(keyup) and key lookup is done with invoking key combination.
  keydown('DUMMY', document.activeElement)
  editor.transact ->
    for key in keys.split(/\s+/g)
      keydown(key, document.activeElement)

atom.commands.add 'atom-workspace',
  'user:change-inner-word': -> keystroke('c i w')
  'user:delete-to-eol-twice': -> keystroke('D j l .')
```

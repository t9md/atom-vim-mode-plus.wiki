You can extends vim-mode-plus by adding your original Motion/Operator/TextObject.  
You don't even create Atom package, just adding small code in your `init.coffee` is enough.  
I'll explain here HOW-TO.  

First define following function in your `init.coffee`

```coffeescript
# init.coffee
# -------------------------
# General service consumer factory
getConsumer = (packageName, provider) ->
  (fn) ->
    atom.packages.onDidActivatePackage (pack) ->
      return unless pack.name is packageName
      service = pack.mainModule[provider]()
      fn(service)

# get vim-mode-plus service API provider
consumeVimModePlus = getConsumer 'vim-mode-plus', 'provideVimModePlus'
```

# Example

## [Simple] moveUp/moveDown motion

All vim-mode-plus's commands must inherit `Base` class directly or indirectly.  
Above `registerCommand()` function is Base class's function.  
When you call `registerCommand` your class name(`MoveUp` or `MoveDown` here) is transformed to **dash-case**ed by prefixing `@commandPrefix`.  
So you get `vim-mode-plus-user:move-up` and `vim-mode-plus-user:move-down` commands here.  
All the rest you have to do is set keymap for those commands.  

* keymap.cson

```coffeescript
'atom-text-editor.vim-mode-plus:not(.insert-mode)':
  'j': 'vim-mode-plus-user:move-down'
  'k': 'vim-mode-plus-user:move-up'
```

* init.coffee

```coffeescript
consumeVimModePlus ({Base}) ->
  Motion = Base.getClass('Motion')
  class MoveUp extends Motion
    @commandPrefix: 'vim-mode-plus-user'
    moveCursor: (cursor) ->
      cursor.moveUp()

  class MoveDown extends Motion
    @commandPrefix: 'vim-mode-plus-user'
    moveCursor: (cursor) ->
      cursor.moveDown()

  MoveUp.registerCommand() # `vim-mode-plus-user:move-up`
  MoveDown.registerCommand() # `vim-mode-plus-user:move-up`

```

## [Advanced] move-up(down)-to-same-indent

MoveUp/MoveDown to row which have same level of indentation.

* keymap.cson

```coffeescript
'atom-text-editor.vim-mode-plus:not(.insert-mode)':
  '(': 'vim-mode-plus-user:move-up-to-same-indent'
  ')': 'vim-mode-plus-user:move-down-to-same-indent'
```

* init.coffee

```coffeescript
consumeVimModePlus = getConsumer 'vim-mode-plus', 'provideVimModePlus'
requireVimModePlus = (path) ->
  packPath = atom.packages.resolvePackagePath('vim-mode-plus')
  require "#{packPath}/lib/#{path}"

consumeVimModePlus ({Base}) ->
  _ = require 'underscore-plus'
  {getIndentLevelForBufferRow} = requireVimModePlus './utils'

  class MoveUpToSameIndent extends Base.getClass('MoveUpToNonBlank')
    @commandPrefix: 'vim-mode-plus-user'
    moveCursor: (cursor) ->
      cursorRow = cursor.getBufferRow()
      baseIndentLevel = getIndentLevelForBufferRow(@editor, cursorRow)
      column = cursor.getBufferColumn()
      @countTimes =>
        newRow = _.detect @getScanRows(cursor), (row) =>
          not @editor.isBufferRowBlank(row) and
            getIndentLevelForBufferRow(@editor, row) is baseIndentLevel
        if newRow?
          cursor.setBufferPosition([newRow, column])

  class MoveDownToSameIndent extends MoveUpToSameIndent
    @extend()
    direction: 'down'

  MoveUpToSameIndent.registerCommand()
  MoveDownToSameIndent.registerCommand()
```

## [Advanced] Releasing package as vmp plugin

If you think your custom operation is useful for many developer.  
Let's release your enhancement as vmp plugin package.  
It's not so difficult, [vim-mode-plus-move-to-symbols](https://github.com/t9md/atom-vim-mode-plus-move-to-symbols) is the 1st package released as example of plugin.  

Although its not difficult to create vmp plugin, follow one important rule.

If you create your command as separate file, you must `require` it in `consumeVim` function.
Don't `require` it before `consumeVim` is called.  
The reason of this is to **delay** require after vmp's `Base` class is initialized.  
You can get any of vmp class via `Base.getClass`, but to being able to do that, Base has to be initialized.  
Since Atom's package activation order is not deterministic, if you `require` `Base` class before vmp call `Base.init` in activation phase, you can't get anything via `Base.getClass`.  

Following code is example of `consumeVim` function in vmp plugin package.

```coffeescript
  consumeVim: ({Base}) ->
    {state, MoveToNextSymbol, MoveToPreviousSymbol} = require "./move-to-symbols"
    @subscribe MoveToNextSymbol.registerCommand()
    @subscribe MoveToPreviousSymbol.registerCommand()
    state.cachedTags = cachedTags
```
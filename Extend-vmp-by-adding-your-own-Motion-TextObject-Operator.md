You can extends vim-mode-plus by adding your original Motion/Operator/TextObject.  
You don't even create Atom package, just adding small code in your `init.coffee` is enough.  
I'll explain here HOW-TO.  

First define following function in your `init.coffee`

```coffeescript
# init.coffee
# -------------------------
# General ervice comsumer factory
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

## Simple moveUp/moveDown motion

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

All vim-mode-plus's commands must inherit `Base` class directly or indirectly.  
Above `registerCommand()` function is Base class's function.  
When you call `registerCommand` your class name(`MoveUp` or `MoveDown` here) is transformed to **dash-case**ed by prefixing `@commandPrefix`.  
So you get `vim-mode-plus-user:move-up` and `vim-mode-plus-user:move-down` commands here.  
All the rest you have to do is set keymap for those commands.  

* `keymap.cson`

```coffeescript
'atom-text-editor.vim-mode-plus:not(.insert-mode)':
  'j': 'vim-mode-plus-user:move-down'
  'k': 'vim-mode-plus-user:move-up'
```
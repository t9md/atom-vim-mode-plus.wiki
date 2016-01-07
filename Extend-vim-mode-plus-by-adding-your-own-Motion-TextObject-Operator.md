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

  MoveUp.registerCommand()
  MoveDown.registerCommand()

```

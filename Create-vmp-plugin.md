TODO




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
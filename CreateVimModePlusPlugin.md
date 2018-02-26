<!-- TOC START min:1 max:3 link:true update:true -->
- [Overview](#overview)
- [Note for plugin author](#note-for-plugin-author)
  - [What function of vmp-core you can safely depend on in your plugin?](#what-function-of-vmp-core-you-can-safely-depend-on-in-your-plugin)
- [General purpose class](#general-purpose-class)

<!-- TOC END -->

# Overview

If you think your custom operation is useful for many developer.  
Let's release your enhancement as vmp plugin package.  
It's not so difficult, [vim-mode-plus-move-to-symbols](https://github.com/t9md/atom-vim-mode-plus-move-to-symbols) is the 1st package released as example of plugin.  

# Note for plugin author

## What function of vmp-core you can safely depend on in your plugin?

Not sure, I won't promise it wont' change.
You can access utility function through `this.vimState.utils` or `this.vimState.swrap` for `selection-wrapper`.  
Basically these utility functions are provided for use of vmp-core.  
I may change function name without notification if necessary.  

# General purpose class

Here is the list of classes where lots of operation is derived from it.

- `TextObject.Pair`
- `Operator.TransformString`
- `Operator.ActivateInsertMode`
- `Motion.MoveToPositionByScope:` You can derive new scope based motion only by changing `scope` field.

When you want to write plugin just adding minimum code, refer how above classes are used in vmp-core.

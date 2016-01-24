Intentionally use word **plugin** to distinguish vim-mode-plus package itself.

Which link should I put here? Should **use link to package on atom.io** user can jump to github repo from there.  

# kind

### Operations package

Add one of Operator/TextObject/Motion for vmp, essentially provide commands which command is derived from child class of `Base` class.

### Other package

Package not fall into operations package like adding ex-mode support.

# Operations package

### [move-to-symbols](https://atom.io/packages/vim-mode-plus-move-to-symbols) by t9md

Provide motion to move around symbols provided by bundled symbols-view package.  
Symbols are where you can move with `cmd-r` command.  

### [jasmine-increase-focus](https://atom.io/packages/vim-mode-plus-jasmine-increase-focus) by t9md

Provide operator to increase/decrease focus level text of jasmine spec.

### [subword-movement](https://atom.io/packages/vim-mode-plus-subword-movement) by crshd

Provide motion and text-object for subword.

### [replace-with-execution](https://atom.io/packages/vim-mode-plus-replace-with-execution) by t9md

Replace selected text with the result of stdout of execution.  

### [move-selected-text](https://atom.io/packages/vim-mode-plus-move-selected-text) by t9md

Move selected text like object.  
Feature migration from [vim-textmanip](https://github.com/t9md/vim-textmanip) plugin for pure Vim.  

# Other package

### [ex-mode](https://github.com/t9md/atom-vim-mode-plus-ex-mode) by t9md

Not published, Experimented to add ex-mode to vmp.  

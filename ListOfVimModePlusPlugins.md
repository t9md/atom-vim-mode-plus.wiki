<!-- TOC START max:3 min:1 link:true update:true -->
- [kind](#kind)
    - [Operations package](#operations-package)
    - [Other package](#other-package)
- [Operations package](#operations-package-1)
    - [vim-mode-plus-move-to-symbols by t9md](#vim-mode-plus-move-to-symbols-by-t9md)
    - [vim-mode-plus-jasmine-increase-focus by t9md](#vim-mode-plus-jasmine-increase-focus-by-t9md)
    - [vim-mode-plus-subword-movement by crshd](#vim-mode-plus-subword-movement-by-crshd)
    - [vim-mode-plus-replace-with-execution by t9md](#vim-mode-plus-replace-with-execution-by-t9md)
    - [vim-mode-plus-move-selected-text by t9md](#vim-mode-plus-move-selected-text-by-t9md)
    - [quick-highlight by t9md](#quick-highlight-by-t9md)
    - [vim-mode-plus-exchange by dillonkearns](#vim-mode-plus-exchange-by-dillonkearns)
    - [vim-mode-plus-duplicate by dillonkearns](#vim-mode-plus-duplicate-by-dillonkearns)
- [Other package](#other-package-1)
    - [ex-mode by lloeki and jazzpi](#ex-mode-by-lloeki-and-jazzpi)
    - [vim-mode-plus-ex-mode by t9md](#vim-mode-plus-ex-mode-by-t9md)
    - [vim-mode-plus-project-find-from-search by t9md :rotating_light: DEPRECATED :rotating_light:](#vim-mode-plus-project-find-from-search-by-t9md-rotating_light-deprecated-rotating_light)
    - [narrow by t9md](#narrow-by-t9md)
    - [keymaps-for-surround by t9md](#keymaps-for-surround-by-t9md)
    - [demo-mode by t9md](#demo-mode-by-t9md)

<!-- TOC END -->

Intentionally use word **plugin** to distinguish it from normal general Atom package.

**Use link to package on atom.io**. User can jump to github repo from there.  

# kind

### Operations package

Add one of Operator/TextObject/Motion for vmp, essentially provide commands which command is derived from child class of `Base` class.

### Other package

Package not fall into operations package like adding ex-mode support.

# Operations package

### [vim-mode-plus-move-to-symbols](https://atom.io/packages/vim-mode-plus-move-to-symbols) by t9md

Provide motion to move around symbols provided by bundled symbols-view package.  
Symbols are where you can move with `cmd-r` command.  

### [vim-mode-plus-jasmine-increase-focus](https://atom.io/packages/vim-mode-plus-jasmine-increase-focus) by t9md

Provide operator to increase/decrease focus level text of jasmine spec.

### [vim-mode-plus-subword-movement](https://atom.io/packages/vim-mode-plus-subword-movement) by crshd

**From vmp v0.77.0 subword is natively supported, so no need to install this pacakge**

Provide motion and text-object for subword.

### [vim-mode-plus-replace-with-execution](https://atom.io/packages/vim-mode-plus-replace-with-execution) by t9md

Replace selected text with the result of stdout of execution.  

### [vim-mode-plus-move-selected-text](https://atom.io/packages/vim-mode-plus-move-selected-text) by t9md

Move selected text like object.  
Feature migration from [vim-textmanip](https://github.com/t9md/vim-textmanip) plugin for pure Vim.  

### [quick-highlight](https://atom.io/packages/quick-highlight) by t9md

This package is not vmp specific, it can create multiple persisted highlight.  
This package includes `vim-mode-plus-user:quick-highlight` commands.  
This is operator to highlight keyword specified as operator target.  

### [vim-mode-plus-exchange](https://atom.io/packages/vim-mode-plus-exchange) by dillonkearns

Exchange two areas of text like Tom McDonald's [vim-exchange](https://github.com/tommcdo/vim-exchange).

### [vim-mode-plus-duplicate](https://atom.io/packages/vim-mode-plus-duplicate) by dillonkearns

Duplicate text selected by a motion or text-object.  

# Other package

### [ex-mode](https://atom.io/packages/ex-mode) by lloeki and jazzpi

Recommend this package over my experimental vim-mode-plus-ex-mode.  

### [vim-mode-plus-ex-mode](https://atom.io/packages/vim-mode-plus-ex-mode) by t9md

### [vim-mode-plus-project-find-from-search](https://atom.io/packages/vim-mode-plus-project-find-from-search) by t9md :rotating_light: DEPRECATED :rotating_light:

**Merged to vim-mode-plus's core from vim-mode-plus v0.68.0**  
Seamless flow from vmp's search(`/`, `?`) to find-and-replace's project-find.

### [narrow](https://atom.io/packages/narrow) by t9md

It's general purpose package similar to `unite.vim` or `helm-emacs`.  
It have special integration with vmp.  
From vmp's search input-ui, directly start `narrow:line` or `narrow:search`.  

### [keymaps-for-surround](https://atom.io/packages/vim-mode-plus-keymaps-for-surround) by t9md

Provides default keymap for surround features.  
**keymap only**: Core surround features are provided by vmp itself.

### [demo-mode](https://atom.io/packages/demo-mode) by t9md

It's have special integration with vim-mode-plus.
- Show command kind(`operator`, `text-object`, `motion`)
- Keep flash-highlight while `demo-mode` is active.

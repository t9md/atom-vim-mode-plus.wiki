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

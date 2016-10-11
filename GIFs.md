<!-- TOC START min:1 max:3 link:true update:true -->
  - [maximize-pane](#maximize-pane)
  - [transform-string-by-select-list](#transform-string-by-select-list)
  - [Incremental search](#incremental-search)
  - [Motion move-up-to-edge, move-down-to-edge](#motion-move-up-to-edge-move-down-to-edge)
  - [Motion move-to-next-fold-start, move-to-previous-fold-start](#motion-move-to-next-fold-start-move-to-previous-fold-start)
  - [Flash on undo and redo](#flash-on-undo-and-redo)
  - [Surround builtin](#surround-builtin)
  - [MapSurround](#mapsurround)
  - [Visual block mode builtin.](#visual-block-mode-builtin)
  - [AnyPair TextObject](#anypair-textobject)
  - [AnyPairAllowForwarding TextObject](#anypairallowforwarding-textobject)
  - [Flash on operate](#flash-on-operate)
  - [Hover icon](#hover-icon)
  - [Hover emoji](#hover-emoji)
  - [ChangeSurroundAnyPair Operator](#changesurroundanypair-operator)
  - [Flash matched word on SearchCurrentWord](#flash-matched-word-on-searchcurrentword)
  - [Submode shift in Visual mode.](#submode-shift-in-visual-mode)
  - [increase/decrease number in visual-mode.](#increasedecrease-number-in-visual-mode)
  - [`g v` to re-select previous visual area.](#g-v-to-re-select-previous-visual-area)

<!-- TOC END -->

## maximize-pane

For macOS user, <kdb>cmd-enter</kbd> maximize current focused pane.

![](https://raw.githubusercontent.com/t9md/t9md/9d1f27a20c81e3fec8cfa8201b38cc23181aef39/img/vim-mode-plus/maximize-pane.gif)

## transform-string-by-select-list

vim-mode-plus supports lots of string transformation operator.  
But remembering all of its keymap is diffcult.  
`transform-string-by-select-list` allow user to choose operator to use from select-list.  

![](https://raw.githubusercontent.com/t9md/t9md/0b12a49a1e39b511de7ab1bee9d34bef5dbca8f4/img/vim-mode-plus/transform-string-by-select-list.gif)

## Incremental search

You can move between match with <kbd>tab</kbd> and <kbd>shift-tab</kdb>.

![](https://raw.githubusercontent.com/t9md/t9md/59ce4757d9d11c8d913efc972b58c18345fdbf06/img/vim-mode-plus/incremental-search.gif)

## Motion move-up-to-edge, move-down-to-edge

Like `j` and `k` but only stop at edge only.  
By default `[` and `]` is mapped to these motion.  

![](https://raw.githubusercontent.com/t9md/t9md/9703213f2ac19aae427c26323f056d9ab027577e/img/move-up-down-to-edge.gif)

## Motion move-to-next-fold-start, move-to-previous-fold-start

Move around fold startRow or endRow.  
Also end version is available(`move-to-next-fold-end`, `move-to-previous-fold-end`).

![](https://raw.githubusercontent.com/t9md/t9md/6c57b20380d99f4a747122781ad3766a5b9a09fe/img/atom-move-to-previous-fold-start.gif)

## Flash on undo and redo

Red for deletion, green for addition and put cursor on start of change(atom's default is end of change)

![](https://raw.githubusercontent.com/t9md/t9md/19e4086ce7f16bd802fd8ec609b422a45a05f8db/img/vim-mode-plus/flash-undo-redo.gif)

## Surround builtin

Off course, you can repeat with `.`.

![](https://raw.githubusercontent.com/t9md/t9md/59ce4757d9d11c8d913efc972b58c18345fdbf06/img/vim-mode-plus/surround.gif)

## MapSurround

Apply surround to each word in target(TextObject/Motion/Visual selection).

![](https://raw.githubusercontent.com/t9md/t9md/0a2b431575ee13fa3f6399cc7611b8b8825c4ee0/img/vim-mode-plus/map-surround.gif)

## Visual block mode builtin.

![](https://raw.githubusercontent.com/t9md/t9md/59ce4757d9d11c8d913efc972b58c18345fdbf06/img/vim-mode-plus/visual-blockwise-cursor.gif)

## AnyPair TextObject

Auto detect inner and a Pair, and expandable.

![](https://raw.githubusercontent.com/t9md/t9md/46f808a31fb62f6d122062b969c03a2cb9196d23/img/vim-mode-plus/text-object-any-pair.gif)

## AnyPairAllowForwarding TextObject

Auto detect inner and a Pair with allowing forwarding range.

![](https://raw.githubusercontent.com/t9md/t9md/604c547d4fa1b3b76fa3690cba57fd2161af5c9c/img/vim-mode-plus/any-pair-allow-forwarding.gif)

## Flash on operate

![](https://raw.githubusercontent.com/t9md/t9md/59ce4757d9d11c8d913efc972b58c18345fdbf06/img/vim-mode-plus/flashing-range.gif)

##  Hover icon

![](https://raw.githubusercontent.com/t9md/t9md/59ce4757d9d11c8d913efc972b58c18345fdbf06/img/vim-mode-plus/hover-icon.gif)

## Hover emoji

![](https://raw.githubusercontent.com/t9md/t9md/59ce4757d9d11c8d913efc972b58c18345fdbf06/img/vim-mode-plus/hover-emoji.gif)

## ChangeSurroundAnyPair Operator

Auto detect pair, and pre-select target range and show pair char which will be changed on hover.

![](https://raw.githubusercontent.com/t9md/t9md/59ce4757d9d11c8d913efc972b58c18345fdbf06/img/vim-mode-plus/preselect-changed-surround.gif)

## Flash matched word on SearchCurrentWord

When search with `#`, `*`, show 'current/total' match on hover, and flash word under cursor.

![](https://raw.githubusercontent.com/t9md/t9md/59ce4757d9d11c8d913efc972b58c18345fdbf06/img/vim-mode-plus/search-flash-and-counter.gif)

## Submode shift in Visual mode.

With showing cursor appropriately in charcterwise and blockwise mode(still cursor hidden in linewise).

![](https://raw.githubusercontent.com/t9md/t9md/59ce4757d9d11c8d913efc972b58c18345fdbf06/img/vim-mode-plus/visualmode-submod-shift.gif)

## increase/decrease number in visual-mode.

![](https://raw.githubusercontent.com/t9md/t9md/3c672ff1ec9c2ee6ad0567bcbbff5e3095dda9b8/img/vim-mode-plus/increase-in-visual-mode.gif)

## `g v` to re-select previous visual area.

![](https://raw.githubusercontent.com/t9md/t9md/416d2692fc3bfec284824bc269458747242c6d53/img/vim-mode-plus/activate-previous-visual-mode.gif)

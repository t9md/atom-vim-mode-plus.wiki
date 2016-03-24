## Operator

| Keymap | Command | Description |
|:-------|:--------|:------------|
|  | select-latest-change | Select latest yanked or changed range |
| :not(.insert-mode): <kbd>d</kbd><br/>.visual-mode: <kbd>x</kbd> | delete |  |
| .normal-mode: <kbd>x</kbd> | delete-right |  |
| .normal-mode: <kbd>X</kbd> | delete-left |  |
| :not(.insert-mode): <kbd>D</kbd> | delete-to-last-character-of-line |  |
| :not(.insert-mode): <kbd>g ~</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>~</kbd> | toggle-case |  |
| :not(.insert-mode): <kbd>~</kbd> | toggle-case-and-move-right |  |
| :not(.insert-mode): <kbd>g U</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>U</kbd> | upper-case |  |
| :not(.insert-mode): <kbd>g u</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>u</kbd> | lower-case |  |
| :not(.insert-mode): <kbd>g c</kbd> | camel-case |  |
|  | snake-case | CamelCase -> camel_case |
| :not(.insert-mode): <kbd>g -</kbd> | dash-case |  |
|  | title-case | CamelCase -> Camel Case |
|  | encode-uri-component | URI encode string |
|  | decode-uri-component | Decode URL encoded string |
|  | transform-string-by-select-list | Transform string by specified oprator selected from select-list |
|  | transform-word-by-select-list | Transform string by specified oprator selected from select-list |
|  | transform-smart-word-by-select-list | Transform InnerSmartWord by `transform-string-by-select-list` |
|  | replace-with-register | Replace target with specified register value |
|  | swap-with-register | Swap register value with target |
| :not(.insert-mode): <kbd>></kbd> | indent |  |
| :not(.insert-mode): <kbd><</kbd> | outdent |  |
| :not(.insert-mode): <kbd>=</kbd> | auto-indent |  |
| :not(.insert-mode): <kbd>g /</kbd> | toggle-line-comments |  |
|  | surround | Surround target by specified character like `(`, `[`, `"` |
|  | surround-word | Surround **word** |
|  | surround-smart-word | Surround **smart-word** |
|  | map-surround | Surround each word(/w+/) within target |
|  | delete-surround | Delete specified surround character like `(`, `[`, `"` |
|  | delete-surround-any-pair | Delete surround character by auto-detect paired char from cursor enclosed pair |
|  | delete-surround-any-pair-allow-forwarding | Delete surround character by auto-detect paired char from cursor enclosed pair and forwarding pair within same line |
|  | change-surround | Change surround character, specify both from and to pair char |
|  | change-surround-any-pair | Change surround character, from char is auto-detected |
|  | change-surround-any-pair-allow-forwarding | Change surround character, from char is auto-detected from enclosed and forwarding area |
| :not(.insert-mode): <kbd>y</kbd> | yank |  |
| :not(.insert-mode): <kbd>Y</kbd> | yank-line |  |
| :not(.insert-mode): <kbd>J</kbd> | join |  |
| :not(.insert-mode): <kbd>g J</kbd> | join-with-keeping-space |  |
|  | join-by-input | Transform multi-line to single-line by with specified separator character |
|  | join-by-input-with-keeping-space | Join lines without padding space between each line |
|  | split-string | Split single-line into multi-line by splitting specified separator chars |
|  | reverse | Reverse lines(e.g reverse selected three line) |
| .normal-mode: <kbd>.</kbd> | repeat |  |
| :not(.insert-mode): <kbd>m</kbd> | mark |  |
| :not(.insert-mode): <kbd>ctrl-a</kbd> | increase |  |
| :not(.insert-mode): <kbd>ctrl-x</kbd> | decrease |  |
| :not(.insert-mode): <kbd>g ctrl-a</kbd> | increment-number |  |
| :not(.insert-mode): <kbd>g ctrl-x</kbd> | decrement-number |  |
| :not(.insert-mode): <kbd>P</kbd> | put-before |  |
| :not(.insert-mode): <kbd>p</kbd> | put-after |  |
|  | put-before-and-select | Paste before then select |
|  | put-after-and-select | Paste after then select |
| :not(.insert-mode): <kbd>r</kbd> | replace |  |
| .normal-mode: <kbd>i</kbd> | activate-insert-mode |  |
| .normal-mode: <kbd>g i</kbd> | insert-at-last-insert |  |
| .normal-mode: <kbd>R</kbd> | activate-replace-mode |  |
| .normal-mode: <kbd>a</kbd> | insert-after |  |
| .normal-mode: <kbd>A</kbd> | insert-after-end-of-line |  |
| :not(.insert-mode): <kbd>I</kbd> | insert-at-beginning-of-line |  |
|  | insert-by-motion | Move by specified motion then enter insert-mode(`i`) |
|  | insert-after-by-motion | Move by specified motion then enter insert-mode(`a`) |
|  | insert-at-previous-fold-start | Move to previous fold start then enter insert-mode |
|  | insert-at-next-fold-start | Move to next fold start then enter insert-mode |
| .normal-mode: <kbd>O</kbd> | insert-above-with-newline |  |
| .normal-mode: <kbd>o</kbd> | insert-below-with-newline |  |
| :not(.insert-mode): <kbd>c</kbd><br/>.visual-mode: <kbd>s</kbd> | change |  |
| .normal-mode: <kbd>s</kbd> | substitute |  |
| :not(.insert-mode): <kbd>S</kbd> | substitute-line |  |
| :not(.insert-mode): <kbd>C</kbd> | change-to-last-character-of-line |  |

## Motion

| Keymap | Command | Description |
|:-------|:--------|:------------|
| :not(.insert-mode): <kbd>h</kbd><br/>:not(.insert-mode): <kbd>left</kbd> | move-left |  |
| :not(.insert-mode): <kbd>l</kbd><br/>:not(.insert-mode): <kbd>space</kbd><br/>:not(.insert-mode): <kbd>right</kbd> | move-right |  |
| :not(.insert-mode): <kbd>k</kbd><br/>:not(.insert-mode): <kbd>up</kbd> | move-up |  |
| :not(.insert-mode): <kbd>j</kbd><br/>:not(.insert-mode): <kbd>down</kbd> | move-down |  |
|  | move-up-to-non-blank | Move cursor up to non-blank char at same-column |
|  | move-down-to-non-blank | Move cursor down to non-blank char at same-column |
|  | move-up-to-edge | Move cursor up to **edge** char at same-column |
|  | move-down-to-edge | Move cursor down to **edge** char at same-column |
| :not(.insert-mode): <kbd>w</kbd> | move-to-next-word |  |
| :not(.insert-mode): <kbd>b</kbd> | move-to-previous-word |  |
| :not(.insert-mode): <kbd>e</kbd> | move-to-end-of-word |  |
| :not(.insert-mode): <kbd>W</kbd> | move-to-next-whole-word |  |
| :not(.insert-mode): <kbd>B</kbd> | move-to-previous-whole-word |  |
| :not(.insert-mode): <kbd>E</kbd> | move-to-end-of-whole-word |  |
|  | move-to-next-alphanumeric-word | Move to next alphanumeric(`/w+/`) word |
|  | move-to-previous-alphanumeric-word | Move to previous alphanumeric(`/w+/`) word |
|  | move-to-end-of-alphanumeric-word | Move to end of alphanumeric(`/w+/`) word |
| :not(.insert-mode): <kbd>}</kbd> | move-to-next-paragraph |  |
| :not(.insert-mode): <kbd>{</kbd> | move-to-previous-paragraph |  |
| :not(.insert-mode): <kbd>0</kbd><br/>:not(.insert-mode): <kbd>home</kbd> | move-to-beginning-of-line |  |
| :not(.insert-mode): <kbd>$</kbd><br/>:not(.insert-mode): <kbd>end</kbd> | move-to-last-character-of-line |  |
| :not(.insert-mode): <kbd>g \_</kbd> | move-to-last-nonblank-character-of-line-and-down |  |
| :not(.insert-mode): <kbd>^</kbd> | move-to-first-character-of-line |  |
| :not(.insert-mode): <kbd>-</kbd> | move-to-first-character-of-line-up |  |
| :not(.insert-mode): <kbd>+</kbd><br/>:not(.insert-mode): <kbd>enter</kbd> | move-to-first-character-of-line-down |  |
| :not(.insert-mode): <kbd>\_</kbd> | move-to-first-character-of-line-and-down |  |
| :not(.insert-mode): <kbd>g g</kbd> | move-to-first-line |  |
| :not(.insert-mode): <kbd>G</kbd> | move-to-last-line |  |
| .with-count:not(.insert-mode): <kbd>%</kbd> | move-to-line-by-percent |  |
| :not(.insert-mode): <kbd>H</kbd> | move-to-top-of-screen |  |
| :not(.insert-mode): <kbd>M</kbd> | move-to-middle-of-screen |  |
| :not(.insert-mode): <kbd>L</kbd> | move-to-bottom-of-screen |  |
| :not(.insert-mode): <kbd>ctrl-f</kbd> | scroll-full-screen-down |  |
| :not(.insert-mode): <kbd>ctrl-b</kbd> | scroll-full-screen-up |  |
| :not(.insert-mode): <kbd>ctrl-d</kbd> | scroll-half-screen-down |  |
| :not(.insert-mode): <kbd>ctrl-u</kbd> | scroll-half-screen-up |  |
| :not(.insert-mode): <kbd>f</kbd> | find |  |
| :not(.insert-mode): <kbd>F</kbd> | find-backwards |  |
| :not(.insert-mode): <kbd>t</kbd> | till |  |
| :not(.insert-mode): <kbd>T</kbd> | till-backwards |  |
| :not(.insert-mode): <kbd>;</kbd> | repeat-find |  |
| :not(.insert-mode): <kbd>,</kbd> | repeat-find-reverse |  |
| :not(.insert-mode): <kbd>\`</kbd> | move-to-mark |  |
| :not(.insert-mode): <kbd>'</kbd> | move-to-mark-line |  |
| :not(.insert-mode): <kbd>/</kbd> | search |  |
| :not(.insert-mode): <kbd>?</kbd> | search-backwards |  |
| :not(.insert-mode): <kbd>*</kbd> | search-current-word |  |
| :not(.insert-mode): <kbd>#</kbd> | search-current-word-backwards |  |
| :not(.insert-mode): <kbd>n</kbd> | repeat-search |  |
| :not(.insert-mode): <kbd>N</kbd> | repeat-search-reverse |  |
|  | move-to-previous-fold-start | Move to previous fold start |
|  | move-to-next-fold-start | Move to next fold start |
|  | move-to-previous-fold-start-with-same-indent | Move to previous same-indented fold start |
|  | move-to-next-fold-start-with-same-indent | Move to next same-indented fold start |
|  | move-to-previous-fold-end | Move to previous fold end |
|  | move-to-next-fold-end | Move to next fold end |
|  | move-to-previous-function | Move to previous function |
|  | move-to-next-function | Move to next function |
|  | move-to-previous-string | Move to previous string(searched by `string.begin` scope) |
|  | move-to-next-string | Move to next string(searched by `string.begin` scope) |
|  | move-to-previous-number | Move to previous number(searched by `constant.numeric` scope) |
|  | move-to-next-number | Move to next number(searched by `constant.numeric` scope) |
| :not(.insert-mode): <kbd>%</kbd> | move-to-pair |  |

## TextObject

| Keymap | Command | Description |
|:-------|:--------|:------------|
| .operator-pending-mode, .visual-mode: <kbd>a w</kbd> | a-word |  |
| .operator-pending-mode, .visual-mode: <kbd>i w</kbd> | inner-word |  |
| .operator-pending-mode, .visual-mode: <kbd>a W</kbd> | a-whole-word |  |
| .operator-pending-mode, .visual-mode: <kbd>i W</kbd> | inner-whole-word |  |
|  | a-smart-word | A word that consists of alphanumeric chars(`/[A-Za-z0-9_]/`) and hyphen `-` |
|  | inner-smart-word | Currently No diff from `a-smart-word` |
| .operator-pending-mode, .visual-mode: <kbd>a s</kbd> | a-any-pair |  |
| .operator-pending-mode, .visual-mode: <kbd>i s</kbd> | inner-any-pair |  |
|  | a-any-pair-allow-forwarding | Range surrounded by auto-detected paired chars from enclosed and forwarding area |
|  | inner-any-pair-allow-forwarding | Range surrounded by auto-detected paired chars from enclosed and forwarding area |
| .operator-pending-mode, .visual-mode: <kbd>a q</kbd> | a-any-quote |  |
| .operator-pending-mode, .visual-mode: <kbd>i q</kbd> | inner-any-quote |  |
| .operator-pending-mode, .visual-mode: <kbd>a "</kbd> | a-double-quote |  |
| .operator-pending-mode, .visual-mode: <kbd>i "</kbd> | inner-double-quote |  |
| .operator-pending-mode, .visual-mode: <kbd>a '</kbd> | a-single-quote |  |
| .operator-pending-mode, .visual-mode: <kbd>i '</kbd> | inner-single-quote |  |
| .operator-pending-mode, .visual-mode: <kbd>a \`</kbd> | a-back-tick |  |
| .operator-pending-mode, .visual-mode: <kbd>i \`</kbd> | inner-back-tick |  |
| .operator-pending-mode, .visual-mode: <kbd>a {</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>a }</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>a B</kbd> | a-curly-bracket |  |
| .operator-pending-mode, .visual-mode: <kbd>i {</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>i }</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>i B</kbd> | inner-curly-bracket |  |
|  | a-curly-bracket-allow-forwarding |  |
|  | inner-curly-bracket-allow-forwarding |  |
| .operator-pending-mode, .visual-mode: <kbd>a [</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>a ]</kbd> | a-square-bracket |  |
| .operator-pending-mode, .visual-mode: <kbd>i [</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>i ]</kbd> | inner-square-bracket |  |
|  | a-square-bracket-allow-forwarding |  |
|  | inner-square-bracket-allow-forwarding |  |
| .operator-pending-mode, .visual-mode: <kbd>a (</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>a )</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>a b</kbd> | a-parenthesis |  |
| .operator-pending-mode, .visual-mode: <kbd>i (</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>i )</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>i b</kbd> | inner-parenthesis |  |
|  | a-parenthesis-allow-forwarding |  |
|  | inner-parenthesis-allow-forwarding |  |
| .operator-pending-mode, .visual-mode: <kbd>a <</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>a ></kbd> | a-angle-bracket |  |
| .operator-pending-mode, .visual-mode: <kbd>i <</kbd><br/>.operator-pending-mode, .visual-mode: <kbd>i ></kbd> | inner-angle-bracket |  |
|  | a-angle-bracket-allow-forwarding |  |
|  | inner-angle-bracket-allow-forwarding |  |
| .operator-pending-mode, .visual-mode: <kbd>a t</kbd> | a-tag |  |
| .operator-pending-mode, .visual-mode: <kbd>i t</kbd> | inner-tag |  |
| .operator-pending-mode, .visual-mode: <kbd>a p</kbd> | a-paragraph |  |
| .operator-pending-mode, .visual-mode: <kbd>i p</kbd> | inner-paragraph |  |
| .operator-pending-mode, .visual-mode: <kbd>a /</kbd> | a-comment |  |
| .operator-pending-mode, .visual-mode: <kbd>i /</kbd> | inner-comment |  |
| .operator-pending-mode, .visual-mode: <kbd>a i</kbd> | a-indentation |  |
| .operator-pending-mode, .visual-mode: <kbd>i i</kbd> | inner-indentation |  |
| .operator-pending-mode, .visual-mode: <kbd>a z</kbd> | a-fold |  |
| .operator-pending-mode, .visual-mode: <kbd>i z</kbd> | inner-fold |  |
| .operator-pending-mode, .visual-mode: <kbd>a f</kbd> | a-function |  |
| .operator-pending-mode, .visual-mode: <kbd>i f</kbd> | inner-function |  |
| .operator-pending-mode, .visual-mode: <kbd>a l</kbd> | a-current-line |  |
| .operator-pending-mode, .visual-mode: <kbd>i l</kbd> | inner-current-line |  |
| .operator-pending-mode, .visual-mode: <kbd>a e</kbd> | a-entire |  |
| .operator-pending-mode, .visual-mode: <kbd>i e</kbd> | inner-entire |  |
| .operator-pending-mode, .visual-mode: <kbd>a c</kbd> | a-latest-change |  |
| .operator-pending-mode, .visual-mode: <kbd>i c</kbd> | inner-latest-change |  |

## InsertMode

| Keymap | Command | Description |
|:-------|:--------|:------------|
| .insert-mode: <kbd>ctrl-r</kbd> | insert-register |  |
|  | insert-last-inserted | Insert text inserted in latest insert-mode. Equivalent to *i_CTRL-A* of pure Vim |
| .insert-mode: <kbd>ctrl-y</kbd> | copy-from-line-above | Insert character of same-column of above line. Equivalent to *i_CTRL-Y* of pure Vim |
|  | copy-from-line-below | Insert character of same-column of above line. Equivalent to *i_CTRL-E* of pure Vim |

## Misc

| Keymap | Command | Description |
|:-------|:--------|:------------|
| .visual-mode: <kbd>o</kbd><br/>.visual-mode.blockwise: <kbd>O</kbd> | reverse-selections |  |
| .normal-mode: <kbd>u</kbd> | undo |  |
| .normal-mode: <kbd>ctrl-r</kbd> | redo |  |
| :not(.insert-mode): <kbd>z a</kbd> | toggle-fold |  |
| .insert-mode.replace: <kbd>ctrl-h</kbd><br/>.insert-mode.replace: <kbd>backspace</kbd> | replace-mode-backspace |  |
|  | maximize-pane |  |

## Scroll

| Keymap | Command | Description |
|:-------|:--------|:------------|
| :not(.insert-mode): <kbd>ctrl-e</kbd> | scroll-down |  |
| :not(.insert-mode): <kbd>ctrl-y</kbd> | scroll-up |  |
| :not(.insert-mode): <kbd>z enter</kbd> | scroll-cursor-to-top |  |
| :not(.insert-mode): <kbd>z t</kbd> | scroll-cursor-to-top-leave |  |
| :not(.insert-mode): <kbd>z -</kbd> | scroll-cursor-to-bottom |  |
| :not(.insert-mode): <kbd>z b</kbd> | scroll-cursor-to-bottom-leave |  |
| :not(.insert-mode): <kbd>z .</kbd> | scroll-cursor-to-middle |  |
| :not(.insert-mode): <kbd>z z</kbd> | scroll-cursor-to-middle-leave |  |
| :not(.insert-mode): <kbd>z s</kbd> | scroll-cursor-to-left |  |
| :not(.insert-mode): <kbd>z e</kbd> | scroll-cursor-to-right |  |

## VisualBlockwise

| Keymap | Command | Description |
|:-------|:--------|:------------|
| .visual-mode.blockwise: <kbd>o</kbd> | blockwise-other-end |  |
| .visual-mode.blockwise: <kbd>j</kbd><br/>.visual-mode.blockwise: <kbd>down</kbd> | blockwise-move-down |  |
| .visual-mode.blockwise: <kbd>k</kbd><br/>.visual-mode.blockwise: <kbd>up</kbd> | blockwise-move-up |  |
| .visual-mode.blockwise: <kbd>D</kbd> | blockwise-delete-to-last-character-of-line |  |
| .visual-mode.blockwise: <kbd>C</kbd> | blockwise-change-to-last-character-of-line |  |
| .visual-mode.blockwise: <kbd>I</kbd> | blockwise-insert-at-beginning-of-line |  |
| .visual-mode.blockwise: <kbd>A</kbd> | blockwise-insert-after-end-of-line |  |

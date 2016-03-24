# Keymap selector abbreviations

In this document, following abbreviations are used for shortness.

| Abbrev | Selector                     | Description             |
|:-------|:-----------------------------|:------------------------|
| `!i`   | `:not(.insert-mode)`         | except insert-mode      |
| `i`    | `.insert-mode`               |                         |
| `o`    | `.operator-pending-mode`     |                         |
| `n`    | `.normal-mode`               |                         |
| `v`    | `.visual-mode`               |                         |
| `vB`   | `.visual-mode.blockwise`     |                         |
| `vL`   | `.visual-mode.linewise`      |                         |
| `vC`   | `.visual-mode.characterwise` |                         |
| `iR`   | `.insert-mode.replace`       |                         |
| `#`    | `.with-count`                | when count is specified |

## Operator

| Scope | Keystroke | Command | Description |
|:------|:----------|:--------|:------------|
|  |  | `select-latest-change` | Select latest yanked or changed range |
| `!i`<br/>`v` | <kbd>d</kbd><br/><kbd>x</kbd> | `delete` |  |
| `n` | <kbd>x</kbd> | `delete-right` |  |
| `n` | <kbd>X</kbd> | `delete-left` |  |
| `!i` | <kbd>D</kbd> | `delete-to-last-character-of-line` |  |
| `!i`<br/>`o,v` | <kbd>g~</kbd><br/><kbd>~</kbd> | `toggle-case` |  |
| `!i` | <kbd>~</kbd> | `toggle-case-and-move-right` |  |
| `!i`<br/>`o,v` | <kbd>gU</kbd><br/><kbd>U</kbd> | `upper-case` |  |
| `!i`<br/>`o,v` | <kbd>gu</kbd><br/><kbd>u</kbd> | `lower-case` |  |
| `!i` | <kbd>gc</kbd> | `camel-case` |  |
| `!i` | <kbd>gc</kbd> | `snake-case` | CamelCase -> camel_case |
| `!i` | <kbd>g-</kbd> | `dash-case` |  |
| `!i` | <kbd>g-</kbd> | `title-case` | CamelCase -> Camel Case |
| `!i` | <kbd>g-</kbd> | `encode-uri-component` | URI encode string |
| `!i` | <kbd>g-</kbd> | `decode-uri-component` | Decode URL encoded string |
| `!i` | <kbd>g-</kbd> | `transform-string-by-select-list` | Transform string by specified oprator selected from select-list |
| `!i` | <kbd>g-</kbd> | `transform-word-by-select-list` | Transform string by specified oprator selected from select-list |
| `!i` | <kbd>g-</kbd> | `transform-smart-word-by-select-list` | Transform InnerSmartWord by `transform-string-by-select-list` |
| `!i` | <kbd>g-</kbd> | `replace-with-register` | Replace target with specified register value |
| `!i` | <kbd>g-</kbd> | `swap-with-register` | Swap register value with target |
| `!i` | <kbd>></kbd> | `indent` |  |
| `!i` | <kbd><</kbd> | `outdent` |  |
| `!i` | <kbd>=</kbd> | `auto-indent` |  |
| `!i` | <kbd>g/</kbd> | `toggle-line-comments` |  |
| `!i` | <kbd>g/</kbd> | `surround` | Surround target by specified character like `(`, `[`, `"` |
| `!i` | <kbd>g/</kbd> | `surround-word` | Surround **word** |
| `!i` | <kbd>g/</kbd> | `surround-smart-word` | Surround **smart-word** |
| `!i` | <kbd>g/</kbd> | `map-surround` | Surround each word(`/w+/`) within target |
| `!i` | <kbd>g/</kbd> | `delete-surround` | Delete specified surround character like `(`, `[`, `"` |
| `!i` | <kbd>g/</kbd> | `delete-surround-any-pair` | Delete surround character by auto-detect paired char from cursor enclosed pair |
| `!i` | <kbd>g/</kbd> | `delete-surround-any-pair-allow-forwarding` | Delete surround character by auto-detect paired char from cursor enclosed pair and forwarding pair within same line |
| `!i` | <kbd>g/</kbd> | `change-surround` | Change surround character, specify both from and to pair char |
| `!i` | <kbd>g/</kbd> | `change-surround-any-pair` | Change surround character, from char is auto-detected |
| `!i` | <kbd>g/</kbd> | `change-surround-any-pair-allow-forwarding` | Change surround character, from char is auto-detected from enclosed and forwarding area |
| `!i` | <kbd>y</kbd> | `yank` |  |
| `!i` | <kbd>Y</kbd> | `yank-line` |  |
| `!i` | <kbd>J</kbd> | `join` |  |
| `!i` | <kbd>gJ</kbd> | `join-with-keeping-space` |  |
| `!i` | <kbd>gJ</kbd> | `join-by-input` | Transform multi-line to single-line by with specified separator character |
| `!i` | <kbd>gJ</kbd> | `join-by-input-with-keeping-space` | Join lines without padding space between each line |
| `!i` | <kbd>gJ</kbd> | `split-string` | Split single-line into multi-line by splitting specified separator chars |
| `!i` | <kbd>gJ</kbd> | `reverse` | Reverse lines(e.g reverse selected three line) |
| `n` | <kbd>.</kbd> | `repeat` |  |
| `!i` | <kbd>m</kbd> | `mark` |  |
| `!i` | <kbd>⌃a</kbd> | `increase` |  |
| `!i` | <kbd>⌃x</kbd> | `decrease` |  |
| `!i` | <kbd>g⌃a</kbd> | `increment-number` |  |
| `!i` | <kbd>g⌃x</kbd> | `decrement-number` |  |
| `!i` | <kbd>P</kbd> | `put-before` |  |
| `!i` | <kbd>p</kbd> | `put-after` |  |
| `!i` | <kbd>p</kbd> | `put-before-and-select` | Paste before then select |
| `!i` | <kbd>p</kbd> | `put-after-and-select` | Paste after then select |
| `!i` | <kbd>r</kbd> | `replace` |  |
| `n` | <kbd>i</kbd> | `activate-insert-mode` |  |
| `n` | <kbd>gi</kbd> | `insert-at-last-insert` |  |
| `n` | <kbd>R</kbd> | `activate-replace-mode` |  |
| `n` | <kbd>a</kbd> | `insert-after` |  |
| `n` | <kbd>A</kbd> | `insert-after-end-of-line` |  |
| `!i` | <kbd>I</kbd> | `insert-at-beginning-of-line` |  |
| `!i` | <kbd>I</kbd> | `insert-by-motion` | Move by specified motion then enter insert-mode(`i`) |
| `!i` | <kbd>I</kbd> | `insert-after-by-motion` | Move by specified motion then enter insert-mode(`a`) |
| `!i` | <kbd>I</kbd> | `insert-at-previous-fold-start` | Move to previous fold start then enter insert-mode |
| `!i` | <kbd>I</kbd> | `insert-at-next-fold-start` | Move to next fold start then enter insert-mode |
| `n` | <kbd>O</kbd> | `insert-above-with-newline` |  |
| `n` | <kbd>o</kbd> | `insert-below-with-newline` |  |
| `!i`<br/>`v` | <kbd>c</kbd><br/><kbd>s</kbd> | `change` |  |
| `n` | <kbd>s</kbd> | `substitute` |  |
| `!i` | <kbd>S</kbd> | `substitute-line` |  |
| `!i` | <kbd>C</kbd> | `change-to-last-character-of-line` |  |

## Motion

| Scope | Keystroke | Command | Description |
|:------|:----------|:--------|:------------|
| `!i`<br/>`!i` | <kbd>h</kbd><br/><kbd>←</kbd> | `move-left` |  |
| `!i`<br/>`!i`<br/>`!i` | <kbd>l</kbd><br/><kbd>SPC</kbd><br/><kbd>→</kbd> | `move-right` |  |
| `!i`<br/>`!i` | <kbd>k</kbd><br/><kbd>↑</kbd> | `move-up` |  |
| `!i`<br/>`!i` | <kbd>j</kbd><br/><kbd>↓</kbd> | `move-down` |  |
| `!i`<br/>`!i` | <kbd>j</kbd><br/><kbd>↓</kbd> | `move-up-to-non-blank` | Move cursor up to non-blank char at same-column |
| `!i`<br/>`!i` | <kbd>j</kbd><br/><kbd>↓</kbd> | `move-down-to-non-blank` | Move cursor down to non-blank char at same-column |
| `!i`<br/>`!i` | <kbd>j</kbd><br/><kbd>↓</kbd> | `move-up-to-edge` | Move cursor up to **edge** char at same-column |
| `!i`<br/>`!i` | <kbd>j</kbd><br/><kbd>↓</kbd> | `move-down-to-edge` | Move cursor down to **edge** char at same-column |
| `!i` | <kbd>w</kbd> | `move-to-next-word` |  |
| `!i` | <kbd>b</kbd> | `move-to-previous-word` |  |
| `!i` | <kbd>e</kbd> | `move-to-end-of-word` |  |
| `!i` | <kbd>W</kbd> | `move-to-next-whole-word` |  |
| `!i` | <kbd>B</kbd> | `move-to-previous-whole-word` |  |
| `!i` | <kbd>E</kbd> | `move-to-end-of-whole-word` |  |
| `!i` | <kbd>E</kbd> | `move-to-next-alphanumeric-word` | Move to next alphanumeric(`/w+/`) word |
| `!i` | <kbd>E</kbd> | `move-to-previous-alphanumeric-word` | Move to previous alphanumeric(`/w+/`) word |
| `!i` | <kbd>E</kbd> | `move-to-end-of-alphanumeric-word` | Move to end of alphanumeric(`/w+/`) word |
| `!i` | <kbd>}</kbd> | `move-to-next-paragraph` |  |
| `!i` | <kbd>{</kbd> | `move-to-previous-paragraph` |  |
| `!i`<br/>`!i` | <kbd>0</kbd><br/><kbd>home</kbd> | `move-to-beginning-of-line` |  |
| `!i`<br/>`!i` | <kbd>$</kbd><br/><kbd>end</kbd> | `move-to-last-character-of-line` |  |
| `!i` | <kbd>g\_</kbd> | `move-to-last-nonblank-character-of-line-and-down` |  |
| `!i` | <kbd>^</kbd> | `move-to-first-character-of-line` |  |
| `!i` | <kbd>-</kbd> | `move-to-first-character-of-line-up` |  |
| `!i`<br/>`!i` | <kbd>+</kbd><br/><kbd>⏎</kbd> | `move-to-first-character-of-line-down` |  |
| `!i` | <kbd>\_</kbd> | `move-to-first-character-of-line-and-down` |  |
| `!i` | <kbd>gg</kbd> | `move-to-first-line` |  |
| `!i` | <kbd>G</kbd> | `move-to-last-line` |  |
| `#!i` | <kbd>%</kbd> | `move-to-line-by-percent` |  |
| `!i` | <kbd>H</kbd> | `move-to-top-of-screen` |  |
| `!i` | <kbd>M</kbd> | `move-to-middle-of-screen` |  |
| `!i` | <kbd>L</kbd> | `move-to-bottom-of-screen` |  |
| `!i` | <kbd>⌃f</kbd> | `scroll-full-screen-down` |  |
| `!i` | <kbd>⌃b</kbd> | `scroll-full-screen-up` |  |
| `!i` | <kbd>⌃d</kbd> | `scroll-half-screen-down` |  |
| `!i` | <kbd>⌃u</kbd> | `scroll-half-screen-up` |  |
| `!i` | <kbd>f</kbd> | `find` |  |
| `!i` | <kbd>F</kbd> | `find-backwards` |  |
| `!i` | <kbd>t</kbd> | `till` |  |
| `!i` | <kbd>T</kbd> | `till-backwards` |  |
| `!i` | <kbd>;</kbd> | `repeat-find` |  |
| `!i` | <kbd>,</kbd> | `repeat-find-reverse` |  |
| `!i` | <kbd>\`</kbd> | `move-to-mark` |  |
| `!i` | <kbd>'</kbd> | `move-to-mark-line` |  |
| `!i` | <kbd>/</kbd> | `search` |  |
| `!i` | <kbd>?</kbd> | `search-backwards` |  |
| `!i` | <kbd>*</kbd> | `search-current-word` |  |
| `!i` | <kbd>#</kbd> | `search-current-word-backwards` |  |
| `!i` | <kbd>n</kbd> | `repeat-search` |  |
| `!i` | <kbd>N</kbd> | `repeat-search-reverse` |  |
| `!i` | <kbd>N</kbd> | `move-to-previous-fold-start` | Move to previous fold start |
| `!i` | <kbd>N</kbd> | `move-to-next-fold-start` | Move to next fold start |
| `!i` | <kbd>N</kbd> | `move-to-previous-fold-start-with-same-indent` | Move to previous same-indented fold start |
| `!i` | <kbd>N</kbd> | `move-to-next-fold-start-with-same-indent` | Move to next same-indented fold start |
| `!i` | <kbd>N</kbd> | `move-to-previous-fold-end` | Move to previous fold end |
| `!i` | <kbd>N</kbd> | `move-to-next-fold-end` | Move to next fold end |
| `!i` | <kbd>N</kbd> | `move-to-previous-function` | Move to previous function |
| `!i` | <kbd>N</kbd> | `move-to-next-function` | Move to next function |
| `!i` | <kbd>N</kbd> | `move-to-previous-string` | Move to previous string(searched by `string.begin` scope) |
| `!i` | <kbd>N</kbd> | `move-to-next-string` | Move to next string(searched by `string.begin` scope) |
| `!i` | <kbd>N</kbd> | `move-to-previous-number` | Move to previous number(searched by `constant.numeric` scope) |
| `!i` | <kbd>N</kbd> | `move-to-next-number` | Move to next number(searched by `constant.numeric` scope) |
| `!i` | <kbd>%</kbd> | `move-to-pair` |  |

## TextObject

| Scope | Keystroke | Command | Description |
|:------|:----------|:--------|:------------|
| `o,v` | <kbd>aw</kbd> | `a-word` |  |
| `o,v` | <kbd>iw</kbd> | `inner-word` |  |
| `o,v` | <kbd>aW</kbd> | `a-whole-word` |  |
| `o,v` | <kbd>iW</kbd> | `inner-whole-word` |  |
| `o,v` | <kbd>iW</kbd> | `a-smart-word` | A word that consists of alphanumeric chars(`/[A-Za-z0-9_]/`) and hyphen `-` |
| `o,v` | <kbd>iW</kbd> | `inner-smart-word` | Currently No diff from `a-smart-word` |
| `o,v` | <kbd>as</kbd> | `a-any-pair` |  |
| `o,v` | <kbd>is</kbd> | `inner-any-pair` |  |
| `o,v` | <kbd>is</kbd> | `a-any-pair-allow-forwarding` | Range surrounded by auto-detected paired chars from enclosed and forwarding area |
| `o,v` | <kbd>is</kbd> | `inner-any-pair-allow-forwarding` | Range surrounded by auto-detected paired chars from enclosed and forwarding area |
| `o,v` | <kbd>aq</kbd> | `a-any-quote` |  |
| `o,v` | <kbd>iq</kbd> | `inner-any-quote` |  |
| `o,v` | <kbd>a"</kbd> | `a-double-quote` |  |
| `o,v` | <kbd>i"</kbd> | `inner-double-quote` |  |
| `o,v` | <kbd>a'</kbd> | `a-single-quote` |  |
| `o,v` | <kbd>i'</kbd> | `inner-single-quote` |  |
| `o,v` | <kbd>a\`</kbd> | `a-back-tick` |  |
| `o,v` | <kbd>i\`</kbd> | `inner-back-tick` |  |
| `o,v`<br/>`o,v`<br/>`o,v` | <kbd>a{</kbd><br/><kbd>a}</kbd><br/><kbd>aB</kbd> | `a-curly-bracket` |  |
| `o,v`<br/>`o,v`<br/>`o,v` | <kbd>i{</kbd><br/><kbd>i}</kbd><br/><kbd>iB</kbd> | `inner-curly-bracket` |  |
| `o,v`<br/>`o,v`<br/>`o,v` | <kbd>i{</kbd><br/><kbd>i}</kbd><br/><kbd>iB</kbd> | `a-curly-bracket-allow-forwarding` |  |
| `o,v`<br/>`o,v`<br/>`o,v` | <kbd>i{</kbd><br/><kbd>i}</kbd><br/><kbd>iB</kbd> | `inner-curly-bracket-allow-forwarding` |  |
| `o,v`<br/>`o,v` | <kbd>a[</kbd><br/><kbd>a]</kbd> | `a-square-bracket` |  |
| `o,v`<br/>`o,v` | <kbd>i[</kbd><br/><kbd>i]</kbd> | `inner-square-bracket` |  |
| `o,v`<br/>`o,v` | <kbd>i[</kbd><br/><kbd>i]</kbd> | `a-square-bracket-allow-forwarding` |  |
| `o,v`<br/>`o,v` | <kbd>i[</kbd><br/><kbd>i]</kbd> | `inner-square-bracket-allow-forwarding` |  |
| `o,v`<br/>`o,v`<br/>`o,v` | <kbd>a(</kbd><br/><kbd>a)</kbd><br/><kbd>ab</kbd> | `a-parenthesis` |  |
| `o,v`<br/>`o,v`<br/>`o,v` | <kbd>i(</kbd><br/><kbd>i)</kbd><br/><kbd>ib</kbd> | `inner-parenthesis` |  |
| `o,v`<br/>`o,v`<br/>`o,v` | <kbd>i(</kbd><br/><kbd>i)</kbd><br/><kbd>ib</kbd> | `a-parenthesis-allow-forwarding` |  |
| `o,v`<br/>`o,v`<br/>`o,v` | <kbd>i(</kbd><br/><kbd>i)</kbd><br/><kbd>ib</kbd> | `inner-parenthesis-allow-forwarding` |  |
| `o,v`<br/>`o,v` | <kbd>a<</kbd><br/><kbd>a></kbd> | `a-angle-bracket` |  |
| `o,v`<br/>`o,v` | <kbd>i<</kbd><br/><kbd>i></kbd> | `inner-angle-bracket` |  |
| `o,v`<br/>`o,v` | <kbd>i<</kbd><br/><kbd>i></kbd> | `a-angle-bracket-allow-forwarding` |  |
| `o,v`<br/>`o,v` | <kbd>i<</kbd><br/><kbd>i></kbd> | `inner-angle-bracket-allow-forwarding` |  |
| `o,v` | <kbd>at</kbd> | `a-tag` |  |
| `o,v` | <kbd>it</kbd> | `inner-tag` |  |
| `o,v` | <kbd>ap</kbd> | `a-paragraph` |  |
| `o,v` | <kbd>ip</kbd> | `inner-paragraph` |  |
| `o,v` | <kbd>a/</kbd> | `a-comment` |  |
| `o,v` | <kbd>i/</kbd> | `inner-comment` |  |
| `o,v` | <kbd>ai</kbd> | `a-indentation` |  |
| `o,v` | <kbd>ii</kbd> | `inner-indentation` |  |
| `o,v` | <kbd>az</kbd> | `a-fold` |  |
| `o,v` | <kbd>iz</kbd> | `inner-fold` |  |
| `o,v` | <kbd>af</kbd> | `a-function` |  |
| `o,v` | <kbd>if</kbd> | `inner-function` |  |
| `o,v` | <kbd>al</kbd> | `a-current-line` |  |
| `o,v` | <kbd>il</kbd> | `inner-current-line` |  |
| `o,v` | <kbd>ae</kbd> | `a-entire` |  |
| `o,v` | <kbd>ie</kbd> | `inner-entire` |  |
| `o,v` | <kbd>ac</kbd> | `a-latest-change` |  |
| `o,v` | <kbd>ic</kbd> | `inner-latest-change` |  |

## InsertMode

| Scope | Keystroke | Command | Description |
|:------|:----------|:--------|:------------|
| `i` | <kbd>⌃r</kbd> | `insert-register` |  |
| `i` | <kbd>⌃r</kbd> | `insert-last-inserted` | Insert text inserted in latest insert-mode.<br/>Equivalent to *i_CTRL-A* of pure Vim |
| `i` | <kbd>⌃y</kbd> | `copy-from-line-above` | Insert character of same-column of above line.<br/>Equivalent to *i_CTRL-Y* of pure Vim |
| `i` | <kbd>⌃y</kbd> | `copy-from-line-below` | Insert character of same-column of above line.<br/>Equivalent to *i_CTRL-E* of pure Vim |

## Misc

| Scope | Keystroke | Command | Description |
|:------|:----------|:--------|:------------|
| `v`<br/>`vB` | <kbd>o</kbd><br/><kbd>O</kbd> | `reverse-selections` |  |
| `n` | <kbd>u</kbd> | `undo` |  |
| `n` | <kbd>⌃r</kbd> | `redo` |  |
| `!i` | <kbd>za</kbd> | `toggle-fold` |  |
| `iR`<br/>`iR` | <kbd>⌃h</kbd><br/><kbd>BS</kbd> | `replace-mode-backspace` |  |
| `iR`<br/>`iR` | <kbd>⌃h</kbd><br/><kbd>BS</kbd> | `maximize-pane` |  |

## Scroll

| Scope | Keystroke | Command | Description |
|:------|:----------|:--------|:------------|
| `!i` | <kbd>⌃e</kbd> | `scroll-down` |  |
| `!i` | <kbd>⌃y</kbd> | `scroll-up` |  |
| `!i` | <kbd>z⏎</kbd> | `scroll-cursor-to-top` |  |
| `!i` | <kbd>zt</kbd> | `scroll-cursor-to-top-leave` |  |
| `!i` | <kbd>z-</kbd> | `scroll-cursor-to-bottom` |  |
| `!i` | <kbd>zb</kbd> | `scroll-cursor-to-bottom-leave` |  |
| `!i` | <kbd>z.</kbd> | `scroll-cursor-to-middle` |  |
| `!i` | <kbd>zz</kbd> | `scroll-cursor-to-middle-leave` |  |
| `!i` | <kbd>zs</kbd> | `scroll-cursor-to-left` |  |
| `!i` | <kbd>ze</kbd> | `scroll-cursor-to-right` |  |

## VisualBlockwise

| Scope | Keystroke | Command | Description |
|:------|:----------|:--------|:------------|
| `vB` | <kbd>o</kbd> | `blockwise-other-end` |  |
| `vB`<br/>`vB` | <kbd>j</kbd><br/><kbd>↓</kbd> | `blockwise-move-down` |  |
| `vB`<br/>`vB` | <kbd>k</kbd><br/><kbd>↑</kbd> | `blockwise-move-up` |  |
| `vB` | <kbd>D</kbd> | `blockwise-delete-to-last-character-of-line` |  |
| `vB` | <kbd>C</kbd> | `blockwise-change-to-last-character-of-line` |  |
| `vB` | <kbd>I</kbd> | `blockwise-insert-at-beginning-of-line` |  |
| `vB` | <kbd>A</kbd> | `blockwise-insert-after-end-of-line` |  |

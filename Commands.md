<!-- TOC START min:1 max:3 link:true update:true -->
  - [Keymap selector abbreviations](#keymap-selector-abbreviations)
  - [Operator](#operator)
  - [Motion](#motion)
  - [TextObject](#textobject)
  - [InsertMode](#insertmode)
  - [MiscCommand](#misccommand)

<!-- TOC END -->

## Keymap selector abbreviations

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

| Keymap | Command | Description |
|:-------|:--------|:------------|
|  | `select-latest-change` | Select latest yanked or changed range |
| `n` <kbd>gv</kbd> | `select-previous-selection` | Select last selected visual area in current buffer |
| `!i` <kbd>d</kbd><br/>`v` <kbd>x</kbd> | `delete` |  |
| `n` <kbd>x</kbd> | `delete-right` |  |
| `n` <kbd>X</kbd> | `delete-left` |  |
| `!i` <kbd>D</kbd><br/>`vB` <kbd>D</kbd> | `delete-to-last-character-of-line` |  |
| `v` <kbd>D</kbd> | `delete-line` |  |
| `!i` <kbd>g~</kbd><br/>`o,v` <kbd>~</kbd> | `toggle-case` |  |
| `!i` <kbd>~</kbd> | `toggle-case-and-move-right` |  |
| `!i` <kbd>gU</kbd><br/>`o,v` <kbd>U</kbd> | `upper-case` |  |
| `!i` <kbd>gu</kbd><br/>`o,v` <kbd>u</kbd> | `lower-case` |  |
|  | `split-by-character` |  |
| `!i` <kbd>gc</kbd> | `camel-case` |  |
|  | `snake-case` | CamelCase -> camel_case |
| `!i` <kbd>gC</kbd> | `pascal-case` | text_before -> TextAfter |
| `!i` <kbd>g-</kbd> | `dash-case` |  |
|  | `title-case` | CamelCase -> Camel Case |
|  | `encode-uri-component` | URI encode string |
|  | `decode-uri-component` | Decode URL encoded string |
| `!i` <kbd>g|</kbd> | `trim-string` | trim() string |
| `!i` <kbd>gSPC</kbd> | `compact-spaces` | Compact multiple spaces to single space |
|  | `transform-string-by-select-list` | Transform string by specified oprator selected from select-list |
|  | `transform-word-by-select-list` | Transform string by specified oprator selected from select-list |
|  | `transform-smart-word-by-select-list` | Transform InnerSmartWord by `transform-string-by-select-list` |
|  | `replace-with-register` | Replace target with specified register value |
|  | `swap-with-register` | Swap register value with target |
| `!i` <kbd>></kbd> | `indent` |  |
| `!i` <kbd><</kbd> | `outdent` |  |
| `!i` <kbd>=</kbd> | `auto-indent` |  |
| `!i` <kbd>g/</kbd> | `toggle-line-comments` |  |
|  | `surround` | Surround target by specified character like `(`, `[`, `"` |
|  | `surround-word` | Surround **word** |
|  | `surround-smart-word` | Surround **smart-word** |
|  | `map-surround` | Surround each word(`/w+/`) within target |
|  | `delete-surround` | Delete specified surround character like `(`, `[`, `"` |
|  | `delete-surround-any-pair` | Delete surround character by auto-detect paired char from cursor enclosed pair |
|  | `delete-surround-any-pair-allow-forwarding` | Delete surround character by auto-detect paired char from cursor enclosed pair and forwarding pair within same line |
|  | `change-surround` | Change surround character, specify both from and to pair char |
|  | `change-surround-any-pair` | Change surround character, from char is auto-detected |
|  | `change-surround-any-pair-allow-forwarding` | Change surround character, from char is auto-detected from enclosed and forwarding area |
| `!i` <kbd>y</kbd> | `yank` |  |
| `!i` <kbd>Y</kbd> | `yank-line` |  |
|  | `yank-to-last-character-of-line` |  |
| `!i` <kbd>J</kbd> | `join` |  |
| `!i` <kbd>gJ</kbd> | `join-with-keeping-space` |  |
|  | `join-by-input` | Transform multi-line to single-line by with specified separator character |
|  | `join-by-input-with-keeping-space` | Join lines without padding space between each line |
|  | `split-string` | Split single-line into multi-line by splitting specified separator chars |
|  | `reverse` | Reverse lines(e.g reverse selected three line) |
| `n` <kbd>.</kbd> | `repeat` |  |
| `!i` <kbd>⌃a</kbd> | `increase` |  |
| `!i` <kbd>⌃x</kbd> | `decrease` |  |
| `!i` <kbd>g⌃a</kbd> | `increment-number` |  |
| `!i` <kbd>g⌃x</kbd> | `decrement-number` |  |
| `!i` <kbd>P</kbd> | `put-before` |  |
| `!i` <kbd>p</kbd> | `put-after` |  |
|  | `put-before-and-select` | Paste before then select |
|  | `put-after-and-select` | Paste after then select |
| `!i` <kbd>r</kbd> | `replace` |  |
| `!i` <kbd>g⌘-d</kbd> | `add-selection` |  |
| `.with-range-marker!i` <kbd>⌘-d</kbd> | `select-all-in-range-marker` |  |
|  | `set-cursors-to-start-of-target` |  |
|  | `set-cursors-to-start-of-range-marker` |  |
|  | `create-range-marker` |  |
| `n` <kbd>i</kbd> | `activate-insert-mode` |  |
| `n` <kbd>R</kbd> | `activate-replace-mode` |  |
| `n` <kbd>a</kbd> | `insert-after` |  |
| `n` <kbd>A</kbd> | `insert-after-end-of-line` |  |
| `!i` <kbd>I</kbd> | `insert-at-beginning-of-line` |  |
| `n` <kbd>gi</kbd> | `insert-at-last-insert` |  |
| `n` <kbd>O</kbd> | `insert-above-with-newline` |  |
| `n` <kbd>o</kbd> | `insert-below-with-newline` |  |
|  | `insert-at-start-of-target` |  |
| `v` <kbd>I</kbd> | `insert-at-start-of-selection` |  |
|  | `insert-at-end-of-target` |  |
| `v` <kbd>A</kbd> | `insert-at-end-of-selection` |  |
|  | `insert-at-head-of-target` |  |
|  | `insert-at-tail-of-target` |  |
|  | `insert-at-previous-fold-start` | Move to previous fold start then enter insert-mode |
|  | `insert-at-next-fold-start` | Move to next fold start then enter insert-mode |
| `!i` <kbd>c</kbd><br/>`v` <kbd>s</kbd> | `change` |  |
| `n` <kbd>s</kbd> | `substitute` |  |
| `!i` <kbd>S</kbd> | `substitute-line` |  |
| `!i` <kbd>C</kbd> | `change-to-last-character-of-line` |  |

## Motion

| Keymap | Command | Description |
|:-------|:--------|:------------|
| `!i` <kbd>h</kbd><br/>`!i` <kbd>←</kbd> | `move-left` |  |
| `!i` <kbd>l</kbd><br/>`!i` <kbd>SPC</kbd><br/>`!i` <kbd>→</kbd> | `move-right` |  |
| `!i` <kbd>k</kbd><br/>`!i` <kbd>↑</kbd> | `move-up` |  |
| `!i` <kbd>j</kbd><br/>`!i` <kbd>↓</kbd> | `move-down` |  |
|  | `move-up-to-edge` | Move cursor up to **edge** char at same-column |
|  | `move-down-to-edge` | Move cursor down to **edge** char at same-column |
| `!i` <kbd>w</kbd> | `move-to-next-word` |  |
| `!i` <kbd>b</kbd> | `move-to-previous-word` |  |
| `!i` <kbd>e</kbd> | `move-to-end-of-word` |  |
| `!i` <kbd>W</kbd> | `move-to-next-whole-word` |  |
| `!i` <kbd>B</kbd> | `move-to-previous-whole-word` |  |
| `!i` <kbd>E</kbd> | `move-to-end-of-whole-word` |  |
|  | `move-to-next-alphanumeric-word` | Move to next alphanumeric(`/w+/`) word |
|  | `move-to-previous-alphanumeric-word` | Move to previous alphanumeric(`/w+/`) word |
|  | `move-to-end-of-alphanumeric-word` | Move to end of alphanumeric(`/w+/`) word |
|  | `move-to-next-smart-word` | Move to next smart word (`/[w-]+/`) word |
|  | `move-to-previous-smart-word` | Move to previous smart word (`/[w-]+/`) word |
|  | `move-to-end-of-smart-word` | Move to end of smart word (`/[w-]+/`) word |
| `!i` <kbd>}</kbd> | `move-to-next-paragraph` |  |
| `!i` <kbd>{</kbd> | `move-to-previous-paragraph` |  |
| `!i` <kbd>0</kbd><br/>`!i` <kbd>home</kbd> | `move-to-beginning-of-line` |  |
| `!i` <kbd>|</kbd> | `move-to-column` |  |
| `!i` <kbd>$</kbd><br/>`!i` <kbd>end</kbd> | `move-to-last-character-of-line` |  |
| `!i` <kbd>g\_</kbd> | `move-to-last-nonblank-character-of-line-and-down` |  |
| `!i` <kbd>^</kbd> | `move-to-first-character-of-line` |  |
| `!i` <kbd>-</kbd> | `move-to-first-character-of-line-up` |  |
| `!i` <kbd>+</kbd><br/>`!i` <kbd>⏎</kbd> | `move-to-first-character-of-line-down` |  |
| `!i` <kbd>\_</kbd> | `move-to-first-character-of-line-and-down` |  |
| `!i` <kbd>gg</kbd> | `move-to-first-line` |  |
| `!i` <kbd>G</kbd> | `move-to-last-line` |  |
| `#!i` <kbd>%</kbd> | `move-to-line-by-percent` |  |
| `!i` <kbd>H</kbd> | `move-to-top-of-screen` |  |
| `!i` <kbd>M</kbd> | `move-to-middle-of-screen` |  |
| `!i` <kbd>L</kbd> | `move-to-bottom-of-screen` |  |
| `!i` <kbd>⌃f</kbd> | `scroll-full-screen-down` |  |
| `!i` <kbd>⌃b</kbd> | `scroll-full-screen-up` |  |
| `!i` <kbd>⌃d</kbd> | `scroll-half-screen-down` |  |
| `!i` <kbd>⌃u</kbd> | `scroll-half-screen-up` |  |
| `!i` <kbd>f</kbd> | `find` |  |
| `!i` <kbd>F</kbd> | `find-backwards` |  |
| `!i` <kbd>t</kbd> | `till` |  |
| `!i` <kbd>T</kbd> | `till-backwards` |  |
| `!i` <kbd>;</kbd> | `repeat-find` |  |
| `!i` <kbd>,</kbd> | `repeat-find-reverse` |  |
|  | `move-to-mark` |  |
|  | `move-to-mark-line` |  |
| `!i` <kbd>/</kbd> | `search` |  |
| `!i` <kbd>?</kbd> | `search-backwards` |  |
| `!i` <kbd>*</kbd> | `search-current-word` |  |
| `!i` <kbd>#</kbd> | `search-current-word-backwards` |  |
| `!i` <kbd>n</kbd> | `repeat-search` |  |
| `!i` <kbd>N</kbd> | `repeat-search-reverse` |  |
|  | `move-to-previous-fold-start` | Move to previous fold start |
|  | `move-to-next-fold-start` | Move to next fold start |
|  | `move-to-previous-fold-start-with-same-indent` | Move to previous same-indented fold start |
|  | `move-to-next-fold-start-with-same-indent` | Move to next same-indented fold start |
|  | `move-to-previous-fold-end` | Move to previous fold end |
|  | `move-to-next-fold-end` | Move to next fold end |
|  | `move-to-previous-function` | Move to previous function |
|  | `move-to-next-function` | Move to next function |
|  | `move-to-previous-string` | Move to previous string(searched by `string.begin` scope) |
|  | `move-to-next-string` | Move to next string(searched by `string.begin` scope) |
|  | `move-to-previous-number` | Move to previous number(searched by `constant.numeric` scope) |
|  | `move-to-next-number` | Move to next number(searched by `constant.numeric` scope) |
| `!i` <kbd>%</kbd> | `move-to-pair` |  |

## TextObject

| Keymap | Command | Description |
|:-------|:--------|:------------|
| `o,v` <kbd>aw</kbd> | `a-word` |  |
| `o,v` <kbd>iw</kbd> | `inner-word` |  |
| `o,v` <kbd>aW</kbd> | `a-whole-word` |  |
| `o,v` <kbd>iW</kbd> | `inner-whole-word` |  |
|  | `a-smart-word` | A word that consists of alphanumeric chars(`/[A-Za-z0-9_]/`) and hyphen `-` |
|  | `inner-smart-word` | Currently No diff from `a-smart-word` |
| `o,v` <kbd>as</kbd> | `a-any-pair` |  |
| `o,v` <kbd>is</kbd> | `inner-any-pair` |  |
|  | `a-any-pair-allow-forwarding` | Range surrounded by auto-detected paired chars from enclosed and forwarding area |
|  | `inner-any-pair-allow-forwarding` | Range surrounded by auto-detected paired chars from enclosed and forwarding area |
| `o,v` <kbd>aq</kbd> | `a-any-quote` |  |
| `o,v` <kbd>iq</kbd> | `inner-any-quote` |  |
| `o,v` <kbd>a"</kbd> | `a-double-quote` |  |
| `o,v` <kbd>i"</kbd> | `inner-double-quote` |  |
| `o,v` <kbd>a'</kbd> | `a-single-quote` |  |
| `o,v` <kbd>i'</kbd> | `inner-single-quote` |  |
| `o,v` <kbd>a\`</kbd> | `a-back-tick` |  |
| `o,v` <kbd>i\`</kbd> | `inner-back-tick` |  |
| `o,v` <kbd>a{</kbd><br/>`o,v` <kbd>a}</kbd><br/>`o,v` <kbd>aB</kbd> | `a-curly-bracket` |  |
| `o,v` <kbd>i{</kbd><br/>`o,v` <kbd>i}</kbd><br/>`o,v` <kbd>iB</kbd> | `inner-curly-bracket` |  |
|  | `a-curly-bracket-allow-forwarding` |  |
|  | `inner-curly-bracket-allow-forwarding` |  |
| `o,v` <kbd>a[</kbd><br/>`o,v` <kbd>a]</kbd> | `a-square-bracket` |  |
| `o,v` <kbd>i[</kbd><br/>`o,v` <kbd>i]</kbd> | `inner-square-bracket` |  |
|  | `a-square-bracket-allow-forwarding` |  |
|  | `inner-square-bracket-allow-forwarding` |  |
| `o,v` <kbd>a(</kbd><br/>`o,v` <kbd>a)</kbd><br/>`o,v` <kbd>ab</kbd> | `a-parenthesis` |  |
| `o,v` <kbd>i(</kbd><br/>`o,v` <kbd>i)</kbd><br/>`o,v` <kbd>ib</kbd> | `inner-parenthesis` |  |
|  | `a-parenthesis-allow-forwarding` |  |
|  | `inner-parenthesis-allow-forwarding` |  |
| `o,v` <kbd>a<</kbd><br/>`o,v` <kbd>a></kbd> | `a-angle-bracket` |  |
| `o,v` <kbd>i<</kbd><br/>`o,v` <kbd>i></kbd> | `inner-angle-bracket` |  |
|  | `a-angle-bracket-allow-forwarding` |  |
|  | `inner-angle-bracket-allow-forwarding` |  |
| `o,v` <kbd>at</kbd> | `a-tag` |  |
| `o,v` <kbd>it</kbd> | `inner-tag` |  |
| `o,v` <kbd>ap</kbd> | `a-paragraph` |  |
| `o,v` <kbd>ip</kbd> | `inner-paragraph` |  |
| `o,v` <kbd>ai</kbd> | `a-indentation` |  |
| `o,v` <kbd>ii</kbd> | `inner-indentation` |  |
| `o,v` <kbd>a/</kbd> | `a-comment` |  |
| `o,v` <kbd>i/</kbd> | `inner-comment` |  |
| `o,v` <kbd>az</kbd> | `a-fold` |  |
| `o,v` <kbd>iz</kbd> | `inner-fold` |  |
| `o,v` <kbd>af</kbd> | `a-function` |  |
| `o,v` <kbd>if</kbd> | `inner-function` |  |
| `o,v` <kbd>al</kbd> | `a-current-line` |  |
| `o,v` <kbd>il</kbd> | `inner-current-line` |  |
| `o,v` <kbd>ae</kbd> | `a-entire` |  |
| `o,v` <kbd>ie</kbd> | `inner-entire` |  |
| `o,v` <kbd>ac</kbd> | `a-latest-change` |  |
| `o,v` <kbd>ic</kbd> | `inner-latest-change` |  |
| `!i` <kbd>gn</kbd> | `search-match-forward` |  |
| `!i` <kbd>gN</kbd> | `search-match-backward` |  |
| `o,v` <kbd>gv</kbd> | `previous-selection` |  |
| `.with-range-marker!i` <kbd>⌃cmd-g</kbd><br/>`o,v` <kbd>ir</kbd> | `range-marker` |  |

## InsertMode

| Keymap | Command | Description |
|:-------|:--------|:------------|
| `i` <kbd>⌃r</kbd> | `insert-register` |  |
|  | `insert-last-inserted` | Insert text inserted in latest insert-mode.<br/>Equivalent to *i_CTRL-A* of pure Vim |
| `i` <kbd>⌃y</kbd> | `copy-from-line-above` | Insert character of same-column of above line.<br/>Equivalent to *i_CTRL-Y* of pure Vim |
|  | `copy-from-line-below` | Insert character of same-column of above line.<br/>Equivalent to *i_CTRL-E* of pure Vim |

## MiscCommand

| Keymap | Command | Description |
|:-------|:--------|:------------|
| `v` <kbd>o</kbd><br/>`vB` <kbd>O</kbd> | `reverse-selections` |  |
| `vB` <kbd>o</kbd> | `blockwise-other-end` |  |
| `n` <kbd>u</kbd> | `undo` |  |
| `n` <kbd>⌃r</kbd> | `redo` |  |
| `!i` <kbd>za</kbd> | `toggle-fold` |  |
| `iR` <kbd>⌃h</kbd><br/>`iR` <kbd>BS</kbd> | `replace-mode-backspace` |  |
| `!i` <kbd>⌃e</kbd> | `scroll-down` |  |
| `!i` <kbd>⌃y</kbd> | `scroll-up` |  |
| `!i` <kbd>z⏎</kbd> | `scroll-cursor-to-top` |  |
| `!i` <kbd>zt</kbd> | `scroll-cursor-to-top-leave` |  |
| `!i` <kbd>z-</kbd> | `scroll-cursor-to-bottom` |  |
| `!i` <kbd>zb</kbd> | `scroll-cursor-to-bottom-leave` |  |
| `!i` <kbd>z.</kbd> | `scroll-cursor-to-middle` |  |
| `!i` <kbd>zz</kbd> | `scroll-cursor-to-middle-leave` |  |
| `!i` <kbd>zs</kbd> | `scroll-cursor-to-left` |  |
| `!i` <kbd>ze</kbd> | `scroll-cursor-to-right` |  |
| `i` <kbd>⌃o</kbd> | `activate-normal-mode-once` |  |

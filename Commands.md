<!-- TOC START min:1 max:3 link:true update:true -->
  - [Keymap selector abbreviations](#keymap-selector-abbreviations)
  - [Operator](#operator)
  - [Motion](#motion)
  - [TextObject](#textobject)
  - [MiscCommand](#misccommand)

<!-- TOC END -->

## Keymap selector abbreviations

In this document, following abbreviations are used for shortness.

| Abbrev | Selector                     | Description                         |
|:-------|:-----------------------------|:------------------------------------|
| `!i`   | `:not(.insert-mode)`         | except insert-mode                  |
| `i`    | `.insert-mode`               |                                     |
| `o`    | `.operator-pending-mode`     |                                     |
| `n`    | `.normal-mode`               |                                     |
| `v`    | `.visual-mode`               |                                     |
| `vB`   | `.visual-mode.blockwise`     |                                     |
| `vL`   | `.visual-mode.linewise`      |                                     |
| `vC`   | `.visual-mode.characterwise` |                                     |
| `iR`   | `.insert-mode.replace`       |                                     |
| `#`    | `.with-count`                | when count is specified             |
| `%`    | `.has-persistent-selection` | when persistent-selection is exists |

## Operator

| Keymap | Command | Description |
|:-------|:--------|:------------|
| `n` <code>gc</code> | `select-latest-change` | Select latest yanked or changed range |
| `n` <code>gv</code> | `select-previous-selection` |  |
| `%!i` <code>⌃⌘g</code> | `select-persistent-selection` | Select persistent-selection and clear all persistent-selection, it's like convert to real-selection |
| `!i` <code>g⌘d</code><br/>`v.is-narrowed` <code>⌘d</code> | `select-occurrence` | Add selection onto each matching word within target range |
| `v` <code>⏎</code> | `create-persistent-selection` |  |
|  | `toggle-persistent-selection` |  |
| `!i` <code>go</code> | `toggle-preset-occurrence` |  |
| `!i` <code>gO</code> | `toggle-preset-subword-occurrence` |  |
| `!i` <code>g\.</code> | `add-preset-occurrence-from-last-occurrence-pattern` |  |
| `!i` <code>d</code><br/>`o.delete-pending` <code>d</code> | `delete` |  |
| `!i` <code>x</code><br/>`n` <code>x</code> | `delete-right` |  |
| `n` <code>X</code> | `delete-left` |  |
| `n` <code>D</code><br/>`vB` <code>D</code> | `delete-to-last-character-of-line` |  |
| `!i` <code>D</code> | `delete-line` |  |
| `!i` <code>y</code> | `yank` |  |
| `!i` <code>Y</code> | `yank-line` |  |
|  | `yank-to-last-character-of-line` |  |
| `!i` <code>⌃a</code> | `increase` |  |
| `!i` <code>⌃x</code> | `decrease` |  |
| `!i` <code>g⌃a</code> | `increment-number` |  |
| `!i` <code>g⌃x</code> | `decrement-number` |  |
| `!i` <code>P</code> | `put-before` |  |
| `!i` <code>p</code> | `put-after` |  |
|  | `put-before-with-auto-indent` |  |
|  | `put-after-with-auto-indent` |  |
|  | `add-blank-line-below` |  |
|  | `add-blank-line-above` |  |
| `n` <code>i</code> | `activate-insert-mode` |  |
| `n` <code>R</code> | `activate-replace-mode` |  |
| `n` <code>a</code> | `insert-after` |  |
| `!i` <code>gI</code> | `insert-at-beginning-of-line` |  |
| `n` <code>A</code> | `insert-after-end-of-line` |  |
| `n` <code>I</code> | `insert-at-first-character-of-line` |  |
| `n` <code>gi</code> | `insert-at-last-insert` |  |
| `n` <code>O</code> | `insert-above-with-newline` |  |
| `n` <code>o</code> | `insert-below-with-newline` |  |
| `%n,v` <code>I</code> | `insert-at-start-of-target` |  |
| `%n,v` <code>A</code> | `insert-at-end-of-target` |  |
|  | `insert-at-start-of-occurrence` |  |
|  | `insert-at-end-of-occurrence` |  |
|  | `insert-at-start-of-subword-occurrence` |  |
|  | `insert-at-end-of-subword-occurrence` |  |
|  | `insert-at-start-of-smart-word` |  |
|  | `insert-at-end-of-smart-word` |  |
|  | `insert-at-previous-fold-start` | Move to previous fold start then enter insert-mode |
|  | `insert-at-next-fold-start` | Move to next fold start then enter insert-mode |
| `!i` <code>c</code><br/>`o.change-pending` <code>c</code> | `change` |  |
| `v.is-narrowed` <code>⌃⌘c</code> | `change-occurrence` | Change all matching word within target range |
| `!i` <code>s</code><br/>`n` <code>s</code> | `substitute` |  |
| `!i` <code>S</code> | `substitute-line` |  |
| `vC` <code>C</code> | `change-line` |  |
| `!i` <code>C</code> | `change-to-last-character-of-line` |  |
| `!i` <code>g~</code><br/>`o,v` <code>~</code> | `toggle-case` | `Hello World` -> `hELLO wORLD` |
| `!i` <code>~</code> | `toggle-case-and-move-right` | `Hello World` -> `hELLO wORLD` |
| `!i` <code>gU</code><br/>`o,v` <code>U</code> | `upper-case` | `Hello World` -> `HELLO WORLD` |
| `!i` <code>gu</code><br/>`o,v` <code>u</code> | `lower-case` | `Hello World` -> `hello world` |
| `!i` <code>r</code> | `replace` |  |
| `n` <code>r</code> | `replace-character` |  |
|  | `split-by-character` |  |
| `!i` <code>gC</code> | `camel-case` | `hello-world` -> `helloWorld` |
|  | `snake-case` | `HelloWorld` -> `hello_world` |
|  | `pascal-case` | `hello_world` -> `HelloWorld` |
| `!i` <code>g\-</code> | `dash-case` | HelloWorld -> hello-world |
|  | `title-case` | `HelloWorld` -> `Hello World` |
|  | `encode-uri-component` | `Hello World` -> `Hello%20World` |
|  | `decode-uri-component` | `Hello%20World` -> `Hello World` |
| `!i` <code>g&#124;</code> | `trim-string` | ` hello ` -> `hello` |
| `!i` <code>gSPC</code> | `compact-spaces` | `  a    b    c` -> `a b c` |
|  | `remove-leading-white-spaces` | `  a b c` -> `a b c` |
|  | `convert-to-soft-tab` |  |
|  | `convert-to-hard-tab` |  |
| `.platform-darwin !i` <code>⌃s</code> | `transform-string-by-select-list` | Interactively choose string transformation operator from select-list |
|  | `transform-word-by-select-list` | Interactively choose string transformation operator from select-list |
|  | `transform-smart-word-by-select-list` | Transform InnerSmartWord by `transform-string-by-select-list` |
|  | `replace-with-register` | Replace target with specified register value |
|  | `swap-with-register` | Swap register value with target |
| `!i` <code>></code> | `indent` |  |
| `!i` <code><</code> | `outdent` |  |
| `!i` <code>=</code> | `auto-indent` |  |
| `!i` <code>g/</code> | `toggle-line-comments` |  |
| `!i` <code>gq</code><br/>`o.reflow-pending` <code>q</code> | `reflow` |  |
| `!i` <code>gw</code><br/>`o.reflow-with-stay-pending` <code>w</code> | `reflow-with-stay` |  |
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
| `!i` <code>J</code> | `join` |  |
| `!i` <code>gJ</code> | `join-with-keeping-space` |  |
|  | `join-by-input` | Transform multi-line to single-line by with specified separator character |
|  | `join-by-input-with-keeping-space` | Join lines without padding space between each line |
|  | `split-string` | Split single-line into multi-line by splitting specified separator chars |
|  | `split-string-with-keeping-splitter` | Split single-line into multi-line by splitting specified separator chars |
| `!i` <code>g,</code> | `split-arguments` |  |
|  | `split-arguments-with-remove-separator` |  |
|  | `split-arguments-of-inner-any-pair` |  |
| `!i` <code>gr</code> | `reverse` |  |
|  | `reverse-inner-any-pair` |  |
|  | `rotate` |  |
|  | `rotate-backwards` |  |
|  | `rotate-arguments-of-inner-pair` |  |
|  | `rotate-arguments-backwards-of-inner-pair` |  |
| `!i` <code>gs</code> | `sort` | Sort alphabetically |
|  | `sort-case-insensitively` | Sort alphabetically with case insensitively |
|  | `sort-by-number` | Sort numerically |

## Motion

| Keymap | Command | Description |
|:-------|:--------|:------------|
| `!i` <code>h</code><br/>`!i` <code>←</code> | `move-left` |  |
| `!i` <code>l</code><br/>`!i` <code>SPC</code><br/>`!i` <code>→</code> | `move-right` |  |
| `!i` <code>k</code><br/>`!i` <code>↑</code> | `move-up` |  |
|  | `move-up-wrap` |  |
| `!i` <code>j</code><br/>`!i` <code>↓</code> | `move-down` |  |
|  | `move-down-wrap` |  |
| `!i` <code>gk</code> | `move-up-screen` |  |
| `!i` <code>gj</code> | `move-down-screen` |  |
| `!i` <code>\[</code> | `move-up-to-edge` | Move cursor up to **edge** char at same-column |
| `!i` <code>\]</code> | `move-down-to-edge` | Move cursor down to **edge** char at same-column |
| `!i` <code>w</code> | `move-to-next-word` |  |
| `!i` <code>b</code> | `move-to-previous-word` |  |
| `!i` <code>e</code> | `move-to-end-of-word` |  |
| `!i` <code>ge</code> | `move-to-previous-end-of-word` |  |
| `!i` <code>W</code> | `move-to-next-whole-word` |  |
| `!i` <code>B</code> | `move-to-previous-whole-word` |  |
| `!i` <code>E</code> | `move-to-end-of-whole-word` |  |
| `!i` <code>gE</code> | `move-to-previous-end-of-whole-word` |  |
|  | `move-to-next-alphanumeric-word` | Move to next alphanumeric(`/w+/`) word |
|  | `move-to-previous-alphanumeric-word` | Move to previous alphanumeric(`/w+/`) word |
|  | `move-to-end-of-alphanumeric-word` | Move to end of alphanumeric(`/w+/`) word |
|  | `move-to-next-smart-word` | Move to next smart word (`/[w-]+/`) word |
|  | `move-to-previous-smart-word` | Move to previous smart word (`/[w-]+/`) word |
|  | `move-to-end-of-smart-word` | Move to end of smart word (`/[w-]+/`) word |
|  | `move-to-next-subword` |  |
|  | `move-to-previous-subword` |  |
|  | `move-to-end-of-subword` |  |
| `!i` <code>\)</code> | `move-to-next-sentence` |  |
| `!i` <code>\(</code> | `move-to-previous-sentence` |  |
|  | `move-to-next-sentence-skip-blank-row` |  |
|  | `move-to-previous-sentence-skip-blank-row` |  |
| `!i` <code>\}</code> | `move-to-next-paragraph` |  |
| `!i` <code>\{</code> | `move-to-previous-paragraph` |  |
| `!i` <code>0</code><br/>`!i` <code>numpad0</code><br/>`!i` <code>home</code> | `move-to-beginning-of-line` |  |
| `!i` <code>&#124;</code> | `move-to-column` |  |
| `!i` <code>$</code><br/>`!i` <code>end</code><br/>`o` <code>A</code> | `move-to-last-character-of-line` |  |
| `!i` <code>g\_</code> | `move-to-last-nonblank-character-of-line-and-down` |  |
| `!i` <code>^</code><br/>`o` <code>I</code> | `move-to-first-character-of-line` |  |
| `!i` <code>\-</code> | `move-to-first-character-of-line-up` |  |
| `!i` <code>\+</code><br/>`!i` <code>⏎</code> | `move-to-first-character-of-line-down` |  |
| `!i` <code>\_</code> | `move-to-first-character-of-line-and-down` |  |
| `!i` <code>gg</code> | `move-to-first-line` |  |
| `!i` <code>G</code> | `move-to-last-line` |  |
| `#!i` <code>%</code> | `move-to-line-by-percent` |  |
| `!i` <code>H</code> | `move-to-top-of-screen` |  |
| `!i` <code>M</code> | `move-to-middle-of-screen` |  |
| `!i` <code>L</code> | `move-to-bottom-of-screen` |  |
| `!i` <code>⌃f</code> | `scroll-full-screen-down` |  |
| `!i` <code>⌃b</code> | `scroll-full-screen-up` |  |
| `!i` <code>⌃d</code> | `scroll-half-screen-down` |  |
| `!i` <code>⌃u</code> | `scroll-half-screen-up` |  |
| `!i` <code>f</code> | `find` |  |
| `!i` <code>F</code> | `find-backwards` |  |
| `!i` <code>t</code> | `till` |  |
| `!i` <code>T</code> | `till-backwards` |  |
| `!i` <code>\`</code> | `move-to-mark` |  |
| `!i` <code>'</code> | `move-to-mark-line` |  |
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
| `.has-occurrence!i` <code>tab</code> | `move-to-next-occurrence` |  |
| `.has-occurrence!i` <code>tab</code> | `move-to-previous-occurrence` |  |
| `!i` <code>%</code> | `move-to-pair` |  |
| `!i` <code>/</code> | `search` |  |
| `!i` <code>?</code> | `search-backwards` |  |
| `!i` <code>\*</code> | `search-current-word` |  |
| `!i` <code>\#</code> | `search-current-word-backwards` |  |

## TextObject

| Keymap | Command | Description |
|:-------|:--------|:------------|
| `o,v` <code>aw</code> | `a-word` |  |
| `o,v` <code>iw</code> | `inner-word` |  |
| `o,v` <code>aW</code> | `a-whole-word` |  |
| `o` <code>C</code><br/>`o,v` <code>iW</code> | `inner-whole-word` |  |
|  | `a-smart-word` |  |
| `o` <code>c</code> | `inner-smart-word` |  |
| `o,v` <code>ad</code> | `a-subword` |  |
| `o` <code>d</code><br/>`o,v` <code>id</code> | `inner-subword` |  |
| `o,v` <code>as</code> | `a-any-pair` |  |
| `o,v` <code>is</code> | `inner-any-pair` |  |
|  | `a-any-pair-allow-forwarding` |  |
|  | `inner-any-pair-allow-forwarding` |  |
| `o,v` <code>aq</code> | `a-any-quote` |  |
| `o,v` <code>iq</code> | `inner-any-quote` |  |
| `o,v` <code>a"</code> | `a-double-quote` |  |
| `o,v` <code>i"</code> | `inner-double-quote` |  |
| `o,v` <code>a'</code> | `a-single-quote` |  |
| `o,v` <code>i'</code> | `inner-single-quote` |  |
| `o,v` <code>a\`</code> | `a-back-tick` |  |
| `o,v` <code>i\`</code> | `inner-back-tick` |  |
| `o,v` <code>a\{</code><br/>`o,v` <code>a\}</code><br/>`o,v` <code>aB</code> | `a-curly-bracket` |  |
| `o,v` <code>i\{</code><br/>`o,v` <code>i\}</code><br/>`o,v` <code>iB</code> | `inner-curly-bracket` |  |
|  | `a-curly-bracket-allow-forwarding` |  |
|  | `inner-curly-bracket-allow-forwarding` |  |
| `o,v` <code>a\[</code><br/>`o,v` <code>a\]</code> | `a-square-bracket` |  |
| `o,v` <code>i\[</code><br/>`o,v` <code>i\]</code> | `inner-square-bracket` |  |
|  | `a-square-bracket-allow-forwarding` |  |
|  | `inner-square-bracket-allow-forwarding` |  |
| `o,v` <code>a\(</code><br/>`o,v` <code>a\)</code><br/>`o,v` <code>ab</code> | `a-parenthesis` |  |
| `o,v` <code>i\(</code><br/>`o,v` <code>i\)</code><br/>`o,v` <code>ib</code> | `inner-parenthesis` |  |
|  | `a-parenthesis-allow-forwarding` |  |
|  | `inner-parenthesis-allow-forwarding` |  |
| `o,v` <code>a<</code><br/>`o,v` <code>a></code> | `a-angle-bracket` |  |
| `o,v` <code>i<</code><br/>`o,v` <code>i></code> | `inner-angle-bracket` |  |
|  | `a-angle-bracket-allow-forwarding` |  |
|  | `inner-angle-bracket-allow-forwarding` |  |
| `o,v` <code>at</code> | `a-tag` |  |
| `o,v` <code>it</code> | `inner-tag` |  |
| `o,v` <code>ap</code> | `a-paragraph` |  |
| `o` <code>p</code><br/>`o.has-occurrence` <code>p</code><br/>`o.has-occurrence` <code>P</code><br/>`o,v` <code>ip</code> | `inner-paragraph` |  |
| `o,v` <code>ai</code> | `a-indentation` |  |
| `o,v` <code>ii</code> | `inner-indentation` |  |
| `o,v` <code>a/</code> | `a-comment` |  |
| `o,v` <code>i/</code> | `inner-comment` |  |
|  | `a-comment-or-paragraph` |  |
|  | `inner-comment-or-paragraph` |  |
| `o` <code>z</code><br/>`o.has-occurrence` <code>z</code><br/>`o,v` <code>az</code> | `a-fold` |  |
| `o,v` <code>iz</code> | `inner-fold` |  |
| `o.has-occurrence` <code>f</code><br/>`o.has-occurrence` <code>F</code><br/>`o,v` <code>af</code> | `a-function` |  |
| `o,v` <code>if</code> | `inner-function` |  |
| `o,v` <code>a,</code> | `a-arguments` |  |
| `o` <code>,</code><br/>`o,v` <code>i,</code> | `inner-arguments` |  |
| `o,v` <code>al</code> | `a-current-line` |  |
| `o.has-occurrence` <code>l</code><br/>`o,v` <code>il</code> | `inner-current-line` |  |
| `o,v` <code>ae</code> | `a-entire` |  |
| `o,v` <code>ie</code><br/>`o,v` <code>⌘a</code> | `inner-entire` |  |
| `o,v` <code>ac</code> | `a-latest-change` |  |
| `o,v` <code>ic</code> | `inner-latest-change` |  |
| `!i` <code>gn</code> | `search-match-forward` |  |
| `!i` <code>gN</code> | `search-match-backward` |  |
| `o,v` <code>gv</code> | `previous-selection` |  |
| `o.has-occurrence` <code>r</code><br/>`o,v` <code>ar</code> | `a-persistent-selection` |  |
| `o,v` <code>ir</code> | `inner-persistent-selection` |  |
| `o,v` <code>av</code> | `a-visible-area` |  |
| `o.has-occurrence` <code>v</code><br/>`o,v` <code>iv</code> | `inner-visible-area` |  |

## MiscCommand

| Keymap | Command | Description |
|:-------|:--------|:------------|
| `!i` <code>m</code> | `mark` |  |
| `v` <code>o</code><br/>`vB` <code>O</code> | `reverse-selections` |  |
| `vB` <code>o</code> | `blockwise-other-end` |  |
| `n` <code>u</code> | `undo` |  |
| `n` <code>⌃r</code> | `redo` |  |
| `!i!o` <code>zc</code> | `fold-current-row` |  |
| `!i!o` <code>zo</code> | `unfold-current-row` |  |
| `!i!o` <code>za</code> | `toggle-fold` |  |
| `!i!o` <code>zC</code> | `fold-current-row-recursively` |  |
| `!i!o` <code>zO</code> | `unfold-current-row-recursively` |  |
| `!i!o` <code>zA</code> | `toggle-fold-recursively` |  |
| `!i!o` <code>zR</code> | `unfold-all` |  |
| `!i!o` <code>zM</code> | `fold-all` |  |
| `!i!o` <code>zr</code> | `unfold-next-indent-level` |  |
| `!i!o` <code>zm</code> | `fold-next-indent-level` |  |
| `iR` <code>⌃h</code><br/>`iR` <code>BS</code> | `replace-mode-backspace` |  |
| `!i` <code>⌃e</code> | `scroll-down` |  |
| `!i` <code>⌃y</code> | `scroll-up` |  |
| `!i!o` <code>z⏎</code> | `scroll-cursor-to-top` |  |
| `!i!o` <code>zt</code> | `scroll-cursor-to-top-leave` |  |
| `!i!o` <code>z\-</code> | `scroll-cursor-to-bottom` |  |
| `!i!o` <code>zb</code> | `scroll-cursor-to-bottom-leave` |  |
| `!i!o` <code>z\.</code> | `scroll-cursor-to-middle` |  |
| `!i!o` <code>zz</code> | `scroll-cursor-to-middle-leave` |  |
| `!i!o` <code>zs</code> | `scroll-cursor-to-left` |  |
| `!i!o` <code>ze</code> | `scroll-cursor-to-right` |  |
| `i` <code>⌃o</code> | `activate-normal-mode-once` |  |
| `i` <code>⌃r</code> | `insert-register` |  |
|  | `insert-last-inserted` | Insert text inserted in latest insert-mode.<br/>Equivalent to *i_CTRL-A* of pure Vim |
| `i` <code>⌃y</code> | `copy-from-line-above` | Insert character of same-column of above line.<br/>Equivalent to *i_CTRL-Y* of pure Vim |
|  | `copy-from-line-below` | Insert character of same-column of above line.<br/>Equivalent to *i_CTRL-E* of pure Vim |
| `!i` <code>gt</code> | `next-tab` |  |
| `!i` <code>gT</code> | `previous-tab` |  |

<!-- TOC START min:1 max:3 link:true update:true -->
  - [Keymap selector abbreviations](#keymap-selector-abbreviations)
  - [operator](#operator)
  - [motion](#motion)
  - [text-object](#text-object)
  - [misc-command](#misc-command)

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
| `%`    | `.has-persistent-selection`  | when persistent-selection exists    |

## operator

| Keymap | Command | Description |
|:-------|:--------|:------------|
|  | `select` |  |
| `n` <code>gc</code> | `select-latest-change` |  |
| `n` <code>gv</code> | `select-previous-selection` |  |
| `%!i` <code>⌃⌘g</code> | `select-persistent-selection` |  |
| `!i` <code>g⌘d</code><br/>`v.is-narrowed` <code>⌘d</code> | `select-occurrence` |  |
| `v` <code>⏎</code> | `create-persistent-selection` |  |
|  | `toggle-persistent-selection` |  |
| `!i` <code>go</code> | `toggle-preset-occurrence` |  |
| `!i` <code>gO</code> | `toggle-preset-subword-occurrence` |  |
| `!i` <code>g\.</code> | `add-preset-occurrence-from-last-occurrence-pattern` |  |
| `!i` <code>d</code><br/>`o.delete-pending` <code>d</code> | `delete` |  |
| `!i` <code>x</code><br/>`n` <code>x</code> | `delete-right` |  |
| `n` <code>X</code> | `delete-left` |  |
| `!i` <code>D</code><br/>`vB` <code>D</code> | `delete-to-last-character-of-line` |  |
| `v` <code>D</code> | `delete-line` |  |
| `!i` <code>y</code> | `yank` |  |
| `!i` <code>Y</code><br/>`v` <code>Y</code> | `yank-line` |  |
|  | `yank-to-last-character-of-line` |  |
|  | `yank-diff-hunk` |  |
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
|  | `resolve-git-conflict` |  |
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
|  | `insert-at-head-of-target` |  |
|  | `insert-at-start-of-occurrence` |  |
|  | `insert-at-end-of-occurrence` |  |
|  | `insert-at-head-of-occurrence` |  |
|  | `insert-at-start-of-subword-occurrence` |  |
|  | `insert-at-end-of-subword-occurrence` |  |
|  | `insert-at-head-of-subword-occurrence` |  |
|  | `insert-at-start-of-smart-word` |  |
|  | `insert-at-end-of-smart-word` |  |
|  | `insert-at-previous-fold-start` |  |
|  | `insert-at-next-fold-start` |  |
| `!i` <code>c</code><br/>`o.change-pending` <code>c</code> | `change` |  |
| `v.is-narrowed` <code>⌃⌘c</code> | `change-occurrence` |  |
|  | `change-subword-occurrence` |  |
| `!i` <code>s</code><br/>`n` <code>s</code> | `substitute` |  |
| `!i` <code>S</code> | `substitute-line` |  |
| `v` <code>C</code> | `change-line` |  |
| `!i` <code>C</code><br/>`vB` <code>C</code> | `change-to-last-character-of-line` |  |
|  | `no-case` |  |
|  | `dot-case` |  |
|  | `swap-case` |  |
|  | `path-case` |  |
| `!i` <code>gU</code><br/>`o,v` <code>U</code> | `upper-case` |  |
| `!i` <code>gu</code><br/>`o,v` <code>u</code> | `lower-case` |  |
| `!i` <code>gC</code> | `camel-case` |  |
|  | `snake-case` |  |
|  | `title-case` |  |
|  | `param-case` |  |
|  | `header-case` |  |
|  | `pascal-case` |  |
|  | `constant-case` |  |
|  | `sentence-case` |  |
|  | `upper-case-first` |  |
|  | `lower-case-first` |  |
| `!i` <code>g\-</code> | `dash-case` |  |
| `!i` <code>g~</code><br/>`!i` <code>g⌥graph ~</code><br/>`o,v` <code>~</code> | `toggle-case` |  |
| `!i` <code>~</code> | `toggle-case-and-move-right` |  |
| `!i` <code>r</code> | `replace` |  |
| `n` <code>r</code> | `replace-character` |  |
|  | `split-by-character` |  |
|  | `encode-uri-component` |  |
|  | `decode-uri-component` |  |
| `!i` <code>g&#124;</code><br/>`!i` <code>g⌥graph &#124;</code> | `trim-string` |  |
| `!i` <code>gSPC</code> | `compact-spaces` |  |
|  | `align-occurrence` |  |
|  | `align-occurrence-by-pad-left` |  |
|  | `align-occurrence-by-pad-right` |  |
|  | `remove-leading-white-spaces` |  |
|  | `convert-to-soft-tab` |  |
|  | `convert-to-hard-tab` |  |
| `.platform-darwin !i` <code>⌃s</code> | `transform-string-by-select-list` |  |
|  | `transform-word-by-select-list` |  |
|  | `transform-smart-word-by-select-list` |  |
|  | `replace-with-register` |  |
|  | `replace-occurrence-with-register` |  |
|  | `swap-with-register` |  |
| `!i` <code>></code> | `indent` |  |
| `!i` <code><</code> | `outdent` |  |
| `!i` <code>=</code> | `auto-indent` |  |
| `!i` <code>g/</code> | `toggle-line-comments` |  |
| `!i` <code>gq</code><br/>`o.reflow-pending` <code>q</code> | `reflow` |  |
| `!i` <code>gw</code><br/>`o.reflow-with-stay-pending` <code>w</code> | `reflow-with-stay` |  |
|  | `surround` |  |
|  | `surround-word` |  |
|  | `surround-smart-word` |  |
|  | `map-surround` |  |
|  | `delete-surround` |  |
|  | `delete-surround-any-pair` |  |
|  | `delete-surround-any-pair-allow-forwarding` |  |
|  | `change-surround` |  |
|  | `change-surround-any-pair` |  |
|  | `change-surround-any-pair-allow-forwarding` |  |
|  | `join-target` |  |
| `!i` <code>J</code> | `join` |  |
| `!i` <code>gJ</code> | `join-with-keeping-space` |  |
|  | `join-by-input` |  |
|  | `join-by-input-with-keeping-space` |  |
|  | `split-string` |  |
|  | `split-string-with-keeping-splitter` |  |
| `!i` <code>g,</code> | `split-arguments` |  |
|  | `split-arguments-with-remove-separator` |  |
|  | `split-arguments-of-inner-any-pair` |  |
| `!i` <code>gr</code> | `reverse` |  |
|  | `reverse-inner-any-pair` |  |
|  | `rotate` |  |
|  | `rotate-backwards` |  |
|  | `rotate-arguments-of-inner-pair` |  |
|  | `rotate-arguments-backwards-of-inner-pair` |  |
| `!i` <code>gs</code> | `sort` |  |
|  | `sort-case-insensitively` |  |
|  | `sort-by-number` |  |
|  | `numbering-lines` |  |
|  | `duplicate-with-comment-out-original` |  |

## motion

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
| `!i` <code>\[</code> | `move-up-to-edge` |  |
| `!i` <code>\]</code> | `move-down-to-edge` |  |
| `!i` <code>w</code> | `move-to-next-word` |  |
| `!i` <code>W</code> | `move-to-next-whole-word` |  |
|  | `move-to-next-alphanumeric-word` |  |
|  | `move-to-next-smart-word` |  |
|  | `move-to-next-subword` |  |
| `!i` <code>b</code> | `move-to-previous-word` |  |
| `!i` <code>B</code> | `move-to-previous-whole-word` |  |
|  | `move-to-previous-alphanumeric-word` |  |
|  | `move-to-previous-smart-word` |  |
|  | `move-to-previous-subword` |  |
| `!i` <code>e</code> | `move-to-end-of-word` |  |
| `!i` <code>E</code> | `move-to-end-of-whole-word` |  |
|  | `move-to-end-of-alphanumeric-word` |  |
|  | `move-to-end-of-smart-word` |  |
|  | `move-to-end-of-subword` |  |
| `!i` <code>ge</code> | `move-to-previous-end-of-word` |  |
| `!i` <code>gE</code> | `move-to-previous-end-of-whole-word` |  |
| `!i` <code>\)</code> | `move-to-next-sentence` |  |
| `!i` <code>\(</code> | `move-to-previous-sentence` |  |
|  | `move-to-next-sentence-skip-blank-row` |  |
|  | `move-to-previous-sentence-skip-blank-row` |  |
| `!i` <code>\}</code> | `move-to-next-paragraph` |  |
| `!i` <code>\{</code> | `move-to-previous-paragraph` |  |
|  | `move-to-next-diff-hunk` |  |
|  | `move-to-previous-diff-hunk` |  |
| `!i` <code>0</code><br/>`!i` <code>numpad0</code><br/>`!i` <code>home</code> | `move-to-beginning-of-line` |  |
| `!i` <code>&#124;</code> | `move-to-column` |  |
| `!i` <code>$</code><br/>`!i` <code>end</code><br/>`o` <code>A</code> | `move-to-last-character-of-line` |  |
| `!i` <code>g\_</code> | `move-to-last-nonblank-character-of-line-and-down` |  |
| `!i` <code>^</code><br/>`o` <code>I</code> | `move-to-first-character-of-line` |  |
| `!i` <code>\-</code> | `move-to-first-character-of-line-up` |  |
| `!i` <code>\+</code><br/>`!i` <code>⏎</code> | `move-to-first-character-of-line-down` |  |
| `!i` <code>\_</code> | `move-to-first-character-of-line-and-down` |  |
| `!i` <code>g0</code> | `move-to-beginning-of-screen-line` |  |
| `!i` <code>g^</code> | `move-to-first-character-of-screen-line` |  |
| `!i` <code>g$</code><br/>`!i` <code>g⌥graph $</code> | `move-to-last-character-of-screen-line` |  |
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
| `!i` <code>g⌃d</code> | `scroll-quarter-screen-down` |  |
| `!i` <code>g⌃u</code> | `scroll-quarter-screen-up` |  |
| `!i` <code>f</code> | `find` |  |
| `!i` <code>F</code> | `find-backwards` |  |
| `!i` <code>t</code> | `till` |  |
| `!i` <code>T</code> | `till-backwards` |  |
| `!i` <code>\`</code> | `move-to-mark` |  |
| `!i` <code>'</code> | `move-to-mark-line` |  |
|  | `move-to-previous-fold-start` |  |
|  | `move-to-next-fold-start` |  |
|  | `move-to-previous-fold-start-with-same-indent` |  |
|  | `move-to-next-fold-start-with-same-indent` |  |
|  | `move-to-previous-fold-end-with-same-indent` |  |
|  | `move-to-next-fold-end-with-same-indent` |  |
|  | `move-to-previous-fold-end` |  |
|  | `move-to-next-fold-end` |  |
|  | `move-to-previous-function` |  |
|  | `move-to-next-function` |  |
|  | `move-to-previous-function-and-redraw-cursor-line-at-upper-middle` |  |
|  | `move-to-next-function-and-redraw-cursor-line-at-upper-middle` |  |
| `.has-occurrence!i` <code>tab</code> | `move-to-next-occurrence` |  |
| `.has-occurrence!i` <code>tab</code> | `move-to-previous-occurrence` |  |
| `!i` <code>%</code> | `move-to-pair` |  |
| `!i` <code>/</code> | `search` |  |
| `!i` <code>?</code> | `search-backwards` |  |
| `!i` <code>\*</code> | `search-current-word` |  |
| `!i` <code>\#</code> | `search-current-word-backwards` |  |

## text-object

| Keymap | Command | Description |
|:-------|:--------|:------------|
| `!i` <code>gn</code> | `search-match-forward` |  |
| `!i` <code>gN</code> | `search-match-backward` |  |
| `o,v` <code>gv</code> | `previous-selection` |  |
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
| `o,v` <code>a\{</code><br/>`o,v` <code>a⌥graph \{</code><br/>`o,v` <code>a\}</code><br/>`o,v` <code>a⌥graph \}</code><br/>`o,v` <code>aB</code> | `a-curly-bracket` |  |
| `o,v` <code>i\{</code><br/>`o,v` <code>i⌥graph \{</code><br/>`o,v` <code>i\}</code><br/>`o,v` <code>i⌥graph \}</code><br/>`o,v` <code>iB</code> | `inner-curly-bracket` |  |
|  | `a-curly-bracket-allow-forwarding` |  |
|  | `inner-curly-bracket-allow-forwarding` |  |
| `o,v` <code>a\[</code><br/>`o,v` <code>a⌥graph \[</code><br/>`o,v` <code>a\]</code><br/>`o,v` <code>a⌥graph \]</code> | `a-square-bracket` |  |
| `o,v` <code>i\[</code><br/>`o,v` <code>i⌥graph \[</code><br/>`o,v` <code>i\]</code><br/>`o,v` <code>i⌥graph \]</code> | `inner-square-bracket` |  |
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
| `o,v` <code>a\*</code> | `a-block-comment` |  |
| `o,v` <code>i\*</code> | `inner-block-comment` |  |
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
| `.platform-win32,o` <code>⌃a</code><br/>`.platform-linux,o` <code>⌃a</code><br/>`o,v` <code>ie</code><br/>`o,v` <code>⌘a</code> | `inner-entire` |  |
| `o,v` <code>ac</code> | `a-latest-change` |  |
| `o,v` <code>ic</code> | `inner-latest-change` |  |
| `o.has-occurrence` <code>r</code><br/>`o,v` <code>ar</code> | `a-persistent-selection` |  |
| `o,v` <code>ir</code> | `inner-persistent-selection` |  |
| `o,v` <code>av</code> | `a-visible-area` |  |
| `o,v` <code>iv</code> | `inner-visible-area` |  |
|  | `a-diff-hunk` |  |
|  | `inner-diff-hunk` |  |

## misc-command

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
| `!i` <code>⌃e</code> | `mini-scroll-down` |  |
| `!i` <code>⌃y</code> | `mini-scroll-up` |  |
| `!i!o` <code>zt</code> | `redraw-cursor-line-at-top` |  |
| `!i!o` <code>z⏎</code> | `redraw-cursor-line-at-top-and-move-to-first-character-of-line` |  |
| `!i!o` <code>zu</code> | `redraw-cursor-line-at-upper-middle` |  |
| `!i!o` <code>zSPC</code> | `redraw-cursor-line-at-upper-middle-and-move-to-first-character-of-line` |  |
| `!i!o` <code>zz</code> | `redraw-cursor-line-at-middle` |  |
| `!i!o` <code>z\.</code> | `redraw-cursor-line-at-middle-and-move-to-first-character-of-line` |  |
| `!i!o` <code>zb</code> | `redraw-cursor-line-at-bottom` |  |
| `!i!o` <code>z\-</code> | `redraw-cursor-line-at-bottom-and-move-to-first-character-of-line` |  |
| `!i!o` <code>zs</code> | `scroll-cursor-to-left` |  |
| `!i!o` <code>ze</code> | `scroll-cursor-to-right` |  |
| `i` <code>⌃o</code> | `activate-normal-mode-once` |  |
|  | `toggle-replace-mode` |  |
| `i` <code>⌃r</code> | `insert-register` |  |
|  | `insert-last-inserted` |  |
| `i` <code>⌃y</code> | `copy-from-line-above` |  |
|  | `copy-from-line-below` |  |
| `!i` <code>gt</code> | `next-tab` |  |
| `!i` <code>gT</code> | `previous-tab` |  |

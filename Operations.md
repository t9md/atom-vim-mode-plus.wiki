vim-mode-plus version: 0.14.0  
*generated at 2016-01-07T17:22:54.692Z*

- [Base](#base)
  - [InsertMode](#insertmode--base)
    - [CopyFromLineAbove](#copyfromlineabove--insertmode)
      - [CopyFromLineBelow](#copyfromlinebelow--copyfromlineabove)
    - [InsertLastInserted](#insertlastinserted--insertmode)
    - [InsertRegister](#insertregister--insertmode)
  - [Misc](#misc--base)
    - [MaximizePane](#maximizepane--misc)
    - [ReplaceModeBackspace](#replacemodebackspace--misc)
    - [ReverseSelections](#reverseselections--misc)
    - [ToggleFold](#togglefold--misc)
    - [Undo](#undo--misc)
      - [Redo](#redo--undo)
  - [Motion](#motion--base)
    - [CurrentSelection](#currentselection--motion)
    - [Find](#find--motion)
      - [FindBackwards](#findbackwards--find)
      - [RepeatFind](#repeatfind--find)
        - [RepeatFindReverse](#repeatfindreverse--repeatfind)
      - [Till](#till--find)
        - [TillBackwards](#tillbackwards--till)
    - [MoveLeft](#moveleft--motion)
    - [MoveRight](#moveright--motion)
    - [MoveToBeginningOfLine](#movetobeginningofline--motion)
    - [MoveToEndOfWord](#movetoendofword--motion)
      - [MoveToEndOfWholeWord](#movetoendofwholeword--movetoendofword)
    - [MoveToFirstCharacterOfLine](#movetofirstcharacterofline--motion)
      - [MoveToFirstCharacterOfLineDown](#movetofirstcharacteroflinedown--movetofirstcharacterofline)
        - [MoveToFirstCharacterOfLineAndDown](#movetofirstcharacteroflineanddown--movetofirstcharacteroflinedown)
      - [MoveToFirstCharacterOfLineUp](#movetofirstcharacteroflineup--movetofirstcharacterofline)
    - [MoveToFirstLine](#movetofirstline--motion)
      - [MoveToLastLine](#movetolastline--movetofirstline)
      - [MoveToLineByPercent](#movetolinebypercent--movetofirstline)
    - [MoveToLastCharacterOfLine](#movetolastcharacterofline--motion)
    - [MoveToLastNonblankCharacterOfLineAndDown](#movetolastnonblankcharacteroflineanddown--motion)
    - [MoveToMark](#movetomark--motion)
      - [MoveToMarkLine](#movetomarkline--movetomark)
    - [MoveToNextParagraph](#movetonextparagraph--motion)
    - [MoveToNextWord](#movetonextword--motion)
      - [MoveToNextWholeWord](#movetonextwholeword--movetonextword)
    - [MoveToPair](#movetopair--motion)
    - [MoveToPreviousFoldStart](#movetopreviousfoldstart--motion)
      - [MoveToNextFoldStart](#movetonextfoldstart--movetopreviousfoldstart)
      - [MoveToPreviousFoldEnd](#movetopreviousfoldend--movetopreviousfoldstart)
        - [MoveToNextFoldEnd](#movetonextfoldend--movetopreviousfoldend)
      - [MoveToPreviousFoldStartWithSameIndent](#movetopreviousfoldstartwithsameindent--movetopreviousfoldstart)
        - [MoveToNextFoldStartWithSameIndent](#movetonextfoldstartwithsameindent--movetopreviousfoldstartwithsameindent)
    - [MoveToPreviousParagraph](#movetopreviousparagraph--motion)
    - [MoveToPreviousWord](#movetopreviousword--motion)
      - [MoveToPreviousWholeWord](#movetopreviouswholeword--movetopreviousword)
    - [MoveToRelativeLine](#movetorelativeline--motion)
      - [MoveToRelativeLineWithMinimum](#movetorelativelinewithminimum--movetorelativeline)
    - [MoveToTopOfScreen](#movetotopofscreen--motion)
      - [MoveToBottomOfScreen](#movetobottomofscreen--movetotopofscreen)
      - [MoveToMiddleOfScreen](#movetomiddleofscreen--movetotopofscreen)
    - [MoveUp](#moveup--motion)
      - [MoveDown](#movedown--moveup)
    - [MoveUpToNonBlank](#moveuptononblank--motion)
      - [MoveDownToNonBlank](#movedowntononblank--moveuptononblank)
      - [MoveUpToEdge](#moveuptoedge--moveuptononblank)
        - [MoveDownToEdge](#movedowntoedge--moveuptoedge)
    - [ScrollFullScreenDown](#scrollfullscreendown--motion)
      - [ScrollFullScreenUp](#scrollfullscreenup--scrollfullscreendown)
      - [ScrollHalfScreenDown](#scrollhalfscreendown--scrollfullscreendown)
        - [ScrollHalfScreenUp](#scrollhalfscreenup--scrollhalfscreendown)
    - [SearchBase](#searchbase--motion)
      - [RepeatSearch](#repeatsearch--searchbase)
        - [RepeatSearchReverse](#repeatsearchreverse--repeatsearch)
      - [Search](#search--searchbase)
        - [SearchBackwards](#searchbackwards--search)
      - [SearchCurrentWord](#searchcurrentword--searchbase)
        - [SearchCurrentWordBackwards](#searchcurrentwordbackwards--searchcurrentword)
  - [OperationAbortedError](#operationabortederror--base)
  - [Operator](#operator--base)
    - [ActivateInsertMode](#activateinsertmode--operator)
      - [ActivateReplaceMode](#activatereplacemode--activateinsertmode)
      - [Change](#change--activateinsertmode)
        - [ChangeToLastCharacterOfLine](#changetolastcharacterofline--change)
        - [Substitute](#substitute--change)
        - [SubstituteLine](#substituteline--change)
      - [InsertAboveWithNewline](#insertabovewithnewline--activateinsertmode)
        - [InsertBelowWithNewline](#insertbelowwithnewline--insertabovewithnewline)
      - [InsertAfter](#insertafter--activateinsertmode)
      - [InsertAfterEndOfLine](#insertafterendofline--activateinsertmode)
      - [InsertAtBeginningOfLine](#insertatbeginningofline--activateinsertmode)
      - [InsertAtLastInsert](#insertatlastinsert--activateinsertmode)
    - [Delete](#delete--operator)
      - [DeleteLeft](#deleteleft--delete)
      - [DeleteRight](#deleteright--delete)
      - [DeleteToLastCharacterOfLine](#deletetolastcharacterofline--delete)
    - [Increase](#increase--operator)
      - [Decrease](#decrease--increase)
    - [IncrementNumber](#incrementnumber--operator)
      - [DecrementNumber](#decrementnumber--incrementnumber)
    - [Join](#join--operator)
    - [Mark](#mark--operator)
    - [PutBefore](#putbefore--operator)
      - [PutAfter](#putafter--putbefore)
    - [Repeat](#repeat--operator)
    - [Replace](#replace--operator)
    - [Select](#select--operator)
      - [SelectLatestChange](#selectlatestchange--select)
    - [TransformString](#transformstring--operator)
      - [CamelCase](#camelcase--transformstring)
      - [DashCase](#dashcase--transformstring)
      - [Indent](#indent--transformstring)
        - [AutoIndent](#autoindent--indent)
        - [Outdent](#outdent--indent)
      - [JoinWithKeepingSpace](#joinwithkeepingspace--transformstring)
        - [JoinByInput](#joinbyinput--joinwithkeepingspace)
          - [JoinByInputWithKeepingSpace](#joinbyinputwithkeepingspace--joinbyinput)
      - [LowerCase](#lowercase--transformstring)
      - [MoveLineUp](#movelineup--transformstring)
        - [MoveLineDown](#movelinedown--movelineup)
      - [ReplaceWithRegister](#replacewithregister--transformstring)
      - [Reverse](#reverse--transformstring)
      - [SnakeCase](#snakecase--transformstring)
      - [SplitString](#splitstring--transformstring)
      - [Surround](#surround--transformstring)
        - [DeleteSurround](#deletesurround--surround)
          - [ChangeSurround](#changesurround--deletesurround)
            - [ChangeSurroundAnyPair](#changesurroundanypair--changesurround)
          - [DeleteSurroundAnyPair](#deletesurroundanypair--deletesurround)
        - [MapSurround](#mapsurround--surround)
        - [SurroundWord](#surroundword--surround)
      - [ToggleCase](#togglecase--transformstring)
        - [ToggleCaseAndMoveRight](#togglecaseandmoveright--togglecase)
      - [ToggleLineComments](#togglelinecomments--transformstring)
      - [UpperCase](#uppercase--transformstring)
    - [Yank](#yank--operator)
      - [YankLine](#yankline--yank)
  - [OperatorError](#operatorerror--base)
  - [Scroll](#scroll--base)
    - [ScrollCursor](#scrollcursor--scroll)
      - [ScrollCursorToBottom](#scrollcursortobottom--scrollcursor)
        - [ScrollCursorToBottomLeave](#scrollcursortobottomleave--scrollcursortobottom)
      - [ScrollCursorToMiddle](#scrollcursortomiddle--scrollcursor)
        - [ScrollCursorToMiddleLeave](#scrollcursortomiddleleave--scrollcursortomiddle)
      - [ScrollCursorToTop](#scrollcursortotop--scrollcursor)
        - [ScrollCursorToTopLeave](#scrollcursortotopleave--scrollcursortotop)
    - [ScrollCursorToLeft](#scrollcursortoleft--scroll)
      - [ScrollCursorToRight](#scrollcursortoright--scrollcursortoleft)
    - [ScrollDown](#scrolldown--scroll)
      - [ScrollUp](#scrollup--scrolldown)
  - [TextObject](#textobject--base)
    - [CurrentLine](#currentline--textobject)
      - [ACurrentLine](#acurrentline--currentline)
      - [InnerCurrentLine](#innercurrentline--currentline)
    - [Entire](#entire--textobject)
      - [AEntire](#aentire--entire)
      - [InnerEntire](#innerentire--entire)
    - [Fold](#fold--textobject)
      - [AFold](#afold--fold)
      - [Function](#function--fold)
        - [AFunction](#afunction--function)
        - [InnerFunction](#innerfunction--function)
      - [InnerFold](#innerfold--fold)
    - [LatestChange](#latestchange--textobject)
      - [ALatestChange](#alatestchange--latestchange)
      - [InnerLatestChange](#innerlatestchange--latestchange)
    - [Pair](#pair--textobject)
      - [AngleBracket](#anglebracket--pair)
        - [AAngleBracket](#aanglebracket--anglebracket)
        - [InnerAngleBracket](#inneranglebracket--anglebracket)
      - [AnyPair](#anypair--pair)
        - [AAnyPair](#aanypair--anypair)
        - [AnyQuote](#anyquote--anypair)
          - [AAnyQuote](#aanyquote--anyquote)
          - [InnerAnyQuote](#inneranyquote--anyquote)
        - [InnerAnyPair](#inneranypair--anypair)
      - [BackTick](#backtick--pair)
        - [ABackTick](#abacktick--backtick)
        - [InnerBackTick](#innerbacktick--backtick)
      - [CurlyBracket](#curlybracket--pair)
        - [ACurlyBracket](#acurlybracket--curlybracket)
        - [InnerCurlyBracket](#innercurlybracket--curlybracket)
      - [DoubleQuote](#doublequote--pair)
        - [ADoubleQuote](#adoublequote--doublequote)
        - [InnerDoubleQuote](#innerdoublequote--doublequote)
      - [Parenthesis](#parenthesis--pair)
        - [AParenthesis](#aparenthesis--parenthesis)
        - [InnerParenthesis](#innerparenthesis--parenthesis)
      - [SingleQuote](#singlequote--pair)
        - [ASingleQuote](#asinglequote--singlequote)
        - [InnerSingleQuote](#innersinglequote--singlequote)
      - [SquareBracket](#squarebracket--pair)
        - [ASquareBracket](#asquarebracket--squarebracket)
        - [InnerSquareBracket](#innersquarebracket--squarebracket)
      - [Tag](#tag--pair)
        - [ATag](#atag--tag)
        - [InnerTag](#innertag--tag)
    - [Paragraph](#paragraph--textobject)
      - [AParagraph](#aparagraph--paragraph)
      - [Comment](#comment--paragraph)
        - [AComment](#acomment--comment)
        - [InnerComment](#innercomment--comment)
      - [Indentation](#indentation--paragraph)
        - [AIndentation](#aindentation--indentation)
        - [InnerIndentation](#innerindentation--indentation)
      - [InnerParagraph](#innerparagraph--paragraph)
    - [Word](#word--textobject)
      - [AWord](#aword--word)
      - [InnerWord](#innerword--word)
      - [WholeWord](#wholeword--word)
        - [AWholeWord](#awholeword--wholeword)
        - [InnerWholeWord](#innerwholeword--wholeword)
  - [VisualBlockwise](#visualblockwise--base)
    - [BlockwiseDeleteToLastCharacterOfLine](#blockwisedeletetolastcharacterofline--visualblockwise)
      - [BlockwiseChangeToLastCharacterOfLine](#blockwisechangetolastcharacterofline--blockwisedeletetolastcharacterofline)
    - [BlockwiseInsertAtBeginningOfLine](#blockwiseinsertatbeginningofline--visualblockwise)
      - [BlockwiseInsertAfterEndOfLine](#blockwiseinsertafterendofline--blockwiseinsertatbeginningofline)
    - [BlockwiseMoveDown](#blockwisemovedown--visualblockwise)
      - [BlockwiseMoveUp](#blockwisemoveup--blockwisemovedown)
    - [BlockwiseOtherEnd](#blockwiseotherend--visualblockwise)
    - [BlockwiseRestoreCharacterwise](#blockwiserestorecharacterwise--visualblockwise)
    - [BlockwiseSelect](#blockwiseselect--visualblockwise)

## Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::recordable: ```false```
- ::repeated: ```false```
- ::defaultCount: ```1```
- ::requireInput: ```false```
- ::requireTarget: ```false```
- ::operator: ```null```
- ::asTarget: ```false```
- ::onDidChangeInput`()`
- ::onDidConfirmInput`()`
- ::onDidCancelInput`()`
- ::onDidUnfocusInput`()`
- ::onDidCommandInput`()`
- ::onDidChangeSearch`()`
- ::onDidConfirmSearch`()`
- ::onDidCancelSearch`()`
- ::onDidUnfocusSearch`()`
- ::onDidCommandSearch`()`
- ::onWillSelect`()`
- ::onDidSelect`()`
- ::onDidSetTarget`()`
- ::onDidOperationFinish`()`
- ::subscribe`()`
- ::isMode`()`
- ::isComplete`()`
- ::isRecordable`()`
- ::isRepeated`()`
- ::setRepeated`()`
- ::isAsOperatorTarget`()`
- ::abort`()`
- ::getCount`()`
- ::isDefaultCount`()`
- ::isCountSpecified`()`
- ::activateMode`(mode, submode)`
- ::addHover`(text, _arg)`
- ::new`(klassName, properties)`
- ::focusInput`(options)`
- ::instanceof`(klassName)`
- ::directInstanceof`(klassName)`
- ::emitWillSelect`()`
- ::emitDidSelect`()`
- ::emitDidSetTarget`(operator)`

### InsertMode < Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::constructor`()`: `super`: **Overridden**

### CopyFromLineAbove < InsertMode
- command: `vim-mode-plus:copy-from-line-above`
  - keymaps
    - `atom-text-editor.vim-mode-plus.insert-mode`: <kbd>ctrl-y</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::rowTranslation: ```-1```
- ::getTextInScreenRange`(range)`
- ::execute`()`

### CopyFromLineBelow < CopyFromLineAbove
- command: `vim-mode-plus:copy-from-line-below`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::rowTranslation: ```1```: **Overridden**

### InsertLastInserted < InsertMode
- command: `vim-mode-plus:insert-last-inserted`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`

### InsertRegister < InsertMode
- command: `vim-mode-plus:insert-register`
  - keymaps
    - `atom-text-editor.vim-mode-plus.insert-mode`: <kbd>ctrl-r</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: '"', emoji: '"' }```
- ::requireInput: ```true```: **Overridden**
- ::initialize`()`
- ::execute`()`

### Misc < Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::constructor`()`: `super`: **Overridden**

### MaximizePane < Misc
- command: `vim-mode-plus:maximize-pane`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`

### ReplaceModeBackspace < Misc
- command: `vim-mode-plus:replace-mode-backspace`
  - keymaps
    - `atom-text-editor.vim-mode-plus.insert-mode.replace`: <kbd>ctrl-h</kbd>
    - `atom-text-editor.vim-mode-plus.insert-mode.replace`: <kbd>backspace</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`

### ReverseSelections < Misc
- command: `vim-mode-plus:reverse-selections`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>o</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>O</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`

### ToggleFold < Misc
- command: `vim-mode-plus:toggle-fold`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>z a</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`

### Undo < Misc
- command: `vim-mode-plus:undo`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>u</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::flash`(ranges, klass, timeout)`
- ::saveRangeAsMarker`(markers, range)`
- ::trimEndOfLineRange`(range)`
- ::mapToChangedRanges`(list, fn)`
- ::mutateWithTrackingChanges`(fn)`
- ::execute`()`
- ::mutate`()`

### Redo < Undo
- command: `vim-mode-plus:redo`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>ctrl-r</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::mutate`()`: **Overridden**

### Motion < Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::constructor`()`: `super`: **Overridden**
- ::inclusive: ```false```
- ::linewise: ```false```
- ::options: ```null```
- ::operator: ```null```: **Overridden**
- ::isLinewise`()`
- ::isInclusive`()`
- ::execute`()`
- ::select`()`
- ::selectInclusively`(selection)`
- ::normalizeVisualModeCursorPosition`(selection)`
- ::countTimes`(fn)`

### CurrentSelection < Motion
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::selectedRange: ```null```
- ::initialize`()`
- ::execute`()`: **Overridden**
- ::select`()`: **Overridden**
- ::selectCharacters`()`

### Find < Motion
- command: `vim-mode-plus:find`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>f</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::backwards: ```false```
- ::inclusive: ```true```: **Overridden**
- ::hover: ```{ icon: ':find:', emoji: ':mag_right:' }```
- ::offset: ```0```
- ::requireInput: ```true```: **Overridden**
- ::initialize`()`
- ::isBackwards`()`
- ::find`(cursor)`
- ::getCount`()`: **Overridden**
- ::moveCursor`(cursor)`

### FindBackwards < Find
- command: `vim-mode-plus:find-backwards`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>F</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::inclusive: ```false```: **Overridden**
- ::backwards: ```true```: **Overridden**
- ::hover: ```{ icon: ':find:', emoji: ':mag:' }```: **Overridden**

### RepeatFind < Find
- command: `vim-mode-plus:repeat-find`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>;</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::repeated: ```true```: **Overridden**
- ::initialize`()`: **Overridden**

### RepeatFindReverse < RepeatFind
- command: `vim-mode-plus:repeat-find-reverse`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>,</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::isBackwards`()`: **Overridden**

### Till < Find
- command: `vim-mode-plus:till`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>t</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::offset: ```1```: **Overridden**
- ::find`()`: `super`: **Overridden**
- ::selectInclusively`(selection)`: `super`: **Overridden**

### TillBackwards < Till
- command: `vim-mode-plus:till-backwards`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>T</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::inclusive: ```false```: **Overridden**
- ::backwards: ```true```: **Overridden**

### MoveLeft < Motion
- command: `vim-mode-plus:move-left`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>h</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>left</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::moveCursor`(cursor)`

### MoveRight < Motion
- command: `vim-mode-plus:move-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>l</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>space</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>right</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::canWrapToNextLine`(cursor)`
- ::moveCursor`(cursor)`

### MoveToBeginningOfLine < Motion
- command: `vim-mode-plus:move-to-beginning-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>0</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>home</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::defaultCount: ```null```: **Overridden**
- ::moveCursor`(cursor)`

### MoveToEndOfWord < Motion
- command: `vim-mode-plus:move-to-end-of-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>e</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::wordRegex: ```null```
- ::inclusive: ```true```: **Overridden**
- ::moveToNextEndOfWord`(cursor)`
- ::moveCursor`(cursor)`

### MoveToEndOfWholeWord < MoveToEndOfWord
- command: `vim-mode-plus:move-to-end-of-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>E</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::wordRegex: ```/\S+/```: **Overridden**

### MoveToFirstCharacterOfLine < Motion
- command: `vim-mode-plus:move-to-first-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>^</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::moveCursor`(cursor)`

### MoveToFirstCharacterOfLineDown < MoveToFirstCharacterOfLine
- command: `vim-mode-plus:move-to-first-character-of-line-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>+</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>enter</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::moveCursor`(cursor)`: `super`: **Overridden**

### MoveToFirstCharacterOfLineAndDown < MoveToFirstCharacterOfLineDown
- command: `vim-mode-plus:move-to-first-character-of-line-and-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>\_</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::defaultCount: ```0```: **Overridden**
- ::getCount`()`: **Overridden**

### MoveToFirstCharacterOfLineUp < MoveToFirstCharacterOfLine
- command: `vim-mode-plus:move-to-first-character-of-line-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>-</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::moveCursor`(cursor)`: `super`: **Overridden**

### MoveToFirstLine < Motion
- command: `vim-mode-plus:move-to-first-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g g</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::defaultCount: ```null```: **Overridden**
- ::getRow`()`
- ::getDefaultRow`()`
- ::moveCursor`(cursor)`

### MoveToLastLine < MoveToFirstLine
- command: `vim-mode-plus:move-to-last-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>G</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::getDefaultRow`()`: **Overridden**

### MoveToLineByPercent < MoveToFirstLine
- command: `vim-mode-plus:move-to-line-by-percent`
  - keymaps
    - `atom-text-editor.vim-mode-plus.with-count:not(.insert-mode)`: <kbd>%</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::getRow`()`: **Overridden**

### MoveToLastCharacterOfLine < Motion
- command: `vim-mode-plus:move-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>$</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>end</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::moveCursor`(cursor)`

### MoveToLastNonblankCharacterOfLineAndDown < Motion
- command: `vim-mode-plus:move-to-last-nonblank-character-of-line-and-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g \_</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::inclusive: ```true```: **Overridden**
- ::skipTrailingWhitespace`(cursor)`
- ::getCount`()`: **Overridden**
- ::moveCursor`(cursor)`

### MoveToMark < Motion
- command: `vim-mode-plus:move-to-mark`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>\`</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::requireInput: ```true```: **Overridden**
- ::hover: ```{ icon: ':move-to-mark:`', emoji: ':round_pushpin:`' }```
- ::initialize`()`
- ::moveCursor`(cursor)`

### MoveToMarkLine < MoveToMark
- command: `vim-mode-plus:move-to-mark-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>'</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::hover: ```{ icon: ':move-to-mark:\'', emoji: ':round_pushpin:\'' }```: **Overridden**

### MoveToNextParagraph < Motion
- command: `vim-mode-plus:move-to-next-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>}</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::moveCursor`(cursor)`

### MoveToNextWord < Motion
- command: `vim-mode-plus:move-to-next-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>w</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::wordRegex: ```null```
- ::getPoint`(cursor, options)`
- ::getPointForChange`(cursor, _arg)`
- ::textToEndOfLineIsAllWhiteSpace`(cursor)`
- ::moveCursor`(cursor)`

### MoveToNextWholeWord < MoveToNextWord
- command: `vim-mode-plus:move-to-next-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>W</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::wordRegex: ```/^\s*$|\S+/```: **Overridden**

### MoveToPair < Motion
- command: `vim-mode-plus:move-to-pair`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>%</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::inclusive: ```true```: **Overridden**
- ::member: ```[ 'Parenthesis', 'CurlyBracket', 'SquareBracket' ]```
- ::getPoint`(cursor)`
- ::moveCursor`(cursor)`

### MoveToPreviousFoldStart < Motion
- command: `vim-mode-plus:move-to-previous-fold-start`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::which: ```'start'```
- ::direction: ```'prev'```
- ::initialize`()`
- ::getFoldRowRanges`()`
- ::getScanRows`(cursor)`
- ::detectRow`(cursor)`
- ::moveCursor`(cursor)`

### MoveToNextFoldStart < MoveToPreviousFoldStart
- command: `vim-mode-plus:move-to-next-fold-start`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'next'```: **Overridden**

### MoveToPreviousFoldEnd < MoveToPreviousFoldStart
- command: `vim-mode-plus:move-to-previous-fold-end`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::which: ```'end'```: **Overridden**

### MoveToNextFoldEnd < MoveToPreviousFoldEnd
- command: `vim-mode-plus:move-to-next-fold-end`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'next'```: **Overridden**

### MoveToPreviousFoldStartWithSameIndent < MoveToPreviousFoldStart
- command: `vim-mode-plus:move-to-previous-fold-start-with-same-indent`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::detectRow`(cursor)`: **Overridden**

### MoveToNextFoldStartWithSameIndent < MoveToPreviousFoldStartWithSameIndent
- command: `vim-mode-plus:move-to-next-fold-start-with-same-indent`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'next'```: **Overridden**

### MoveToPreviousParagraph < Motion
- command: `vim-mode-plus:move-to-previous-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>{</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::moveCursor`(cursor)`

### MoveToPreviousWord < Motion
- command: `vim-mode-plus:move-to-previous-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>b</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::wordRegex: ```null```
- ::moveCursor`(cursor)`

### MoveToPreviousWholeWord < MoveToPreviousWord
- command: `vim-mode-plus:move-to-previous-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>B</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::wordRegex: ```/^\s*$|\S+/```: **Overridden**

### MoveToRelativeLine < Motion
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::moveCursor`(cursor)`
- ::getCount`()`: **Overridden**

### MoveToRelativeLineWithMinimum < MoveToRelativeLine
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::min: ```0```
- ::getCount`()`: `super`: **Overridden**

### MoveToTopOfScreen < Motion
- command: `vim-mode-plus:move-to-top-of-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>H</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::scrolloff: ```2```
- ::defaultCount: ```0```: **Overridden**
- ::moveCursor`(cursor)`
- ::getRow`()`
- ::getCount`()`: **Overridden**

### MoveToBottomOfScreen < MoveToTopOfScreen
- command: `vim-mode-plus:move-to-bottom-of-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>L</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::getRow`()`: **Overridden**

### MoveToMiddleOfScreen < MoveToTopOfScreen
- command: `vim-mode-plus:move-to-middle-of-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>M</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::getRow`()`: **Overridden**

### MoveUp < Motion
- command: `vim-mode-plus:move-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>k</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>up</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::amount: ```-1```
- ::move`(cursor)`
- ::moveCursor`(cursor)`

### MoveDown < MoveUp
- command: `vim-mode-plus:move-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>j</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>down</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::amount: ```1```: **Overridden**
- ::move`(cursor)`: **Overridden**

### MoveUpToNonBlank < Motion
- command: `vim-mode-plus:move-up-to-non-blank`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::linewise: ```true```: **Overridden**
- ::direction: ```'up'```
- ::moveCursor`(cursor)`
- ::getScanRows`(cursor)`
- ::isMovableColumn`(row, column)`
- ::isBlankColumn`(row, column)`
- ::isNonBlankColumn`(row, column)`

### MoveDownToNonBlank < MoveUpToNonBlank
- command: `vim-mode-plus:move-down-to-non-blank`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'down'```: **Overridden**

### MoveUpToEdge < MoveUpToNonBlank
- command: `vim-mode-plus:move-up-to-edge`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'up'```: **Overridden**
- ::isMovableColumn`(row, column)`: **Overridden**
- ::isValidStoppableColumn`(row, column)`
- ::isStoppableColumn`(row, column)`

### MoveDownToEdge < MoveUpToEdge
- command: `vim-mode-plus:move-down-to-edge`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'down'```: **Overridden**

### ScrollFullScreenDown < Motion
- command: `vim-mode-plus:scroll-full-screen-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-f</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::coefficient: ```1```
- ::initialize`()`
- ::scroll`()`
- ::select`()`: `super()`: **Overridden**
- ::execute`()`: `super()`: **Overridden**
- ::moveCursor`(cursor)`

### ScrollFullScreenUp < ScrollFullScreenDown
- command: `vim-mode-plus:scroll-full-screen-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-b</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::coefficient: ```-1```: **Overridden**

### ScrollHalfScreenDown < ScrollFullScreenDown
- command: `vim-mode-plus:scroll-half-screen-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-d</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::coefficient: ```0.5```: **Overridden**

### ScrollHalfScreenUp < ScrollHalfScreenDown
- command: `vim-mode-plus:scroll-half-screen-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-u</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::coefficient: ```-0.5```: **Overridden**

### SearchBase < Motion
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::saveCurrentSearch: ```true```
- ::backwards: ```false```
- ::escapeRegExp: ```false```
- ::initialize`()`
- ::isBackwards`()`
- ::getInput`()`
- ::getCount`()`: `super`: **Overridden**
- ::flash`(range, _arg)`
- ::finish`()`
- ::moveCursor`(cursor)`
- ::visit`(match, cursor)`
- ::isIncrementalSearch`()`
- ::scan`(cursor)`
- ::getPattern`(term)`
- ::updateEscapeRegExpOption`(input)`
- ::updateUI`(options)`

### RepeatSearch < SearchBase
- command: `vim-mode-plus:repeat-search`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>n</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::saveCurrentSearch: ```false```: **Overridden**
- ::initialize`()`: `super`: **Overridden**

### RepeatSearchReverse < RepeatSearch
- command: `vim-mode-plus:repeat-search-reverse`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>N</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::isBackwards`()`: **Overridden**

### Search < SearchBase
- command: `vim-mode-plus:search`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>/</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::requireInput: ```true```: **Overridden**
- ::confirmed: ```false```
- ::initialize`()`: `super`: **Overridden**
- ::isComplete`()`: `super`: **Overridden**
- ::subscribeScrollChange`()`
- ::isRepeatLastSearch`(input)`
- ::finish`()`: `super`: **Overridden**
- ::onConfirm`(@input)`
- ::onCancel`()`
- ::onChange`(@input)`
- ::onCommand`(command)`

### SearchBackwards < Search
- command: `vim-mode-plus:search-backwards`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>?</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::backwards: ```true```: **Overridden**

### SearchCurrentWord < SearchBase
- command: `vim-mode-plus:search-current-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>*</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::wordRegex: ```null```
- ::getInput`()`: **Overridden**
- ::getPattern`(text)`: **Overridden**
- ::getCurrentWord`()`

### SearchCurrentWordBackwards < SearchCurrentWord
- command: `vim-mode-plus:search-current-word-backwards`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>#</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::backwards: ```true```: **Overridden**

### OperationAbortedError < Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::constructor`(@message)`: **Overridden**

### Operator < Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::constructor`()`: `super`: **Overridden**
- ::recordable: ```true```: **Overridden**
- ::target: ```null```
- ::flashTarget: ```true```
- ::trackChange: ```false```
- ::requireTarget: ```true```: **Overridden**
- ::setMarkForChange`(_arg)`
- ::haveSomeSelection`()`
- ::needFlash`()`
- ::needTrackChange`()`
- ::needStay`()`
- ::observeSelectAction`()`
- ::setTarget`(@target)`
- ::selectTarget`(force)`
- ::setTextToRegister`(text)`
- ::flash`(ranges)`
- ::preservePoints`(_arg)`
- ::eachSelection`(fn)`

### ActivateInsertMode < Operator
- command: `vim-mode-plus:activate-insert-mode`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>i</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::requireTarget: ```false```: **Overridden**
- ::flashTarget: ```false```: **Overridden**
- ::checkpoint: ```null```
- ::submode: ```null```
- ::initialize`()`
- ::setCheckpoint`(purpose)`
- ::getCheckpoint`()`
- ::getText`()`
- ::repeatInsert`(selection, text)`
- ::execute`()`

### ActivateReplaceMode < ActivateInsertMode
- command: `vim-mode-plus:activate-replace-mode`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>R</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::submode: ```'replace'```: **Overridden**
- ::repeatInsert`(selection, text)`: **Overridden**

### Change < ActivateInsertMode
- command: `vim-mode-plus:change`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>c</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>s</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::requireTarget: ```true```: **Overridden**
- ::trackChange: ```true```: **Overridden**
- ::execute`()`: `super`: **Overridden**

### ChangeToLastCharacterOfLine < Change
- command: `vim-mode-plus:change-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>C</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::target: ```'MoveToLastCharacterOfLine'```: **Overridden**

### Substitute < Change
- command: `vim-mode-plus:substitute`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>s</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::target: ```'MoveRight'```: **Overridden**

### SubstituteLine < Change
- command: `vim-mode-plus:substitute-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>S</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::target: ```'MoveToRelativeLine'```: **Overridden**

### InsertAboveWithNewline < ActivateInsertMode
- command: `vim-mode-plus:insert-above-with-newline`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>O</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`: `super`: **Overridden**
- ::insertNewline`()`
- ::repeatInsert`(selection, text)`: **Overridden**

### InsertBelowWithNewline < InsertAboveWithNewline
- command: `vim-mode-plus:insert-below-with-newline`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>o</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::insertNewline`()`: **Overridden**

### InsertAfter < ActivateInsertMode
- command: `vim-mode-plus:insert-after`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>a</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`: `super`: **Overridden**

### InsertAfterEndOfLine < ActivateInsertMode
- command: `vim-mode-plus:insert-after-end-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>A</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`: `super`: **Overridden**

### InsertAtBeginningOfLine < ActivateInsertMode
- command: `vim-mode-plus:insert-at-beginning-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>I</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`: `super`: **Overridden**

### InsertAtLastInsert < ActivateInsertMode
- command: `vim-mode-plus:insert-at-last-insert`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>g i</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`: `super`: **Overridden**

### Delete < Operator
- command: `vim-mode-plus:delete`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>d</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>x</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':delete:', emoji: ':scissors:' }```
- ::trackChange: ```true```: **Overridden**
- ::flashTarget: ```false```: **Overridden**
- ::ensureCursorNotPastEOF`(s)`
- ::execute`()`

### DeleteLeft < Delete
- command: `vim-mode-plus:delete-left`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>X</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::target: ```'MoveLeft'```: **Overridden**

### DeleteRight < Delete
- command: `vim-mode-plus:delete-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>x</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::target: ```'MoveRight'```: **Overridden**

### DeleteToLastCharacterOfLine < Delete
- command: `vim-mode-plus:delete-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>D</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::target: ```'MoveToLastCharacterOfLine'```: **Overridden**

### Increase < Operator
- command: `vim-mode-plus:increase`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-a</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::requireTarget: ```false```: **Overridden**
- ::step: ```1```
- ::execute`()`
- ::increaseNumber`(cursor, scanRange, pattern)`

### Decrease < Increase
- command: `vim-mode-plus:decrease`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-x</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::step: ```-1```: **Overridden**

### IncrementNumber < Operator
- command: `vim-mode-plus:increment-number`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g ctrl-a</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::step: ```1```
- ::baseNumber: ```null```
- ::execute`()`
- ::replaceNumber`(scanRange, pattern)`
- ::getNewText`(text)`

### DecrementNumber < IncrementNumber
- command: `vim-mode-plus:decrement-number`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g ctrl-x</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::step: ```-1```: **Overridden**

### Join < Operator
- command: `vim-mode-plus:join`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>J</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::requireTarget: ```false```: **Overridden**
- ::execute`()`

### Mark < Operator
- command: `vim-mode-plus:mark`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>m</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':mark:', emoji: ':round_pushpin:' }```
- ::requireInput: ```true```: **Overridden**
- ::requireTarget: ```false```: **Overridden**
- ::initialize`()`
- ::execute`()`

### PutBefore < Operator
- command: `vim-mode-plus:put-before`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>P</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::requireTarget: ```false```: **Overridden**
- ::location: ```'before'```
- ::execute`()`
- ::pasteLinewise`(selection, text)`
- ::pasteCharacterwise`(selection, text)`
- ::insertTextAbove`(selection, text)`
- ::insertTextBelow`(selection, text)`

### PutAfter < PutBefore
- command: `vim-mode-plus:put-after`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>p</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::location: ```'after'```: **Overridden**

### Repeat < Operator
- command: `vim-mode-plus:repeat`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>.</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::requireTarget: ```false```: **Overridden**
- ::recordable: ```false```: **Overridden**
- ::execute`()`

### Replace < Operator
- command: `vim-mode-plus:replace`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>r</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::input: ```null```
- ::hover: ```{ icon: ':replace:', emoji: ':tractor:' }```
- ::flashTarget: ```false```: **Overridden**
- ::trackChange: ```true```: **Overridden**
- ::requireInput: ```true```: **Overridden**
- ::requireTarget: ```false```: **Overridden**
- ::initialize`()`
- ::execute`()`

### Select < Operator
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::flashTarget: ```false```: **Overridden**
- ::recordable: ```false```: **Overridden**
- ::execute`()`

### SelectLatestChange < Select
- command: `vim-mode-plus:select-latest-change`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::target: ```'ALatestChange'```: **Overridden**

### TransformString < Operator
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::trackChange: ```true```: **Overridden**
- ::stayOnLinewise: ```true```
- ::setPoint: ```true```
- ::autoIndent: ```false```
- ::execute`()`
- ::mutate`(s, setPoint)`

### CamelCase < TransformString
- command: `vim-mode-plus:camel-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g c</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':camel-case:', emoji: ':camel:' }```
- ::getNewText`(text)`

### DashCase < TransformString
- command: `vim-mode-plus:dash-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g -</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':dash-case:', emoji: ':dash:' }```
- ::getNewText`(text)`

### Indent < TransformString
- command: `vim-mode-plus:indent`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>></kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':indent:', emoji: ':point_right:' }```
- ::stayOnLinewise: ```false```: **Overridden**
- ::mutate`(s, setPoint)`: **Overridden**
- ::indent`(s)`

### AutoIndent < Indent
- command: `vim-mode-plus:auto-indent`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>=</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':auto-indent:', emoji: ':open_hands:' }```: **Overridden**
- ::indent`(s)`: **Overridden**

### Outdent < Indent
- command: `vim-mode-plus:outdent`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd><</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':outdent:', emoji: ':point_left:' }```: **Overridden**
- ::indent`(s)`: **Overridden**

### JoinWithKeepingSpace < TransformString
- command: `vim-mode-plus:join-with-keeping-space`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g J</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::input: ```''```
- ::requireTarget: ```false```: **Overridden**
- ::trim: ```false```
- ::initialize`()`
- ::mutate`(s)`: **Overridden**
- ::join`(rows)`

### JoinByInput < JoinWithKeepingSpace
- command: `vim-mode-plus:join-by-input`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':join:', emoji: ':couple:' }```
- ::requireInput: ```true```: **Overridden**
- ::input: ```null```: **Overridden**
- ::trim: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::join`(rows)`: **Overridden**

### JoinByInputWithKeepingSpace < JoinByInput
- command: `vim-mode-plus:join-by-input-with-keeping-space`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::trim: ```false```: **Overridden**
- ::join`(rows)`: **Overridden**

### LowerCase < TransformString
- command: `vim-mode-plus:lower-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g u</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>u</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':lower-case:', emoji: ':point_down:' }```
- ::getNewText`(text)`

### MoveLineUp < TransformString
- command: `vim-mode-plus:move-line-up`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'up'```
- ::execute`()`: **Overridden**
- ::isMovable`(s)`
- ::getRangeTranslationSpec`()`
- ::mutate`(s, setPoint)`: **Overridden**
- ::isLastRow`(row)`
- ::rotateRows`(rows)`

### MoveLineDown < MoveLineUp
- command: `vim-mode-plus:move-line-down`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'down'```: **Overridden**
- ::isMovable`(s)`: **Overridden**
- ::rotateRows`(rows)`: **Overridden**
- ::getRangeTranslationSpec`()`: **Overridden**

### ReplaceWithRegister < TransformString
- command: `vim-mode-plus:replace-with-register`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':replace-with-register:', emoji: ':pencil:' }```
- ::getNewText`(text)`

### Reverse < TransformString
- command: `vim-mode-plus:reverse`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::mutate`(s, setPoint)`: **Overridden**

### SnakeCase < TransformString
- command: `vim-mode-plus:snake-case`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':snake-case:', emoji: ':snake:' }```
- ::getNewText`(text)`

### SplitString < TransformString
- command: `vim-mode-plus:split-string`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':split-string:', emoji: ':hocho:' }```
- ::requireInput: ```true```: **Overridden**
- ::input: ```null```
- ::initialize`()`
- ::getNewText`(text)`

### Surround < TransformString
- command: `vim-mode-plus:surround`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pairs: ```[ [Object], [Object], [Object], [Object] ]```
- ::input: ```null```
- ::charsMax: ```1```
- ::hover: ```{ icon: ':surround:', emoji: ':two_women_holding_hands:' }```
- ::requireInput: ```true```: **Overridden**
- ::autoIndent: ```true```: **Overridden**
- ::initialize`()`
- ::onConfirm`(@input)`
- ::getPair`(input)`
- ::surround`(text, pair)`
- ::getNewText`(text)`

### DeleteSurround < Surround
- command: `vim-mode-plus:delete-surround`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pairChars: ```'[](){}'```
- ::requireTarget: ```false```: **Overridden**
- ::onConfirm`(@input)`: **Overridden**
- ::getNewText`(text)`: **Overridden**

### ChangeSurround < DeleteSurround
- command: `vim-mode-plus:change-surround`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::charsMax: ```2```: **Overridden**
- ::char: ```null```
- ::onConfirm`(input)`: `super(from)`: **Overridden**
- ::getNewText`(text)`: `super(text), @getPair(@char))`: **Overridden**

### ChangeSurroundAnyPair < ChangeSurround
- command: `vim-mode-plus:change-surround-any-pair`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::charsMax: ```1```: **Overridden**
- ::target: ```'AAnyPair'```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::onConfirm`(@char)`: **Overridden**

### DeleteSurroundAnyPair < DeleteSurround
- command: `vim-mode-plus:delete-surround-any-pair`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::requireInput: ```false```: **Overridden**
- ::target: ```'AAnyPair'```: **Overridden**

### MapSurround < Surround
- command: `vim-mode-plus:map-surround`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::mapRegExp: ```/\w+/g```
- ::execute`()`: **Overridden**

### SurroundWord < Surround
- command: `vim-mode-plus:surround-word`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::target: ```'InnerWord'```: **Overridden**

### ToggleCase < TransformString
- command: `vim-mode-plus:toggle-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g ~</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>~</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':toggle-case:', emoji: ':clap:' }```
- ::toggleCase`(char)`
- ::getNewText`(text)`

### ToggleCaseAndMoveRight < ToggleCase
- command: `vim-mode-plus:toggle-case-and-move-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>~</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```null```: **Overridden**
- ::setPoint: ```false```: **Overridden**
- ::target: ```'MoveRight'```: **Overridden**

### ToggleLineComments < TransformString
- command: `vim-mode-plus:toggle-line-comments`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g /</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':toggle-line-comments:', emoji: ':mute:' }```
- ::stayOption: ```{ asMarker: true }```
- ::mutate`(s, setPoint)`: **Overridden**

### UpperCase < TransformString
- command: `vim-mode-plus:upper-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g U</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>U</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':upper-case:', emoji: ':point_up:' }```
- ::getNewText`(text)`

### Yank < Operator
- command: `vim-mode-plus:yank`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>y</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::hover: ```{ icon: ':yank:', emoji: ':clipboard:' }```
- ::trackChange: ```true```: **Overridden**
- ::stayOnLinewise: ```true```
- ::execute`()`

### YankLine < Yank
- command: `vim-mode-plus:yank-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>Y</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::target: ```'MoveToRelativeLine'```: **Overridden**

### OperatorError < Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::constructor`(@message)`: **Overridden**

### Scroll < Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::constructor`()`: `super`: **Overridden**
- ::scrolloff: ```2```
- ::cursorPixel: ```null```
- ::getFirstVisibleScreenRow`()`
- ::getLastVisibleScreenRow`()`
- ::getLastScreenRow`()`
- ::getCursorPixel`()`

### ScrollCursor < Scroll
- command: `vim-mode-plus:scroll-cursor`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::execute`()`
- ::moveToFirstCharacterOfLine`()`
- ::getOffSetPixelHeight`(lineDelta)`

### ScrollCursorToBottom < ScrollCursor
- command: `vim-mode-plus:scroll-cursor-to-bottom`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>z -</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::isScrollable`()`
- ::getScrollTop`()`

### ScrollCursorToBottomLeave < ScrollCursorToBottom
- command: `vim-mode-plus:scroll-cursor-to-bottom-leave`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>z b</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::moveToFirstCharacterOfLine: ```null```: **Overridden**

### ScrollCursorToMiddle < ScrollCursor
- command: `vim-mode-plus:scroll-cursor-to-middle`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>z .</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::isScrollable`()`
- ::getScrollTop`()`

### ScrollCursorToMiddleLeave < ScrollCursorToMiddle
- command: `vim-mode-plus:scroll-cursor-to-middle-leave`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>z z</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::moveToFirstCharacterOfLine: ```null```: **Overridden**

### ScrollCursorToTop < ScrollCursor
- command: `vim-mode-plus:scroll-cursor-to-top`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>z enter</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::isScrollable`()`
- ::getScrollTop`()`

### ScrollCursorToTopLeave < ScrollCursorToTop
- command: `vim-mode-plus:scroll-cursor-to-top-leave`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>z t</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::moveToFirstCharacterOfLine: ```null```: **Overridden**

### ScrollCursorToLeft < Scroll
- command: `vim-mode-plus:scroll-cursor-to-left`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>z s</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'left'```
- ::execute`()`

### ScrollCursorToRight < ScrollCursorToLeft
- command: `vim-mode-plus:scroll-cursor-to-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>z e</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'right'```: **Overridden**
- ::execute`()`: **Overridden**

### ScrollDown < Scroll
- command: `vim-mode-plus:scroll-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-e</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'down'```
- ::execute`()`
- ::keepCursorOnScreen`()`

### ScrollUp < ScrollDown
- command: `vim-mode-plus:scroll-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-y</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::direction: ```'up'```: **Overridden**

### TextObject < Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::constructor`()`: `super`: **Overridden**
- ::isInner`()`
- ::isA`()`
- ::isLinewise`()`
- ::select`()`

### CurrentLine < TextObject
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::selectTextObject`(selection)`

### ACurrentLine < CurrentLine
- command: `vim-mode-plus:a-current-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a l</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerCurrentLine < CurrentLine
- command: `vim-mode-plus:inner-current-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i l</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Entire < TextObject
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::selectTextObject`(selection)`

### AEntire < Entire
- command: `vim-mode-plus:a-entire`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a e</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerEntire < Entire
- command: `vim-mode-plus:inner-entire`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i e</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Fold < TextObject
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::getFoldRowRangeForBufferRow`(bufferRow)`
- ::selectTextObject`(selection)`

### AFold < Fold
- command: `vim-mode-plus:a-fold`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a z</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Function < Fold
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::indentScopedLanguages: ```[ 'python', 'coffee' ]```
- ::omittingClosingCharLanguages: ```[ 'go' ]```
- ::initialize`()`
- ::getScopesForRow`(row)`
- ::isFunctionScope`(scope)`
- ::isIncludeFunctionScopeForRow`(row)`
- ::getFoldRowRangeForBufferRow`(bufferRow)`: **Overridden**
- ::adjustRowRange`(startRow, endRow)`

### AFunction < Function
- command: `vim-mode-plus:a-function`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a f</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerFunction < Function
- command: `vim-mode-plus:inner-function`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i f</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerFold < Fold
- command: `vim-mode-plus:inner-fold`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i z</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### LatestChange < TextObject
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::getRange`()`
- ::selectTextObject`(selection)`

### ALatestChange < LatestChange
- command: `vim-mode-plus:a-latest-change`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a c</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerLatestChange < LatestChange
- command: `vim-mode-plus:inner-latest-change`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i c</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Pair < TextObject
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::allowNextLine: ```false```
- ::enclosed: ```true```
- ::pair: ```null```
- ::getPairState`(pair, matchText, range)`
- ::pairStateInBufferRange`(range, char)`
- ::isEscapedCharAtPoint`(point)`
- ::findPair`(pair, options)`
- ::findOpen`(pair, options)`
- ::findClose`(pair, options)`
- ::getPairInfo`(from, pair, enclosed)`
- ::getRange`(selection, _arg)`
- ::selectTextObject`(selection)`

### AngleBracket < Pair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pair: ```[ '<', '>' ]```: **Overridden**

### AAngleBracket < AngleBracket
- command: `vim-mode-plus:a-angle-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a <</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a ></kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerAngleBracket < AngleBracket
- command: `vim-mode-plus:inner-angle-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i <</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i ></kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### AnyPair < Pair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::member: ```[ 'DoubleQuote',
  'SingleQuote',
  'BackTick',
  'CurlyBracket',
  'AngleBracket',
  'Tag',
  'SquareBracket',
  'Parenthesis' ]```
- ::getRangeBy`(klass, selection)`
- ::getRanges`(selection)`
- ::getNearestRange`(selection)`
- ::selectTextObject`(selection)`: **Overridden**

### AAnyPair < AnyPair
- command: `vim-mode-plus:a-any-pair`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a s</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### AnyQuote < AnyPair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::enclosed: ```false```: **Overridden**
- ::member: ```[ 'DoubleQuote', 'SingleQuote', 'BackTick' ]```: **Overridden**
- ::getNearestRange`(selection)`: **Overridden**

### AAnyQuote < AnyQuote
- command: `vim-mode-plus:a-any-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a q</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerAnyQuote < AnyQuote
- command: `vim-mode-plus:inner-any-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i q</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerAnyPair < AnyPair
- command: `vim-mode-plus:inner-any-pair`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i s</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### BackTick < Pair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pair: ```[ '`', '`' ]```: **Overridden**
- ::enclosed: ```false```: **Overridden**

### ABackTick < BackTick
- command: `vim-mode-plus:a-back-tick`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a \`</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerBackTick < BackTick
- command: `vim-mode-plus:inner-back-tick`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i \`</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### CurlyBracket < Pair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pair: ```[ '{', '}' ]```: **Overridden**
- ::allowNextLine: ```true```: **Overridden**

### ACurlyBracket < CurlyBracket
- command: `vim-mode-plus:a-curly-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a {</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a }</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a B</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerCurlyBracket < CurlyBracket
- command: `vim-mode-plus:inner-curly-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i {</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i }</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i B</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### DoubleQuote < Pair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pair: ```[ '"', '"' ]```: **Overridden**
- ::enclosed: ```false```: **Overridden**

### ADoubleQuote < DoubleQuote
- command: `vim-mode-plus:a-double-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a "</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerDoubleQuote < DoubleQuote
- command: `vim-mode-plus:inner-double-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i "</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Parenthesis < Pair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pair: ```[ '(', ')' ]```: **Overridden**
- ::allowNextLine: ```true```: **Overridden**

### AParenthesis < Parenthesis
- command: `vim-mode-plus:a-parenthesis`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a (</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a )</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a b</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerParenthesis < Parenthesis
- command: `vim-mode-plus:inner-parenthesis`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i (</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i )</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i b</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### SingleQuote < Pair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pair: ```[ '\'', '\'' ]```: **Overridden**
- ::enclosed: ```false```: **Overridden**

### ASingleQuote < SingleQuote
- command: `vim-mode-plus:a-single-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a '</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerSingleQuote < SingleQuote
- command: `vim-mode-plus:inner-single-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i '</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### SquareBracket < Pair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pair: ```[ '[', ']' ]```: **Overridden**
- ::allowNextLine: ```true```: **Overridden**

### ASquareBracket < SquareBracket
- command: `vim-mode-plus:a-square-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a [</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a ]</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerSquareBracket < SquareBracket
- command: `vim-mode-plus:inner-square-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i [</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i ]</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Tag < Pair
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::pair: ```[ '>', '<' ]```: **Overridden**

### ATag < Tag
- command: `vim-mode-plus:a-tag`
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerTag < Tag
- command: `vim-mode-plus:inner-tag`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i t</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Paragraph < TextObject
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::getStartRow`(startRow, fn)`
- ::getEndRow`(startRow, fn)`
- ::getRange`(startRow)`
- ::selectParagraph`(selection)`
- ::selectTextObject`(selection)`

### AParagraph < Paragraph
- command: `vim-mode-plus:a-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a p</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Comment < Paragraph
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::getRange`(startRow)`: **Overridden**

### AComment < Comment
- command: `vim-mode-plus:a-comment`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a /</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerComment < Comment
- command: `vim-mode-plus:inner-comment`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i /</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Indentation < Paragraph
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::getRange`(startRow)`: **Overridden**

### AIndentation < Indentation
- command: `vim-mode-plus:a-indentation`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a i</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerIndentation < Indentation
- command: `vim-mode-plus:inner-indentation`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i i</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerParagraph < Paragraph
- command: `vim-mode-plus:inner-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i p</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### Word < TextObject
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::selectTextObject`(selection)`
- ::selectInner`(selection, wordRegex)`
- ::selectA`(selection)`

### AWord < Word
- command: `vim-mode-plus:a-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a w</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerWord < Word
- command: `vim-mode-plus:inner-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i w</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### WholeWord < Word
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```
- ::wordRegExp: ```/\S+/```
- ::selectInner`(s, wordRegex)`: **Overridden**

### AWholeWord < WholeWord
- command: `vim-mode-plus:a-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a W</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### InnerWholeWord < WholeWord
- command: `vim-mode-plus:inner-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i W</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- @subscriptions: ```CompositeDisposable { disposables: [Object] }```

### VisualBlockwise < Base
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::constructor`()`: `super`: **Overridden**
- ::initialize`()`
- ::eachSelection`(fn)`
- ::countTimes`(fn)`
- ::setProperties`(_arg)`
- ::isSingleLine`()`
- ::getTop`()`
- ::getBottom`()`
- ::isReversed`()`
- ::getHead`()`
- ::getTail`()`
- ::getBufferRowRange`()`

### BlockwiseDeleteToLastCharacterOfLine < VisualBlockwise
- command: `vim-mode-plus:blockwise-delete-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>D</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::delegateTo: ```'DeleteToLastCharacterOfLine'```
- ::initialize`()`: **Overridden**
- ::execute`()`

### BlockwiseChangeToLastCharacterOfLine < BlockwiseDeleteToLastCharacterOfLine
- command: `vim-mode-plus:blockwise-change-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>C</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::recordable: ```true```: **Overridden**
- ::delegateTo: ```'ChangeToLastCharacterOfLine'```: **Overridden**
- ::getCheckpoint`()`
- ::initialize`()`: **Overridden**

### BlockwiseInsertAtBeginningOfLine < VisualBlockwise
- command: `vim-mode-plus:blockwise-insert-at-beginning-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>I</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::delegateTo: ```'ActivateInsertMode'```
- ::recordable: ```true```: **Overridden**
- ::after: ```false```
- ::getCheckpoint`()`
- ::initialize`()`: **Overridden**
- ::execute`()`

### BlockwiseInsertAfterEndOfLine < BlockwiseInsertAtBeginningOfLine
- command: `vim-mode-plus:blockwise-insert-after-end-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>A</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::after: ```true```: **Overridden**

### BlockwiseMoveDown < VisualBlockwise
- command: `vim-mode-plus:blockwise-move-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>j</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>down</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::direction: ```'Below'```
- ::isExpanding`()`
- ::execute`()`

### BlockwiseMoveUp < BlockwiseMoveDown
- command: `vim-mode-plus:blockwise-move-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>k</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>up</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::direction: ```'Above'```: **Overridden**

### BlockwiseOtherEnd < VisualBlockwise
- command: `vim-mode-plus:blockwise-other-end`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>o</kbd>
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::execute`()`

### BlockwiseRestoreCharacterwise < VisualBlockwise
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::execute`()`

### BlockwiseSelect < VisualBlockwise
- @commandPrefix: ```'vim-mode-plus'```
- @reset`()`
- ::execute`()`
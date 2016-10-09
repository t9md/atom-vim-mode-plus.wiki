vim-mode-plus version: 0.60.0  
*generated at 2016-10-09T17:59:05.139Z*

- [Base](#base)
  - [InsertMode](#insertmode--base)
    - [CopyFromLineAbove](#copyfromlineabove--insertmode)
      - [CopyFromLineBelow](#copyfromlinebelow--copyfromlineabove)
    - [InsertLastInserted](#insertlastinserted--insertmode)
    - [InsertRegister](#insertregister--insertmode)
  - [MiscCommand](#misccommand--base)
    - [ActivateNormalModeOnce](#activatenormalmodeonce--misccommand)
    - [ReplaceModeBackspace](#replacemodebackspace--misccommand)
    - [ReverseSelections](#reverseselections--misccommand)
      - [BlockwiseOtherEnd](#blockwiseotherend--reverseselections)
    - [Scroll](#scroll--misccommand)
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
      - [ScrollUp](#scrollup--scroll)
    - [ToggleFold](#togglefold--misccommand)
    - [Undo](#undo--misccommand)
      - [Redo](#redo--undo)
  - [Motion](#motion--base)
    - [CurrentSelection](#currentselection--motion)
    - [Find](#find--motion)
      - [FindBackwards](#findbackwards--find)
      - [Till](#till--find)
        - [TillBackwards](#tillbackwards--till)
    - [MoveLeft](#moveleft--motion)
    - [MoveRight](#moveright--motion)
    - [MoveToBeginningOfLine](#movetobeginningofline--motion)
    - [MoveToColumn](#movetocolumn--motion)
    - [MoveToEndOfWord](#movetoendofword--motion)
      - [MoveToEndOfAlphanumericWord](#movetoendofalphanumericword--movetoendofword)
      - [MoveToEndOfSmartWord](#movetoendofsmartword--movetoendofword)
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
      - [MoveToPreviousParagraph](#movetopreviousparagraph--movetonextparagraph)
    - [MoveToNextWord](#movetonextword--motion)
      - [MoveToNextAlphanumericWord](#movetonextalphanumericword--movetonextword)
      - [MoveToNextSmartWord](#movetonextsmartword--movetonextword)
      - [MoveToNextWholeWord](#movetonextwholeword--movetonextword)
    - [MoveToPair](#movetopair--motion)
    - [MoveToPositionByScope](#movetopositionbyscope--motion)
      - [MoveToPreviousNumber](#movetopreviousnumber--movetopositionbyscope)
        - [MoveToNextNumber](#movetonextnumber--movetopreviousnumber)
      - [MoveToPreviousString](#movetopreviousstring--movetopositionbyscope)
        - [MoveToNextString](#movetonextstring--movetopreviousstring)
    - [MoveToPreviousFoldStart](#movetopreviousfoldstart--motion)
      - [MoveToNextFoldStart](#movetonextfoldstart--movetopreviousfoldstart)
      - [MoveToPreviousFoldEnd](#movetopreviousfoldend--movetopreviousfoldstart)
        - [MoveToNextFoldEnd](#movetonextfoldend--movetopreviousfoldend)
      - [MoveToPreviousFoldStartWithSameIndent](#movetopreviousfoldstartwithsameindent--movetopreviousfoldstart)
        - [MoveToNextFoldStartWithSameIndent](#movetonextfoldstartwithsameindent--movetopreviousfoldstartwithsameindent)
      - [MoveToPreviousFunction](#movetopreviousfunction--movetopreviousfoldstart)
        - [MoveToNextFunction](#movetonextfunction--movetopreviousfunction)
    - [MoveToPreviousWord](#movetopreviousword--motion)
      - [MoveToPreviousAlphanumericWord](#movetopreviousalphanumericword--movetopreviousword)
      - [MoveToPreviousSmartWord](#movetoprevioussmartword--movetopreviousword)
      - [MoveToPreviousWholeWord](#movetopreviouswholeword--movetopreviousword)
    - [MoveToRelativeLine](#movetorelativeline--motion)
      - [MoveToRelativeLineWithMinimum](#movetorelativelinewithminimum--movetorelativeline)
    - [MoveToTopOfScreen](#movetotopofscreen--motion)
      - [MoveToBottomOfScreen](#movetobottomofscreen--movetotopofscreen)
      - [MoveToMiddleOfScreen](#movetomiddleofscreen--movetotopofscreen)
    - [MoveUp](#moveup--motion)
      - [MoveDown](#movedown--moveup)
    - [MoveUpScreen](#moveupscreen--motion)
      - [MoveDownScreen](#movedownscreen--moveupscreen)
    - [MoveUpToEdge](#moveuptoedge--motion)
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
        - [SearchCurrentLine](#searchcurrentline--search)
          - [SearchCurrentLineBackwards](#searchcurrentlinebackwards--searchcurrentline)
      - [SearchCurrentWord](#searchcurrentword--searchbase)
        - [SearchCurrentWordBackwards](#searchcurrentwordbackwards--searchcurrentword)
  - [Operator](#operator--base)
    - [ActivateInsertMode](#activateinsertmode--operator)
      - [ActivateReplaceMode](#activatereplacemode--activateinsertmode)
      - [Change](#change--activateinsertmode)
        - [ChangeOccurrence](#changeoccurrence--change)
          - [ChangeOccurrenceInAFunctionOrInnerParagraph](#changeoccurrenceinafunctionorinnerparagraph--changeoccurrence)
          - [ChangeOccurrenceInAPersistentSelection](#changeoccurrenceinapersistentselection--changeoccurrence)
        - [ChangeToLastCharacterOfLine](#changetolastcharacterofline--change)
        - [Substitute](#substitute--change)
        - [SubstituteLine](#substituteline--change)
      - [InsertAboveWithNewline](#insertabovewithnewline--activateinsertmode)
        - [InsertBelowWithNewline](#insertbelowwithnewline--insertabovewithnewline)
      - [InsertAfter](#insertafter--activateinsertmode)
      - [InsertAfterEndOfLine](#insertafterendofline--activateinsertmode)
      - [InsertAtBeginningOfLine](#insertatbeginningofline--activateinsertmode)
      - [InsertAtLastInsert](#insertatlastinsert--activateinsertmode)
      - [InsertByTarget](#insertbytarget--activateinsertmode)
        - [InsertAtEndOfInnerSmartWord](#insertatendofinnersmartword--insertbytarget)
        - [InsertAtEndOfTarget](#insertatendoftarget--insertbytarget)
          - [InsertAtStartOfSearchCurrentLine](#insertatstartofsearchcurrentline--insertatendoftarget)
            - [InsertAtEndOfSearchCurrentLine](#insertatendofsearchcurrentline--insertatstartofsearchcurrentline)
        - [InsertAtHeadOfTarget](#insertatheadoftarget--insertbytarget)
          - [InsertAtNextFoldStart](#insertatnextfoldstart--insertatheadoftarget)
          - [InsertAtPreviousFoldStart](#insertatpreviousfoldstart--insertatheadoftarget)
        - [InsertAtStartOfInnerSmartWord](#insertatstartofinnersmartword--insertbytarget)
        - [InsertAtStartOfTarget](#insertatstartoftarget--insertbytarget)
        - [InsertAtTailOfTarget](#insertattailoftarget--insertbytarget)
    - [CreatePersistentSelection](#createpersistentselection--operator)
      - [TogglePersistentSelection](#togglepersistentselection--createpersistentselection)
    - [Delete](#delete--operator)
      - [DeleteLeft](#deleteleft--delete)
      - [DeleteLine](#deleteline--delete)
      - [DeleteOccurrenceInAFunctionOrInnerParagraph](#deleteoccurrenceinafunctionorinnerparagraph--delete)
      - [DeleteRight](#deleteright--delete)
      - [DeleteToLastCharacterOfLine](#deletetolastcharacterofline--delete)
    - [Increase](#increase--operator)
      - [Decrease](#decrease--increase)
    - [IncrementNumber](#incrementnumber--operator)
      - [DecrementNumber](#decrementnumber--incrementnumber)
    - [PutBefore](#putbefore--operator)
      - [PutAfter](#putafter--putbefore)
      - [PutBeforeAndSelect](#putbeforeandselect--putbefore)
        - [PutAfterAndSelect](#putafterandselect--putbeforeandselect)
    - [Select](#select--operator)
      - [SelectLatestChange](#selectlatestchange--select)
      - [SelectPersistentSelection](#selectpersistentselection--select)
      - [SelectPreviousSelection](#selectpreviousselection--select)
    - [SelectOccurrence](#selectoccurrence--operator)
      - [SelectOccurrenceInAFunctionOrInnerParagraph](#selectoccurrenceinafunctionorinnerparagraph--selectoccurrence)
    - [TogglePresetOccurrence](#togglepresetoccurrence--operator)
    - [TransformString](#transformstring--operator)
      - [CamelCase](#camelcase--transformstring)
      - [ChangeOrder](#changeorder--transformstring)
        - [Reverse](#reverse--changeorder)
        - [Sort](#sort--changeorder)
      - [CompactSpaces](#compactspaces--transformstring)
      - [DashCase](#dashcase--transformstring)
      - [DecodeUriComponent](#decodeuricomponent--transformstring)
      - [EncodeUriComponent](#encodeuricomponent--transformstring)
      - [Indent](#indent--transformstring)
        - [AutoIndent](#autoindent--indent)
        - [Outdent](#outdent--indent)
      - [Join](#join--transformstring)
      - [JoinWithKeepingSpace](#joinwithkeepingspace--transformstring)
        - [JoinByInput](#joinbyinput--joinwithkeepingspace)
          - [JoinByInputWithKeepingSpace](#joinbyinputwithkeepingspace--joinbyinput)
      - [LowerCase](#lowercase--transformstring)
      - [PascalCase](#pascalcase--transformstring)
      - [Replace](#replace--transformstring)
        - [ReplaceAndMoveRight](#replaceandmoveright--replace)
      - [ReplaceWithRegister](#replacewithregister--transformstring)
      - [SnakeCase](#snakecase--transformstring)
      - [SplitByCharacter](#splitbycharacter--transformstring)
      - [SplitString](#splitstring--transformstring)
      - [Surround](#surround--transformstring)
        - [DeleteSurround](#deletesurround--surround)
          - [ChangeSurround](#changesurround--deletesurround)
            - [ChangeSurroundAnyPair](#changesurroundanypair--changesurround)
              - [ChangeSurroundAnyPairAllowForwarding](#changesurroundanypairallowforwarding--changesurroundanypair)
          - [DeleteSurroundAnyPair](#deletesurroundanypair--deletesurround)
            - [DeleteSurroundAnyPairAllowForwarding](#deletesurroundanypairallowforwarding--deletesurroundanypair)
        - [MapSurround](#mapsurround--surround)
        - [SurroundSmartWord](#surroundsmartword--surround)
        - [SurroundWord](#surroundword--surround)
      - [SwapWithRegister](#swapwithregister--transformstring)
      - [TitleCase](#titlecase--transformstring)
      - [ToggleCase](#togglecase--transformstring)
        - [ToggleCaseAndMoveRight](#togglecaseandmoveright--togglecase)
      - [ToggleLineComments](#togglelinecomments--transformstring)
      - [TransformStringByExternalCommand](#transformstringbyexternalcommand--transformstring)
      - [TransformStringBySelectList](#transformstringbyselectlist--transformstring)
        - [TransformSmartWordBySelectList](#transformsmartwordbyselectlist--transformstringbyselectlist)
        - [TransformWordBySelectList](#transformwordbyselectlist--transformstringbyselectlist)
      - [TrimString](#trimstring--transformstring)
      - [UpperCase](#uppercase--transformstring)
    - [Yank](#yank--operator)
      - [YankLine](#yankline--yank)
      - [YankToLastCharacterOfLine](#yanktolastcharacterofline--yank)
  - [TextObject](#textobject--base)
    - [ACurrentSelectionAndAPersistentSelection](#acurrentselectionandapersistentselection--textobject)
    - [Comment](#comment--textobject)
      - [AComment](#acomment--comment)
      - [InnerComment](#innercomment--comment)
    - [CurrentLine](#currentline--textobject)
      - [ACurrentLine](#acurrentline--currentline)
      - [InnerCurrentLine](#innercurrentline--currentline)
    - [Edge](#edge--textobject)
      - [AEdge](#aedge--edge)
      - [InnerEdge](#inneredge--edge)
    - [Empty](#empty--textobject)
    - [Entire](#entire--textobject)
      - [AEntire](#aentire--entire)
      - [All](#all--entire)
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
        - [AAngleBracketAllowForwarding](#aanglebracketallowforwarding--anglebracket)
        - [InnerAngleBracket](#inneranglebracket--anglebracket)
        - [InnerAngleBracketAllowForwarding](#inneranglebracketallowforwarding--anglebracket)
      - [AnyPair](#anypair--pair)
        - [AAnyPair](#aanypair--anypair)
        - [AnyPairAllowForwarding](#anypairallowforwarding--anypair)
          - [AAnyPairAllowForwarding](#aanypairallowforwarding--anypairallowforwarding)
          - [InnerAnyPairAllowForwarding](#inneranypairallowforwarding--anypairallowforwarding)
        - [AnyQuote](#anyquote--anypair)
          - [AAnyQuote](#aanyquote--anyquote)
          - [InnerAnyQuote](#inneranyquote--anyquote)
        - [InnerAnyPair](#inneranypair--anypair)
      - [CurlyBracket](#curlybracket--pair)
        - [ACurlyBracket](#acurlybracket--curlybracket)
        - [ACurlyBracketAllowForwarding](#acurlybracketallowforwarding--curlybracket)
        - [InnerCurlyBracket](#innercurlybracket--curlybracket)
        - [InnerCurlyBracketAllowForwarding](#innercurlybracketallowforwarding--curlybracket)
      - [Parenthesis](#parenthesis--pair)
        - [AParenthesis](#aparenthesis--parenthesis)
        - [AParenthesisAllowForwarding](#aparenthesisallowforwarding--parenthesis)
        - [InnerParenthesis](#innerparenthesis--parenthesis)
        - [InnerParenthesisAllowForwarding](#innerparenthesisallowforwarding--parenthesis)
      - [Quote](#quote--pair)
        - [BackTick](#backtick--quote)
          - [ABackTick](#abacktick--backtick)
          - [InnerBackTick](#innerbacktick--backtick)
        - [DoubleQuote](#doublequote--quote)
          - [ADoubleQuote](#adoublequote--doublequote)
          - [InnerDoubleQuote](#innerdoublequote--doublequote)
        - [SingleQuote](#singlequote--quote)
          - [ASingleQuote](#asinglequote--singlequote)
          - [InnerSingleQuote](#innersinglequote--singlequote)
      - [SquareBracket](#squarebracket--pair)
        - [ASquareBracket](#asquarebracket--squarebracket)
        - [ASquareBracketAllowForwarding](#asquarebracketallowforwarding--squarebracket)
        - [InnerSquareBracket](#innersquarebracket--squarebracket)
        - [InnerSquareBracketAllowForwarding](#innersquarebracketallowforwarding--squarebracket)
      - [Tag](#tag--pair)
        - [ATag](#atag--tag)
        - [InnerTag](#innertag--tag)
    - [Paragraph](#paragraph--textobject)
      - [AParagraph](#aparagraph--paragraph)
      - [Indentation](#indentation--paragraph)
        - [AIndentation](#aindentation--indentation)
        - [InnerIndentation](#innerindentation--indentation)
      - [InnerParagraph](#innerparagraph--paragraph)
    - [PersistentSelection](#persistentselection--textobject)
      - [APersistentSelection](#apersistentselection--persistentselection)
      - [InnerPersistentSelection](#innerpersistentselection--persistentselection)
    - [PreviousSelection](#previousselection--textobject)
    - [SearchMatchForward](#searchmatchforward--textobject)
      - [SearchMatchBackward](#searchmatchbackward--searchmatchforward)
    - [TextObjectFirstFound](#textobjectfirstfound--textobject)
    - [UnionTextObject](#uniontextobject--textobject)
      - [AFunctionOrInnerParagraph](#afunctionorinnerparagraph--uniontextobject)
    - [VisibleArea](#visiblearea--textobject)
      - [AVisibleArea](#avisiblearea--visiblearea)
      - [InnerVisibleArea](#innervisiblearea--visiblearea)
    - [Word](#word--textobject)
      - [AWord](#aword--word)
      - [InnerWord](#innerword--word)
      - [SmartWord](#smartword--word)
        - [ASmartWord](#asmartword--smartword)
        - [InnerSmartWord](#innersmartword--smartword)
      - [WholeWord](#wholeword--word)
        - [AWholeWord](#awholeword--wholeword)
        - [InnerWholeWord](#innerwholeword--wholeword)

## Base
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
- ::onDidSetTarget`()`
- ::onWillSelectTarget`()`
- ::onDidSelectTarget`()`
- ::preemptWillSelectTarget`()`
- ::preemptDidSelectTarget`()`
- ::onDidRestoreCursorPositions`()`
- ::onDidSetOperatorModifier`()`
- ::onWillActivateMode`()`
- ::onDidActivateMode`()`
- ::onWillDeactivateMode`()`
- ::preemptWillDeactivateMode`()`
- ::onDidDeactivateMode`()`
- ::onDidFinishOperation`()`
- ::onDidCancelSelectList`()`
- ::subscribe`()`
- ::isMode`()`
- ::getBlockwiseSelections`()`
- ::updateSelectionProperties`()`
- ::addToClassList`()`
- ::initialize`()`
- ::isComplete`()`
- ::target: ```null```
- ::hasTarget`()`
- ::getTarget`()`
- ::requireTarget: ```false```
- ::isRequireTarget`()`
- ::requireInput: ```false```
- ::isRequireInput`()`
- ::recordable: ```false```
- ::isRecordable`()`
- ::repeated: ```false```
- ::isRepeated`()`
- ::setRepeated`()`
- ::operator: ```null```
- ::hasOperator`()`
- ::getOperator`()`
- ::setOperator`(@operator)`
- ::isAsOperatorTarget`()`
- ::abort`()`
- ::count: ```null```
- ::defaultCount: ```1```
- ::getDefaultCount`()`
- ::getCount`()`
- ::resetCount`()`
- ::isDefaultCount`()`
- ::register: ```null```
- ::getRegisterName`()`
- ::getRegisterValueAsText`(name, selection)`
- ::isDefaultRegisterName`()`
- ::countTimes`(fn)`
- ::activateMode`(mode, submode)`
- ::activateModeIfNecessary`(mode, submode)`
- ::addHover`(text, _arg, point)`
- ::new`(name, properties)`
- ::clone`(vimState)`
- ::cancelOperation`()`
- ::processOperation`()`
- ::focusSelectList`(options)`
- ::input: ```null```
- ::hasInput`()`
- ::getInput`()`
- ::focusInput`(options)`
- ::getVimEofBufferPosition`()`
- ::getVimLastBufferRow`()`
- ::getVimLastScreenRow`()`
- ::getWordBufferRangeAndKindAtBufferPosition`(point, options)`
- ::instanceof`(klassName)`
- ::isOperator`()`
- ::isMotion`()`
- ::isTextObject`()`
- ::isTarget`()`
- ::getName`()`
- ::getCursorBufferPosition`()`
- ::getCursorBufferPositions`()`
- ::getCursorPositionForSelection`(selection)`
- ::toString`()`
- ::emitWillSelectTarget`()`
- ::emitDidSelectTarget`()`
- ::emitDidSetTarget`(operator)`
- ::emitDidRestoreCursorPositions`()`

### InsertMode < Base
- ::constructor`()`: `super`: **Overridden**

### CopyFromLineAbove < InsertMode
- command: `vim-mode-plus:copy-from-line-above`
  - keymaps
    - `atom-text-editor.vim-mode-plus.insert-mode`: <kbd>ctrl-y</kbd>
- ::rowDelta: ```-1```
- ::execute`()`

### CopyFromLineBelow < CopyFromLineAbove
- command: `vim-mode-plus:copy-from-line-below`
- ::rowDelta: ```1```: **Overridden**

### InsertLastInserted < InsertMode
- command: `vim-mode-plus:insert-last-inserted`
- ::execute`()`

### InsertRegister < InsertMode
- command: `vim-mode-plus:insert-register`
  - keymaps
    - `atom-text-editor.vim-mode-plus.insert-mode`: <kbd>ctrl-r</kbd>
- ::hover: ```{ icon: '"', emoji: '"' }```
- ::requireInput: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::execute`()`

### MiscCommand < Base
- ::constructor`()`: `super`: **Overridden**

### ActivateNormalModeOnce < MiscCommand
- command: `vim-mode-plus:activate-normal-mode-once`
  - keymaps
    - `atom-text-editor.vim-mode-plus.insert-mode`: <kbd>ctrl-o</kbd>
- ::thisCommandName: ```'vim-mode-plus:activate-normal-mode-once'```
- ::execute`()`

### ReplaceModeBackspace < MiscCommand
- command: `vim-mode-plus:replace-mode-backspace`
  - keymaps
    - `atom-text-editor.vim-mode-plus.insert-mode.replace`: <kbd>ctrl-h</kbd>
    - `atom-text-editor.vim-mode-plus.insert-mode.replace`: <kbd>backspace</kbd>
- ::execute`()`

### ReverseSelections < MiscCommand
- command: `vim-mode-plus:reverse-selections`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>o</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>O</kbd>
- ::execute`()`

### BlockwiseOtherEnd < ReverseSelections
- command: `vim-mode-plus:blockwise-other-end`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>o</kbd>
- ::execute`()`: `super`: **Overridden**

### Scroll < MiscCommand
- ::scrolloff: ```2```
- ::cursorPixel: ```null```
- ::getFirstVisibleScreenRow`()`
- ::getLastVisibleScreenRow`()`
- ::getLastScreenRow`()`
- ::getCursorPixel`()`

### ScrollCursor < Scroll
- ::execute`()`
- ::moveToFirstCharacterOfLine`()`
- ::getOffSetPixelHeight`(lineDelta)`

### ScrollCursorToBottom < ScrollCursor
- command: `vim-mode-plus:scroll-cursor-to-bottom`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z -</kbd>
- ::isScrollable`()`
- ::getScrollTop`()`

### ScrollCursorToBottomLeave < ScrollCursorToBottom
- command: `vim-mode-plus:scroll-cursor-to-bottom-leave`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z b</kbd>
- ::moveToFirstCharacterOfLine: ```null```: **Overridden**

### ScrollCursorToMiddle < ScrollCursor
- command: `vim-mode-plus:scroll-cursor-to-middle`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z .</kbd>
- ::isScrollable`()`
- ::getScrollTop`()`

### ScrollCursorToMiddleLeave < ScrollCursorToMiddle
- command: `vim-mode-plus:scroll-cursor-to-middle-leave`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z z</kbd>
- ::moveToFirstCharacterOfLine: ```null```: **Overridden**

### ScrollCursorToTop < ScrollCursor
- command: `vim-mode-plus:scroll-cursor-to-top`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z enter</kbd>
- ::isScrollable`()`
- ::getScrollTop`()`

### ScrollCursorToTopLeave < ScrollCursorToTop
- command: `vim-mode-plus:scroll-cursor-to-top-leave`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z t</kbd>
- ::moveToFirstCharacterOfLine: ```null```: **Overridden**

### ScrollCursorToLeft < Scroll
- command: `vim-mode-plus:scroll-cursor-to-left`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z s</kbd>
- ::execute`()`

### ScrollCursorToRight < ScrollCursorToLeft
- command: `vim-mode-plus:scroll-cursor-to-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z e</kbd>
- ::execute`()`: **Overridden**

### ScrollDown < Scroll
- command: `vim-mode-plus:scroll-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-e</kbd>
- ::execute`()`

### ScrollUp < Scroll
- command: `vim-mode-plus:scroll-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-y</kbd>
- ::execute`()`

### ToggleFold < MiscCommand
- command: `vim-mode-plus:toggle-fold`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z a</kbd>
- ::execute`()`

### Undo < MiscCommand
- command: `vim-mode-plus:undo`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>u</kbd>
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
- ::mutate`()`: **Overridden**

### Motion < Base
- ::constructor`()`: `super`: **Overridden**
- ::inclusive: ```false```
- ::linewise: ```false```
- ::isBlockwise`()`
- ::isInclusive`()`
- ::isLinewise`()`
- ::setBufferPositionSafely`(cursor, point)`
- ::setScreenPositionSafely`(cursor, point)`
- ::execute`()`
- ::select`()`
- ::selectByMotion`(selection)`

### CurrentSelection < Motion
- ::selectionExtent: ```null```
- ::inclusive: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::execute`()`: **Overridden**
- ::moveCursor`(cursor)`
- ::select`()`: `super`: **Overridden**

### Find < Motion
- command: `vim-mode-plus:find`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>f</kbd>
- ::backwards: ```false```
- ::inclusive: ```true```: **Overridden**
- ::hover: ```{ icon: ':find:', emoji: ':mag_right:' }```
- ::offset: ```0```
- ::requireInput: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::isBackwards`()`
- ::getPoint`(fromPoint)`
- ::getCount`()`: **Overridden**
- ::moveCursor`(cursor)`

### FindBackwards < Find
- command: `vim-mode-plus:find-backwards`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>F</kbd>
- ::inclusive: ```false```: **Overridden**
- ::backwards: ```true```: **Overridden**
- ::hover: ```{ icon: ':find:', emoji: ':mag:' }```: **Overridden**

### Till < Find
- command: `vim-mode-plus:till`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>t</kbd>
- ::offset: ```1```: **Overridden**
- ::getPoint`()`: `super`: **Overridden**
- ::selectByMotion`(selection)`: `super`: **Overridden**

### TillBackwards < Till
- command: `vim-mode-plus:till-backwards`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>T</kbd>
- ::inclusive: ```false```: **Overridden**
- ::backwards: ```true```: **Overridden**

### MoveLeft < Motion
- command: `vim-mode-plus:move-left`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>h</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>left</kbd>
- ::moveCursor`(cursor)`

### MoveRight < Motion
- command: `vim-mode-plus:move-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>l</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>space</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>right</kbd>
- ::canWrapToNextLine`(cursor)`
- ::moveCursor`(cursor)`

### MoveToBeginningOfLine < Motion
- command: `vim-mode-plus:move-to-beginning-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>0</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>home</kbd>
- ::getPoint`(_arg)`
- ::moveCursor`(cursor)`

### MoveToColumn < Motion
- command: `vim-mode-plus:move-to-column`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>|</kbd>
- ::getCount`()`: **Overridden**
- ::getPoint`(_arg)`
- ::moveCursor`(cursor)`

### MoveToEndOfWord < Motion
- command: `vim-mode-plus:move-to-end-of-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>e</kbd>
- ::wordRegex: ```null```
- ::inclusive: ```true```: **Overridden**
- ::moveToNextEndOfWord`(cursor)`
- ::moveCursor`(cursor)`

### MoveToEndOfAlphanumericWord < MoveToEndOfWord
- command: `vim-mode-plus:move-to-end-of-alphanumeric-word`
- ::wordRegex: ```/\w+/```: **Overridden**

### MoveToEndOfSmartWord < MoveToEndOfWord
- command: `vim-mode-plus:move-to-end-of-smart-word`
- ::wordRegex: ```/[\w-]+/```: **Overridden**

### MoveToEndOfWholeWord < MoveToEndOfWord
- command: `vim-mode-plus:move-to-end-of-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>E</kbd>
- ::wordRegex: ```/\S+/```: **Overridden**

### MoveToFirstCharacterOfLine < Motion
- command: `vim-mode-plus:move-to-first-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>^</kbd>
- ::moveCursor`(cursor)`
- ::getPoint`(cursor)`

### MoveToFirstCharacterOfLineDown < MoveToFirstCharacterOfLine
- command: `vim-mode-plus:move-to-first-character-of-line-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>+</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>enter</kbd>
- ::linewise: ```true```: **Overridden**
- ::moveCursor`(cursor)`: `super`: **Overridden**

### MoveToFirstCharacterOfLineAndDown < MoveToFirstCharacterOfLineDown
- command: `vim-mode-plus:move-to-first-character-of-line-and-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>\_</kbd>
- ::defaultCount: ```0```: **Overridden**
- ::getCount`()`: **Overridden**

### MoveToFirstCharacterOfLineUp < MoveToFirstCharacterOfLine
- command: `vim-mode-plus:move-to-first-character-of-line-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>-</kbd>
- ::linewise: ```true```: **Overridden**
- ::moveCursor`(cursor)`: `super`: **Overridden**

### MoveToFirstLine < Motion
- command: `vim-mode-plus:move-to-first-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g g</kbd>
- ::linewise: ```true```: **Overridden**
- ::defaultCount: ```null```: **Overridden**
- ::moveCursor`(cursor)`
- ::getPoint`()`
- ::getRow`()`
- ::getDefaultRow`()`

### MoveToLastLine < MoveToFirstLine
- command: `vim-mode-plus:move-to-last-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>G</kbd>
- ::getDefaultRow`()`: **Overridden**

### MoveToLineByPercent < MoveToFirstLine
- command: `vim-mode-plus:move-to-line-by-percent`
  - keymaps
    - `atom-text-editor.vim-mode-plus.with-count:not(.insert-mode)`: <kbd>%</kbd>
- ::getRow`()`: **Overridden**

### MoveToLastCharacterOfLine < Motion
- command: `vim-mode-plus:move-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>$</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>end</kbd>
- ::getCount`()`: **Overridden**
- ::getPoint`(_arg)`
- ::moveCursor`(cursor)`

### MoveToLastNonblankCharacterOfLineAndDown < Motion
- command: `vim-mode-plus:move-to-last-nonblank-character-of-line-and-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g \_</kbd>
- ::inclusive: ```true```: **Overridden**
- ::getCount`()`: **Overridden**
- ::moveCursor`(cursor)`
- ::getPoint`(_arg)`

### MoveToMark < Motion
- command: `vim-mode-plus:move-to-mark`
- ::requireInput: ```true```: **Overridden**
- ::hover: ```{ icon: ':move-to-mark:`', emoji: ':round_pushpin:`' }```
- ::input: ```null```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::getPoint`(fromPoint)`
- ::moveCursor`(cursor)`

### MoveToMarkLine < MoveToMark
- command: `vim-mode-plus:move-to-mark-line`
- ::hover: ```{ icon: ':move-to-mark:\'', emoji: ':round_pushpin:\'' }```: **Overridden**
- ::linewise: ```true```: **Overridden**

### MoveToNextParagraph < Motion
- command: `vim-mode-plus:move-to-next-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>}</kbd>
- ::direction: ```'next'```
- ::moveCursor`(cursor)`
- ::getPoint`(fromPoint)`

### MoveToPreviousParagraph < MoveToNextParagraph
- command: `vim-mode-plus:move-to-previous-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>{</kbd>
- ::direction: ```'previous'```: **Overridden**

### MoveToNextWord < Motion
- command: `vim-mode-plus:move-to-next-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>w</kbd>
- ::wordRegex: ```null```
- ::getPoint`(cursor)`
- ::moveCursor`(cursor)`

### MoveToNextAlphanumericWord < MoveToNextWord
- command: `vim-mode-plus:move-to-next-alphanumeric-word`
- ::wordRegex: ```/\w+/g```: **Overridden**

### MoveToNextSmartWord < MoveToNextWord
- command: `vim-mode-plus:move-to-next-smart-word`
- ::wordRegex: ```/[\w-]+/g```: **Overridden**

### MoveToNextWholeWord < MoveToNextWord
- command: `vim-mode-plus:move-to-next-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>W</kbd>
- ::wordRegex: ```/^\s*$|\S+/g```: **Overridden**

### MoveToPair < Motion
- command: `vim-mode-plus:move-to-pair`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>%</kbd>
- ::inclusive: ```true```: **Overridden**
- ::member: ```[ 'Parenthesis', 'CurlyBracket', 'SquareBracket', 'AngleBracket' ]```
- ::moveCursor`(cursor)`
- ::getPoint`(cursor)`

### MoveToPositionByScope < Motion
- ::direction: ```'backward'```
- ::scope: ```'.'```
- ::getPoint`(fromPoint)`
- ::moveCursor`(cursor)`

### MoveToPreviousNumber < MoveToPositionByScope
- command: `vim-mode-plus:move-to-previous-number`
- ::direction: ```'backward'```: **Overridden**
- ::scope: ```'constant.numeric'```: **Overridden**

### MoveToNextNumber < MoveToPreviousNumber
- command: `vim-mode-plus:move-to-next-number`
- ::direction: ```'forward'```: **Overridden**

### MoveToPreviousString < MoveToPositionByScope
- command: `vim-mode-plus:move-to-previous-string`
- ::direction: ```'backward'```: **Overridden**
- ::scope: ```'string.begin'```: **Overridden**

### MoveToNextString < MoveToPreviousString
- command: `vim-mode-plus:move-to-next-string`
- ::direction: ```'forward'```: **Overridden**

### MoveToPreviousFoldStart < Motion
- command: `vim-mode-plus:move-to-previous-fold-start`
- ::linewise: ```false```: **Overridden**
- ::which: ```'start'```
- ::direction: ```'prev'```
- ::initialize`()`: `super`: **Overridden**
- ::getFoldRows`(which)`
- ::getScanRows`(cursor)`
- ::detectRow`(cursor)`
- ::moveCursor`(cursor)`

### MoveToNextFoldStart < MoveToPreviousFoldStart
- command: `vim-mode-plus:move-to-next-fold-start`
- ::direction: ```'next'```: **Overridden**

### MoveToPreviousFoldEnd < MoveToPreviousFoldStart
- command: `vim-mode-plus:move-to-previous-fold-end`
- ::which: ```'end'```: **Overridden**

### MoveToNextFoldEnd < MoveToPreviousFoldEnd
- command: `vim-mode-plus:move-to-next-fold-end`
- ::direction: ```'next'```: **Overridden**

### MoveToPreviousFoldStartWithSameIndent < MoveToPreviousFoldStart
- command: `vim-mode-plus:move-to-previous-fold-start-with-same-indent`
- ::detectRow`(cursor)`: **Overridden**

### MoveToNextFoldStartWithSameIndent < MoveToPreviousFoldStartWithSameIndent
- command: `vim-mode-plus:move-to-next-fold-start-with-same-indent`
- ::direction: ```'next'```: **Overridden**

### MoveToPreviousFunction < MoveToPreviousFoldStart
- command: `vim-mode-plus:move-to-previous-function`
- ::direction: ```'prev'```: **Overridden**
- ::detectRow`(cursor)`: **Overridden**

### MoveToNextFunction < MoveToPreviousFunction
- command: `vim-mode-plus:move-to-next-function`
- ::direction: ```'next'```: **Overridden**

### MoveToPreviousWord < Motion
- command: `vim-mode-plus:move-to-previous-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>b</kbd>
- ::wordRegex: ```null```
- ::moveCursor`(cursor)`

### MoveToPreviousAlphanumericWord < MoveToPreviousWord
- command: `vim-mode-plus:move-to-previous-alphanumeric-word`
- ::wordRegex: ```/\w+/```: **Overridden**

### MoveToPreviousSmartWord < MoveToPreviousWord
- command: `vim-mode-plus:move-to-previous-smart-word`
- ::wordRegex: ```/[\w-]+/```: **Overridden**

### MoveToPreviousWholeWord < MoveToPreviousWord
- command: `vim-mode-plus:move-to-previous-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>B</kbd>
- ::wordRegex: ```/^\s*$|\S+/```: **Overridden**

### MoveToRelativeLine < Motion
- ::linewise: ```true```: **Overridden**
- ::moveCursor`(cursor)`
- ::getCount`()`: **Overridden**
- ::getPoint`(_arg)`

### MoveToRelativeLineWithMinimum < MoveToRelativeLine
- ::min: ```0```
- ::getCount`()`: **Overridden**

### MoveToTopOfScreen < Motion
- command: `vim-mode-plus:move-to-top-of-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>H</kbd>
- ::linewise: ```true```: **Overridden**
- ::scrolloff: ```2```
- ::defaultCount: ```0```: **Overridden**
- ::getCount`()`: **Overridden**
- ::moveCursor`(cursor)`
- ::getPoint`()`
- ::getScrolloff`()`
- ::getRow`()`

### MoveToBottomOfScreen < MoveToTopOfScreen
- command: `vim-mode-plus:move-to-bottom-of-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>L</kbd>
- ::getRow`()`: **Overridden**

### MoveToMiddleOfScreen < MoveToTopOfScreen
- command: `vim-mode-plus:move-to-middle-of-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>M</kbd>
- ::getRow`()`: **Overridden**

### MoveUp < Motion
- command: `vim-mode-plus:move-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>k</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>up</kbd>
- ::linewise: ```true```: **Overridden**
- ::getPoint`(cursor)`
- ::getRow`(row)`
- ::moveCursor`(cursor)`

### MoveDown < MoveUp
- command: `vim-mode-plus:move-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>j</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>down</kbd>
- ::linewise: ```true```: **Overridden**
- ::getRow`(row)`: **Overridden**

### MoveUpScreen < Motion
- command: `vim-mode-plus:move-up-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g k</kbd>
- ::linewise: ```true```: **Overridden**
- ::direction: ```'up'```
- ::moveCursor`(cursor)`

### MoveDownScreen < MoveUpScreen
- command: `vim-mode-plus:move-down-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g j</kbd>
- ::linewise: ```true```: **Overridden**
- ::direction: ```'down'```: **Overridden**
- ::moveCursor`(cursor)`: **Overridden**

### MoveUpToEdge < Motion
- command: `vim-mode-plus:move-up-to-edge`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>[</kbd>
- ::linewise: ```true```: **Overridden**
- ::direction: ```'up'```
- ::moveCursor`(cursor)`
- ::getPoint`(fromPoint)`
- ::getScanRows`(_arg)`
- ::isMovablePoint`(point)`
- ::isEdge`(point)`
- ::isValidStoppablePoint`(_arg)`
- ::isStoppablePoint`(point)`
- ::isNonBlankPoint`(point)`

### MoveDownToEdge < MoveUpToEdge
- command: `vim-mode-plus:move-down-to-edge`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>]</kbd>
- ::direction: ```'down'```: **Overridden**

### ScrollFullScreenDown < Motion
- command: `vim-mode-plus:scroll-full-screen-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-f</kbd>
- ::amountOfPage: ```1```
- ::isSmoothScrollEnabled`()`
- ::getSmoothScrollDuation`()`
- ::getPixelRectTopForSceenRow`(row)`
- ::smoothScroll`(fromRow, toRow, options)`
- ::highlightScreenRow`(screenRow)`
- ::getAmountOfRows`()`
- ::getPoint`(cursor)`
- ::moveCursor`(cursor)`

### ScrollFullScreenUp < ScrollFullScreenDown
- command: `vim-mode-plus:scroll-full-screen-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-b</kbd>
- ::amountOfPage: ```-1```: **Overridden**

### ScrollHalfScreenDown < ScrollFullScreenDown
- command: `vim-mode-plus:scroll-half-screen-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-d</kbd>
- ::amountOfPage: ```0.5```: **Overridden**

### ScrollHalfScreenUp < ScrollHalfScreenDown
- command: `vim-mode-plus:scroll-half-screen-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-u</kbd>
- ::amountOfPage: ```-0.5```: **Overridden**

### SearchBase < Motion
- ::backwards: ```false```
- ::useRegexp: ```true```
- ::configScope: ```null```
- ::updateSearchHistory: ```true```
- ::scanRanges: ```null```
- ::landingPoint: ```null```
- ::defaultLandingPoint: ```'start'```
- ::caseSensitivity: ```null```
- ::quiet: ```false```
- ::isQuiet`()`
- ::getCount`()`: **Overridden**
- ::isBackwards`()`
- ::getVisualEffectFor`(key)`
- ::needToUpdateSearchHistory`()`
- ::isCaseSensitive`(term)`
- ::getCaseSensitivity`()`
- ::finish`()`
- ::flashScreen`()`
- ::getLandingPoint`()`
- ::getPoint`(cursor)`
- ::moveCursor`(cursor)`
- ::getFromPoint`(cursor)`
- ::getScanRanges`()`
- ::getMatchList`(cursor, input)`
- ::visitMatch`(direction, options)`

### RepeatSearch < SearchBase
- command: `vim-mode-plus:repeat-search`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>n</kbd>
- ::initialize`()`: `super`: **Overridden**

### RepeatSearchReverse < RepeatSearch
- command: `vim-mode-plus:repeat-search-reverse`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>N</kbd>
- ::isBackwards`()`: **Overridden**

### Search < SearchBase
- command: `vim-mode-plus:search`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>/</kbd>
- ::configScope: ```'Search'```: **Overridden**
- ::requireInput: ```true```: **Overridden**
- ::isIncrementalSearch`()`
- ::initialize`()`: `super`: **Overridden**
- ::activateIncrementalSearch`()`
- ::visitCursors`()`
- ::getPattern`(term)`

### SearchBackwards < Search
- command: `vim-mode-plus:search-backwards`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>?</kbd>
- ::backwards: ```true```: **Overridden**

### SearchCurrentLine < Search
- command: `vim-mode-plus:search-current-line`
- ::quiet: ```true```: **Overridden**
- ::getScanRanges`()`: **Overridden**

### SearchCurrentLineBackwards < SearchCurrentLine
- command: `vim-mode-plus:search-current-line-backwards`
- ::backwards: ```true```: **Overridden**

### SearchCurrentWord < SearchBase
- command: `vim-mode-plus:search-current-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>*</kbd>
- ::configScope: ```'SearchCurrentWord'```: **Overridden**
- ::getInput`()`: **Overridden**
- ::getPattern`(term)`
- ::getNextNonWhiteSpacePoint`(from)`
- ::getCurrentWordBufferRange`()`

### SearchCurrentWordBackwards < SearchCurrentWord
- command: `vim-mode-plus:search-current-word-backwards`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>#</kbd>
- ::backwards: ```true```: **Overridden**

### Operator < Base
- ::constructor`()`: `super`: **Overridden**
- ::requireTarget: ```true```: **Overridden**
- ::recordable: ```true```: **Overridden**
- ::wise: ```null```
- ::occurrence: ```false```
- ::patternForOccurrence: ```null```
- ::stayOnLinewise: ```false```
- ::stayAtSamePosition: ```null```
- ::clipToMutationEndOnStay: ```true```
- ::useMarkerForStay: ```false```
- ::restorePositions: ```true```
- ::restorePositionsToMutationEnd: ```false```
- ::flashTarget: ```true```
- ::trackChange: ```false```
- ::acceptPresetOccurrence: ```true```
- ::acceptPersistentSelection: ```true```
- ::needStay`()`
- ::getStayParam`()`
- ::isOccurrence`()`
- ::setMarkForChange`(range)`
- ::needFlash`()`
- ::flashIfNecessary`(ranges)`
- ::flashChangeIfNecessary`()`
- ::trackChangeIfNecessary`()`
- ::getImplicitTarget`()`
- ::canSelectPersistentSelection`()`
- ::setOccurrence`(type)`
- ::addOccurrencePattern`(pattern)`
- ::setTarget`(@target)`
- ::forceTargetWise`()`
- ::setTextToRegisterForSelection`(selection)`
- ::setTextToRegister`(text, selection)`
- ::execute`()`
- ::selectOccurrence`()`
- ::selectTarget`()`
- ::restoreCursorPositionsIfNecessary`()`

### ActivateInsertMode < Operator
- command: `vim-mode-plus:activate-insert-mode`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>i</kbd>
- ::requireTarget: ```false```: **Overridden**
- ::flashTarget: ```false```: **Overridden**
- ::checkpoint: ```null```
- ::finalSubmode: ```null```
- ::supportInsertionCount: ```true```
- ::observeWillDeactivateMode`()`
- ::initialize`()`: `super`: **Overridden**
- ::setCheckpoint`(purpose)`
- ::getCheckpoint`(purpose)`
- ::saveInsertedText`(@insertedText)`
- ::getInsertedText`()`
- ::repeatInsert`(selection, text)`
- ::getInsertionCount`()`
- ::execute`()`: **Overridden**

### ActivateReplaceMode < ActivateInsertMode
- command: `vim-mode-plus:activate-replace-mode`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>R</kbd>
- ::finalSubmode: ```'replace'```: **Overridden**
- ::repeatInsert`(selection, text)`: **Overridden**

### Change < ActivateInsertMode
- command: `vim-mode-plus:change`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>c</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>s</kbd>
- ::requireTarget: ```true```: **Overridden**
- ::trackChange: ```true```: **Overridden**
- ::supportInsertionCount: ```false```: **Overridden**
- ::execute`()`: `super`: **Overridden**

### ChangeOccurrence < Change
- command: `vim-mode-plus:change-occurrence`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.is-narrowed`: <kbd>ctrl-cmd-c</kbd>
- ::occurrence: ```true```: **Overridden**

### ChangeOccurrenceInAFunctionOrInnerParagraph < ChangeOccurrence
- command: `vim-mode-plus:change-occurrence-in-a-function-or-inner-paragraph`
- ::target: ```'AFunctionOrInnerParagraph'```: **Overridden**

### ChangeOccurrenceInAPersistentSelection < ChangeOccurrence
- command: `vim-mode-plus:change-occurrence-in-a-persistent-selection`
- ::target: ```'APersistentSelection'```: **Overridden**

### ChangeToLastCharacterOfLine < Change
- command: `vim-mode-plus:change-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>C</kbd>
- ::target: ```'MoveToLastCharacterOfLine'```: **Overridden**
- ::execute`()`: `super`: **Overridden**

### Substitute < Change
- command: `vim-mode-plus:substitute`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>s</kbd>
- ::target: ```'MoveRight'```: **Overridden**

### SubstituteLine < Change
- command: `vim-mode-plus:substitute-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>S</kbd>
- ::target: ```'MoveToRelativeLine'```: **Overridden**

### InsertAboveWithNewline < ActivateInsertMode
- command: `vim-mode-plus:insert-above-with-newline`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>O</kbd>
- ::execute`()`: `super`: **Overridden**
- ::insertNewline`()`
- ::repeatInsert`(selection, text)`: **Overridden**

### InsertBelowWithNewline < InsertAboveWithNewline
- command: `vim-mode-plus:insert-below-with-newline`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>o</kbd>
- ::insertNewline`()`: **Overridden**

### InsertAfter < ActivateInsertMode
- command: `vim-mode-plus:insert-after`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>a</kbd>
- ::execute`()`: `super`: **Overridden**

### InsertAfterEndOfLine < ActivateInsertMode
- command: `vim-mode-plus:insert-after-end-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>A</kbd>
- ::execute`()`: `super`: **Overridden**

### InsertAtBeginningOfLine < ActivateInsertMode
- command: `vim-mode-plus:insert-at-beginning-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>I</kbd>
- ::execute`()`: `super`: **Overridden**

### InsertAtLastInsert < ActivateInsertMode
- command: `vim-mode-plus:insert-at-last-insert`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>g i</kbd>
- ::execute`()`: `super`: **Overridden**

### InsertByTarget < ActivateInsertMode
- ::requireTarget: ```true```: **Overridden**
- ::which: ```null```
- ::execute`()`: `super`: **Overridden**

### InsertAtEndOfInnerSmartWord < InsertByTarget
- command: `vim-mode-plus:insert-at-end-of-inner-smart-word`
- ::which: ```'end'```: **Overridden**
- ::target: ```'InnerSmartWord'```: **Overridden**

### InsertAtEndOfTarget < InsertByTarget
- command: `vim-mode-plus:insert-at-end-of-target`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode.has-occurrence`: <kbd>A</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>A</kbd>
- ::which: ```'end'```: **Overridden**

### InsertAtStartOfSearchCurrentLine < InsertAtEndOfTarget
- command: `vim-mode-plus:insert-at-start-of-search-current-line`
- ::defaultLandingPoint: ```'start'```
- ::initialize`()`: `super`: **Overridden**

### InsertAtEndOfSearchCurrentLine < InsertAtStartOfSearchCurrentLine
- command: `vim-mode-plus:insert-at-end-of-search-current-line`
- ::defaultLandingPoint: ```'end'```: **Overridden**

### InsertAtHeadOfTarget < InsertByTarget
- command: `vim-mode-plus:insert-at-head-of-target`
- ::which: ```'head'```: **Overridden**

### InsertAtNextFoldStart < InsertAtHeadOfTarget
- command: `vim-mode-plus:insert-at-next-fold-start`
- ::target: ```'MoveToNextFoldStart'```: **Overridden**

### InsertAtPreviousFoldStart < InsertAtHeadOfTarget
- command: `vim-mode-plus:insert-at-previous-fold-start`
- ::target: ```'MoveToPreviousFoldStart'```: **Overridden**

### InsertAtStartOfInnerSmartWord < InsertByTarget
- command: `vim-mode-plus:insert-at-start-of-inner-smart-word`
- ::which: ```'start'```: **Overridden**
- ::target: ```'InnerSmartWord'```: **Overridden**

### InsertAtStartOfTarget < InsertByTarget
- command: `vim-mode-plus:insert-at-start-of-target`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode.has-occurrence`: <kbd>I</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>I</kbd>
- ::which: ```'start'```: **Overridden**

### InsertAtTailOfTarget < InsertByTarget
- command: `vim-mode-plus:insert-at-tail-of-target`
- ::which: ```'tail'```: **Overridden**

### CreatePersistentSelection < Operator
- command: `vim-mode-plus:create-persistent-selection`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>enter</kbd>
- ::flashTarget: ```false```: **Overridden**
- ::stayAtSamePosition: ```true```: **Overridden**
- ::acceptPresetOccurrence: ```false```: **Overridden**
- ::acceptPersistentSelection: ```false```: **Overridden**
- ::mutateSelection`(selection)`
- ::execute`()`: `super`: **Overridden**

### TogglePersistentSelection < CreatePersistentSelection
- command: `vim-mode-plus:toggle-persistent-selection`
- ::isComplete`()`: `super`: **Overridden**
- ::execute`()`: `super`: **Overridden**

### Delete < Operator
- command: `vim-mode-plus:delete`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>d</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>x</kbd>
- ::hover: ```{ icon: ':delete:', emoji: ':scissors:' }```
- ::trackChange: ```true```: **Overridden**
- ::flashTarget: ```false```: **Overridden**
- ::execute`()`: `super`: **Overridden**
- ::mutateSelection`(selection)`
- ::requestAdjustCursorPositions`()`
- ::adjustCursor`(cursor)`

### DeleteLeft < Delete
- command: `vim-mode-plus:delete-left`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>X</kbd>
- ::target: ```'MoveLeft'```: **Overridden**

### DeleteLine < Delete
- command: `vim-mode-plus:delete-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>D</kbd>
- ::wise: ```'linewise'```: **Overridden**

### DeleteOccurrenceInAFunctionOrInnerParagraph < Delete
- command: `vim-mode-plus:delete-occurrence-in-a-function-or-inner-paragraph`
- ::occurrence: ```true```: **Overridden**
- ::target: ```'AFunctionOrInnerParagraph'```: **Overridden**

### DeleteRight < Delete
- command: `vim-mode-plus:delete-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>x</kbd>
- ::target: ```'MoveRight'```: **Overridden**
- ::hover: ```null```: **Overridden**

### DeleteToLastCharacterOfLine < Delete
- command: `vim-mode-plus:delete-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>D</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>D</kbd>
- ::target: ```'MoveToLastCharacterOfLine'```: **Overridden**
- ::execute`()`: `super`: **Overridden**

### Increase < Operator
- command: `vim-mode-plus:increase`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-a</kbd>
- ::requireTarget: ```false```: **Overridden**
- ::step: ```1```
- ::execute`()`: **Overridden**
- ::increaseNumber`(cursor, scanRange, pattern)`

### Decrease < Increase
- command: `vim-mode-plus:decrease`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-x</kbd>
- ::step: ```-1```: **Overridden**

### IncrementNumber < Operator
- command: `vim-mode-plus:increment-number`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g ctrl-a</kbd>
- ::displayName: ```'Increment ++'```
- ::step: ```1```
- ::baseNumber: ```null```
- ::execute`()`: **Overridden**
- ::replaceNumber`(scanRange, pattern)`
- ::getNewText`(text)`

### DecrementNumber < IncrementNumber
- command: `vim-mode-plus:decrement-number`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g ctrl-x</kbd>
- ::displayName: ```'Decrement --'```: **Overridden**
- ::step: ```-1```: **Overridden**

### PutBefore < Operator
- command: `vim-mode-plus:put-before`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>P</kbd>
- ::restorePositions: ```false```: **Overridden**
- ::location: ```'before'```
- ::initialize`()`: **Overridden**
- ::mutateSelection`(selection)`
- ::paste`(selection, text, _arg)`
- ::pasteLinewise`(selection, text)`
- ::pasteCharacterwise`(selection, text)`

### PutAfter < PutBefore
- command: `vim-mode-plus:put-after`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>p</kbd>
- ::location: ```'after'```: **Overridden**

### PutBeforeAndSelect < PutBefore
- command: `vim-mode-plus:put-before-and-select`
- ::selectPastedText: ```true```
- ::activateMode`()`: `super('visual', submode)`: **Overridden**

### PutAfterAndSelect < PutBeforeAndSelect
- command: `vim-mode-plus:put-after-and-select`
- ::location: ```'after'```: **Overridden**

### Select < Operator
- ::flashTarget: ```false```: **Overridden**
- ::recordable: ```false```: **Overridden**
- ::acceptPresetOccurrence: ```false```: **Overridden**
- ::acceptPersistentSelection: ```false```: **Overridden**
- ::canChangeMode`()`
- ::execute`()`: **Overridden**

### SelectLatestChange < Select
- command: `vim-mode-plus:select-latest-change`
- ::target: ```'ALatestChange'```: **Overridden**

### SelectPersistentSelection < Select
- command: `vim-mode-plus:select-persistent-selection`
  - keymaps
    - `atom-text-editor.vim-mode-plus.has-persistent-selection:not(.insert-mode)`: <kbd>ctrl-cmd-g</kbd>
- ::target: ```'APersistentSelection'```: **Overridden**

### SelectPreviousSelection < Select
- command: `vim-mode-plus:select-previous-selection`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>g v</kbd>
- ::target: ```'PreviousSelection'```: **Overridden**
- ::execute`()`: **Overridden**

### SelectOccurrence < Operator
- command: `vim-mode-plus:select-occurrence`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g cmd-d</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode.is-narrowed`: <kbd>cmd-d</kbd>
- ::occurrence: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::execute`()`: **Overridden**

### SelectOccurrenceInAFunctionOrInnerParagraph < SelectOccurrence
- command: `vim-mode-plus:select-occurrence-in-a-function-or-inner-paragraph`
- ::target: ```'AFunctionOrInnerParagraph'```: **Overridden**

### TogglePresetOccurrence < Operator
- command: `vim-mode-plus:toggle-preset-occurrence`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g o</kbd>
- ::flashTarget: ```false```: **Overridden**
- ::requireTarget: ```false```: **Overridden**
- ::stayAtSamePosition: ```true```: **Overridden**
- ::acceptPresetOccurrence: ```false```: **Overridden**
- ::execute`()`: **Overridden**

### TransformString < Operator
- @registerToSelectList`()`
- ::trackChange: ```true```: **Overridden**
- ::stayOnLinewise: ```true```: **Overridden**
- ::autoIndent: ```false```
- ::mutateSelection`(selection, stopMutation)`

### CamelCase < TransformString
- command: `vim-mode-plus:camel-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g c</kbd>
- @registerToSelectList`()`
- ::displayName: ```'Camelize'```
- ::hover: ```{ icon: ':camel-case:', emoji: ':camel:' }```
- ::getNewText`(text)`

### ChangeOrder < TransformString
- @registerToSelectList`()`
- ::wise: ```'linewise'```: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**

### Reverse < ChangeOrder
- command: `vim-mode-plus:reverse`
- @registerToSelectList`()`
- ::getNewRows`(rows)`

### Sort < ChangeOrder
- command: `vim-mode-plus:sort`
- @registerToSelectList`()`
- ::getNewRows`(rows)`

### CompactSpaces < TransformString
- command: `vim-mode-plus:compact-spaces`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g space</kbd>
- @registerToSelectList`()`
- ::displayName: ```'Compact space'```
- ::getNewText`(text)`

### DashCase < TransformString
- command: `vim-mode-plus:dash-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g -</kbd>
- @registerToSelectList`()`
- ::displayName: ```'Dasherize -'```
- ::hover: ```{ icon: ':dash-case:', emoji: ':dash:' }```
- ::getNewText`(text)`

### DecodeUriComponent < TransformString
- command: `vim-mode-plus:decode-uri-component`
- @registerToSelectList`()`
- ::displayName: ```'Decode URI Component %%'```
- ::hover: ```{ icon: 'decodeURI', emoji: 'decodeURI' }```
- ::getNewText`(text)`

### EncodeUriComponent < TransformString
- command: `vim-mode-plus:encode-uri-component`
- @registerToSelectList`()`
- ::displayName: ```'Encode URI Component %'```
- ::hover: ```{ icon: 'encodeURI', emoji: 'encodeURI' }```
- ::getNewText`(text)`

### Indent < TransformString
- command: `vim-mode-plus:indent`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>></kbd>
- @registerToSelectList`()`
- ::hover: ```{ icon: ':indent:', emoji: ':point_right:' }```
- ::stayOnLinewise: ```false```: **Overridden**
- ::useMarkerForStay: ```true```: **Overridden**
- ::clipToMutationEndOnStay: ```false```: **Overridden**
- ::execute`()`: `super`: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**

### AutoIndent < Indent
- command: `vim-mode-plus:auto-indent`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>=</kbd>
- @registerToSelectList`()`
- ::hover: ```{ icon: ':auto-indent:', emoji: ':open_hands:' }```: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**

### Outdent < Indent
- command: `vim-mode-plus:outdent`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd><</kbd>
- @registerToSelectList`()`
- ::hover: ```{ icon: ':outdent:', emoji: ':point_left:' }```: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**

### Join < TransformString
- command: `vim-mode-plus:join`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>J</kbd>
- @registerToSelectList`()`
- ::target: ```'MoveToRelativeLine'```: **Overridden**
- ::flashTarget: ```false```: **Overridden**
- ::restorePositions: ```false```: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**

### JoinWithKeepingSpace < TransformString
- command: `vim-mode-plus:join-with-keeping-space`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g J</kbd>
- @registerToSelectList`()`
- ::input: ```''```: **Overridden**
- ::requireTarget: ```false```: **Overridden**
- ::trim: ```false```
- ::initialize`()`: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**
- ::join`(rows)`

### JoinByInput < JoinWithKeepingSpace
- command: `vim-mode-plus:join-by-input`
- @registerToSelectList`()`
- ::hover: ```{ icon: ':join:', emoji: ':couple:' }```
- ::requireInput: ```true```: **Overridden**
- ::input: ```null```: **Overridden**
- ::trim: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::join`(rows)`: **Overridden**

### JoinByInputWithKeepingSpace < JoinByInput
- command: `vim-mode-plus:join-by-input-with-keeping-space`
- @registerToSelectList`()`
- ::trim: ```false```: **Overridden**
- ::join`(rows)`: **Overridden**

### LowerCase < TransformString
- command: `vim-mode-plus:lower-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g u</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>u</kbd>
- @registerToSelectList`()`
- ::hover: ```{ icon: ':lower-case:', emoji: ':point_down:' }```
- ::displayName: ```'Lower'```
- ::getNewText`(text)`

### PascalCase < TransformString
- command: `vim-mode-plus:pascal-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g C</kbd>
- @registerToSelectList`()`
- ::displayName: ```'Pascalize'```
- ::hover: ```{ icon: ':pascal-case:', emoji: ':triangular_ruler:' }```
- ::getNewText`(text)`

### Replace < TransformString
- command: `vim-mode-plus:replace`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>r</kbd>
- @registerToSelectList`()`
- ::input: ```null```: **Overridden**
- ::hover: ```{ icon: ':replace:', emoji: ':tractor:' }```
- ::requireInput: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::getInput`()`: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**

### ReplaceAndMoveRight < Replace
- command: `vim-mode-plus:replace-and-move-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>r</kbd>
- @registerToSelectList`()`
- ::target: ```'MoveRight'```: **Overridden**
- ::mutateSelection`(selection)`: `super`: **Overridden**

### ReplaceWithRegister < TransformString
- command: `vim-mode-plus:replace-with-register`
- @registerToSelectList`()`
- ::hover: ```{ icon: ':replace-with-register:', emoji: ':pencil:' }```
- ::getNewText`(text)`

### SnakeCase < TransformString
- command: `vim-mode-plus:snake-case`
- @registerToSelectList`()`
- ::displayName: ```'Underscore _'```
- ::hover: ```{ icon: ':snake-case:', emoji: ':snake:' }```
- ::getNewText`(text)`

### SplitByCharacter < TransformString
- command: `vim-mode-plus:split-by-character`
- @registerToSelectList`()`
- ::getNewText`(text)`

### SplitString < TransformString
- command: `vim-mode-plus:split-string`
- @registerToSelectList`()`
- ::hover: ```{ icon: ':split-string:', emoji: ':hocho:' }```
- ::requireInput: ```true```: **Overridden**
- ::input: ```null```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::getNewText`(text)`

### Surround < TransformString
- command: `vim-mode-plus:surround`
- @registerToSelectList`()`
- ::displayName: ```'Surround ()'```
- ::hover: ```{ icon: ':surround:', emoji: ':two_women_holding_hands:' }```
- ::pairs: ```[ [ '[', ']' ], [ '(', ')' ], [ '{', '}' ], [ '<', '>' ] ]```
- ::input: ```null```: **Overridden**
- ::charsMax: ```1```
- ::requireInput: ```true```: **Overridden**
- ::autoIndent: ```false```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::onConfirm`(@input)`
- ::getPair`(char)`
- ::surround`(text, char, options)`
- ::getNewText`(text)`

### DeleteSurround < Surround
- command: `vim-mode-plus:delete-surround`
- @registerToSelectList`()`
- ::pairChars: ```'[](){}'```
- ::requireTarget: ```false```: **Overridden**
- ::onConfirm`(@input)`: **Overridden**
- ::getNewText`(text)`: **Overridden**

### ChangeSurround < DeleteSurround
- command: `vim-mode-plus:change-surround`
- @registerToSelectList`()`
- ::charsMax: ```2```: **Overridden**
- ::char: ```null```
- ::onConfirm`(input)`: `super(from)`: **Overridden**
- ::getNewText`(text)`: `super`: **Overridden**

### ChangeSurroundAnyPair < ChangeSurround
- command: `vim-mode-plus:change-surround-any-pair`
- @registerToSelectList`()`
- ::charsMax: ```1```: **Overridden**
- ::target: ```'AAnyPair'```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::onConfirm`(@char)`: **Overridden**

### ChangeSurroundAnyPairAllowForwarding < ChangeSurroundAnyPair
- command: `vim-mode-plus:change-surround-any-pair-allow-forwarding`
- @registerToSelectList`()`
- ::target: ```'AAnyPairAllowForwarding'```: **Overridden**

### DeleteSurroundAnyPair < DeleteSurround
- command: `vim-mode-plus:delete-surround-any-pair`
- @registerToSelectList`()`
- ::requireInput: ```false```: **Overridden**
- ::target: ```'AAnyPair'```: **Overridden**

### DeleteSurroundAnyPairAllowForwarding < DeleteSurroundAnyPair
- command: `vim-mode-plus:delete-surround-any-pair-allow-forwarding`
- @registerToSelectList`()`
- ::target: ```'AAnyPairAllowForwarding'```: **Overridden**

### MapSurround < Surround
- command: `vim-mode-plus:map-surround`
- @registerToSelectList`()`
- ::occurrence: ```true```: **Overridden**
- ::patternForOccurrence: ```/\w+/g```: **Overridden**

### SurroundSmartWord < Surround
- command: `vim-mode-plus:surround-smart-word`
- @registerToSelectList`()`
- ::target: ```'InnerSmartWord'```: **Overridden**

### SurroundWord < Surround
- command: `vim-mode-plus:surround-word`
- @registerToSelectList`()`
- ::target: ```'InnerWord'```: **Overridden**

### SwapWithRegister < TransformString
- command: `vim-mode-plus:swap-with-register`
- @registerToSelectList`()`
- ::getNewText`(text, selection)`

### TitleCase < TransformString
- command: `vim-mode-plus:title-case`
- @registerToSelectList`()`
- ::displayName: ```'Titlize'```
- ::getNewText`(text)`

### ToggleCase < TransformString
- command: `vim-mode-plus:toggle-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g ~</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>~</kbd>
- @registerToSelectList`()`
- ::displayName: ```'Toggle ~'```
- ::hover: ```{ icon: ':toggle-case:', emoji: ':clap:' }```
- ::toggleCase`(char)`
- ::getNewText`(text)`

### ToggleCaseAndMoveRight < ToggleCase
- command: `vim-mode-plus:toggle-case-and-move-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>~</kbd>
- @registerToSelectList`()`
- ::hover: ```null```: **Overridden**
- ::flashTarget: ```false```: **Overridden**
- ::restorePositions: ```false```: **Overridden**
- ::target: ```'MoveRight'```: **Overridden**

### ToggleLineComments < TransformString
- command: `vim-mode-plus:toggle-line-comments`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g /</kbd>
- @registerToSelectList`()`
- ::hover: ```{ icon: ':toggle-line-comments:', emoji: ':mute:' }```
- ::useMarkerForStay: ```true```: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**

### TransformStringByExternalCommand < TransformString
- @registerToSelectList`()`
- ::autoIndent: ```true```: **Overridden**
- ::args: ```[]```
- ::stdoutBySelection: ```null```
- ::execute`()`: **Overridden**
- ::collect`(resolve)`
- ::runExternalCommand`(options)`
- ::getNewText`(text, selection)`
- ::getCommand`(selection)`
- ::getStdin`(selection)`
- ::getStdout`(selection)`

### TransformStringBySelectList < TransformString
- command: `vim-mode-plus:transform-string-by-select-list`
- @registerToSelectList`()`
- ::requireInput: ```true```: **Overridden**
- ::getItems`()`
- ::initialize`()`: `super`: **Overridden**
- ::execute`()`: **Overridden**

### TransformSmartWordBySelectList < TransformStringBySelectList
- command: `vim-mode-plus:transform-smart-word-by-select-list`
- @registerToSelectList`()`
- ::target: ```'InnerSmartWord'```: **Overridden**

### TransformWordBySelectList < TransformStringBySelectList
- command: `vim-mode-plus:transform-word-by-select-list`
- @registerToSelectList`()`
- ::target: ```'InnerWord'```: **Overridden**

### TrimString < TransformString
- command: `vim-mode-plus:trim-string`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g |</kbd>
- @registerToSelectList`()`
- ::displayName: ```'Trim string'```
- ::getNewText`(text)`

### UpperCase < TransformString
- command: `vim-mode-plus:upper-case`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g U</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>U</kbd>
- @registerToSelectList`()`
- ::hover: ```{ icon: ':upper-case:', emoji: ':point_up:' }```
- ::displayName: ```'Upper'```
- ::getNewText`(text)`

### Yank < Operator
- command: `vim-mode-plus:yank`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>y</kbd>
- ::hover: ```{ icon: ':yank:', emoji: ':clipboard:' }```
- ::trackChange: ```true```: **Overridden**
- ::stayOnLinewise: ```true```: **Overridden**
- ::clipToMutationEndOnStay: ```false```: **Overridden**
- ::mutateSelection`(selection)`

### YankLine < Yank
- command: `vim-mode-plus:yank-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>Y</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::initialize`()`: **Overridden**

### YankToLastCharacterOfLine < Yank
- command: `vim-mode-plus:yank-to-last-character-of-line`
- ::target: ```'MoveToLastCharacterOfLine'```: **Overridden**

### TextObject < Base
- ::constructor`()`: `super`: **Overridden**
- ::allowSubmodeChange: ```true```
- ::isInner`()`
- ::isA`()`
- ::isAllowSubmodeChange`()`
- ::isLinewise`()`
- ::stopSelection`()`
- ::getNormalizedHeadBufferPosition`(selection)`
- ::getNormalizedHeadScreenPosition`(selection)`
- ::select`()`
- ::selectTextObject`(selection)`
- ::getRange`()`

### ACurrentSelectionAndAPersistentSelection < TextObject
- command: `vim-mode-plus:a-current-selection-and-a-persistent-selection`
- ::select`()`: **Overridden**

### Comment < TextObject
- ::getRange`(selection)`: **Overridden**

### AComment < Comment
- command: `vim-mode-plus:a-comment`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a /</kbd>

### InnerComment < Comment
- command: `vim-mode-plus:inner-comment`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i /</kbd>

### CurrentLine < TextObject
- ::getRange`(selection)`: **Overridden**

### ACurrentLine < CurrentLine
- command: `vim-mode-plus:a-current-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a l</kbd>

### InnerCurrentLine < CurrentLine
- command: `vim-mode-plus:inner-current-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode.has-occurrence`: <kbd>l</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i l</kbd>

### Edge < TextObject
- ::select`()`: `super`: **Overridden**
- ::getRange`(selection)`: **Overridden**

### AEdge < Edge
- command: `vim-mode-plus:a-edge`

### InnerEdge < Edge
- command: `vim-mode-plus:inner-edge`

### Empty < TextObject

### Entire < TextObject
- ::getRange`(selection)`: **Overridden**

### AEntire < Entire
- command: `vim-mode-plus:a-entire`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a e</kbd>

### All < Entire

### InnerEntire < Entire
- command: `vim-mode-plus:inner-entire`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i e</kbd>

### Fold < TextObject
- ::adjustRowRange`(_arg)`
- ::getFoldRowRangesContainsForRow`(row)`
- ::getRange`(selection)`: **Overridden**

### AFold < Fold
- command: `vim-mode-plus:a-fold`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode.has-occurrence`: <kbd>z</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a z</kbd>

### Function < Fold
- ::omittingClosingCharLanguages: ```[ 'go' ]```
- ::initialize`()`: `super`: **Overridden**
- ::getFoldRowRangesContainsForRow`(row)`: **Overridden**
- ::adjustRowRange`(rowRange)`: **Overridden**

### AFunction < Function
- command: `vim-mode-plus:a-function`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode.has-occurrence`: <kbd>f</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a f</kbd>

### InnerFunction < Function
- command: `vim-mode-plus:inner-function`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i f</kbd>

### InnerFold < Fold
- command: `vim-mode-plus:inner-fold`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i z</kbd>

### LatestChange < TextObject
- ::getRange`()`: **Overridden**

### ALatestChange < LatestChange
- command: `vim-mode-plus:a-latest-change`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a c</kbd>

### InnerLatestChange < LatestChange
- command: `vim-mode-plus:inner-latest-change`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i c</kbd>

### Pair < TextObject
- ::allowNextLine: ```false```
- ::allowSubmodeChange: ```false```: **Overridden**
- ::adjustInnerRange: ```true```
- ::pair: ```null```
- ::getPattern`()`
- ::getPairState`(_arg)`
- ::pairStateInBufferRange`(range, char)`
- ::isEscapedCharAtPoint`(point)`
- ::findPair`(which, options, fn)`
- ::findOpen`(from, pattern)`
- ::findClose`(from, pattern)`
- ::getPairInfo`(from)`
- ::getPointToSearchFrom`(selection, searchFrom)`
- ::getRange`(selection, options)`: **Overridden**

### AngleBracket < Pair
- ::pair: ```[ '<', '>' ]```: **Overridden**

### AAngleBracket < AngleBracket
- command: `vim-mode-plus:a-angle-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a <</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a ></kbd>

### AAngleBracketAllowForwarding < AngleBracket
- command: `vim-mode-plus:a-angle-bracket-allow-forwarding`
- ::allowForwarding: ```true```

### InnerAngleBracket < AngleBracket
- command: `vim-mode-plus:inner-angle-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i <</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i ></kbd>

### InnerAngleBracketAllowForwarding < AngleBracket
- command: `vim-mode-plus:inner-angle-bracket-allow-forwarding`
- ::allowForwarding: ```true```

### AnyPair < Pair
- ::allowForwarding: ```false```
- ::allowNextLine: ```null```: **Overridden**
- ::skipEmptyPair: ```false```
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
- ::getRange`(selection)`: **Overridden**

### AAnyPair < AnyPair
- command: `vim-mode-plus:a-any-pair`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a s</kbd>

### AnyPairAllowForwarding < AnyPair
- ::allowForwarding: ```true```: **Overridden**
- ::skipEmptyPair: ```false```: **Overridden**
- ::searchFrom: ```'start'```
- ::getRange`(selection)`: **Overridden**

### AAnyPairAllowForwarding < AnyPairAllowForwarding
- command: `vim-mode-plus:a-any-pair-allow-forwarding`

### InnerAnyPairAllowForwarding < AnyPairAllowForwarding
- command: `vim-mode-plus:inner-any-pair-allow-forwarding`

### AnyQuote < AnyPair
- ::allowForwarding: ```true```: **Overridden**
- ::member: ```[ 'DoubleQuote', 'SingleQuote', 'BackTick' ]```: **Overridden**
- ::getRange`(selection)`: **Overridden**

### AAnyQuote < AnyQuote
- command: `vim-mode-plus:a-any-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a q</kbd>

### InnerAnyQuote < AnyQuote
- command: `vim-mode-plus:inner-any-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i q</kbd>

### InnerAnyPair < AnyPair
- command: `vim-mode-plus:inner-any-pair`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i s</kbd>

### CurlyBracket < Pair
- ::pair: ```[ '{', '}' ]```: **Overridden**
- ::allowNextLine: ```true```: **Overridden**

### ACurlyBracket < CurlyBracket
- command: `vim-mode-plus:a-curly-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a {</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a }</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a B</kbd>

### ACurlyBracketAllowForwarding < CurlyBracket
- command: `vim-mode-plus:a-curly-bracket-allow-forwarding`
- ::allowForwarding: ```true```

### InnerCurlyBracket < CurlyBracket
- command: `vim-mode-plus:inner-curly-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i {</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i }</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i B</kbd>

### InnerCurlyBracketAllowForwarding < CurlyBracket
- command: `vim-mode-plus:inner-curly-bracket-allow-forwarding`
- ::allowForwarding: ```true```

### Parenthesis < Pair
- ::pair: ```[ '(', ')' ]```: **Overridden**
- ::allowNextLine: ```true```: **Overridden**

### AParenthesis < Parenthesis
- command: `vim-mode-plus:a-parenthesis`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a (</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a )</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a b</kbd>

### AParenthesisAllowForwarding < Parenthesis
- command: `vim-mode-plus:a-parenthesis-allow-forwarding`
- ::allowForwarding: ```true```

### InnerParenthesis < Parenthesis
- command: `vim-mode-plus:inner-parenthesis`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i (</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i )</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i b</kbd>

### InnerParenthesisAllowForwarding < Parenthesis
- command: `vim-mode-plus:inner-parenthesis-allow-forwarding`
- ::allowForwarding: ```true```

### Quote < Pair
- ::allowForwarding: ```true```
- ::allowNextLine: ```false```: **Overridden**

### BackTick < Quote
- ::pair: ```[ '`', '`' ]```: **Overridden**

### ABackTick < BackTick
- command: `vim-mode-plus:a-back-tick`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a \`</kbd>

### InnerBackTick < BackTick
- command: `vim-mode-plus:inner-back-tick`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i \`</kbd>

### DoubleQuote < Quote
- ::pair: ```[ '"', '"' ]```: **Overridden**

### ADoubleQuote < DoubleQuote
- command: `vim-mode-plus:a-double-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a "</kbd>

### InnerDoubleQuote < DoubleQuote
- command: `vim-mode-plus:inner-double-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i "</kbd>

### SingleQuote < Quote
- ::pair: ```[ '\'', '\'' ]```: **Overridden**

### ASingleQuote < SingleQuote
- command: `vim-mode-plus:a-single-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a '</kbd>

### InnerSingleQuote < SingleQuote
- command: `vim-mode-plus:inner-single-quote`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i '</kbd>

### SquareBracket < Pair
- ::pair: ```[ '[', ']' ]```: **Overridden**
- ::allowNextLine: ```true```: **Overridden**

### ASquareBracket < SquareBracket
- command: `vim-mode-plus:a-square-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a [</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a ]</kbd>

### ASquareBracketAllowForwarding < SquareBracket
- command: `vim-mode-plus:a-square-bracket-allow-forwarding`
- ::allowForwarding: ```true```

### InnerSquareBracket < SquareBracket
- command: `vim-mode-plus:inner-square-bracket`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i [</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i ]</kbd>

### InnerSquareBracketAllowForwarding < SquareBracket
- command: `vim-mode-plus:inner-square-bracket-allow-forwarding`
- ::allowForwarding: ```true```

### Tag < Pair
- ::allowNextLine: ```true```: **Overridden**
- ::allowForwarding: ```true```
- ::adjustInnerRange: ```false```: **Overridden**
- ::getPattern`()`: **Overridden**
- ::getPairState`(_arg)`: **Overridden**
- ::getTagStartPoint`(from)`
- ::findTagState`(stack, tagState)`
- ::findOpen`(from, pattern)`: **Overridden**
- ::findClose`(from, pattern)`: **Overridden**

### ATag < Tag
- command: `vim-mode-plus:a-tag`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a t</kbd>

### InnerTag < Tag
- command: `vim-mode-plus:inner-tag`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i t</kbd>

### Paragraph < TextObject
- ::findRow`(fromRow, direction, fn)`
- ::findRowRangeBy`(fromRow, fn)`
- ::getPredictFunction`(fromRow, selection)`
- ::getRange`(selection)`: **Overridden**

### AParagraph < Paragraph
- command: `vim-mode-plus:a-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a p</kbd>

### Indentation < Paragraph
- ::getRange`(selection)`: **Overridden**

### AIndentation < Indentation
- command: `vim-mode-plus:a-indentation`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a i</kbd>

### InnerIndentation < Indentation
- command: `vim-mode-plus:inner-indentation`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i i</kbd>

### InnerParagraph < Paragraph
- command: `vim-mode-plus:inner-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode.has-occurrence`: <kbd>p</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i p</kbd>

### PersistentSelection < TextObject
- ::select`()`: **Overridden**

### APersistentSelection < PersistentSelection
- command: `vim-mode-plus:a-persistent-selection`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode.has-occurrence`: <kbd>r</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a r</kbd>

### InnerPersistentSelection < PersistentSelection
- command: `vim-mode-plus:inner-persistent-selection`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i r</kbd>

### PreviousSelection < TextObject
- command: `vim-mode-plus:previous-selection`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>g v</kbd>
- ::select`()`: **Overridden**

### SearchMatchForward < TextObject
- command: `vim-mode-plus:search-match-forward`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g n</kbd>
- ::backward: ```false```
- ::findMatch`(fromPoint, pattern)`
- ::getRange`(selection)`: **Overridden**
- ::unionRangeAndDetermineReversedState`(selection, found, whichIsHead)`
- ::selectTextObject`(selection)`: **Overridden**

### SearchMatchBackward < SearchMatchForward
- command: `vim-mode-plus:search-match-backward`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g N</kbd>
- ::backward: ```true```: **Overridden**
- ::findMatch`(fromPoint, pattern)`: **Overridden**

### TextObjectFirstFound < TextObject
- ::member: ```[]```
- ::memberOptoins: ```{ allowNextLine: false }```
- ::getRangeBy`(klass, selection)`
- ::getRanges`(selection)`
- ::getRange`(selection)`: **Overridden**

### UnionTextObject < TextObject
- ::member: ```[]```
- ::getRange`(selection)`: **Overridden**

### AFunctionOrInnerParagraph < UnionTextObject
- command: `vim-mode-plus:a-function-or-inner-paragraph`
- ::member: ```[ 'AFunction', 'InnerParagraph' ]```: **Overridden**

### VisibleArea < TextObject
- ::getRange`(selection)`: **Overridden**

### AVisibleArea < VisibleArea
- command: `vim-mode-plus:a-visible-area`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a v</kbd>

### InnerVisibleArea < VisibleArea
- command: `vim-mode-plus:inner-visible-area`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode.has-occurrence`: <kbd>v</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i v</kbd>

### Word < TextObject
- ::getRange`(selection)`: **Overridden**
- ::expandRangeToWhiteSpaces`(range)`

### AWord < Word
- command: `vim-mode-plus:a-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a w</kbd>

### InnerWord < Word
- command: `vim-mode-plus:inner-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i w</kbd>

### SmartWord < Word
- ::wordRegex: ```/[\w-]+/```

### ASmartWord < SmartWord
- command: `vim-mode-plus:a-smart-word`

### InnerSmartWord < SmartWord
- command: `vim-mode-plus:inner-smart-word`

### WholeWord < Word
- ::wordRegex: ```/\S+/```

### AWholeWord < WholeWord
- command: `vim-mode-plus:a-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a W</kbd>

### InnerWholeWord < WholeWord
- command: `vim-mode-plus:inner-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>i W</kbd>

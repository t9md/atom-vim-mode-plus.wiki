vim-mode-plus version: 0.74.0  
*generated at 2016-12-17T13:40:11.809Z*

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
    - [ScrollWithoutChangingCursorPosition](#scrollwithoutchangingcursorposition--misccommand)
      - [ScrollCursor](#scrollcursor--scrollwithoutchangingcursorposition)
        - [ScrollCursorToBottom](#scrollcursortobottom--scrollcursor)
          - [ScrollCursorToBottomLeave](#scrollcursortobottomleave--scrollcursortobottom)
        - [ScrollCursorToMiddle](#scrollcursortomiddle--scrollcursor)
          - [ScrollCursorToMiddleLeave](#scrollcursortomiddleleave--scrollcursortomiddle)
        - [ScrollCursorToTop](#scrollcursortotop--scrollcursor)
          - [ScrollCursorToTopLeave](#scrollcursortotopleave--scrollcursortotop)
      - [ScrollCursorToLeft](#scrollcursortoleft--scrollwithoutchangingcursorposition)
        - [ScrollCursorToRight](#scrollcursortoright--scrollcursortoleft)
      - [ScrollDown](#scrolldown--scrollwithoutchangingcursorposition)
      - [ScrollUp](#scrollup--scrollwithoutchangingcursorposition)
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
    - [MoveRightBufferColumn](#moverightbuffercolumn--motion)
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
    - [MoveToNextOccurrence](#movetonextoccurrence--motion)
      - [MoveToPreviousOccurrence](#movetopreviousoccurrence--movetonextoccurrence)
    - [MoveToNextParagraph](#movetonextparagraph--motion)
      - [MoveToPreviousParagraph](#movetopreviousparagraph--movetonextparagraph)
    - [MoveToNextSentence](#movetonextsentence--motion)
      - [MoveToNextSentenceSkipBlankRow](#movetonextsentenceskipblankrow--movetonextsentence)
      - [MoveToPreviousSentence](#movetoprevioussentence--movetonextsentence)
        - [MoveToPreviousSentenceSkipBlankRow](#movetoprevioussentenceskipblankrow--movetoprevioussentence)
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
      - [MoveToPreviousEndOfWord](#movetopreviousendofword--movetopreviousword)
        - [MoveToPreviousEndOfWholeWord](#movetopreviousendofwholeword--movetopreviousendofword)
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
    - [Scroll](#scroll--motion)
      - [ScrollFullScreenDown](#scrollfullscreendown--scroll)
      - [ScrollFullScreenUp](#scrollfullscreenup--scroll)
      - [ScrollHalfScreenDown](#scrollhalfscreendown--scroll)
      - [ScrollHalfScreenUp](#scrollhalfscreenup--scroll)
    - [SearchBase](#searchbase--motion)
      - [Search](#search--searchbase)
        - [SearchBackwards](#searchbackwards--search)
      - [SearchCurrentWord](#searchcurrentword--searchbase)
        - [SearchCurrentWordBackwards](#searchcurrentwordbackwards--searchcurrentword)
  - [Operator](#operator--base)
    - [ActivateInsertMode](#activateinsertmode--operator)
      - [ActivateReplaceMode](#activatereplacemode--activateinsertmode)
      - [Change](#change--activateinsertmode)
        - [ChangeOccurrence](#changeoccurrence--change)
        - [ChangeToLastCharacterOfLine](#changetolastcharacterofline--change)
        - [Substitute](#substitute--change)
        - [SubstituteLine](#substituteline--change)
          - [ChangeLine](#changeline--substituteline)
      - [InsertAboveWithNewline](#insertabovewithnewline--activateinsertmode)
        - [InsertBelowWithNewline](#insertbelowwithnewline--insertabovewithnewline)
      - [InsertAfter](#insertafter--activateinsertmode)
      - [InsertAfterEndOfLine](#insertafterendofline--activateinsertmode)
      - [InsertAtBeginningOfLine](#insertatbeginningofline--activateinsertmode)
      - [InsertAtFirstCharacterOfLine](#insertatfirstcharacterofline--activateinsertmode)
      - [InsertAtLastInsert](#insertatlastinsert--activateinsertmode)
      - [InsertByTarget](#insertbytarget--activateinsertmode)
        - [InsertAtEndOfOccurrence](#insertatendofoccurrence--insertbytarget)
        - [InsertAtEndOfSmartWord](#insertatendofsmartword--insertbytarget)
        - [InsertAtEndOfTarget](#insertatendoftarget--insertbytarget)
        - [InsertAtNextFoldStart](#insertatnextfoldstart--insertbytarget)
        - [InsertAtPreviousFoldStart](#insertatpreviousfoldstart--insertbytarget)
        - [InsertAtStartOfOccurrence](#insertatstartofoccurrence--insertbytarget)
        - [InsertAtStartOfSmartWord](#insertatstartofsmartword--insertbytarget)
        - [InsertAtStartOfTarget](#insertatstartoftarget--insertbytarget)
    - [AddBlankLineBelow](#addblanklinebelow--operator)
      - [AddBlankLineAbove](#addblanklineabove--addblanklinebelow)
    - [CreatePersistentSelection](#createpersistentselection--operator)
      - [TogglePersistentSelection](#togglepersistentselection--createpersistentselection)
    - [Delete](#delete--operator)
      - [DeleteLeft](#deleteleft--delete)
      - [DeleteLine](#deleteline--delete)
      - [DeleteRight](#deleteright--delete)
      - [DeleteToLastCharacterOfLine](#deletetolastcharacterofline--delete)
    - [Increase](#increase--operator)
      - [Decrease](#decrease--increase)
    - [IncrementNumber](#incrementnumber--operator)
      - [DecrementNumber](#decrementnumber--incrementnumber)
    - [Mark](#mark--operator)
    - [PutBefore](#putbefore--operator)
      - [PutAfter](#putafter--putbefore)
    - [Select](#select--operator)
      - [SelectLatestChange](#selectlatestchange--select)
      - [SelectPersistentSelection](#selectpersistentselection--select)
      - [SelectPreviousSelection](#selectpreviousselection--select)
    - [SelectOccurrence](#selectoccurrence--operator)
    - [TogglePresetOccurrence](#togglepresetoccurrence--operator)
      - [AddPresetOccurrenceFromLastOccurrencePattern](#addpresetoccurrencefromlastoccurrencepattern--togglepresetoccurrence)
    - [TransformString](#transformstring--operator)
      - [CamelCase](#camelcase--transformstring)
      - [ChangeOrder](#changeorder--transformstring)
        - [Reverse](#reverse--changeorder)
        - [Sort](#sort--changeorder)
      - [CompactSpaces](#compactspaces--transformstring)
      - [ConvertToHardTab](#converttohardtab--transformstring)
      - [ConvertToSoftTab](#converttosofttab--transformstring)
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
- ::onDidChangeSearch`()`
- ::onDidConfirmSearch`()`
- ::onDidCancelSearch`()`
- ::onDidCommandSearch`()`
- ::onDidSetTarget`()`
- ::onWillSelectTarget`()`
- ::onDidSelectTarget`()`
- ::preemptWillSelectTarget`()`
- ::preemptDidSelectTarget`()`
- ::onDidRestoreCursorPositions`()`
- ::onDidGroupChangesSinceBufferCheckpoint`()`
- ::onDidSetOperatorModifier`()`
- ::onDidResetOperationStack`()`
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
- ::getLastBlockwiseSelection`()`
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
- ::setOperator`(operator1)`
- ::isAsOperatorTarget`()`
- ::abort`()`
- ::count: ```null```
- ::defaultCount: ```1```
- ::getCount`(offset)`
- ::resetCount`()`
- ::isDefaultCount`()`
- ::countTimes`(last, fn)`
- ::activateMode`(mode, submode)`
- ::activateModeIfNecessary`(mode, submode)`
- ::addHover`(text, arg, point)`
- ::new`(name, properties)`
- ::newInputUI`()`
- ::clone`(vimState)`
- ::cancelOperation`()`
- ::processOperation`()`
- ::focusSelectList`(options)`
- ::input: ```null```
- ::hasInput`()`
- ::getInput`()`
- ::focusInput`(charsMax)`
- ::getVimEofBufferPosition`()`
- ::getVimLastBufferRow`()`
- ::getVimLastScreenRow`()`
- ::getWordBufferRangeAndKindAtBufferPosition`(point, options)`
- ::getFirstCharacterPositionForBufferRow`(row)`
- ::instanceof`(klassName)`
- ::is`(klassName)`
- ::isOperator`()`
- ::isMotion`()`
- ::isTextObject`()`
- ::isTarget`()`
- ::getName`()`
- ::getCursorBufferPosition`()`
- ::getCursorBufferPositions`()`
- ::getBufferPositionForCursor`(cursor)`
- ::getCursorPositionForSelection`(selection)`
- ::toString`()`
- ::emitWillSelectTarget`()`
- ::emitDidSelectTarget`()`
- ::emitDidSetTarget`(operator)`
- ::emitDidRestoreCursorPositions`()`
- ::emitDidGroupChangesSinceBufferCheckpoint`(purpose)`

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

### ScrollWithoutChangingCursorPosition < MiscCommand
- ::scrolloff: ```2```
- ::cursorPixel: ```null```
- ::getFirstVisibleScreenRow`()`
- ::getLastVisibleScreenRow`()`
- ::getLastScreenRow`()`
- ::getCursorPixel`()`

### ScrollCursor < ScrollWithoutChangingCursorPosition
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

### ScrollCursorToLeft < ScrollWithoutChangingCursorPosition
- command: `vim-mode-plus:scroll-cursor-to-left`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z s</kbd>
- ::execute`()`

### ScrollCursorToRight < ScrollCursorToLeft
- command: `vim-mode-plus:scroll-cursor-to-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode):not(.operator-pending-mode)`: <kbd>z e</kbd>
- ::execute`()`: **Overridden**

### ScrollDown < ScrollWithoutChangingCursorPosition
- command: `vim-mode-plus:scroll-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-e</kbd>
- ::execute`()`

### ScrollUp < ScrollWithoutChangingCursorPosition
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
- ::withTrackingChanges`(fn)`
- ::flash`(flashRanges, options)`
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
- ::wise: ```'characterwise'```
- ::jump: ```false```
- ::verticalMotion: ```false```
- ::isInclusive`()`
- ::isJump`()`
- ::isVerticalMotion`()`
- ::isCharacterwise`()`
- ::isLinewise`()`
- ::isBlockwise`()`
- ::forceWise`(wise)`
- ::setBufferPositionSafely`(cursor, point)`
- ::setScreenPositionSafely`(cursor, point)`
- ::moveWithSaveJump`(cursor)`
- ::execute`()`
- ::select`()`
- ::selectByMotion`(selection)`
- ::setCursorBuffeRow`(cursor, row, options)`
- ::moveCursorCountTimes`(cursor, fn)`

### CurrentSelection < Motion
- ::selectionExtent: ```null```
- ::inclusive: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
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

### MoveRightBufferColumn < Motion
- ::moveCursor`(cursor)`

### MoveToBeginningOfLine < Motion
- command: `vim-mode-plus:move-to-beginning-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>0</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>home</kbd>
- ::moveCursor`(cursor)`

### MoveToColumn < Motion
- command: `vim-mode-plus:move-to-column`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>|</kbd>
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
    - `atom-text-editor.vim-mode-plus.operator-pending-mode`: <kbd>I</kbd>
- ::moveCursor`(cursor)`

### MoveToFirstCharacterOfLineDown < MoveToFirstCharacterOfLine
- command: `vim-mode-plus:move-to-first-character-of-line-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>+</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>enter</kbd>
- ::wise: ```'linewise'```: **Overridden**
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
- ::wise: ```'linewise'```: **Overridden**
- ::moveCursor`(cursor)`: `super`: **Overridden**

### MoveToFirstLine < Motion
- command: `vim-mode-plus:move-to-first-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g g</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::jump: ```true```: **Overridden**
- ::verticalMotion: ```true```: **Overridden**
- ::moveCursor`(cursor)`
- ::getRow`()`

### MoveToLastLine < MoveToFirstLine
- command: `vim-mode-plus:move-to-last-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>G</kbd>
- ::defaultCount: ```Infinity```: **Overridden**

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
    - `atom-text-editor.vim-mode-plus.operator-pending-mode`: <kbd>A</kbd>
- ::moveCursor`(cursor)`

### MoveToLastNonblankCharacterOfLineAndDown < Motion
- command: `vim-mode-plus:move-to-last-nonblank-character-of-line-and-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g \_</kbd>
- ::inclusive: ```true```: **Overridden**
- ::moveCursor`(cursor)`
- ::getPoint`(arg)`

### MoveToMark < Motion
- command: `vim-mode-plus:move-to-mark`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>\`</kbd>
- ::jump: ```true```: **Overridden**
- ::requireInput: ```true```: **Overridden**
- ::hover: ```{ icon: ':move-to-mark:`', emoji: ':round_pushpin:`' }```
- ::input: ```null```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::getPoint`()`
- ::moveCursor`(cursor)`

### MoveToMarkLine < MoveToMark
- command: `vim-mode-plus:move-to-mark-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>'</kbd>
- ::hover: ```{ icon: ':move-to-mark:\'', emoji: ':round_pushpin:\'' }```: **Overridden**
- ::wise: ```'linewise'```: **Overridden**
- ::getPoint`()`: **Overridden**

### MoveToNextOccurrence < Motion
- command: `vim-mode-plus:move-to-next-occurrence`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>tab</kbd>
- ::jump: ```true```: **Overridden**
- ::direction: ```'next'```
- ::getRanges`()`
- ::execute`()`: `super`: **Overridden**
- ::moveCursor`(cursor)`
- ::getIndex`(fromPoint)`

### MoveToPreviousOccurrence < MoveToNextOccurrence
- command: `vim-mode-plus:move-to-previous-occurrence`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>tab</kbd>
- ::direction: ```'previous'```: **Overridden**
- ::getIndex`(fromPoint)`: **Overridden**

### MoveToNextParagraph < Motion
- command: `vim-mode-plus:move-to-next-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>}</kbd>
- ::jump: ```true```: **Overridden**
- ::direction: ```'next'```
- ::moveCursor`(cursor)`
- ::getPoint`(fromPoint)`

### MoveToPreviousParagraph < MoveToNextParagraph
- command: `vim-mode-plus:move-to-previous-paragraph`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>{</kbd>
- ::direction: ```'previous'```: **Overridden**

### MoveToNextSentence < Motion
- command: `vim-mode-plus:move-to-next-sentence`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>)</kbd>
- ::jump: ```true```: **Overridden**
- ::sentenceRegex: ```/(?:[\.!\?][\)\]"']*\s+)|(\n|\r\n)/g```
- ::direction: ```'next'```
- ::moveCursor`(cursor)`
- ::getPoint`(fromPoint)`
- ::isBlankRow`(row)`
- ::getNextStartOfSentence`(fromPoint)`
- ::getPreviousStartOfSentence`(fromPoint)`

### MoveToNextSentenceSkipBlankRow < MoveToNextSentence
- command: `vim-mode-plus:move-to-next-sentence-skip-blank-row`
- ::skipBlankRow: ```true```

### MoveToPreviousSentence < MoveToNextSentence
- command: `vim-mode-plus:move-to-previous-sentence`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>(</kbd>
- ::direction: ```'previous'```: **Overridden**

### MoveToPreviousSentenceSkipBlankRow < MoveToPreviousSentence
- command: `vim-mode-plus:move-to-previous-sentence-skip-blank-row`
- ::skipBlankRow: ```true```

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
- ::jump: ```true```: **Overridden**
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
- ::wise: ```'characterwise'```: **Overridden**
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

### MoveToPreviousEndOfWord < MoveToPreviousWord
- command: `vim-mode-plus:move-to-previous-end-of-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g e</kbd>
- ::inclusive: ```true```: **Overridden**
- ::moveCursor`(cursor)`: **Overridden**
- ::moveToNextEndOfWord`(cursor)`

### MoveToPreviousEndOfWholeWord < MoveToPreviousEndOfWord
- command: `vim-mode-plus:move-to-previous-end-of-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g E</kbd>
- ::wordRegex: ```/\S+/```: **Overridden**

### MoveToPreviousSmartWord < MoveToPreviousWord
- command: `vim-mode-plus:move-to-previous-smart-word`
- ::wordRegex: ```/[\w-]+/```: **Overridden**

### MoveToPreviousWholeWord < MoveToPreviousWord
- command: `vim-mode-plus:move-to-previous-whole-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>B</kbd>
- ::wordRegex: ```/^\s*$|\S+/```: **Overridden**

### MoveToRelativeLine < Motion
- ::wise: ```'linewise'```: **Overridden**
- ::moveCursor`(cursor)`

### MoveToRelativeLineWithMinimum < MoveToRelativeLine
- ::min: ```0```
- ::getCount`()`: **Overridden**

### MoveToTopOfScreen < Motion
- command: `vim-mode-plus:move-to-top-of-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>H</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::jump: ```true```: **Overridden**
- ::scrolloff: ```2```
- ::defaultCount: ```0```: **Overridden**
- ::verticalMotion: ```true```: **Overridden**
- ::moveCursor`(cursor)`
- ::getScrolloff`()`
- ::getScreenRow`()`

### MoveToBottomOfScreen < MoveToTopOfScreen
- command: `vim-mode-plus:move-to-bottom-of-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>L</kbd>
- ::getScreenRow`()`: **Overridden**

### MoveToMiddleOfScreen < MoveToTopOfScreen
- command: `vim-mode-plus:move-to-middle-of-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>M</kbd>
- ::getScreenRow`()`: **Overridden**

### MoveUp < Motion
- command: `vim-mode-plus:move-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>k</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>up</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::getBufferRow`(row)`
- ::moveCursor`(cursor)`

### MoveDown < MoveUp
- command: `vim-mode-plus:move-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>j</kbd>
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>down</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::getBufferRow`(row)`: **Overridden**

### MoveUpScreen < Motion
- command: `vim-mode-plus:move-up-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g k</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::direction: ```'up'```
- ::moveCursor`(cursor)`

### MoveDownScreen < MoveUpScreen
- command: `vim-mode-plus:move-down-screen`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g j</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::direction: ```'down'```: **Overridden**
- ::moveCursor`(cursor)`: **Overridden**

### MoveUpToEdge < Motion
- command: `vim-mode-plus:move-up-to-edge`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>[</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::jump: ```true```: **Overridden**
- ::direction: ```'up'```
- ::moveCursor`(cursor)`
- ::getPoint`(fromPoint)`
- ::getScanRows`(arg)`
- ::isEdge`(point)`
- ::isStoppablePoint`(point)`
- ::isNonWhiteSpacePoint`(point)`

### MoveDownToEdge < MoveUpToEdge
- command: `vim-mode-plus:move-down-to-edge`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>]</kbd>
- ::direction: ```'down'```: **Overridden**

### Scroll < Motion
- ::verticalMotion: ```true```: **Overridden**
- ::isSmoothScrollEnabled`()`
- ::getSmoothScrollDuation`()`
- ::getPixelRectTopForSceenRow`(row)`
- ::smoothScroll`(fromRow, toRow, options)`
- ::getAmountOfRows`()`
- ::getBufferRow`(cursor)`
- ::moveCursor`(cursor)`

### ScrollFullScreenDown < Scroll
- command: `vim-mode-plus:scroll-full-screen-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-f</kbd>
- ::amountOfPage: ```1```

### ScrollFullScreenUp < Scroll
- command: `vim-mode-plus:scroll-full-screen-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-b</kbd>
- ::amountOfPage: ```-1```

### ScrollHalfScreenDown < Scroll
- command: `vim-mode-plus:scroll-half-screen-down`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-d</kbd>
- ::amountOfPage: ```0.5```

### ScrollHalfScreenUp < Scroll
- command: `vim-mode-plus:scroll-half-screen-up`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-u</kbd>
- ::amountOfPage: ```-0.5```

### SearchBase < Motion
- ::jump: ```true```: **Overridden**
- ::backwards: ```false```
- ::useRegexp: ```true```
- ::configScope: ```null```
- ::landingPoint: ```null```
- ::defaultLandingPoint: ```'start'```
- ::relativeIndex: ```null```
- ::updatelastSearchPattern: ```true```
- ::isBackwards`()`
- ::isIncrementalSearch`()`
- ::initialize`()`: `super`: **Overridden**
- ::getCount`()`: `super`: **Overridden**
- ::isCaseSensitive`(term)`
- ::finish`()`
- ::getLandingPoint`()`
- ::getPoint`(cursor)`
- ::moveCursor`(cursor)`
- ::getSearchModel`()`
- ::search`(cursor, input, relativeIndex)`

### Search < SearchBase
- command: `vim-mode-plus:search`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>/</kbd>
- ::configScope: ```'Search'```: **Overridden**
- ::requireInput: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::focusSearchInputEditor`()`
- ::handleCommandEvent`(commandEvent)`
- ::handleCancelSearch`()`
- ::isSearchRepeatCharacter`(char)`
- ::handleConfirmSearch`(arg)`
- ::handleChangeSearch`(input)`
- ::getPattern`(term)`

### SearchBackwards < Search
- command: `vim-mode-plus:search-backwards`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>?</kbd>
- ::backwards: ```true```: **Overridden**

### SearchCurrentWord < SearchBase
- command: `vim-mode-plus:search-current-word`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>*</kbd>
- ::configScope: ```'SearchCurrentWord'```: **Overridden**
- ::getInput`()`: **Overridden**
- ::getPattern`(term)`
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
- ::bufferCheckpointByPurpose: ```null```
- ::wise: ```null```
- ::occurrence: ```false```
- ::flashTarget: ```true```
- ::flashCheckpoint: ```'did-finish'```
- ::flashType: ```'operator'```
- ::flashTypeForOccurrence: ```'operator-occurrence'```
- ::trackChange: ```false```
- ::patternForOccurrence: ```null```
- ::stayAtSamePosition: ```null```
- ::stayOptionName: ```null```
- ::stayByMarker: ```false```
- ::restorePositions: ```true```
- ::acceptPresetOccurrence: ```true```
- ::acceptPersistentSelection: ```true```
- ::acceptCurrentSelection: ```true```
- ::needStay`()`
- ::needStayOnRestore`()`
- ::isOccurrence`()`
- ::setOccurrence`(@occurrence)`
- ::setMarkForChange`(range)`
- ::needFlash`()`
- ::flashIfNecessary`(ranges)`
- ::flashChangeIfNecessary`()`
- ::getFlashType`()`
- ::trackChangeIfNecessary`()`
- ::subscribeResetOccurrencePatternIfNeeded`()`
- ::setModifier`(options)`
- ::canSelectPersistentSelection`()`
- ::selectPersistentSelection`()`
- ::addOccurrencePattern`(pattern)`
- ::resetOccurrencePattern`()`
- ::setTarget`(@target)`
- ::setTextToRegisterForSelection`(selection)`
- ::setTextToRegister`(text, selection)`
- ::createBufferCheckpoint`(purpose)`
- ::getBufferCheckpoint`(purpose)`
- ::deleteBufferCheckpoint`(purpose)`
- ::groupChangesSinceBufferCheckpoint`(purpose)`
- ::execute`()`
- ::selectTarget`()`
- ::restoreCursorPositionsIfNecessary`()`

### ActivateInsertMode < Operator
- command: `vim-mode-plus:activate-insert-mode`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>i</kbd>
- ::requireTarget: ```false```: **Overridden**
- ::flashTarget: ```false```: **Overridden**
- ::finalSubmode: ```null```
- ::supportInsertionCount: ```true```
- ::observeWillDeactivateMode`()`
- ::getChangeSinceCheckpoint`(purpose)`
- ::replayLastChange`(selection)`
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
- ::requireTarget: ```true```: **Overridden**
- ::trackChange: ```true```: **Overridden**
- ::supportInsertionCount: ```false```: **Overridden**
- ::mutateText`()`

### ChangeOccurrence < Change
- command: `vim-mode-plus:change-occurrence`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.is-narrowed`: <kbd>ctrl-cmd-c</kbd>
- ::occurrence: ```true```: **Overridden**

### ChangeToLastCharacterOfLine < Change
- command: `vim-mode-plus:change-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>C</kbd>
- ::target: ```'MoveToLastCharacterOfLine'```: **Overridden**
- ::initialize`()`: `super`: **Overridden**

### Substitute < Change
- command: `vim-mode-plus:substitute`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>s</kbd>
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>s</kbd>
- ::target: ```'MoveRight'```: **Overridden**

### SubstituteLine < Change
- command: `vim-mode-plus:substitute-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>S</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::target: ```'MoveToRelativeLine'```: **Overridden**

### ChangeLine < SubstituteLine
- command: `vim-mode-plus:change-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode.characterwise`: <kbd>C</kbd>

### InsertAboveWithNewline < ActivateInsertMode
- command: `vim-mode-plus:insert-above-with-newline`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>O</kbd>
- ::mutateText`()`
- ::repeatInsert`(selection, text)`: **Overridden**

### InsertBelowWithNewline < InsertAboveWithNewline
- command: `vim-mode-plus:insert-below-with-newline`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>o</kbd>
- ::mutateText`()`: **Overridden**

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
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g I</kbd>
- ::execute`()`: `super`: **Overridden**

### InsertAtFirstCharacterOfLine < ActivateInsertMode
- command: `vim-mode-plus:insert-at-first-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>I</kbd>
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
- ::modifySelection`()`

### InsertAtEndOfOccurrence < InsertByTarget
- command: `vim-mode-plus:insert-at-end-of-occurrence`
- ::which: ```'end'```: **Overridden**
- ::occurrence: ```true```: **Overridden**

### InsertAtEndOfSmartWord < InsertByTarget
- command: `vim-mode-plus:insert-at-end-of-smart-word`
- ::which: ```'end'```: **Overridden**
- ::target: ```'MoveToEndOfSmartWord'```: **Overridden**

### InsertAtEndOfTarget < InsertByTarget
- command: `vim-mode-plus:insert-at-end-of-target`
  - keymaps
    - `atom-text-editor.vim-mode-plus.has-occurrence:not(.insert-mode)`: <kbd>A</kbd>
    - `atom-text-editor.vim-mode-plus.has-persistent-selection.normal-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>A</kbd>
- ::which: ```'end'```: **Overridden**

### InsertAtNextFoldStart < InsertByTarget
- command: `vim-mode-plus:insert-at-next-fold-start`
- ::which: ```'end'```: **Overridden**
- ::target: ```'MoveToNextFoldStart'```: **Overridden**

### InsertAtPreviousFoldStart < InsertByTarget
- command: `vim-mode-plus:insert-at-previous-fold-start`
- ::which: ```'start'```: **Overridden**
- ::target: ```'MoveToPreviousFoldStart'```: **Overridden**

### InsertAtStartOfOccurrence < InsertByTarget
- command: `vim-mode-plus:insert-at-start-of-occurrence`
- ::which: ```'start'```: **Overridden**
- ::occurrence: ```true```: **Overridden**

### InsertAtStartOfSmartWord < InsertByTarget
- command: `vim-mode-plus:insert-at-start-of-smart-word`
- ::which: ```'start'```: **Overridden**
- ::target: ```'MoveToPreviousSmartWord'```: **Overridden**

### InsertAtStartOfTarget < InsertByTarget
- command: `vim-mode-plus:insert-at-start-of-target`
  - keymaps
    - `atom-text-editor.vim-mode-plus.has-occurrence:not(.insert-mode)`: <kbd>I</kbd>
    - `atom-text-editor.vim-mode-plus.has-persistent-selection.normal-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>I</kbd>
- ::which: ```'start'```: **Overridden**

### AddBlankLineBelow < Operator
- command: `vim-mode-plus:add-blank-line-below`
- ::flashTarget: ```false```: **Overridden**
- ::target: ```'Empty'```: **Overridden**
- ::stayAtSamePosition: ```true```: **Overridden**
- ::stayByMarker: ```true```: **Overridden**
- ::where: ```'below'```
- ::mutateSelection`(selection, stopMutation)`

### AddBlankLineAbove < AddBlankLineBelow
- command: `vim-mode-plus:add-blank-line-above`
- ::where: ```'above'```: **Overridden**

### CreatePersistentSelection < Operator
- command: `vim-mode-plus:create-persistent-selection`
  - keymaps
    - `atom-text-editor.vim-mode-plus.visual-mode`: <kbd>enter</kbd>
- ::flashTarget: ```false```: **Overridden**
- ::stayAtSamePosition: ```true```: **Overridden**
- ::acceptPresetOccurrence: ```false```: **Overridden**
- ::acceptPersistentSelection: ```false```: **Overridden**
- ::initialize`()`: **Overridden**
- ::mutateSelection`(selection)`

### TogglePersistentSelection < CreatePersistentSelection
- command: `vim-mode-plus:toggle-persistent-selection`
- ::isComplete`()`: `super`: **Overridden**
- ::execute`()`: `super`: **Overridden**

### Delete < Operator
- command: `vim-mode-plus:delete`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>d</kbd>
- ::hover: ```{ icon: ':delete:', emoji: ':scissors:' }```
- ::trackChange: ```true```: **Overridden**
- ::flashCheckpoint: ```'did-select-occurrence'```: **Overridden**
- ::flashTypeForOccurrence: ```'operator-remove-occurrence'```: **Overridden**
- ::stayOptionName: ```'stayOnDelete'```: **Overridden**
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
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>D</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::initialize`()`: `super`: **Overridden**

### DeleteRight < Delete
- command: `vim-mode-plus:delete-right`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>x</kbd>
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>x</kbd>
- ::target: ```'MoveRight'```: **Overridden**
- ::hover: ```null```: **Overridden**

### DeleteToLastCharacterOfLine < Delete
- command: `vim-mode-plus:delete-to-last-character-of-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus.normal-mode`: <kbd>D</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode.blockwise`: <kbd>D</kbd>
- ::target: ```'MoveToLastCharacterOfLine'```: **Overridden**
- ::initialize`()`: `super`: **Overridden**

### Increase < Operator
- command: `vim-mode-plus:increase`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>ctrl-a</kbd>
- ::requireTarget: ```false```: **Overridden**
- ::stayOptionName: ```'stayOnIncrease'```: **Overridden**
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

### Mark < Operator
- command: `vim-mode-plus:mark`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>m</kbd>
- ::requireInput: ```true```: **Overridden**
- ::requireTarget: ```false```: **Overridden**
- ::initialize`()`: **Overridden**
- ::execute`()`: **Overridden**

### PutBefore < Operator
- command: `vim-mode-plus:put-before`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>P</kbd>
- ::location: ```'before'```
- ::target: ```'Empty'```: **Overridden**
- ::flashType: ```'operator-long'```: **Overridden**
- ::restorePositions: ```false```: **Overridden**
- ::flashTarget: ```true```: **Overridden**
- ::trackChange: ```false```: **Overridden**
- ::execute`()`: `super`: **Overridden**
- ::adjustCursorPosition`()`
- ::mutateSelection`(selection)`
- ::paste`(selection, text, arg)`
- ::pasteCharacterwise`(selection, text)`
- ::pasteLinewise`(selection, text)`

### PutAfter < PutBefore
- command: `vim-mode-plus:put-after`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>p</kbd>
- ::location: ```'after'```: **Overridden**

### Select < Operator
- ::flashTarget: ```false```: **Overridden**
- ::recordable: ```false```: **Overridden**
- ::acceptPresetOccurrence: ```false```: **Overridden**
- ::acceptPersistentSelection: ```false```: **Overridden**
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

### SelectOccurrence < Operator
- command: `vim-mode-plus:select-occurrence`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g cmd-d</kbd>
    - `atom-text-editor.vim-mode-plus.visual-mode.is-narrowed`: <kbd>cmd-d</kbd>
- ::occurrence: ```true```: **Overridden**
- ::execute`()`: **Overridden**

### TogglePresetOccurrence < Operator
- command: `vim-mode-plus:toggle-preset-occurrence`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g o</kbd>
- ::flashTarget: ```false```: **Overridden**
- ::requireTarget: ```false```: **Overridden**
- ::acceptPresetOccurrence: ```false```: **Overridden**
- ::acceptPersistentSelection: ```false```: **Overridden**
- ::execute`()`: **Overridden**

### AddPresetOccurrenceFromLastOccurrencePattern < TogglePresetOccurrence
- command: `vim-mode-plus:add-preset-occurrence-from-last-occurrence-pattern`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>g .</kbd>
- ::execute`()`: **Overridden**

### TransformString < Operator
- @registerToSelectList`()`
- ::trackChange: ```true```: **Overridden**
- ::stayOptionName: ```'stayOnTransformString'```: **Overridden**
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

### ConvertToHardTab < TransformString
- command: `vim-mode-plus:convert-to-hard-tab`
- @registerToSelectList`()`
- ::displayName: ```'Hard Tab'```
- ::mutateSelection`(selection)`: **Overridden**

### ConvertToSoftTab < TransformString
- command: `vim-mode-plus:convert-to-soft-tab`
- @registerToSelectList`()`
- ::displayName: ```'Soft Tab'```
- ::wise: ```'linewise'```: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**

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
- ::stayByMarker: ```true```: **Overridden**
- ::wise: ```'linewise'```: **Overridden**
- ::execute`()`: `super`: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**
- ::indent`(selection)`

### AutoIndent < Indent
- command: `vim-mode-plus:auto-indent`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>=</kbd>
- @registerToSelectList`()`
- ::hover: ```{ icon: ':auto-indent:', emoji: ':open_hands:' }```: **Overridden**
- ::indent`(selection)`: **Overridden**

### Outdent < Indent
- command: `vim-mode-plus:outdent`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd><</kbd>
- @registerToSelectList`()`
- ::hover: ```{ icon: ':outdent:', emoji: ':point_left:' }```: **Overridden**
- ::indent`(selection)`: **Overridden**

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
- ::flashCheckpoint: ```'did-select-occurrence'```: **Overridden**
- ::requireInput: ```true```: **Overridden**
- ::initialize`()`: `super`: **Overridden**
- ::mutateSelection`(selection)`: **Overridden**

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
- ::focusInput`(charsMax)`: **Overridden**
- ::onConfirm`(input1)`
- ::getPair`(char)`
- ::surround`(text, char, options)`
- ::getNewText`(text)`

### DeleteSurround < Surround
- command: `vim-mode-plus:delete-surround`
- @registerToSelectList`()`
- ::pairChars: ```'[](){}'```
- ::requireTarget: ```false```: **Overridden**
- ::onConfirm`(input1)`: **Overridden**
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
- ::highlightRange`(range)`
- ::initialize`()`: `super`: **Overridden**
- ::onConfirm`(char1)`: **Overridden**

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
- ::stayByMarker: ```true```: **Overridden**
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
- ::stayOptionName: ```'stayOnYank'```: **Overridden**
- ::mutateSelection`(selection)`

### YankLine < Yank
- command: `vim-mode-plus:yank-line`
  - keymaps
    - `atom-text-editor.vim-mode-plus:not(.insert-mode)`: <kbd>Y</kbd>
- ::wise: ```'linewise'```: **Overridden**
- ::initialize`()`: `super`: **Overridden**

### YankToLastCharacterOfLine < Yank
- command: `vim-mode-plus:yank-to-last-character-of-line`
- ::target: ```'MoveToLastCharacterOfLine'```: **Overridden**

### TextObject < Base
- ::constructor`()`: `super`: **Overridden**
- ::wise: ```null```
- ::supportCount: ```false```
- ::isInner`()`
- ::isA`()`
- ::isSuportCount`()`
- ::getWise`()`
- ::isCharacterwise`()`
- ::isLinewise`()`
- ::isBlockwise`()`
- ::getNormalizedHeadBufferPosition`(selection)`
- ::getNormalizedHeadScreenPosition`(selection)`
- ::needToKeepColumn`()`
- ::execute`()`
- ::select`()`
- ::selectTextObject`(selection)`
- ::getRange`()`

### Comment < TextObject
- ::wise: ```'linewise'```: **Overridden**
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
- ::wise: ```'linewise'```: **Overridden**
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
- ::wise: ```'linewise'```: **Overridden**
- ::adjustRowRange`(rowRange)`
- ::getFoldRowRangesContainsForRow`(row)`
- ::getRange`(selection)`: **Overridden**

### AFold < Fold
- command: `vim-mode-plus:a-fold`
  - keymaps
    - `atom-text-editor.vim-mode-plus.operator-pending-mode.has-occurrence`: <kbd>z</kbd>
    - `atom-text-editor.vim-mode-plus.operator-pending-mode, atom-text-editor.vim-mode-plus.visual-mode`: <kbd>a z</kbd>

### Function < Fold
- ::scopeNamesOmittingEndRow: ```[ 'source.go', 'source.elixir' ]```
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
- ::adjustInnerRange: ```true```
- ::pair: ```null```
- ::wise: ```'characterwise'```: **Overridden**
- ::supportCount: ```true```: **Overridden**
- ::getPattern`()`
- ::getPairState`(arg)`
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
- ::allowNextLine: ```true```: **Overridden**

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
- ::getPairState`(arg)`: **Overridden**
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
- ::wise: ```'linewise'```: **Overridden**
- ::supportCount: ```true```: **Overridden**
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

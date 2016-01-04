# Seamless development process

When you want to refactor/change/enhance some of vim-mode-plus's operator, text-object, motion..
You need speedy feedback of result of your change.
Thus its good to code change become effective without reloading Atom itself.

I'll explain how to make your change effective without reloading Atom itself and reload code on each save of buffer.


# TODO

1. create `working.coffee`.
2. put content of following code.
3. replace `Main code` to whatever code you want to develop/enhance/change.
e.g. whole content of `text-object.coffee`, `operator.coffee` or one of class like `MoveRight` in `motion.coffee`.

4. Then execute `run-in-atom:run-in-atom` once. after that each time you save buffer your code is automatically reloaded!

run-in-atom is package simply evaluate buffer's text in Chrome devTools.
I use my local [fork](https://github.com/t9md/run-in-atom)

```coffeescript
# Setup dev environment
# -------------------------

# Preserve original `require` function
unless originalRequire?
  originalRequire = require

# Monkey patch `require` function to load vim-mode-plus's relative path
require = (libPath) ->
  packPath = atom.packages.resolvePackagePath('vim-mode-plus')
  if libPath.startsWith './'
    originalRequire "#{packPath}/lib/#{libPath}"
  else
    originalRequire libPath

# evaluate editor's content `run-in-atom` package
reload = (editor) ->
  editorElement = atom.views.getView(editor)
  atom.commands.dispatch(editorElement, 'run-in-atom:run-in-atom')

registerAutoReload = (editor) ->
  editor.onDidSave ->
    reload(editor)
    Base.reset() # re-register commands by reloading whole vim-mode-plus's classes
    console.log "reloaded"

editor = atom.workspace.getActiveTextEditor()
disposable?.dispose()
disposable = registerAutoReload(editor)

# require library
# -------------------------
{Range} = require 'atom'
_ = require 'underscore-plus'

Base = require './base'
swrap = require './selection-wrapper'
{
  rangeToBeginningOfFileFromPoint, rangeToEndOfFileFromPoint
  sortRanges, characterAtPoint
  countChar
} = require './utils'

# You can get any class of vim-mode-plus with `Base.getClass()`
TextObject = Base.getClass('TextObject')

# Main code
# -------------------------
# Here I put Pair text-object as example.
# You put whatever class(text-object/operator/motion/misc-commands).

class Pair extends TextObject
  @extend(false)
  allowNextLine: false
  enclosed: true
  pair: null

  # Return 'open' or 'close'
  {inspect} = require 'util'
  getPairState: (pair, matchText, range) ->
    [openChar, closeChar] = pair
    if openChar is closeChar
      @pairStateInBufferRange(range, openChar)
    else
      ['open', 'close'][pair.indexOf(matchText)]

  pairStateInBufferRange: (range, char) ->
    {row, column} = range.end
    text = @editor.lineTextForBufferRow(row)[0...column]
    pattern = ///[^\\]?#{_.escapeRegExp(char)}///
    ['close', 'open'][(countChar(text, pattern) % 2)]

  # Take start point of matched range.
  escapeChar = '\\'
  isEscapedCharAtPoint: (point) ->
    range = Range.fromPointWithDelta(point, 0, -1)
    @editor.getTextInBufferRange(range) is escapeChar

  findPair: (pair, options) ->
    {from, which, allowNextLine, enclosed} = options
    switch which
      when 'open'
        scanFunc = 'backwardsScanInBufferRange'
        # from = from.translate([0, +1])
        scanRange = rangeToBeginningOfFileFromPoint(from)
      when 'close'
        scanFunc = 'scanInBufferRange'
        scanRange = rangeToEndOfFileFromPoint(from)
    pairRegexp = pair.map(_.escapeRegExp).join('|')
    pattern = ///#{pairRegexp}///g

    found = null # We will search to fill this var.
    state = {open: [], close: []}

    @editor[scanFunc] pattern, scanRange, ({matchText, range, stop}) =>
      {start, end} = range
      if (not allowNextLine) and (from.row isnt start.row)
        return stop()

      if @isEscapedCharAtPoint(start)
        return

      pairState = @getPairState(pair, matchText, range)
      [point, oppositeState] = switch pairState
        when 'open' then [start, 'close']
        when 'close' then [end, 'open']

      if pairState is which
        tmpFrom = state[oppositeState].pop()
      else
        state[pairState].push(point)

      if (pairState is which) and (state.open.length is 0) and (state.close.length is 0)
        if enclosed and tmpFrom?
          # [FIXME] really need? better way?
          # When checking enclosed state, we have to be exclude for end of Range.
          tmpRange = new Range(tmpFrom, point).translate([0, 0], [0, -1])
          unless tmpRange.containsPoint(from)
            return
        found = range
        # @report {was: "fnd", which, pair, state, pairState, matchText}
        return stop()
      # @report {was: "cnt", which, pair, state, pairState, matchText}
    found

  report: (status) ->
    {was, which, pair, state, pairState, matchText} = status
    searching = switch which
      when 'open' then pair[0]
      when 'close' then pair[1]
    console.log {searching, was, matchText, pairState, state: inspect(state)}

  findOpen: (pair, options) ->
    options.which = 'open'
    options.allowNextLine ?= @allowNextLine
    @findPair(pair, options)

  findClose: (pair, options) ->
    options.which = 'close'
    options.allowNextLine ?= @allowNextLine
    @findPair(pair, options)

  # Translate range to `a` or `inner`
  translateRange: (range, pair, to) ->
    [openLength, closeLength] = pair.map((char) -> char.length)
    translation = switch to
      when 'a' then [[0, -openLength], [0, +closeLength]]
      when 'inner' then [[0, +openLength], [0, -closeLength]]
    range.translate(translation...)

  # getPair: (from, pair, enclosed) ->
  {inspect} = require 'util'
  p = (subject, args...) -> console.log subject, inspect(args...)

  getPairRange: (from, pair, enclosed) ->
    pairRange = null

    closeRange = @findClose pair, {from: from, enclosed}
    openRange = @findOpen pair, {from: closeRange.end} if closeRange?

    if openRange? and closeRange?
      aRange = new Range(openRange.start, closeRange.end)
      innerRange = new Range(openRange.end, closeRange.start)
      targetRange = if @isInner() then innerRange else aRange
      pairRange = {openRange, closeRange, aRange, innerRange, targetRange}
    pairRange

  getRange: (selection, {enclosed}={}) ->
    originalRange = selection.getBufferRange()
    from = selection.getHeadBufferPosition()

    # When selection is not empty, we have to start to search one column left
    if (not selection.isEmpty() and not selection.isReversed())
      from = from.translate([0, -1])

    pairRange = @getPairRange(from, @pair, enclosed)
    if pairRange?.targetRange.isEqual(originalRange)
      # When range was same, try to expand range
      pairRange = @getPairRange(from: pairRange.aRange.end, @pair, enclosed)
    pairRange?.targetRange

  select: ->
    @eachSelection (s) =>
      swrap(s).setBufferRangeSafely @getRange(s, {@enclosed})

# -------------------------
```
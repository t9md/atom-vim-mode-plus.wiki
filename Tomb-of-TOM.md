TOM is not person's name.  
Abbreviation of TextObject, Operator, Motion.  

This page is tomb of TOM.  
What this mean?  
I once created those TOM, but removed from main code by some reason.  

If you want to try those TOM, refer [this how to](https://github.com/t9md/atom-vim-mode-plus/wiki/Extend-vmp-by-adding-your-own-Motion-TextObject-Operator).  

# Motion.MoveUpToSameIndent

```coffeescript
# [TODO] Really usefull?
# In most case MoveToPreviousFoldStartWithSameIndent is better since it's skip
# comments etc.. This motion tend to stop too much.
class MoveUpToSameIndent extends MoveUpToNonBlank
  @extend()
  moveCursor: (cursor) ->
    cursorRow = cursor.getBufferRow()
    baseIndentLevel = getIndentLevelForBufferRow(@editor, cursorRow)
    column = cursor.getBufferColumn()
    @countTimes =>
      newRow = _.detect @getScanRows(cursor), (row) =>
        not @editor.isBufferRowBlank(row) and
          getIndentLevelForBufferRow(@editor, row) is baseIndentLevel
      if newRow?
        cursor.setBufferPosition([newRow, column])

class MoveDownToSameIndent extends MoveUpToSameIndent
  @extend()
  direction: 'down'
```
# VSCode-Specific Properties Not Covered by Zed Theme

These are VSCode theme properties that don't have direct equivalents in the Zed theme and were mapped using best-guess colors:

## Editor Enhancements
- `editor.findMatchBackground` - Current search match highlight
- `editor.findMatchHighlightBackground` - Other search matches
- `editor.findRangeHighlightBackground` - Search range limit highlight
- `editor.rangeHighlightBackground` - Quick open/peek range highlight
- `editor.hoverHighlightBackground` - Hover highlight
- `editor.lineHighlightBorder` - Border for line highlight
- `editor.linkedEditingBackground` - Linked editing mode
- `editor.wordHighlightBackground` - Symbol highlight
- `editor.wordHighlightStrongBackground` - Write-access symbol highlight
- `editor.wordHighlightBorder` - Symbol highlight border
- `editor.wordHighlightStrongBorder` - Write-access symbol border

## Editor Rulers and Guides
- `editorRuler.foreground` - Ruler color (vertical lines at column positions)
- `editor.foldBackground` - Folded code region background

## Diff Editor
- `diffEditor.insertedTextBackground` - Background for inserted lines
- `diffEditor.removedTextBackground` - Background for removed lines
- `diffEditor.border` - Border between diff panes
- `diffEditor.diagonalFill` - Diagonal fill for unchanged regions

## Widget Colors
- `editorWidget.resizeBorder` - Resize border for widgets
- `debugExceptionWidget.background` - Exception widget background
- `debugExceptionWidget.border` - Exception widget border

## Editor Markers
- `editorOverviewRuler.findMatchForeground` - Find match marker
- `editorOverviewRuler.rangeHighlightForeground` - Range highlight marker
- `editorOverviewRuler.selectionHighlightForeground` - Selection marker
- `editorOverviewRuler.wordHighlightForeground` - Word highlight marker
- `editorOverviewRuler.wordHighlightStrongForeground` - Write-access word marker
- `editorOverviewRuler.bracketMatchForeground` - Bracket match marker

## Gutter
- `editorGutter.modifiedBackground` - Modified line indicator
- `editorGutter.addedBackground` - Added line indicator
- `editorGutter.deletedBackground` - Deleted line indicator
- `editorGutter.commentRangeForeground` - Comment range indicator
- `editorGutter.foldingControlForeground` - Folding control color

## Peek View Additional
- `peekViewEditor.matchHighlightBackground` - Match highlight in peek view
- `peekViewResult.fileForeground` - File names in results
- `peekViewResult.lineForeground` - Line numbers in results
- `peekViewResult.matchHighlightBackground` - Match highlight in results

## Panel Specific
- `panel.dropBorder` - Border when dragging over panel
- `panelSection.border` - Border between panel sections
- `panelSection.dropBackground` - Drop overlay background
- `panelSectionHeader.background` - Section header background
- `panelSectionHeader.foreground` - Section header text
- `panelSectionHeader.border` - Section header border

## Status Bar Variants
- `statusBar.debuggingBackground` - Status bar when debugging
- `statusBar.debuggingForeground` - Status bar text when debugging
- `statusBar.debuggingBorder` - Status bar border when debugging
- `statusBar.noFolderBackground` - Status bar when no folder is open
- `statusBar.noFolderForeground` - Status bar text when no folder is open
- `statusBar.noFolderBorder` - Status bar border when no folder is open
- `statusBarItem.activeBackground` - Active status bar item
- `statusBarItem.hoverBackground` - Hover background for status bar items
- `statusBarItem.prominentBackground` - Prominent status bar items
- `statusBarItem.prominentForeground` - Prominent status bar item text
- `statusBarItem.prominentHoverBackground` - Prominent item hover
- `statusBarItem.remoteBackground` - Remote indicator background
- `statusBarItem.remoteForeground` - Remote indicator text

## Activity Bar Additions
- `activityBar.activeBorder` - Border for active item
- `activityBar.dropBorder` - Border when dragging over activity bar
- `activityBar.inactiveForeground` - Inactive icon color

## Side Bar Additions
- `sideBar.dropBackground` - Drop overlay in sidebar
- `tree.indentGuidesStroke` - Tree indent guide color
- `tree.tableColumnsBorder` - Table tree column border
- `tree.tableOddRowsBackground` - Odd row background in tables

## Title Bar Additions
- `titleBar.activeBackground` - Already mapped
- `titleBar.menuBackground` - Menu background (Windows/Linux)
- `titleBar.menuForeground` - Menu text color
- `titleBar.menuSelectionBackground` - Menu selection background
- `titleBar.menuSelectionForeground` - Menu selection text
- `titleBar.menuSelectionBorder` - Menu selection border

## Menu (Windows/Linux)
- `menu.background` - Menu background
- `menu.foreground` - Menu text
- `menu.selectionBackground` - Selected menu item background
- `menu.selectionForeground` - Selected menu item text
- `menu.selectionBorder` - Selected menu item border
- `menu.separatorBackground` - Menu separator color

## Command Center
- `commandCenter.foreground` - Command center text
- `commandCenter.background` - Command center background
- `commandCenter.activeBackground` - Active command center background
- `commandCenter.activeForeground` - Active command center text
- `commandCenter.border` - Command center border

## Notifications Additional
- `notificationToast.border` - Toast notification border
- `notificationLink.foreground` - Notification link color
- `notificationCenterHeader.border` - Notification center header border
- `notifications.errorBackground` - Error notification background
- `notifications.warningBackground` - Warning notification background
- `notifications.infoBackground` - Info notification background

## Extension Management
- `extensionBadge.remoteBackground` - Remote extension badge
- `extensionBadge.remoteForeground` - Remote extension badge text
- `extensionIcon.starForeground` - Star rating color
- `extensionIcon.verifiedForeground` - Verified extension icon

## Quick Input Additional
- `quickInput.list.focusIconForeground` - Focus icon in quick input
- `quickInputList.focusBackground` - Already mapped
- `quickInputTitle.background` - Quick input title background

## Keybinding
- `keybindingLabel.background` - Keybinding label background
- `keybindingLabel.foreground` - Keybinding label text
- `keybindingLabel.border` - Keybinding label border
- `keybindingLabel.bottomBorder` - Keybinding label bottom border

## Integrated Terminal Additional
- `terminal.dropBackground` - Drop overlay in terminal
- `terminal.findMatchBackground` - Current find match
- `terminal.findMatchHighlightBackground` - Other find matches
- `terminal.selectionForeground` - Selection text color
- `terminal.inactiveSelectionBackground` - Inactive selection

## Testing
- `testing.iconFailed` - Failed test icon
- `testing.iconErrored` - Errored test icon
- `testing.iconPassed` - Passed test icon
- `testing.iconQueued` - Queued test icon
- `testing.iconUnset` - Unset test icon
- `testing.iconSkipped` - Skipped test icon
- `testing.runAction` - Run test action icon
- `testing.peekBorder` - Test peek view border
- `testing.peekHeaderBackground` - Test peek header
- `testing.message.error.decorationForeground` - Error message decoration
- `testing.message.info.decorationForeground` - Info message decoration

## Welcome Page
- `welcomePage.background` - Welcome page background
- `welcomePage.tileBackground` - Tile background
- `welcomePage.tileHoverBackground` - Tile hover background
- `welcomePage.progress.background` - Progress bar background
- `welcomePage.progress.foreground` - Progress bar foreground

## Walkthrough
- `walkThrough.embeddedEditorBackground` - Embedded editor background
- `walkthrough.stepTitle.foreground` - Step title color

## Source Control
- `scm.providerBorder` - SCM provider border
- `editorGutter.commentRangeForeground` - Comment range in gutter

## Debug Console
- `debugConsole.infoForeground` - Info messages
- `debugConsole.warningForeground` - Warning messages
- `debugConsole.errorForeground` - Error messages
- `debugConsole.sourceForeground` - Source location text
- `debugConsoleInputIcon.foreground` - Input icon color

## Merge Editor
- `mergeEditor.change.background` - Change background
- `mergeEditor.change.word.background` - Word change background
- `mergeEditor.conflict.unhandledUnfocused.border` - Unhandled conflict border
- `mergeEditor.conflict.unhandledFocused.border` - Focused unhandled conflict
- `mergeEditor.conflict.handledUnfocused.border` - Handled conflict border
- `mergeEditor.conflict.handledFocused.border` - Focused handled conflict

## Minimap Gutter
- `minimapGutter.addedBackground` - Added lines in minimap
- `minimapGutter.modifiedBackground` - Modified lines in minimap
- `minimapGutter.deletedBackground` - Deleted lines in minimap

## Chart Colors
- `charts.foreground` - Chart text color
- `charts.lines` - Chart line color
- `charts.red` - Red in charts
- `charts.blue` - Blue in charts
- `charts.yellow` - Yellow in charts
- `charts.orange` - Orange in charts
- `charts.green` - Green in charts
- `charts.purple` - Purple in charts

## Port Forwarding
- `ports.iconRunningProcessForeground` - Running process icon

## Comments Widget
- `commentsView.resolvedIcon` - Resolved comment icon
- `commentsView.unresolvedIcon` - Unresolved comment icon

## Action Bar
- `actionBar.toggledBackground` - Toggled action background

## Profile Badge
- `profileBadge.background` - Profile badge background
- `profileBadge.foreground` - Profile badge text

## Keyboard Shortcut Table
- `keybindingTable.headerBackground` - Table header
- `keybindingTable.rowsBackground` - Table rows

## Debug Icons (Specific)
- `debugIcon.breakpointForeground` - Breakpoint icon
- `debugIcon.breakpointDisabledForeground` - Disabled breakpoint
- `debugIcon.breakpointUnverifiedForeground` - Unverified breakpoint
- `debugIcon.breakpointCurrentStackframeForeground` - Current stack frame
- `debugIcon.breakpointStackframeForeground` - Stack frame breakpoint
- `debugIcon.startForeground` - Start debugging icon
- `debugIcon.pauseForeground` - Pause icon
- `debugIcon.stopForeground` - Stop icon
- `debugIcon.disconnectForeground` - Disconnect icon
- `debugIcon.restartForeground` - Restart icon
- `debugIcon.stepOverForeground` - Step over icon
- `debugIcon.stepIntoForeground` - Step into icon
- `debugIcon.stepOutForeground` - Step out icon
- `debugIcon.continueForeground` - Continue icon

## Notebook
- `notebook.cellBorderColor` - Cell border
- `notebook.focusedEditorBorder` - Focused cell editor border
- `notebookStatusSuccessIcon.foreground` - Success status icon
- `notebookStatusErrorIcon.foreground` - Error status icon
- `notebookStatusRunningIcon.foreground` - Running status icon
- `notebook.outputContainerBackgroundColor` - Output container background
- `notebook.cellToolbarSeparator` - Cell toolbar separator
- `notebook.focusedCellBackground` - Focused cell background
- `notebook.cellHoverBackground` - Cell hover background
- `notebook.insertionIndicator` - Cell insertion indicator
- `notebookScrollbarSlider.background` - Notebook scrollbar
- `notebookScrollbarSlider.hoverBackground` - Notebook scrollbar hover
- `notebookScrollbarSlider.activeBackground` - Notebook scrollbar active

## Inline Chat
- `inlineChat.foreground` - Inline chat text
- `inlineChat.background` - Inline chat background
- `inlineChat.border` - Inline chat border
- `inlineChat.regionHighlight` - Region highlight

## Interactive Editor
- `interactiveEditor.border` - Interactive editor border
- `interactiveEditor.shadow` - Interactive editor shadow

Note: Many of these properties were given reasonable defaults based on the Zed theme's color palette, but they don't have direct mappings from the original Zed theme structure.
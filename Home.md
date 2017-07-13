# Emacs learning tutorial for starters and maybe useful for others.


Basic emacs commands [EmacsWiki reference](https://www.emacswiki.org/emacs/EmacsNewbieKeyReference)

Quit Emacs: `C-x C-c`  

### Buffers and Windows
Open a file, existing or new: `C-x C-f` – then type the file name.  
Save Buffer: `C-x C-s`  
Save buffer as a different file (Save As): `C-x C-w`  
Save all open buffers: `C-x s`  
Insert a file into buffer: `C-x i`  
Kill current buffer and open another file: `C-x C-v`  
Kill (close) a buffer: `C-x k`  
Split Window: `C-x 2` or `C-x 3`  
Unsplit windows (maximize selected window, within its Frame): `C-x 1`  
Select next window: `C-x o`  
Switch to another buffer: `C-x b`  
Buffer menu (list of buffers): `C-x C-b` – save, delete, open rename buffers  

### Cursor Motion
Forward a character: `C-f`  
Backward a charcter: `C-b`  
Forward a line: `C-n`  
Backward a line: `C-p`  
Go to the beginning of the line: `C-a`  
Go to the end of the line: `C-e`  
Forward a word: `M-f`  
Backward a word: `M-b`  
Forward a sentence: `M-e`  
Backward a sentence: `M-a`  
Go to the beginning of the buffer: `M-<'  
Go to the end of the buffer: `M->'  

### Undoing

undo: C-x u, C-_, C-/, or from the menu: `Edit` → `Undo`. You`ve undone all changes when the mode line shows `--` instead of `**`  
redo: after undo, C-g and then C-x u  
undo unsaved changes to a buffer: M-x revert-buffer  


### Canceling

cancel current operation: `C-g`  
if that doesn`t happen to work (abort or exit recursive edit): `C-]', `C-M-c'  
or `M-x top-level`  

### Whitespace Edits

Indent current line: `TAB`  
Shift a block of lines rigidly right or left: `C-x TAB`  
Fill (justify) paragraph: `M-q`;  
Add a new line after this one: `RET`
Open a new line before this one: `C-o`  
Remove all but 1 empty line: `C-x C-o`  
Remove all but 1 space: `M-SPC`  


### Deleting

Delete character backward: `DEL`  
Delete character forward: `C-d`  
Delete word backward: `M-DEL`  
Delete word forward: `M-D`  
Delete to end of line: `C-k`  
Delete entire line: `C-S-DEL`  
Delete to end of sentence: `M-k`  


### Selecting and Modifying Regions

Copy, cut, paste, select all, …

Set mark: `C-SPC`, `C-@`, `M-x set-mark-command`  
Select entire buffer: `C-x h`  
Select page: `C-x C-p`  
Exchange TextCursor position (Point) and Mark: `C-x C-x`  
Copy text after setting mark: `C-Insert`, `M-w`  
Cut text after setting mark: `C-w`, `S-DEL`  
Paste (“yank”) text: `C-y`, `S-Insert`  
Replace just pasted text with text copied or cut earlier: `M-y`  


### Query-Replace: Search & Replace Individually or Not
Query-replace literal string matches:

`M-%` string-to-find `RET` newstring `RET`  
Query-replace regexp matches:  

`C-M-%` regexp `RET` newstring `RET`   
(newstring can in fact be a pattern that reuses the regexp in powerful ways – use `C-h f query-replace-regexp` for more info)  
When query-replace is in progress:  

`q` or `RET` to quit (no more replacements)  
`.` to replace the current match and quit  
`SPC` to replace the current match and find the next one  
`!` to replace all remaining matches and then quit  
`^` to go back to the previous match  
`E` to change (edit) the replacement string  
`C-r` to enter a recursive edit (`C-M-c` to resume this query-replace)  
`C-w`: like `C-r`, but delete this match first  
`C-l` to refresh the screen  
`Y` to replace all across all buffers of a multi-buffer query-replace  
`N` to skip to the next buffer of a multi-buffer query-replace  
`?` to see this help list of possibilities  
  

### Other Simple Editing

Make word uppercase: `M-u`  
Make word lowercase: `M-l`  
Capitalize word (first character): `M-c`  
Transpose (swap) adjacent characters: `C-t`  
Transpose adjacent words: `M-t`  
Transpose lines: `C-x C-t`  
Move line 2 lines forward: `C-u 2 C-x C-t`  
Join previous line: `M-^`  
Join next line: `C-1 M-^`  

### Repeating Previous Commands

Repeat the most recent command: `C-x z`, and again with `z`.  


### Scrolling

Recenter the screen at the TextCursor: `C-l`  
Center the screen at the top: `C-0 C-l` or `C-u 0 C-l`  
Recenter the screen at the bottom: `C-- C-l` or `C-u - C-l`  


### Keyboard macro usage
[Stackoverflow reference](http://stackoverflow.com/questions/761706/in-emacs-edit-multiple-lines-at-once/21725509#21725509)   
Place cursor at first line  
Press C-x ( to start recording macro [At this point all your key inputs are being recorded so please follow the instructions carefully]  
Press C-a to go to the beginning of the line  
Type "(" followed by M-f to move forward a word and then type "," (this show what to add)  
C-n to go to the next line, followed by C-x ) to end the macro  
C-u 11 C-x e repeat the macro n (11 in this case) times  


### Paragraph and sexp
Here are a number of shortcuts for dealing with sexp:  

C-M-n     forward-list  Move forward over a parenthetical group  
C-M-p     backward-list  Move backward over a parenthetical group  
C-M-f     forward-sexp Move forward over a balanced expression  
C-M-b     backward-sexp  Move backward over a balanced expression  
C-M-k     kill-sexp  Kill balanced expression forward  
C-M-SPC   mark-sexp  Put the mark at the end of the sexp.  

### Bookmarks
Some bookmarking commands to get you started:

`C-x r m` – set a bookmark at the current location (e.g. in a file)  
`C-x r b` – jump to a bookmark  
`C-x r l` – list your bookmarks  
`M-x bookmark-delete` – delete a bookmark by name  

### Emacs modes

#### dumb-jump mode  
Reference [dump-jump](https://github.com/jacktasia/dumb-jump)  
M-x dumb-jump-mode  
dumb-jump-go C-M-g core functionality. Attempts to jump to the definition for the thing under point  
dumb-jump-back C-M-p jumps back to where you were when you jumped. These are chained so if you go down a rabbit hole you can get back out or where you want to be.  
dumb-jump-quick-look C-M-q like dumb-jump-go but shows tooltip with file, line, and context  
dumb-jump-go-other-window exactly like dumb-jump-go but uses find-file-other-window instead of find-file  
dumb-jump-go-prefer-external like dumb-jump-go but will prefer definitions not in the current buffer  
dumb-jump-go-prefer-external-other-window expected combination of dumb-jump-go-prefer-external and dumb-jump-go-other-window  
dumb-jump-go-prompt exactly like dumb-jump-go but prompts user for function to jump to instead of using symbol at point

### Language specifics
#### Scala  
[Ensime](http://ensime.org/editors/emacs/userguide/)  
`C-c C-v z` to launch the embedded Scala REPL  
Typing `C-c C-c e` lists all errors and warnings in a separate window  
Hovering the mouse over a highlighted error or typing `C-c C-v e` displays the error details in the echo area
Type `C-c C-v f` to format the current buffer  
Place your cursor over the symbol you`d like to add the type and type `C-c C-r a`  
Place your cursor over the symbol you`d like to rename. Type C-c C-r r and follow the minibuffer instructions  
With your cursor on a line of Scala source, type C-c C-d b to set a breakpoint. Type C-c C-d u to remove the breakpoint  
##### Launching the debugger
Launch your application using your build tool with debugging enabled. e.g. via the sbt-ensime debugging support.  

Then attach ENSIME to the running process with M-x ensime-db-attach. The first breakpoint your program hits will be highlighted and centered in Emacs.  

Run control  
Type C-c C-d c to continue after hitting a breakpoint, or C-c C-d s to step into the current line, or C-c C-d n to step to the next line, or C-c C-d o to step out of the current function.  

Value inspection  
When execution is paused, with your cursor over a local variable, type C-c C-d i to inspect the runtime value of a variable.  

Show backtrace  
When execution is paused, type C-c C-d t to display the current backtrace.  

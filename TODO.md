## Features ##
* Keyboard shortcut to search for word under the cursor (open current search with word as the default entry)
* Way to enable/change syntax highlighting for an open buffer?
* Keyboard shortcut to comment/uncomment the current line (need to define 'comment' style, probably with syntax highlighting)
* Keyboard shortcut to quickly exit when multiple buffers are open (closing all unchanged buffers) 

## Misc. Changes ##
* Remove PINOT_TINY option/flag/code
* Update syntax highlighting files to include improvements and PCRE-related fixes
* Remove justify/unjustify?
* Remove overlap-prevention code in winio.c? (or fix)
* Add "header" and "magic" coloring to pinotrc.pinotrc 
* Show more helpful error messages for certain exit codes for executed commands (126="permission denied", 127="command not found", etc.)
* When indenting a block, don't add indentation for blank lines
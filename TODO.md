## Features ##
* Keyboard shortcut to search for word under the cursor (open current search with word as the default entry)
* Way to enable/change syntax highlighting for an open buffer?
* Keyboard shortcut to comment/uncomment the current line (need to define 'comment' style, probably with syntax highlighting)
* Keyboard shortcut to quickly exit when multiple buffers are open (closing all unchanged buffers)
* Ability to override `tabstospaces` and `tabsize` options on a per-syntax basis (for example, use tabs for Makefiles but spaces for YAML, etc.)

## Misc. Changes ##
* Way to delete entire word (forward and backward)
* Quick way to exit when multiple unchanged buffers are open

## Internal ##
* Convert linked-list structs to use STL containers
* Investigate whether `sc` and `shortcut` can be combined into a single type
* Instead of a single global `sclist` with a flag for menus, maybe have one instance per menu
* Completely remove "justify" support (current disabled-by-default with configure flag to enable)
* Make pcreposix a hard dependency
* Remove --disable-color and --disable-pinotrc configure options and associated conditional code
* Remove --disable-help configure option and associated conditional code
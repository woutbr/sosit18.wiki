Check _View > Show Versioning Labels_ to show the current branch name.

Close the database connection when you're done.

In the toolbar you can add icons for common git actions like fetch, pull and push.

## Short-cuts
* Shift+Alt+F
   * Format current file
* Alt+Insert
   * Generate code at cursor
* F6
   * Run Project
* Ctrl+F5
   * Debug Project
* sout+Tab
   * System.out.println(“”)
* Shift+Enter
   * New line under current
* Ctrl+Shift+C
   * Comment lines
* Ctrl+R
   * Rename
* Shift+Alt+Up
   * Move selected lines up
* Shift+Alt+Left
   * Shift selected line left
* Ctrl+Shift+Enter
   * Show only editor
* Alt+Shift+Enter
   * Fullscreen
* Shift+Escape
   * Toggle maximize window  
* Ctrl+I
   * Search commands in NetBeans
* Ctrl+Shift+F
   * Search in all files
* Ctrl+4
   * Open Output window
* Ctrl+6
   * Open Action window (to-dos)

## SQL queries logging to Output
Change in persistence.xm the line `<properties/>` to  
`<properties>`  
`<property name="eclipselink.logging.level.sql" value="FINE"/>`  
`<property name="eclipselink.logging.parameters" value="true"/>`  
`</properties>`  

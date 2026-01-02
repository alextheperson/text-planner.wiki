# Command Reference

## Creation

`:new text` Creates a new text element at the cursor with the content 'New Text'.

`:new text <STRING>` Creates a new text element at the cursor with the specified content.

`:new line` Creates a new line from the cursor to 5 units down and to the right.

`:new line <INT> <INT> <INT> <INT>` Creates a line with the specified endpoints.

`:new connector` Creates a new connector from the cursor to 5 units down and to the right.

`:new connector <INT> <INT> <INT> <INT>` Creates a new connector with the specified endpoints.

`:new rect` Creates a new rectangle at the cursor with a width and height of 5.

`:new rect <INT> <INT> <INT> <INT>` Creates a new rectangle with the top left and bottom right corners at the specified points.

`:new bookmark` Creates a new bookmark at the cursor with the name 'New Bookmark'.

`:new bookmark <STRING>` Creates a new bookmark at the cursor with the name 'New Bookmark'.

`:new button <COMMAND>` Creates a button with the name 'New Button' that executes the specified command when pressed.

`:new button <COMMAND> <STRING>` Creates a button with the specified name that executes the specified command when pressed.

`:new bracket` Creates a new bracket at the cursor with a height of 3.

`:new file` Creates a new file. **DOES NOT SAVE YOU FILE!** It just deletes everything. Make sure to run `save` first.

# Editing

`:del <SHAPE>` Deletes the specified shape.

`:del file <STRING>` Deletes the specified file.

`:invisibles` Toggles the visibility of invisible characters. I'm pretty sure this doesn't actually do anything right now.

`:border <SHAPE>` Creates a rectangle that dynamically adapts to the size of a text element using bindings.

`:id <SHAPE>` Gets the id of a shape.

# Binding

`:get <SHAPE> <STRING>` Get the current value of the binding on the shape.

`:bindables <SHAPE>` List all of the available bindings on the shape.

`:bind <SHAPE> <STRING> <COMMAND>` Bind the command to the specified binding.

`:unbind <SHAPE> <STRING>` Remove a bound command from the specified binding.

`:set <SHAPE> <STRING> <ANY>` Set the binding to a static value.

# Math

`:add <INT> <INT>`

`:add <FLOAT> <FLOAT>`

`:sub <INT> <INT>`

`:sub <FLOAT> <FLOAT>`

`:mult <INT> <INT>`

`:mult <FLOAT> <FLOAT>`

`:div <FLOAT> <FLOAT>`

`:exp <INT> <INT>`

`:exp <FLOAT> <FLOAT>`

`:mod <INT> <INT>`

`:mod <FLOAT> <FLOAT>`

`:floor <FLOAT>`

`:ceil <FLOAT>`

`:round <FLOAT>`

# Logic

`:if <BOOLEAN> <ANY> <ANY>`

`:eq <ANY> <ANY>`

`:and <BOOLEAN> <BOOLEAN>`

`:or <BOOLEAN> <BOOLEAN>`

`:not <BOOLEAN>`

# Strings

`:concat <STRING> <STRING>` Concatenates the two strings.

`:startswith <STRING> <STRING>` Returns whether the first string starts with the second string.

`:endswith <STRING> <STRING>` Returns whether the first string ends with the second string.

`:slice <STRING> <INT> <INT>` Returns a substring with the specified start and end indices.

`:slice <STRING> <INT>` Returns the substring from the specified index until the end of the string. Equivalent to `:slice <STRING> <INT> (:sub (:length <STRING>) 1)`.

`:section <STRING> <INT> <INT>` Returns a substring with the specified start and length.

`:splice <STRING> <INT> <INT>` Returns the string without the substring with the specified start and end indices. Basically the opposite of `slice <STRING> <INT> <INT>`

`:length <STRING>` Returns the length of the string.

# Type Conversion

`:string <INT>`

`:string <FLOAT>`

`:string <BOOLEAN>`

`:string <NULL>`

`:string <STRING>`

`:string <COMMAND>`

`:int <STRING>`

`:int <BOOLEAN>`

`:float <STRING>`

`:float <INT>`

`:boolean <STRING>`

`:boolean <INT>`

`:command <STRING>`

# IO

`:log <ANY>` Logs the input in the console.

`:save` Is supposed to save the file if it has a name already, but doesn't seem to work right now.

`:save <STRING>` Saves the file under the specified name.

`:load <STRING>` Loads the specified file.

`:clear confirm` Erases all shapes.

`:clear` Does not do anything.

`:ls` Show a list of files. Stows the current document in '$tmp'.

`:back` Opens a file from '$tmp'.

# Movement

`:goto <INT> <INT>` Moves the cursor to the specified location.

`:goto <STRING>` Moves the cursor to a bookmark with the specified name.

# Settings

`:keymap dvorak|qwerty` Change the keymap.
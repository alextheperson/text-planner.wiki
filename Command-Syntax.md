# Syntax
## Primitive Types
### Strings
Strings can be written inside double quotes (`"Hello World"`). If they are composed entirely of alphabetic characters and isn't "true", "false", or "null", then the quotes can be omitted (`Hello`). Quotes can be escaped with backslashes (`"Hello \"World\""`).
### Integers
Integers are simply written with numerals (`123`). In most cases, integers should automatically be cast into floats when needed (but not the other way around).
### Floats
Floats can be written as you normally would (`12.3`). If you are writing a number with no decimal places, you can omit them (`12.`).
### Booleans
Booleans are written simply as `true` or `false`.
### Shapes
Shapes are written as selectors to target specific shapes that are being drawn on the screen. There are 4 types of selectors.
1) **Under cursor (`@c`)** – This targets the first shape that the cursor overlaps.
2) **By ID (`@***`)** – This targets the shape with the ID `***`. You can find a shapes ID with the `:ID <SHAPE>` command.
3) **By Location (`@##,##`)** – This targets the first shape that overlaps the point `##,##`.
4) **By Index (`@i###`)** – This targets the `###`th shape in the document.
### Commands
Commands are written as a command name followed by space-separated parameters (`:add 4 6`). A colon at the beginning signifies that the function should be evaluated, while a command lacking a colon can be passed around and executed at a later date (WIP). When used as a parameter, command are wrapped in parentheses (`:add (:sub 5 2) 5` = `8`).
### Null
A null value is simply written `null`.
## Variables
Variables have not been implemented yet. Consider it a challenge.
## Flow Control
If statements are written with the `:if <BOOLEAN> <ANY> <ANY>` command.

Loops have not been implemented yet.
# The Prog Structure
The Prog structure is defined as the whole text input field. It is split into statements, commands, and arguments. Some commands are context sensitive and change depending on what the previous commands where.

### Version and Character Check Header
Every Prog Structure should have a version and character number as the first line of the file. This makes sure that old Prog Structures don't get interpreted with new rulesets if they ever become incompatible. The character check is just a simple count of how many characters are in the Prog Structure _**including the header and comments**_. The version and header are separated by a colon.

the simplest Prog Structure is 3 characters long and only includes the header:
```
1:3
```

### Comments
Comments are denoted only on newlines and cannot be put with other commands. It is denoted by a hash or double forward slashes. Multiline comments do not exist.

Only the first and second comments are valid:
```
# valid
// valid too
1:3 // invalid
/* 
  block comments are invalid
*/
condition and True // invalid
```

## Statements
Statements make up the backbone of a Prog Structure and is made up of multiple commands. Statements should be formatted with one or more `Condition` commands followed by one or more "then" commands, either `True` or `False`. Statements can have any amount of each type of command as long as one of each exists. The switch between the `Condition` command and the "then" commands is what defines the boundary of a Statement. "Then" commands should _**always**_ go after `Condition` commands.

Note how statements can have multiple of any command and it is not required to have both "then" commands in a Statement
```
# first Statement
Condition ...
Condition ...
True ...
True ...
False ...
# second Statement
Condition ...
False ...
```
## Condition Command
The condition command takes a list of arguments. The first argument being a Boolean condition and the rest are checked (see [Condition Arguments](https://github.com/Coy-Allen/DRGProgrammaticLoadouts/wiki/Condition-Arguments/))
The Condition command is context sensitive. The first condition command will behave differently if it is not the only Condition command in a statement. 


## True and False / "Then" Commands

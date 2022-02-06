The Prog structure is defined as the whole text input field. It is split into statements, commands, arguments, and parts. Some commands are context sensitive and change depending on what the _**next**_ commands are.

## Version and Character Check Header
Every Prog Structure should have a version and character number as the first line of the file. This makes sure that old Prog Structures don't get interpreted with new rulesets if they ever become incompatible. The character check is just a simple count of how many characters are in The Prog Structure _**including the header and comments**_. The version and header are separated by a space.

the simplest non zero length Prog Structure is 3 characters long and only includes the header:
```
1 3
```

## Comments
Comments are denoted only on newlines and cannot be put with other commands. It is denoted by a hash or double forward slashes followed by a space. Multiline comments do not exist.

Only the first and second comments are valid:
```
# valid
// valid too
//invalid without space
1 3 // invalid
/* 
  block comments are invalid
*/
Condition and True // invalid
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
The condition command takes a list of arguments. The first argument being a Boolean condition and the rest are checked (see [Condition Arguments](https://github.com/Coy-Allen/DRGProgrammaticLoadouts/wiki/Condition-Arguments/)) and applied through the Boolean operator. Available conditions are `and` `or` `xor` `nor` `nand` `nxor`. Short-circuit evaluation is not implemented so all arguments are checked. Condition checks can be prefixed with an exclamation point to NOT the check before Boolean operator evaluation.

The condition command is context sensitive. The first condition command will behave differently if it is not the only condition command in a statement. If only one condition command is present in a Statement it behaves as described, otherwise the first condition also treats the results of the other conditions as arguments. The context sensitive version of the command does not need any arguments beyond the actual Boolean condition.

A condition with no test cases is only valid if it is in a context sensitive state.\
A condition with one test case will always return the test case as is and ignore the Boolean operator.\
A condition with more than one test case will chain together the Boolean operator with each test one after another.

This context sensitivity allows for 1 deep nested conditions. Reminder that A can be removed here and this will still be valid.
```
Condition xor A
Condition nand B C D
Condition or E !F G
Condition nor H
```
would be the same as this pseudo code.
```
(((A xor ((B nand C) nand D)) xor ((E or (not F)) or G)) xor H)
```

## True and False / "Then" Commands
The `True` and `False` commands are synthetically the same and only differ logically. Once all conditions are processed the final Boolean determines which "Then" command is ran. It goes down the statement line by line and skipping any commands that are not the correct Boolean. For the commands that are ran, it will run each argument from left to right (see [Then Arguments](https://github.com/Coy-Allen/DRGProgrammaticLoadouts/wiki/Then-Arguments/)).

Since each command is checked individually you can split a "Then" command across multiple lines for readability or organization.
```
True Will_Run_1st Will_Run_2nd
True Will_Run_3rd
False Wont_Run_1st
True Will_Run_4th
False Wont_Run_2nd
```

## Arguments and Parts
Arguments are sometimes separated into parts, One is referred as the argument and the rest are referred as it's parts `argument:part1:part2`. the argument might also be called the "0th part" or "part 0".

Some arguments refer to an in game item or upgrade. This results in 1 to 3 parts of just numbers formatted like so `XXX:0:2:1`. These refer to the item index, upgrade tier, and upgrade index respectively. These indexes are zero based. The shorthand for arguments that use this type of format is `X:X:X` for arguments that require all three parts and `x(:X:X)` for arguments that can use either 1 or 3 parts depending on if it is referencing the item itself or the upgrade on the item. This is not used to reference overclocks.

```
# see the arguments lists for more details on how to read the "Self" argument
# references your driller's CRSPR Flamethrower's "Sticky Flame Duration" upgrade.
Self:0:Primary:0:1:2
```
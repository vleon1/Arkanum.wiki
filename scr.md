# Script files

Script files (`.scr`) are used inside the Arcanum engine to execute a series of action to manipulate the game state. This page documents the structure of script files.

## Structure
A script file is made up out of a [header](#Header) and an array of [lines](#Line).
* The header contains basic information about the script such as a description and the number of lines. 
* Each script line defines a [condition](#Condition) and a pair of [actions](#Action). On the execution of every line exactly one of the actions is executed based on the evaluation of the condition.

## Header
The script header provides information about the script and holds local variables. The size of the header is always 64 bytes.

The format of the header is as follows:
```c
struct ScriptHeader
{
    unsigned int flags; // local flags
    unsigned char[4] counters; // local counters
    unsigned char[40] description; // description of the script, zero terminated
    unsigned int script_flags; // script options
    unsigned int n_lines; // number of lines in the script
    unsigned char[8] unknown; // currently unknown data
}
```
The script_flags are defined like this:
```c
enum
{
    NONMAGICAL_TRAP  = 1 << 0,
    MAGICAL_TRAP     = 1 << 1,
    AUTO_REMOVING    = 1 << 2,
    DEATH_SPEECH     = 1 << 3,
    SURRENDER_SPEECH = 1 << 4,
    RADIUS_TWO       = 1 << 5,
    RADIUS_THREE     = 1 << 6,
    RADIUS_FIVE      = 1 << 7,
    TELEPORT_TRIGGER = 1 << 8,
}
```
The remaining bits are unused.

## Line

### Action

### Condition

### Parameter

#### Object

#### Number
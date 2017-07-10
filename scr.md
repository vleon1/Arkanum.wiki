# Script files

Script files (`.scr`) are used inside the Arcanum engine to execute a series of action to manipulate the game state. This page documents the structure of script files.

## Structure
A script file is made up out of a [header](#header) and an array of [lines](#line).
* The header contains basic information about the script such as a description and the number of lines. 
* Each script line defines a [condition](#condition) and a pair of [actions](#action). On the execution of every line exactly one of the actions is executed based on the evaluation of the condition.

## Header
The script header provides information about the script and holds local variables. The size of the header is always 64 bytes.

The format of the header is as follows:
```c
struct ScriptHeader
{
    unsigned int flags;            // local flags
    unsigned char[4] counters;     // local counters
    unsigned char[40] description; // description of the script, zero terminated
    unsigned int script_flags;     // script options
    unsigned int n_lines;          // number of lines in the script
    unsigned int n_lines_ceil;     // divisible by 10
    unsigned int stamp;            // stamp;
}
```
#### Notes:
* The `n_lines_ceil` member is (presumably) the historical maximum of `n_lines` rounded up to tens.
* The `stamp` member is some sort of stamp that seems to serve no function,

The script flags are defined like this:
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
The remaining bits are presumably unused.

## Line
A script line defines the action the script takes. A line is made up out of three parts:
* A [condition](#condition) that is evaluated during runtime to either true or false.
* An [action](#action) that will be executed if the condition is evaluated to true.
* Another action that will be executed if the condition is evaluated to false.

Based on the type of a condition or action [parameters](#parameter) will be parsed from the line.

The format of a script line is:
```c
struct ScriptLine
{
    unsigned int condition;
    unsigned char[8] condition_param_types;
    Parameter[8] condition_parameters; // size of a single parameter is 4 bytes
    unsigned int true_action;
    unsigned char[8] true_action_param_types;
    Parameter[8] true_action_parameters;
    unsigned int false_action;
    unsigned char[8] false_action_param_types;
    Parameter[8] false_action_parameters;
}
```
### Action
A script action is a single instruction that manipulates the game state. 

Each action has a specified set of [parameters](#parameter). An action is simply represented by a single `unsigned int`.

In the Arcanum game there are 142 defined actions. Desriptions can be found in the `data/semes/action.mes` file of the game.

### Condition
A script condition is a type of branch behaviour that is put on a script [line](#line).

A condition evaluates either to true or false, and based on the result one of the two [actions](#action) attached to the line will be called. Like an action, a condition is represented by a single `unsigned int` and has a specified set of [parameters](#parameter).

In the Arcanum game there are 52 defined conditions. Desriptions can be found in the `data/semes/condition.mes` file of the game.

### Parameter
A script parameter is a constant, global- or local variable which are used by script [actions](#action) and [conditions](#condition).

There are two different main types of parameters: [objects](#object) and [numbers](#number).
Both kinds of parameters are defined by a type (`unsigned char`) and a value (union of 4 bytes).
```c
struct Parameter
{
    unsigned char type;
    unsigned int value;
}
```
#### Object
Script parameter objects are parameters that represent specific game objects.
```c
enum
{
    TRIGGERER                   = 0,
    ATTACHEE                    = 1,
    EVERY_FOLLOWER              = 2, \\ single player
    ANY_FOLLOWER                = 3, \\ single player
    EVERYONE_IN_PARTY           = 4, \\ PC only, multi player
    ANYONE_IN_PARTY             = 5, \\ PC only, multi player
    EVERYONE_IN_TEAM            = 6, \\ PC and NPC, multiplayer
    ANYONE_IN_TEAM              = 7, \\ PC and NPC, multiplayer
    EVERYONE_IN_VICINITY        = 8,
    ANYONE_IN_VICINITY          = 9,
    CURRENT_LOOPED_OBJECT       = 10,
    LOCAL_OBJECT                = 11,
    EXTRA_OBJECT                = 12,
    EVERYONE_IN_GROUP           = 13, \\ PC and NPC, single player
    ANYONE_IN_GROUP             = 14, \\ PC and NPC, single player
    EVERY_SCENERY_IN_VICINITY   = 15,
    ANY_SCENERY_IN_VICINITY     = 16,
    EVERY_CONTAINER_IN_VICINITY = 17,
    ANY_CONTAINER_IN_VICINITY   = 18,
    EVERY_PORTAL_IN_VICINITY    = 19,
    ANY_PORTAL_IN_VICINITY      = 20,
    PLAYER                      = 21,
    EVERY_ITEM_IN_VICINITY      = 22,
    ANY_ITEM_IN_VICINITY        = 23,
}
```

#### Number
A script parameter number is some representation of an integer.

The definition of number types is below.
```c
enum
{
    COUNTER         = 0, // local counter
    GLOBAL_VARIABLE = 1,
    LOCAL           = 2, // ?
    NUMBER          = 3, // constant
    GLOBAL_FLAG     = 4,
    PC_VARIABLE     = 5,
    PC_FLAG         = 6,
}
```
In addition to being open source, Terrain TD has a modding system to enable the simple creation of [[Towers]], [[Enemies]], [[Obstacles]], [[Worlds]], and [[Levels]], which is based on the prototype system from [Factorio](http://www.factorio.com).

Objects are created in `.proto` files (short for prototype). Each file contains a JSON array of objects. Each game object itself is a JSON object, which must contain the key `"type"`, which must correspond to one of the five strings `"tower"`, `"enemy"`, `"obstacle"`, `"world"`, or `"level"`, which specifies the type of object it is, and the other keys that can be used in it.

*Note*: JSON used is, for the most part, standard JSON. A notable exception is that only quotes `"` and backslashes `\` can be escaped, and any other escaped character behaves as if it was not escaped (i.e. `\n`, `\t`, etc. represent `n`, `t`, etc.).

##Towers

###`id`
String

All towers must have the key `"id"`. The value should correspond to an entry in a .lang file specifying the display name of the tower.

*Note*: Duplicate IDs can result in incorrect display names. It is recommended that the mod name or some other unique identifier be used in the ID to ensure uniqueness.

###`cost`
Integer

The amount of money required to purchase the tower.

###`collision`
Array or Object

The collision box of the tower. Can be expressed as an array:

    [width, height]

or as an object:

    {"width": width, "height": height}

###`terrain`
Array

A list of [[Terrain]] types that this tower can be placed on.

###`on-hill`
Boolean

Whether or not this tower's collision box can cover multiple elevations.

###`rotate`
Boolean

Whether or not the tower rotates.

###`image`
Image

The image for this tower (in the game).

###`icon`
Image

The icon on the button to buy the tower.

###`projectiles`
Array

An array of the projectiles that this tower shoots.

##Enemies

###`speed`
Array or Object

The enemy's speed, in tiles per second, for each terrain type. Arrays with one value have the same speed for all terrains. Arrays with two values correspond to the general terrains `land` and `water` respectively.

Can also be expressed as an object:

    {"grass": 1, "stone": 1.5, "sand": 0.8, "marshlands": 0.7, "snow": 0.65, "water": 0}
        
These values will be taken into account while pathfinding.

###`vertical-speed`
Array

The speed multiplier for moving up and down a slope, respectively. Can also be expressed as an object:

    {"up": 0.5, "down": 1.4}
        
These values will be taken into account when pathfinding.

###`health`
Decimal

The enemy's maximum/starting health.

###`damage`
Decimal

The amount of damage that is done to the player if this enemy reaches the goal.

###`reward`
Integer

The amount of money that is given to the player when this enemy is destroyed.

###`image`
Image

The image for this enemy (in the game).

###`death`
Image

The image for this enemy after it dies.

###`projectiles`
Array

An array of the projectiles that this enemy shoots.

_Note_: these projectiles still target enemies (not towers) and are intended for use for healing.

##Obstacles

###`id`
String

All obstacles must have the key `id`. The value should correspond to an entry in a .lang file specifying the display name of the obstacle.

*Note*: Duplicate IDs can result in incorrect display names. It is recommended that the mod name or some other unique identifier be used in the ID to ensure uniqueness.
###`collision`
 
Array or Object

The collision box of the obstacle. Can be expressed as

    [width, height]

or

    {width = width, height = height}

###`cost`
 
Integer
        
The amount of money spent to purchase the obstacle. If `cost` &le; `0`, this obstacle cannot be purchased.
###`remove-cost`
 
Integer
        
The amount of money spent (or given back, if negative) to remove the obstacle.
###`spawn-rate`
 
Decimal
        
The probability that a given square has this obstacle (from 0 to 1).
###`image`
 
Image
        
The image for this obstacle (in the game).
###`icon`
 
Image
        
The icon on the button to buy the obstacle (if it can be bought).

##Worlds

###`id`
String

All worlds must have the key `id`. The value should correspond to an entry in a .lang file specifying the display name of the world.

*Note*: Duplicate IDs can result in incorrect display names. It is recommended that the mod name or some other unique identifier be used in the ID to ensure uniqueness.
###`collision`

###`goal`
Array or Object

The position of the goal of the level. Expressed as either

    [x, y, top]

or 

    {"x": x, "y": y, "top": top}

where `x` and `y` are integers representing the location of the goal (with the top left tile being `0, 0`), and `top` is a boolean specifying whether the goal is on the top or the left side of the specified square.

###`spawnpoints`
Array or Object

An array consisting of four arrays with the x coordinates of the spawnpoints on the top and bottom of the map, and the y coordinates of those on the sides, in the order `top`, `left`, `bottom`, `right`. Example:

    [
        [0, 4],
        [1, 3],
        [0, 1, 2, 3, 4],
        []
    ]

will spawn enemies at `x = 0` and `x = 4` on the top of the map, `y = 1` and `y = 3` on the left, etc.

Can also be expressed as an object:

    {
        "top": [0, 4],
        "left": [1, 3],
        "bottom": [0, 1, 2, 3, 4]
    }

###`terrain`
Array

An array of arrays representing the [[Terrain]] of each square. Each array in `terrain` represents a row (one y coordinate), and each value represents the square (or x-coordinate) at that y-coordinate. Each value is an integer, which represent:

1. `"grass"`
2. `"stone"`
3. `"sand"`
4. `"marshlands"`
5. `"snow"`
6. `"frozen_water"`
7. `"shallow_water"`
8. `"deep_water"`

The number of arrays determines the height of the world, and the number of numbers in the first array determines the width of the level. Subsequent rows that are shorter than the first have Deep Water appended at the end until the lengths are equal.

###`elevations`
Array

An array of arrays representing the elevation of each square. Each array in `elevations` represents a row (one y coordinate), and each value represents the square (or x-coordinate) at that y-coordinate. Each value is an integer. Missing values are given an elevation of `0`.
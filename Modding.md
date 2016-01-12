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
Decimal Array

The enemy's speed, in tiles per second, for each terrain type. Arrays with one value have the same speed for all terrains. Arrays with two values correspond to the general terrains `land` and `water` respectively.
        
Can also be expressed in key-value pairs:

    {
        grass = 1,
        stone = 2,
        sand = 3,
        marshlands = 4,
        snow = 5,
        frozen_water = 0.1,
        shallow_water = 0.05,
        deep_water = 0.001,
    }
        
These values will be taken into account while pathfinding.

###`vertical-speed`
Decimal Array

The speed multiplier for moving up and down a slope, respectively. Can also be expressed as key-value pairs:

    {
        up = 0.5,
        down = 1.4
    }
        
These values will be taken into account when pathfinding.

###`health`
Decimal

The enemy's maximum health.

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
Projectile Array

An array of the projectiles that this enemy shoots. Note that these projectiles still target enemies (not towers) and are intended for use for healing.
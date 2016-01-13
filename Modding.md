In addition to being open source, Terrain TD has a modding system to enable the simple creation of [[Towers]], [[Enemies]], [[Obstacles]], [[Worlds]], and [[Levels]], which is based on the prototype system from [Factorio](http://www.factorio.com).

Objects are created in `.proto` files (short for prototype). Each file contains a JSON array of objects. Each game object itself is a JSON object, which must contain the key `"type"`, which must correspond to one of the five strings `"tower"`, `"enemy"`, `"obstacle"`, `"world"`, or `"level"`, which specifies the type of object it is, and the other keys that can be used in it.

All objects also must have the key `id`. The value should correspond to an entry in a `.lang` file specifying the display name of the object.

*Note*: Duplicate IDs can result in incorrect display names. It is recommended that the mod name or some other unique identifier be used in the ID to ensure uniqueness.

*Note*: JSON used is, for the most part, standard JSON. A notable exception is that only quotes `"` and backslashes `\` can be escaped, and any other escaped character behaves as if it was not escaped (i.e. `\n`, `\t`, etc. represent `n`, `t`, etc.).

##Towers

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

##Projectiles

###`delivery`
Delivery Type

How the projectile deals damage. Delivery types can be `single_target`, `area`, `line`, or `sector`.

Single target: hits one target, and one target only. If follow: Any enemies that the projectile goes over are unaffected. If not follow, hits the first enemy that it touches.

Area: hits all targets in its radius.

Line: hits all targets on the line between the shooter and its target.

Sector: hits all targets between the target and the arc given by angle (i.e. in the shape of a slice of pie).

###`explosion-radius`
Decimal

(For `"delivery": "single_target"` only) the distance from the target in which to apply damage to other enemies on contact. `0` means doesn't explode.

###`speed`
Decimal

The speed at which the projectile travels (in tiles/s).

###`damage`
Array or Object

The damage that this projectile does at minimum (0) and maximum distance (max-dist) from the shooter respectively. Damage changes linearly between the two values.

Can also be expressed as an object:

    {"near": 10, "far": 5}

###`rate`
Decimal

The rate at which this projectile is fired, in rounds per second.

###`follow`
Boolean

Whether or not the projectile follows the target (i.e. is guaranteed to hit).

###`max-dist`
Decimal

The maximum distance that the projectile can travel away from the shooter. Can be `inf` for infinity.

Note: using `inf` for delivery types other than `single_target` will result in many projectiles infinitely expanding over the map and significantly reducing frame rates (from rendering so many images). Avoid using `inf` for other `delivery` types.

###`max-dist`
Decimal

The maximum distance that an enemy must be from the shooter for this projectile to be fired.

###`angle`
Decimal

For `"delivery": "sector"`, the measure of central angle of the arc that damage is applied in, in radians. Values ending in "`pi`" will be multiplied by &pi;

###`rotation`
Decimal

The direction at which the projectile is fired, in radians. Values ending in "`pi`" will be multiplied by &pi;

###`abs-rotation`
Boolean

Whether or not rotation is absolute (not relative to the tower's rotation).

E.g. if rotation is zero, and `abs-rotation` is true, the projectile will always be shot to the right.

###`dying-fade-time`
Decimal

The amount of time, in seconds, that the projectile takes to disappear after it has hit its target/reached its max range.

###`dying-fade`
Boolean

Whether or not the projectile('s explosion) fades out after it has hit its target/reached its max range. If `dying-fade` is `false`, the projectile will instantly disappear.

###`damage-fade`
Boolean

Whether or not the projectile fades based on the damage that it would do at that point, e.g. if damage is `[22.5, 0]`, the projectile will be fully opaque when it is shot, half opaque halfway to its max-dist, and completely transparent at `max-dist` (showing that it does 0 damage).

###`image`
Image

The projectile's image. If `delivery` is `line`, `area`, or `sector`, the width and x offset have no effect. If `delivery` is `area` or `sector`, the height and y offset also have no effect.

###`explosion`
Image

(For `"delivery": "single_target"` only) the image of the projectile after it hits its target.

###`effects`
Array

An array of the effects that will be applied to damaged enemies.

##Effects

###`effect-type`
Effect Type

The type of the effect. Can be:
        
    "fire"
    "paralysis"
    "slowness"
    "weakness"
    "bluntness"
    "frost"
    "poison"
    "bleed"
        

###`duration`
Decimal

The amount of time this effect lasts for, in seconds.

###`level`
Decimal

The level of this effect. 0 generally means "has no effect", and 10 is generally a maximum, although values above 10 are allowed.
##Worlds

###`id`
String

All worlds must have the key `id`. The value should correspond to an entry in a .lang file specifying the display name of the world.

*Note*: Duplicate IDs can result in incorrect display names. It is recommended that the mod name or some other unique identifier be used in the ID to ensure uniqueness.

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

##Levels

###`id`
String

All levels must have the key `id`. The value should correspond to an entry in a .lang file specifying the display name of the level.

###`health`
Decimal

The player's starting/maximum health.

###`enemies`
Array

An array of enemies that will be spawned in this level.

Each enemy can be expressed as

    [type, delay, count]

or

    {"type": type, "delay": delay, "count": count}

where `type` is a string containing the `id` of the enemy, `delay` is a decimal representing the amount of time before the subsequent enemy spawns, and `count` is an optional integer representing the number of times this element repeats, which defaults to 1.
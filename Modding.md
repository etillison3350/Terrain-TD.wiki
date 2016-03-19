In addition to being open source, Terrain TD has a modding system to enable the simple creation of [[Towers]], [[Enemies]], [[Instants]], [[Obstacles]], [[Worlds]], and [[Level Sets]], which is based on the prototype modding system from [Factorio](http://www.factorio.com).

Objects are created in `.proto` files (short for prototype). Each file contains a JSON array of objects. Each game object itself is a JSON object, which must contain the key `"type"`, which must correspond to one of the five strings `"tower"`, `"enemy"`, `"instant"`, `"obstacle"`, `"world"`, or `"level"`, which specifies the type of object it is, and the other keys that can be used in it.

All objects (including [[Projectiles]], [[Effects]], [[Levels]], and Images) also must have the key `id`.

For towers, enemies, instants, obstacles, worlds, and levels, the value should correspond to an entry in a `.lang` file specifying the display name of the object. Duplicate IDs can result in incorrect display names. It is recommended that the mod name and/or some other unique identifier be used in the ID to ensure uniqueness.

Projectiles and effects only use the `id` field for upgrades. Projectile and effect IDs do not have to be unique, although it is recommended that they are different from all other projectiles or effects in its parent object (i.e. a tower, enemy, or instant for projectiles, or a projectile for an effect). Projectiles or effects with the same ID within the same parent will be upgraded at the same time. Multiple projectiles created using the `count` field will _always_ have the same ID.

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
Array or Object

A list of [[Terrain]] types that this tower can be placed on. The convenience terrain names `"all"`, `"land"`, and `"water"` can also be used.

Alternatively, can be expressed as an objects, with terrain name keys and boolean values.

###`on-hill`
Boolean

Whether or not this tower's collision box can cover multiple elevations.

###`range`
Decimal

The range in which the tower can detect enemies.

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

###`range`
Decimal

The range in which the enemy can detect other enemies.

###`health-bar`
Object

The health bar of the enemy. Expressed as 

    {"width": width, "offset": offset}

where `width` is the width of the bar in tiles, and `offset` is the vertical distance the bar is from the center of the enemy, also in tiles.

###`image`
Image

The image for this enemy (in the game).

###`death`
Image

The image for this enemy after it dies.

###`projectiles`
Array

An array of the projectiles that this enemy shoots.

*Note*: these projectiles still target enemies (not towers) and are intended for use for healing.

##Instants

###`cost`
Integer

The amount of money required to purchase the instant.

###`target`
Instant Target Type

What the instant fires at. Can be:

* `"enemy"` &ndash; Fires at nearby enemies.
* `"position"` or `"pos"` &ndash; Fires at random locations within a range
* `"rotation"` or `"rot"` &ndash; Fires in random directions. This is the same as `"position"` if the delivery type of the projectiles is not `single_target`.
* `"spread"` &ndash; Fires away from the instant, based on the randomly generated start location. `spread` _must_ be greater than zero.

###`unique`
Boolean

If `target` is `enemy`, determines whether or not multiple projectiles can be fired at the same enemy in a single repetition of the instant. If `true`, each enemy will have no more than one projectile fired at it. Extra projectiles are discarded and not fired. The order in which the projectiles are fired in is the same order that they are listed in `projectiles`.

If `target` is not `enemy`, this field has no effect.

###`range`
Decimal

The range for finding target positions.

###`spread`
Decimal

The range in which locations to fire the projectiles _from_ can be chosen.

###`individual`
Boolean

Whether or not calculations (such as damage and max distance) treat each projectile's firing point as the origin. If `false`, the location of the instant is used as the origin instead. For projectiles with delivery types other than `single_target`, this field is disregarded and defaults to `true`.

###`delay`
Decimal

The amount of time, in seconds, between the placement of the instant and the start of the first repetition.

###`sync`
Boolean

Whether or not all projectiles are fired at the same time. If `false`, projectiles are fired in the order that they appear in `projectiles`, and the delay between them is determined by the `rate` field in each. The first projectile has no delay before it is fired.

###`count`
Integer

The number of times this instant repeats

###`repeat-delay`
Decimal

The amount of time, in seconds, between repetitions of the instant.

###`icon`
Image

The icon on the button to buy the instant.

###`projectiles`
Array

An array of the projectiles that this instant fires.

The `rate` field is used only to determine the amount of time before the projectile is fired.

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

Note: using `inf` for delivery types other than `single_target` will result in projectiles that don't disappear, lowering frame rates. Avoid using `inf` for other `delivery` types.

###`offset`
Decimal

The starting distance from the shooter in the direction of the shooter's rotation.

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

###`count`
Integer

An optional integer representing the amount of this projectile that are fired at the same time. `count` projectiles are fired from the tower, at angles starting at `rotation` and increasing by 2&pi; / `count`.

###`image`
Image

The projectile's image. If `delivery` is `line`, `area`, or `sector`, the width and x offset have no effect. If `delivery` is `area` or `sector`, the height and y offset also have no effect.

###`explosion`
Image

The image of the projectile after it hits its target.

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

The level of this effect. Values &le; 0 have no effect, and 10 is generally a maximum, although values above 10 are allowed.

##Obstacles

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

##Images

###`src`
String

The file path of the image.

###`width`

###`height`

###`x`

###`y`

##Worlds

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

    0 "grass"
    1 "stone"
    2 "sand"
    3 "marshlands"
    4 "snow"
    5 "frozen_water"
    6 "shallow_water"
    7 "deep_water"

The number of arrays determines the height of the world, and the number of numbers in the first array determines the width of the level. Subsequent rows that are shorter than the first have Deep Water appended at the end until the lengths are equal.

###`elevations`
Array

An array of arrays representing the elevation of each square. Each array in `elevations` represents a row (one y coordinate), and each value represents the square (or x-coordinate) at that y-coordinate. Each value is an integer. Missing values are given an elevation of `0`.

##Levels (Level sets)

###`health`
Decimal

The player's starting/maximum health.

###`levels`
Array

An array of the levels contained in this set. Each level is an object with the properties `money` and `enemies`, where `money` is an integer representing the amount of money given to the player at the start of the level, and enemies is an array of enemies that will be spawned in the level.

Each enemy can be expressed as

    [type, delay, count]

or

    {"type": type, "delay": delay, "count": count}

where `type` is a string containing the `id` of the enemy, `delay` is a decimal representing the amount of time, in seconds, before the enemy spawns, and `count` is an optional integer representing the number of times this element repeats, which defaults to 1.
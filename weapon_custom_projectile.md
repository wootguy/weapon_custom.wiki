Projectiles are physical entities that are launched from the weapon.

Some possibilities: 
* grenades
* bouncy balls
* zombies
* sticky bombs.



#### Keyvalues:

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
________________________________ | 
**Projectile Type**<br><sup>_integer_</sup> | Choose a prefab or set to custom/other to build your own type.
**Projectile Entity**<br><sup>_string_</sup> | If **Projectile Type** is set to **Other** or **Tripmine**, then this is the class name of the entity you want to spawn.
**Projectile Speed**<br><sup>_float_</sup> | Initial velocity of the projectile.
**Projectile Direction**<br><sup>_Vector_</sup> | Direction of the projectile, relative to the aim direction. Coordinates are given as Right, Up, and Forward units. Usually you want to set this to straight forward (0 0 1).
**Projectile Elasticity**<br><sup>_float_</sup> | Percentage of speed reflected after hitting a surface.
**Projectile Gravity**<br><sup>_float_</sup> | Percentage of gravity applied to the projectile.
**Projectile Air Friction**<br><sup>_float_</sup> | Percentage of speed to reduce while the projectile is in the air. <br>Only for **Custom** projectiles, currently.
**Projectile Water Friction**<br><sup>_float_</sup> | Percentage of speed to reduce while the projectile is in water. <br>Only for **Custom** projectiles, currently.
**Projectile Angles**<br><sup>_Vector_</sup> | Initial Pitch/Yaw/Roll for the projectile.
**Projectile Angular Velocity**<br><sup>_Vector_</sup> | Initial Pitch/Yaw/Roll rotation speed for the projectile.
**Projectile Offset**<br><sup>_Vector_</sup> | Projectile spawn offset, relative to the player's gun position. Coordinates are given as Right, Up, and Forward units.
**Projectile Plyr. Vel. Influence**<br><sup>_Vector_</sup> | Percentage of player velocity to add to the initial velocity of the projectile. Coordinates are given as Right, Up, and Forward percentages, and are relative to the player's aim direction. The Up axis always points above the player, no matter where they're aiming.
**Projectile Life Time**<br><sup>_float_</sup> | Time in seconds before the projectile is removed from the world.
**Projectile Model**<br><sup>_string_</sup> | Custom model for the projectile.<br>Only for **Custom** and **Other** projectiles, currently.
**Projectile Movement Sound**<br><sup>_weapon_custom_sound_</sup> | Looping sound attached to the projectile while it is alive.
**Projectile Sprite**<br><sup>_string_</sup> | Sprite that attaches to the projectile.
**Projectile Sprite Color**<br><sup>_Color_</sup> | Color of the attached sprite.
**Projectile Sprite Scale**<br><sup>_float_</sup> | Size of the attached sprite.
**Projectile Follow Behavior**<br><sup>_integer_</sup> | Choose if you want the projectile to follow your crosshairs (like the RPG) or nearby enemies (like the hornet gun).
**Projectile Follow Radius**<br><sup>_float_</sup> | If **Projectile Follow Behavior** is set to **Follow Nearby Enemies**, then enemies must be within this radius for them to be targeted.
**Projectile Follow Turn Angle**<br><sup>_float_</sup> | If the projectile is set to follow something, then the projectile turning radius will be limited to this value.
**Projectile Follow Delay + Dur. + Freq.**<br><sup>_3 floats_</sup> | If **Projectile Follow Behavior** is set to **Follow Crosshairs**, then these 3 values are applied as follows:<br>**Delay** = The time before the projectile begins following after the shot is fired.<br>**Duration** = The time until the projectile will stop following.<br>**Frequency** = The delay between follow updates, which impacts turning speed and server performance.
**Projectile Trail Sprite**<br><sup>_string_</sup> | If set, a beam trail is added to the projectile using this sprite.
**Projectile Trail Life**<br><sup>_integer_</sup> | Life time of the trail (Seconds*0.1).
**Projectile Trail Width**<br><sup>_integer_</sup> | Size of the trail.
**Projectile Trail Color**<br><sup>_Color_</sup> | Color and opacity of the trail.
**Projectile Trail Effect**<br><sup>_weapon_custom_effect_</sup> | Effect to repeatedly spawn on the projectile while it is alive.
**Projectile Trail Effect Frequency**<br><sup>_float_</sup> | Delay between spawns of the trail effect.
**Projectile Hull Size**<br><sup>_float_</sup> | Size of the projectile's collision hull.
**Projectile Life Expired Effect**<br><sup>_weapon_custom_effect_</sup> | Effect to spawn when the projectile's life time has expired.
**Projectile Custom Hit World Action**<br><sup>_integer_</sup> | Action to take when the projectile impacts a solid surface.
**Projectile Custom Hit World Effect**<br><sup>_weapon_custom_effect_</sup> | Effect to spawn when the projectile impacts a solid surface.
**Projectile Custom Hit Monster Action**<br><sup>_integer_</sup> | Action to take when the projectile impacts a monster.
**Projectile Custom Hit Monster Effect**<br><sup>_weapon_custom_effect_</sup> | Effect to spawn when the projectile impacts a monster.
**Projectile Bounce Effect Min. Freq**<br><sup>_float_</sup> | Minimum time to wait before spawning another effect triggered by bouncing off a surface or monster.

See the [[Shoot Entities|Shoot Entities#common-keyvalues]] page for the common keyvalues and flags that this entity uses.
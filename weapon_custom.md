This entity is the base definition of your weapon. It will define a new weapon entity for you to place in your map or cfg. It doesn't spawn anything on its own, and you will need to attach at least one [[shoot entity|Shoot Entities]] for your weapon to be usable.

#### Keyvalues:

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
_____________________________ | 
**Name**<br><sup>_string_</sup> | Name of the entity (not the name of the weapon).
**Weapon Class**<br><sup>_string_</sup> | Name of your weapon. This is the new entity you'll place in your map or cfg.
**Default Ammo**<br><sup>_integer_</sup> | Amount of ammo to put in the clip when the weapon is first picked up. For weapons without a clip, this will be the starting ammo. Set to -1 to start with a full clip (or full ammo if no clip is used).
**Primary Fire**<br><sup>_weapon_custom_shoot_</sup> | Primary fire shoot settings.
**Primary Alternate Fire**<br><sup>_weapon_custom_shoot_</sup> | Primary alternate fire shoot settings.
**Primary Empty Sound**<br><sup>_weapon_custom_sound_</sup> | Sound played when attempting to fire without ammo or under water.
**Primary Clip Size**<br><sup>_integer_</sup> | Amount of ammo held in the primary clip.
**Primary Ammo Type**<br><sup>_string_</sup> | Ammo type used for primary fire.
**Primary Ammo Drop Class**<br><sup>_float_</sup> | Classname of entity to create when dropping primary ammo. If left blank, the smallest known ammo class is used. For example, if your weapon uses 9mm ammo, ammo_9mmclip will be the dropped ammo type.
**Primary Ammo Regen Time**<br><sup>_float_</sup> | Time in seconds for primary ammo to regenerate.
**Primary Ammo Regen Amount**<br><sup>_float_</sup> | Amount of primary ammo regenerated at each interval.
**Secondary Action**<br><sup>_integer_</sup> | What to do when the secondary fire button is pressed.
**Secondary Fire**<br><sup>_weapon_custom_shoot_</sup> | Secondary fire shoot settings.
**Secondary Empty Sound**<br><sup>_weapon_custom_sound_</sup> | Sound played when attempting to fire without ammo or under water.
**Secondary Clip Size**<br><sup>_integer_</sup> | Amount of ammo to put in the secondary clip when the weapon is first picked up.
**Secondary Default Ammo**<br><sup>_integer_</sup> | Amount of ammo held in the secondary clip.
**Secondary Ammo Type**<br><sup>_string_</sup> | Ammo type used for secondary fire.
**Secondary Ammo Drop Class**<br><sup>_float_</sup> | Classname of entity to create when dropping secondary ammo. If left blank, the smallest known ammo class is used. For example, if your weapon uses 9mm ammo, ammo_9mmclip will be the dropped ammo type.
**Secondary Ammo Regen Time**<br><sup>_float_</sup> | Time in seconds for secondary ammo to regenerate.
**Secondary Ammo Regen Amount**<br><sup>_float_</sup> | Amount of secondary ammo regenerated at each interval.
**Tertiary Action**<br><sup>_integer_</sup> | What to do when the tertiary fire button is pressed.
**Tertiary Fire**<br><sup>_weapon_custom_shoot_</sup> | Tertiary fire shoot settings.
**Tertiary Empty Sound**<br><sup>_weapon_custom_sound_</sup> | Sound played when attempting to fire without ammo or under water.
**Tertiary Ammo Type**<br><sup>_integer_</sup> | Ammo type used for tertiary fire.
**Max Live Projectiles**<br><sup>_integer_</sup> | Maximum projectiles allowed to exist at once. The weapon will not fire if the number of live projectiles is above this limit. 0 = no limit.
**V_Model**<br><sup>_string_</sup> | Default first-person model.
**P_Model**<br><sup>_string_</sup> | Default third-person model.
**W_Model**<br><sup>_string_</sup> | Default world model (weapon on ground).
**V_Model Body**<br><sup>_integer_</sup> | Default first-person sub-model/model body.
**Reload Mode**<br><sup>_integer_</sup> | Reload method.
**Reload Time**<br><sup>_float_</sup> | Total reload time when **Reload Mode** = **Simple**.<br>Time between load stages when **Reload Mode** = **Staged**.<br>Ignored when **Reload Mode** = **Effect Chain**.
**Reload Animation**<br><sup>_integer_</sup> | Reload animation when **Reload Mode** = **Simple**.<br>Load stage animation when **Reload Mode** = **Staged**.<br>Ignored when **Reload Mode** = **Effect Chain**.
**Reload Sound**<br><sup>_weapon_custom_sound_</sup> | Reload sound when **Reload Mode** = **Simple**.<br>Load stage sound when **Reload Mode** = **Staged**.<br>Ignored when **Reload Mode** = **Effect Chain**.
**Reload Empty Animation**<br><sup>_integer_</sup> | Animation played when reloading with no ammo left in clip.<br> Ignored when **Reload Mode** = **Effect Chain**.
**Reload Staged Start Time**<br><sup>_float_</sup> | Duration (in seconds) of the reload start stage.
**Reload Staged Start Animation**<br><sup>_integer_</sup> | Animation played for the reload start stage.
**Reload Staged Start Sound**<br><sup>_weapon_custom_sound_</sup> | Sound played for the reload start stage.
**Reload Staged End Time**<br><sup>_float_</sup> | Duration (in seconds) of the reload end stage.
**Reload Staged End Animation**<br><sup>_integer_</sup> | Animation played for the reload end stage.
**Reload Staged End Sound**<br><sup>_weapon_custom_sound_</sup> | Sound played for the reload end stage.
**Reload Staged Cancel Time**<br><sup>_float_</sup> | Duration (in seconds) of the reload cancel stage.
**Reload Staged Cancel Animation**<br><sup>_integer_</sup> | Animation played for the reload cancel stage.
**Reload Staged Cancel Sound**<br><sup>_weapon_custom_sound_</sup> | Sound played for the reload cancel stage.
**Reload Staged Ammo Amount**<br><sup>_integer_</sup> | Amount of ammo replenished after each load stage.
**Reload User Effect**<br><sup>_weapon_custom_user_effect_</sup> | User effect triggered when a reload is started.
**Reload Empty User Effect**<br><sup>_weapon_custom_user_effect_</sup> | User effect triggered when a reload is started with no ammo left in the clip.
**Secondary Reload Mode**<br><sup>_integer_</sup> | Reload method for secondary clip.
**Secondary Reload Time**<br><sup>_float_</sup> | Total reload time when **Secondary Reload Mode** = **Simple**.<br>Ignored when **Secondary Reload Mode** = **Effect Chain**.
**Secondary Reload Animation**<br><sup>_integer_</sup> | Reload animation when **Secondary Reload Mode** = **Simple**.<br>Ignored when **Secondary Reload Mode** = **Effect Chain**.
**Secondary Reload Sound**<br><sup>_weapon_custom_sound_</sup> | Reload sound when **Secondary Reload Mode** = **Simple**.<br>Ignored when **Secondary Reload Mode** = **Effect Chain**.
**Secondary Reload User Effect**<br><sup>_weapon_custom_user_effect_</sup> | User effect triggered when a reload is started.
**Deploy Time**<br><sup>_float_</sup> | Time in seconds for weapon deployment to finish. All weapon actions are blocked until then.
**Deploy Animation**<br><sup>_integer_</sup> | Animation played when weapon is deployed.
**Deploy Sound**<br><sup>_weapon_custom_sound_</sup> | Sound played when weapon is deployed.
**Idle Animations**<br><sup>_List of integers_</sup> | Animations to randomly play when weapon is idle.
**Idle Animation Time**<br><sup>_float_</sup> | Delay between idle animations.
**Player Animations**<br><sup>_integer_</sup> | Third-person reference animations.
**Laser Sight Sprite**<br><sup>_string_</sup> | Sprite displayed at crosshair surface.
**Laser Sight Sprite Scale**<br><sup>_float_</sup> | Size of of the laser sprite (1.0 = 100%).
**Laser Sight Sprite Color**<br><sup>_Color_</sup> | Color and opacity of the laser sprite.
**Zoom FOV**<br><sup>_float_</sup> | Field of view when zoomed in (degrees).
**HUD Sprite**<br><sup>_string_</sup> | A convenient place to precache the HUD sprite for your weapon.
**HUD Sprite Info Folder**<br><sup>_string_</sup> | Folder where the HUD Sprite text file is stored (relative to "sprites/").
**Weapon Slot**<br><sup>_integer_</sup> | Horizontal positioning in the weapon menu.
**Weapon Slot Position**<br><sup>_integer_</sup> | Vertical positioning in a weapon menu.
**Auto Switch Priority**<br><sup>_integer_</sup> | Higher number means you'll likely switch to this weapon when picking it up for the first time or depleting another weapon(?)

#### Flags:

\# | Name | Description
:---: | --- | ---
 | ___________________ | 
**1** | Can Select If Empty | Allow the weapon to be selected even if it has no ammo.
**2** | No Auto Reload | Disable automatic reloading when the clip is empty.
**4** | No Empty Switch | Disable automatic weapon switching when no ammo is left.
**8** | Limit In World | If there are few entity slots left, this weapon will not respawn.
**16** | Exhaustible | Destroy weapon when ammo is depleted.
**32** | Hide Secondary Ammo | Don't show the secondary ammo count on the HUD. Use this only when the secondary ammo type matches the primary ammo type.
**64** | Laser Sight | Laser sight is enabled by default.
**128** | Disable Jumping | Player can't jump while the weapon is deployed.
**256** | Wait for Projectiles | Weapon won't reload or holster until all projectiles are dead.
**512** | Exclusive Hold | Disables weapon switching. Only one weapon with this flag should be held at any given time.
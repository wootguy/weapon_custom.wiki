Melee attacks are very similar to bullets. The difference is that collision detection is a little different (cube-shaped instead of a line) and the tracers and impact particles aren't created.

I was too lazy to create another entity, so this one also includes keyvalues for hooks (like the grapple gun uses). I separated those keys out into another table since they don't really belong in a melee weapon.

#### Keyvalues:

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
________________________________ | 
**Melee Strikes**<br><sup>_integer_</sup> | Number of strikes to make for a single shot.
**Melee Burst Fire Delay**<br><sup>_integer_</sup> | If **Melee Strikes** is greater than 1, this will be the delay between strikes when firing a single burst.
**Impact Decal**<br><sup>_integer_</sup> | Impact decal shown on solid surfaces.
**Melee Hit Sounds**<br><sup>_List of weapon_custom_sounds_</sup> | Sounds made when striking a solid surface or machine. Chosen randomly.
**Melee Hit Flesh Sounds**<br><sup>_List of weapon_custom_sounds_</sup> | Sounds made when striking a monster or player. Chosen randomly.
**Melee Hit Animations**<br><sup>_List of integers_</sup> | Animations played when the melee attack hits something (uses **Shoot Animations** otherwise). Chosen sequentially.
**Melee Miss Cooldown**<br><sup>_float_</sup> | Time to wait if the melee attack does not hit anything (uses **Cooldown** otherwise).
**Melee Impact World Effect**<br><sup>_weapon_custom_effect_</sup> | Effect spawned when hitting a solid surface.
**Melee Impact Monster Effect**<br><sup>_weapon_custom_effect_</sup> | Effect spawned when hitting a monster.

#### Hook Keyvalues:

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
________________________________ | 
**Hook Type**<br><sup>_integer_</sup> | Enable/Disable the hook functionality.
**Hook Targets**<br><sup>_integer_</sup> | Type of surface that can be hooked on to.
**Hook Pull Force**<br><sup>_float_</sup> | Pull force of the hook, applied every frame.
**Hook Max User Speed**<br><sup>_float_</sup> | Maximum speed of the player while hooked.
**Hook Projectile Speed**<br><sup>_float_</sup> | Initial speed of the hook when shot.
**Hook Extend Sound**<br><sup>_weapon_custom_user_sound_</sup> | Sound played while the hook is extending.
**Hook Extend Animation**<br><sup>_integer_</sup> | Animation played while the hook is extending.
**Hook Extend Anim/Sound Delay**<br><sup>_float_</sup> | Time after shooting to play the extend animation and sound. Usually you set this to the length of the shoot animation.
**Hook Retract Sound**<br><sup>_weapon_custom_sound_</sup> | Sound to play when the hook has been released.
**Hook Retract Animation**<br><sup>_integer_</sup> | Animation to play when the hook has been released.
**Hook Retract Idle Delay**<br><sup>_float_</sup> | Time after releasing the hook to play an idle animation. Usually you set this to the length of the retract animation.
**Hook End Model**<br><sup>_string_</sup> | Model to display at the tip of the hook.
**Hook End Sprite**<br><sup>_string_</sup> | Sprite to display at the tip of the hook.
**Hook Texture Filter**<br><sup>_string_</sup> | When hooking to a solid surface, the hook will not attach unless the texture name begins with this value (e.g. "xeno_grapple").
**Hook Beam Style**<br><sup>_integer_</sup> | Style of the hook beam.
**Hook Beam Sprite**<br><sup>_string_</sup> | Sprite used as a texture for the hook beam.
**Hook Beam Color**<br><sup>_Color_</sup> | Color and opacity of the hook beam.
**Hook Beam Width**<br><sup>_integer_</sup> | Size of the hook beam.
**Hook Beam Noise**<br><sup>_integer_</sup> | Distortion of the hook beam.
**Hook Beam Scroll Rate**<br><sup>_integer_</sup> | Texture scroll speed of the hook beam.

See the [[Shoot Entities|Shoot Entities#common-keyvalues]] page for the common keyvalues and flags that this entity uses.
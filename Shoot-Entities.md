Shoot entities define what happens when you pull the trigger. There are 4 types of these, and all of them share a large chunk of keyvalues. You can connect up to 4 of these to a weapon_custom entity - one for each fire button plus an alternate primary fire.
 
The "Shoot Entities":
* [[weapon_custom_bullet|weapon_custom_bullet]]
* [[weapon_custom_projectile|weapon_custom_projectile]]
* [[weapon_custom_beam|weapon_custom_beam]]
* [[weapon_custom_melee|weapon_custom_melee]]

#### Shared Keyvalues:
These keyvalues are shared across all 4 shoot entities. These are for configuring generic settings like damage, accuracy, and cooldowns.

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
_____________________________ | 
**Name**<br><sup>_string_</sup> | Name of the entity (this is what you write in weapon_custom).
**Damage**<br><sup>_float_</sup> | Damage to apply. For projectiles, this applies only when bouncing off an entity.
**Damage Type**<br><sup>_integer_</sup> | Override default damage type.
**Damage Type 2**<br><sup>_integer_</sup> | Additional damage type. Combines with default or overridden type.
**Gib Mode**<br><sup>_integer_</sup> | Choose how the weapon should explode monsters.
**Friendly Fire**<br><sup>_integer_</sup> | Enable this for PvP.
**Shoot Sounds**<br><sup>_List of weapon_custom_sounds_</sup> | Sounds to play when firing, chosen randomly.
**Shoot Animations**<br><sup>_List of integers_</sup> | Animations to play when firing, chosen sequentially.
**Shoot Empty Animation**<br><sup>_integer_</sup> | Animation to play when the last shot in the clip is fired.
**Shoot Empty Sound**<br><sup>_weapon_custom_sound_</sup> | Sound to play when the last shot in the clip is fired.
**Shoot Failure Sounds**<br><sup>_List of weapon_custom_sounds_</sup> | Sounds to play when the fire is aborted (due to enabled flags). Chosen randomly.
**Ammo Cost**<br><sup>_integer_</sup> | Amount of ammo used when a single shot is fired.
**Cooldown**<br><sup>_float_</sup> | Time to wait (seconds) after firing a shot.
**Cooldown On Fail/Empty**<br><sup>_float_</sup> | Time to wait (seconds) after failing to shoot (e.g. out of ammo, in water).
**Accuracy**<br><sup>_float_</sup> | Bullet spread in degrees. 0 = perfect accuracy, 180 = worst possible.
**Accuracy Function**<br><sup>_integer_</sup> | **Gaussian** = Bullets will mostly hit in the center of the accuracy cone.<br>**Uniform** = Any point in the accuracy cone is equally likely (combine with 180 deg accuracy for disco parties).
**Recoil**<br><sup>_2 floats_</sup> | The minimum and maximum amount of vertical recoil. A random value is selected between these 2 values each time you shoot.
**Kickback**<br><sup>_float_</sup> | Push force applied to the player in the opposite direction of where the gun is pointed.
**Knockback**<br><sup>_float_</sup> | Push force applied to monsters when hit.
**Max Range**<br><sup>_float_</sup> | Maximum shoot distance (does not apply to projectiles).
**Heal Mode**<br><sup>_integer_</sup> | Healing action (e.g. medkit fire)
**Heal Targets**<br><sup>_integer_</sup> | Selectively heal based on classification.
**Ricochet Max Angle**<br><sup>_float_</sup> | Maximum angle (degrees) that a shot will ricochet off a wall (only works for beams, currently).
**Muzzle Flash Color**<br><sup>_Color_</sup> | Dynamic light color (0 0 0 = disabled)
**Muzzle Flash Adv.**<br><sup>_3 integers_</sup> | Radius, Life time (seconds*0.1), and rate of decay of the muzzle flash.
**Shell Ejection Type**<br><sup>_integer_</sup> | Type of shell to eject after firing.
**Shell Custom Model**<br><sup>_string_</sup> | Custom shell model.
**Shell Offset**<br><sup>_Vector_</sup> | Position to eject the shell from, relative to the gun position. Coordinates are given as Right, Up, and Forward units.
**Shell Velocity**<br><sup>_Vector_</sup> | Shell ejection direction and speed, relative to the aim vector. Coordinates are given as Right, Up, and Forward units.
**Shell Spread**<br><sup>_float_</sup> | Amount to randomize the shell ejection direction.
**Shell Ejection Delay**<br><sup>_float_</sup> | Time in seconds to delay the shell ejection after firing.
**Shell Ejection Delay Sound**<br><sup>_weapon_custom_sound_</sup> | Sound to play if after the ejection delay has finished (but only if the delay is greater than 0).
**Wind Up Time**<br><sup>_float_</sup> | Time in seconds to wait before firing after the button is pressed.
**Min Responsive Wind Up Time**<br><sup>_float_</sup> | Minimum time to windup if windups can be cancelled.
**Wind Up Action**<br><sup>_integer_</sup> | What to do after the windup has finished.
**Wind Up Ammo Cost**<br><sup>_integer_</sup> | Amount of ammo used for a full windup.
**Wind Up Damage Multiplier**<br><sup>_float_</sup> | Extra damage done if the shot is fired at maximum windup (scales to match however long the windup was held).
**Wind Up Kickback Multiplier**<br><sup>_float_</sup> | Extra kickback force applied if the shot is fired at maximum windup (scales to match however long the windup was held).
**Wind Up Easing**<br><sup>_integer_</sup> | Smoothing function to use for windup (accelerates and decelerates the windup).
**Wind up Sound**<br><sup>_weapon_custom_sound_</sup> | Sound to play during the windup
**Wind Up Pitch Start**<br><sup>_integer_</sup> | Starting pitch for the windup sound.
**Wind Up Pitch End**<br><sup>_integer_</sup> | Ending pitch for the windup sound.
**Wind Up Animation**<br><sup>_integer_</sup> | Animation to play when the windup is started.
**Wind Up Animation Time**<br><sup>_float_</sup> | Time to wait before playing the windup loop animation, if one is set.
**Wind Up Loop Animation**<br><sup>_integer_</sup> | Animation to play after the windup start animation.
**Wind Up Loop Sound**<br><sup>_weapon_custom_sound_</sup> | Sound to play while the windup loop animation is active.
**Wind Up Overcharge Time**<br><sup>_float_</sup> | Time to wait before triggering the overcharge action.
**Wind Up Overcharge Action**<br><sup>_integer_</sup> | What to do when the windup has been held for too long (overcharged).
**Wind Up Overcharge Effect**<br><sup>_weapon_custom_user_effect_</sup> | Effect to trigger when the windup has been overcharged.
**Wind Up Overcharge Animation**<br><sup>_integer_</sup> | Animation to play when the windup has been overcharged.
**Wind Up Overcharge Cooldown**<br><sup>_float_</sup> | Time to wait after the windup has been overcharged.
**Wind Up Move Speed Multiplier**<br><sup>_float_</sup> | Scales player movement speed while the weapon is winding up.
**Wind Up Shoot Move Speed Mult.**<br><sup>_float_</sup> | Scales player movement speed while the weapon is wound up and the player is shooting (e.g. minigun fire makes you stop moving)
**Wind Down Time**<br><sup>_float_</sup> | Time for the weapon to wind down after winding up.
**Wind Down Min Cancel Time**<br><sup>_float_</sup> | Minimum wind down time required before you can try to wind up again.
**Wind Down Animation**<br><sup>_integer_</sup> | Animation to play while the weapon is winding down.
**Wind Down Sound**<br><sup>_weapon_custom_sound_</sup> | Sound to play while the weapon is winding down.
**Toggle Cooldown**<br><sup>_float_</sup> | Time to wait after toggling to this fire mode.

#### Shared Flags:
All Shoot Entities get these flags

\# | Name | Description
:---: | --- | ---
 | ___________________ | 
**1** | Don't Fire On Damage | Abort the attack if shooting would not result in the target being healed.
**2** | Don't Fire On Miss | Abort the attack if shooting would not hit anything.
**4** | No Sound Overlap | Prevents weapon shoot sounds from overlapping by default. For melee weapons, this prevents the swing and hit sounds from playing at the same time.
**8** | Responsive Windup | Allows windups to be cancelled part way through.
**16** | Partial Ammo Shooting | Allows shooting if only a fraction of the required ammo is available (scales back damage accordingly).
**32** | Quake Muzzle Flash | Flashes yellow light at the player's third-person model.
**64** | No Autofire | Holding down the shoot button won't let you shoot continuously.
**128** | No Projectile Orienting | Projectiles won't rotate to face their movement direction.
**256** | Works In Water | Shots can be fired under water.
**512** | No Bubbles In Water | Shooting into water won't spawn bubbles.
**1024** | Detonate Satchels | Any satchels owned by the player will be detonated.
This entity can create a wide variety of explosions and impact effects. All effects are implemented as unreliable temporary entities, so there's no risk of going overboard and crashing the server. Effects can be chained together to create more satisfying blasts.

#### Keyvalues:

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
_____________________________ | 
**Name**<br><sup>_string_</sup> | Name of the entity. Use this for keyvalues of type _weapon_custom_effect_.
**Delay**<br><sup>_float_</sup> | Time before detonation and triggering of the next effect (if one is set).
**Next Effect**<br><sup>_weapon_custom_effect_</sup> | Effect to trigger after the **Delay** of this effect.
**Decal**<br><sup>_integer_</sup> | Decal to apply to the nearest surface. If there are no surfaces within 32 units of the effect, then no decal is applied.
**Sounds**<br><sup>_List of weapon_custom_sounds_</sup> | Sounds to play when this effect is activated. Chosen randomly.
**Blood Stream Power**<br><sup>_integer_</sup> | Speed of the bloodstream. 0 disables the effect. See [TE_BLOODSTREAM](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_BLOODSTREAM) for a demonstration.
**Explosion Style**<br><sup>_integer_</sup> | Style of the sprite-based explosion. Demonstrations:<br>* **Sprite (+ Particles)** = [TE_EXPLOSION](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_EXPLOSION)<br>* **Disk** = [TE_BEAMDISK](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_BEAMDISK)<br>* **Cylinder** = [TE_BEAMCYLINDER](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_BEAMCYLINDER)<br>* **Torus** = [TE_BEAMTORUS](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_BEAMTORUS)
**Explosion Damage Radius**<br><sup>_float_</sup> | Radius in units of the damage sphere. Damage is scaled based on how far away you are from the center of the explosion.
**Explosion Damage**<br><sup>_float_</sup> | Damage inflicted at the center of the explosion sphere.
**Explosion Damage Type**<br><sup>_integer_</sup> | Damage type of the explosion.
**Explosion Damage Type 2**<br><sup>_integer_</sup> | Additional damage type of the explosion. Combines with the first damage type.
**Explosion Damage Gib Mode**<br><sup>_integer_</sup> | Choose how explosions should gib monsters.
**Explosion Offset**<br><sup>_float_</sup> | Offsets the explosion away from the impact surface. This will adjust the sprite so that it doesn't appear to be stuck inside walls and floors. Usually you set this to half the height or width of the sprite.
**Explosion Sprite**<br><sup>_string_</sup> | Sprite used to texture the explosion.
**Explosion Sprite Scale**<br><sup>_float_</sup> | Size of the explosion sprite. Has no effect if **Explosion Style** is not set to **Sprite (+ particles)**
**Explosion Sprite FPS**<br><sup>_float_</sup> | Frame rate of the explosion sprite. Has no effect if **Explosion Style** is not set to **Sprite (+ particles)**
**Explosion Water Sprite**<br><sup>_string_</sup> | Sprite to display when the effect spawns in water (optional).
**Explosion Smoke Sprite**<br><sup>_string_</sup> | Sprite to display using the [TE_SMOKE](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_SMOKE) effect. Plays in addition to the primary explosion sprite.
**Explosion Smoke Scale**<br><sup>_float_</sup> | Size of the explosion smoke sprite.
**Explosion Smoke FPS**<br><sup>_float_</sup> | Frame rate of the explosion smoke sprite.
**Explosion Smoke Delay**<br><sup>_float_</sup> | Time to wait before spawning the smoke effect, after the explosion has started.
**Explosion Beam Radius**<br><sup>_float_</sup> | Radius of the beam for beam-type explosions.
**Explosion Beam Width**<br><sup>_integer_</sup> | Width of the beam for beam-type explosions.
**Explosion Beam Life**<br><sup>_integer_</sup> | Life time of the beam for beam-type explosions.
**Explosion Beam Noise**<br><sup>_integer_</sup> | Distortion of the beam for beam-type explosions.
**Explosion Beam Color**<br><sup>_integer_</sup> | Color and opacity of the beam for beam-type explosions.
**Explosion Beam Sprite Frame**<br><sup>_integer_</sup> | Sprite frame to display as the texture of the beam for beam-type explosions.
**Bubble Count**<br><sup>_integer_</sup> | Amount of bubbles to spawn when under water.
**Bubble Mins**<br><sup>_Vector_</sup> | Minimum coordinates for the box that bubbles spawn from.
**Bubble Maxs**<br><sup>_Vector_</sup> | Maximum coordinates for the box that bubbles spawn from.
**Bubble Delay**<br><sup>_float_</sup> | Time to wait before spawning bubbles, after the explosion has started.
**Bubble Speed**<br><sup>_float_</sup> | Movement speed of the bubbles.
**Bubble Custom Sprite**<br><sup>_string_</sup> | Sprite to display for bubbles (optional).
**Dynamic Light 1 Color**<br><sup>_Color_</sup> | Color of the first dynamic light.
**Dynamic Light 1 Adv.**<br><sup>_3 floats_</sup> | Radius, Life time (seconds*0.1), and rate of decay of the first dynamic light.
**Dynamic Light 2 Color**<br><sup>_Color_</sup> | Color of the second dynamic light.
**Dynamic Light 2 Adv.**<br><sup>_3 floats_</sup> | Radius, Life time (seconds*0.1), and rate of decay of the second dynamic light.
**Gibs**<br><sup>_integer_</sup> | Number of gibs to spawn. Gibs are shot out in the opposite direction of the impact surface.
**Gib Speed**<br><sup>_integer_</sup> | Initial speed of each gib.
**Gib Randomness**<br><sup>_integer_</sup> | Amount to randomize the speed and direction of each gib.
**Gib Model/Sprite**<br><sup>_string_</sup> | Model or sprite to use for gibs. When using a model, a random body is selected for each gib.
**Gib Material**<br><sup>_integer_</sup> | Bounce sounds for the gibs. This works the same as with func_breakable. Choosing **Glass** will cause the models to render at 50% opacity.
**Gib Material**<br><sup>_integer_</sup> | Bounce sounds for the gibs. This works the same as with func_breakable. Glass gibs also cause the models to render at 50% opacity.
**Gib Effects**<br><sup>_integer_</sup> | Adds smoke trails or transparency to gibs.
**Particle Count**<br><sup>_integer_</sup> | Number of sprite-based particles to spawn. Particles are shot out in the opposite direction of the impact surface.
**Particle Sprite**<br><sup>_string_</sup> | Sprite used to display particles.
**Particle Scale**<br><sup>_integer_</sup> | Size of the particles.
**Particle Speed**<br><sup>_integer_</sup> | Initial speed of the particles.
**Tracers**<br><sup>_integer_</sup> | Number of tracers to spawn. Tracers are shot out in the opposite direction of the impact surface. See [TE_STREAK_SPLASH](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_STREAK_SPLASH) for an example.
**Tracer Color**<br><sup>_integer_</sup> | Color of the tracers. This is an index into an [Engine-defined palette](https://github.com/SamVanheer/SC_Angelscript/wiki/Temporary-Entities#engine-pallete-2).
**Tracer Speed**<br><sup>_integer_</sup> | Initial speed of the tracers.
**Tracer Randomness**<br><sup>_float_</sup> | Amount to randomize the speed and direction of each tracer.
**Glow Sprite**<br><sup>_string_</sup> | Sprite to spawn using the [TE_GLOWSPRITE](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_GLOWSPRITE) effect.
**Glow Sprite Scale**<br><sup>_integer_</sup> | Size of the glow sprite (scale = value*0.1).
**Glow Sprite Life**<br><sup>_string_</sup> | Time to wait before the glow sprite fades out (seconds*0.1).
**Glow Sprite Opacity**<br><sup>_integer_</sup> | Initial opacity of the glow sprite.
**Spray Count**<br><sup>_integer_</sup> | Number of spray sprites to spawn. These sprites are shot out in the opposite direction of the impact surface. See [TE_SPRITE_SPRAY](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_SPRITE_SPRAY) for an example.
**Spray Sprite**<br><sup>_string_</sup> | Sprite to display for the spray effect.
**Spray Speed**<br><sup>_integer_</sup> | Initial speed of the sprayed sprites.
**Spray Randomness**<br><sup>_integer_</sup> | Amount to randomize speed and direction of each sprayed sprite.
**Particle Burst Duration**<br><sup>_integer_</sup> | Speed and life time of the particle burst effect (**Quake Particle Burst**).
**Particle Burst Radius**<br><sup>_integer_</sup> | Size of the particle burst effect.
**Particle Burst Color Index**<br><sup>_integer_</sup> | Color of the particle burst effect. This is an index into an [Engine-defined palette](Temporary-Entities#engine-pallete-1).
**Implosion Tracer Count**<br><sup>_integer_</sup> | Number of tracers to spawn for the [TE_IMPOSION](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_IMPLOSION) effect.
**Implosion Radius**<br><sup>_integer_</sup> | Size of the implosion effect.
**Implosion Duration**<br><sup>_integer_</sup> | Speed of the implosion effect. This also affects the length of each tracer.
**Shake Radius**<br><sup>_float_</sup> | Players within this distance will have their screens shaked. 0 disables the effect.
**Shake Amplitude**<br><sup>_float_</sup> | Power of the screen shake effect.
**Shake Frequency**<br><sup>_float_</sup> | Speed of the screen shake effect.
**Shake Duration**<br><sup>_float_</sup> | Duration of the screen shake effect.
**Armor Ricochet Scale**<br><sup>_float_</sup> | Size of the armor ricochet effect.

#### Flags:

\# | Name | Description
:---: | --- | ---
 | ___________________ | 
**1** | Explosion | Enables the explosion effect.
**2** | Armor Ricochet | Spawns a [TE_ARMOR_RICOCHET](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_ARMOR_RICOCHET).
**4** | Sparks | Spawns [TE_SPARKS](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_SPARKS).
**8** | Dynamic Lights | Enables dynamic lights.
**16** | Bubbles Outside Water | Will spawn bubbles even if the effect is not in water.
**32** | Gunshot Ricochet | Applies decals with [TE_GUNSHOTDECAL](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_GUNSHOTDECAL). Note that this effect will not occur if there are no surfaces in range (32 units).
**64** | Quake Explosion | Spawns a [TE_TAREXPLOSION](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_TAREXPLOSION).
**128** | Quake Explosion 2 | Spawns a [TE_EXPLOSION2](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_EXPLOSION2).
**256** | Quake Particle Burst | Spawns a [TE_PARTICLEBURST](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_PARTICLEBURST).
**512** | Quake Lava Splash | Spawns a [TE_LAVASPLASH](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_LAVASPLASH).
**1024** | Quake Teleport | Spawns a [TE_TELEPORT](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_TELEPORT).

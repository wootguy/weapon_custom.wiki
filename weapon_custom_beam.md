Beams are similar to bullets, except that they can bounce off walls and have advanced visual effects.

It might look like this entity has a lot of keyvalues, but many of them are similar or duplicates (since there are 2 beams with 2 alternates that you can customize).

#### Keyvalues:

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
________________________________ | 
**Beam Impact Frequency**<br><sup>_string_</sup> | Delay between impacts when the beam is constant.
**Beam Impact Sprite**<br><sup>_string_</sup> | Sprite to display when the beam hits something that takes damage (monster or breakable entity).
**Beam Impact Sprite Scale**<br><sup>_float_</sup> | Size of the impact sprite.
**Beam Impact Sprite FPS**<br><sup>_float_</sup> | Frame rate of the impact sprite.
**Beam Impact Sprite Color**<br><sup>_Color_</sup> | Color and opacity of the impact sprite.
**Beam Ricochet Limit**<br><sup>_integer_</sup> | Maximum number of ricochets allowed for the beam.
**Beam 1 Type**<br><sup>_integer_</sup> | Visual style of the primary beam.
**Beam 1 Duration**<br><sup>_float_</sup> | Time to display the beam after shooting. If set the 0, the beam is made constant and will stop only after the shoot button is released (or if out of ammo or under water).
**Beam 1 Sprite**<br><sup>_string_</sup> | Sprite used as a texture for the primary beam.
**Beam 1 Color**<br><sup>_Color_</sup> | Color and opacity of the primary beam.
**Beam 1 Width**<br><sup>_integer_</sup> | Size of the primary beam.
**Beam 1 Noise**<br><sup>_integer_</sup> | Distortion of the primary beam.
**Beam 1 Scroll Rate**<br><sup>_integer_</sup> | Texture scroll speed of the primary beam.
**Beam 1 Alt Color**<br><sup>_Color_</sup> | Alternate color for the primary beam.
**Beam 1 Alt Width**<br><sup>_integer_</sup> | Alternate size for the primary beam.
**Beam 1 Alt Noise**<br><sup>_integer_</sup> | Alternate distortion for the primary beam.
**Beam 1 Alt Scroll Rate**<br><sup>_integer_</sup> | Alternate texture scroll speed for the primary beam.
**Beam 1 Alt Interpolation**<br><sup>_integer_</sup> | Choose how to animate the primary beam to and from its alternate settings.
**Beam 1 Alt Interpolation Time**<br><sup>_float_</sup> | The length of the primary beam animation.
**Beam 2 Type**<br><sup>_integer_</sup> | Visual style of the secondary beam.
**Beam 2 Duration**<br><sup>_float_</sup> | Time to display the beam after shooting. If set the 0, the beam is made constant, but only if the primary beam is also constant.
**Beam 2 Sprite**<br><sup>_string_</sup> | Sprite used as a texture for the secondary beam.
**Beam 2 Color**<br><sup>_Color_</sup> | Color and opacity of the secondary beam.
**Beam 2 Width**<br><sup>_integer_</sup> | Size of the secondary beam.
**Beam 2 Noise**<br><sup>_integer_</sup> | Distortion of the secondary beam.
**Beam 2 Scroll Rate**<br><sup>_integer_</sup> | Texture scroll speed of the secondary beam.
**Beam 2 Alt Color**<br><sup>_Color_</sup> | Alternate color for the secondary beam.
**Beam 2 Alt Width**<br><sup>_integer_</sup> | Alternate size for the secondary beam.
**Beam 2 Alt Noise**<br><sup>_integer_</sup> | Alternate distortion for the secondary beam.
**Beam 2 Alt Scroll Rate**<br><sup>_integer_</sup> | Alternate texture scroll speed for the secondary beam.
**Beam 2 Alt Interpolation**<br><sup>_integer_</sup> | Choose how to animate the secondary beam to and from its alternate settings.
**Beam 2 Alt Interpolation Time**<br><sup>_float_</sup> | The length of the secondary beam animation.
**Constant Beam Ammo Cooldown**<br><sup>_float_</sup> | Delay between ammo uses when the beam is constant.
**Constant Beam Sound**<br><sup>_weapon_custom_sound_</sup> | Sound to play (looped) when the beam is constant.
**Constant Beam Sound Delay**<br><sup>_float_</sup> | Delay before playing the constant beam sound.
**Constant Beam End Sound**<br><sup>_float_</sup> | Sound to play when the constant beam has stopped.

See the [[Shoot Entities|Shoot Entities#common-keyvalues]] page for the common keyvalues and flags that this entity uses.
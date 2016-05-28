This entity is similar to ambient_generic, but is a bit simpler and supports pitch variation and sound chaining. 

#### Keyvalues:

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
_____________________________ | 
**Name**<br><sup>_string_</sup> | Name of the entity. Use this for keyvalues that are of type _weapon_custom_sound_.
**Delay**<br><sup>_float_</sup> | Time to wait before playing the sound.
**Sound File**<br><sup>_string_</sup> | Sound file to play.
**Sound Channel**<br><sup>_integer_</sup> | Sound channel to play on. If your sound is being cut off by some other sound (or if you want that to happen), then you'll want to change this. Note that other player sounds share these channels. For instance: **Item** is used for item pickup sounds and **Body** is used for footsteps sounds.
**Play Mode**<br><sup>_integer_</sup> | Use this to force sounds to loop or play once.
**Radius**<br><sup>_integer_</sup> | The same type of radius options used with ambient_generic. There is one new one (**Very Large**) which is used for all of the Half-Life explosions. I'm not sure why this one is missing from ambient_generic.
**Volume**<br><sup>_integer_</sup> | Volume of the sound, given as a whole-number percentage.
**Pitch**<br><sup>_integer_</sup> | Pitch of the sound.
**Pitch Variation**<br><sup>_integer_</sup> | Amount to randomize the pitch (up or down) each time it is played. The range of pitches will be (pitch - variation) to (pitch + variation).
**Next Sound**<br><sup>_weapon_custom_sound_</sup> | Sound to trigger after this one has been triggered. The delay of this sound does not delay the trigger. Unlike other paramters of type _weapon_custom_sound_, this one can not just be a path to a sound file.

#### Flags:

\# | Name | Description
:---: | --- | ---
 | ___________________ | 
**1** | No Underwater Effects | When a weapon_custom_sound is played under water, the volume and pitch are reduced to make it sound somewhat realistic when heard out of water. This flag will disable that.
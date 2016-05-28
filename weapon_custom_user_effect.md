User effects do something to the player that triggered it. It can be used to simulate status effects (e.g. poison), alter weapon appearance, push players around, and more. By using the **Trigger Target** keyvalue, you can create your own user effects with the standard entities (like trigger_changevalue).

#### Keyvalues:

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
_____________________________ | 
**Name**<br><sup>_string_</sup> | Name of the entity. Use this for keyvalues of type weapon_custom_user_effect.
**Delay**<br><sup>_float_</sup> | Delay before activating the effect.
**Next Effect**<br><sup>_float_</sup> | Effect to trigger after the **Delay** of this effect.
**Sounds**<br><sup>_List of weapon_custom_sounds_</sup> | Sounds to play when activating the effect. Chosen randomly.
**Damage**<br><sup>_float_</sup> | Damage to apply to the player.
**Damage Type**<br><sup>_integer_</sup> | Type of damage to apply.
**Damage Type 2**<br><sup>_integer_</sup> | Additional damage type. Combines with the first damage type.
**Damage Gib Mode**<br><sup>_integer_</sup> | Choose how damage should gib the player.
**Primary Fire Mode**<br><sup>_integer_</sup> | Change the primary fire mode of the player's deployed weapon.
**Add Angles**<br><sup>_Vector_</sup> | Rotates the player's view (degrees).
**Add Angle Time**<br><sup>_float_</sup> | Time to animate the rotation of the player's view. Set to 0 for instant rotation.
**Punch Angle**<br><sup>_Vector_</sup> | Rotates the player's screen, but doesn't change where the player is looking. This is what happens when an alien grunt punches you in the face, or when your weapon recoils.
**Push Velocity**<br><sup>_Vector_</sup> | Adds velocity to the player. Coordinates are given as Right, Up, and Forward units, relative to where the player is aiming. The Up axis always points directly above the player.
**Overhead Sprite**<br><sup>_string_</sup> | Sprite to display above the player's head (e.g. "Take Cover!").
**Overhead Sprite Height**<br><sup>_float_</sup> | Height to display the overhead sprite. 0 = player origin.
**Overhead Sprite Time**<br><sup>_float_</sup> | Time to display the overhead sprite.
**Player Animation**<br><sup>_integer_</sup> | Third-person player animation to play.
**Player Animation Speed**<br><sup>_float_</sup> | Frame rate of the player animation.
**Player Animation Start Frame**<br><sup>_float_</sup> | Starting frame for the player animation.
**HUD Text**<br><sup>_string_</sup> | Text to display on the player's HUD. This is not like game_text. It's in the same style as the "Respawing in 3 seconds..." text.
**Fade Mode**<br><sup>_integer_</sup> | Choose a method to fade the player's screen. This works the same as env_fade.
**Fade Color**<br><sup>_Color_</sup> | Color and opacity of the screen fade.
**Fade Hold Time**<br><sup>_float_</sup> | Screen fade hold time.
**Fade Duration**<br><sup>_float_</sup> | Screen fade time.
**Player Sprites Count**<br><sup>_integer_</sup> | Number of sprites to spawn inside the player's collision box. See [TE_PLAYERSPRITES](https://github.com/SamVanheer/SC_Angelscript/wiki/TE_PLAYERSPRITES) for an example.
**Player Sprites Sprite**<br><sup>_integer_</sup> | Sprite to display for the player sprites effect.
**Player Sprites Frequency**<br><sup>_float_</sup> | Repeat delay for the player sprites effect.
**Player Sprites Duration**<br><sup>_float_</sup> | Time before stopping the player sprites effect.
**Glow Duration**<br><sup>_float_</sup> | Time to apply a glow shell effect on the player. If the player is already glowing, the original glow will be restored after this time.
**Glow Thickness**<br><sup>_integer_</sup> | Thickness of the glow effect.
**Glow Color**<br><sup>_Color_</sup> | Color of the glow effect.
**Beam Mode**<br><sup>_integer_</sup> | Creates a beam between attachments on the player's weapon model.
**Beam Type**<br><sup>_integer_</sup> | Style of beam to display.
**Beam Start**<br><sup>_integer_</sup> | Starting bone attachment on the player's weapon model.
**Beam End**<br><sup>_integer_</sup> | Ending bone attachment on the player's weapon model.
**Beam Duration**<br><sup>_float_</sup> | Time to display the beam. If set to 0, the beam will display until the weapon is dropped or holstered.
**Beam Sprite**<br><sup>_float_</sup> | Sprite used to texture the beam.
**Beam Color**<br><sup>_Color_</sup> | Color and opacity of the beam.
**Beam Width**<br><sup>_integer_</sup> | Size of the beam.
**Beam Noise**<br><sup>_integer_</sup> | Distortion of the beam.
**Beam Scroll Rate**<br><sup>_integer_</sup> | Texture scroll speed of the beam.
**Weapon Animation**<br><sup>_integer_</sup> | First-person weapon animation to play.
**Swap Weapon V_Model**<br><sup>_string_</sup> | Replace first-person weapon model with this.
**Swap Weapon P_Model**<br><sup>_string_</sup> | Replace third-person weapon model with this.
**Swap Weapon W_Model**<br><sup>_string_</sup> | Replace weapon item model with this.
**Swap Weapon V_Model Body**<br><sup>_integer_</sup> | Change the body (sub-model) of the first-person weapon model.
**Trigger Target**<br><sup>_string_</sup> | Entity to trigger when this effect is activated. The player is passed as the !activator.
**Trigger State**<br><sup>_integer_</sup> | Trigger mode for the **Trigger Target**.

#### Flags:

\# | Name | Description
:---: | --- | ---
 | ___________________ | 
**1** | User Only Sounds | Only the targeted player can hear the sounds played by this entity.
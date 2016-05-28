The goal of this project is to allow mappers with no scripting experience to make cool new weapons, or just tweak the existing ones. There are 9 entities, 34 flags, and 356 keyvalues to learn, so you may want to start with a tutorial or just experiment with the example map.

## Tutorials:
* [[Editor & Script Setup|Editor & Script Setup]]
* [[Your First Weapon|Your First Weapon]]

<br>
## Entity References:
General:
* [[weapon_custom|weapon_custom]]
* [[weapon_custom_ammo|weapon_custom_ammo]]

Shoot Entities: ([[more info here|Shoot Entities]])
* [[weapon_custom_bullet|weapon_custom_bullet]]
* [[weapon_custom_projectile|weapon_custom_projectile]]
* [[weapon_custom_beam|weapon_custom_beam]]
* [[weapon_custom_melee|weapon_custom_melee]]

Custom effects:
* [[weapon_custom_effect|weapon_custom_effect]]
* [[weapon_custom_user_effect|weapon_custom_user_effect]]
* [[weapon_custom_sound|weapon_custom_sound]]

See the [[Value Types|Value Types]] page for an explanation of each type of keyvalue.

<br>
## Example Map
This map contains 28 weapons for you to experiment with and tweak. Most of the default weapons have been accurately recreated, and the tutorial gun (weapon_best) is also included in case you had trouble getting it to work. Use these as a template for your new weapons.

There is a single button that triggers the spore explode effect. This is just to show you that you can trigger the effect-type entities by themselves, without attaching to any weapon logic.

You will need halflife.wad in your editor's WAD list in order to see the textures. The included lights.rad is a one-liner that you can add onto your own file. You could also just put a bright light entity into the map (it's not like this map was meant to look pretty).

The files are included in the release package, which you [can find here](https://github.com/wootguy/weapon_custom/releases/tag/v1).
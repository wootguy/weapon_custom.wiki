This defines a new ammo entity for you to use with your custom weapons. Similarly to [[weapon_custom|weapon_custom]], this does not spawn anything on its own.

Not only can you create brand new ammo types with this entity, but you can also create alternate versions of existing ammo boxes. For example, you could create an ammo entity that gives you 20 crossbow bolts, or 50 hornets.

#### Keyvalues:

Keyvalue<br><sup>_Value Type_</sup> | Description
--- | ---
_____________________________ | 
**Name**<br><sup>_string_</sup> | Name of the entity (not the name of the ammo).
**Ammo Class**<br><sup>_string_</sup> | Class name of the ammo (use this when placing ammo in the map or cfg).
**Ammo Type**<br><sup>_integer_</sup> | Choose a default ammo type or set to **Custom** to create your own.
**Custom Ammo Type**<br><sup>_string_</sup> | If **Ammo Type** is set to **Custom**, then this is what you want your custom ammo type to be called. This is also what you write in the Ammo Type keyvalues for weapon_custom.
**Give Ammo**<br><sup>_integer_</sup> | Amount of ammo to give the player on pickup.
**Max Ammo**<br><sup>_integer_</sup> | Maximum amount of ammo the player is allowed to carry. This might not work properly with the default ammo types.
**Model**<br><sup>_string_</sup> | Default model for the ammo item when placed in the world.
**Pickup Sound**<br><sup>_weapon_custom_sound_</sup> | Sound played when picking up the ammo item.
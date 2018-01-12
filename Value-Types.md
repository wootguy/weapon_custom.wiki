This page describes what you're expected to write for each type of keyvalue.

## Basic Value Types:
* **integer**
  * A whole number (like 0 or 1). If you write a decimal value here (1.5), it will be truncated (1.5 -> 1).
* **float**
  * A decimal number. Anything goes.
* **string**
  * Plain text.
* **Vector**
  * 3 float values, separated by spaces (0.5 1.3 124)

## Entity Reference Types:
* **weapon_custom_effect**
  * The **Name** of a [[weapon_custom_effect|weapon_custom_effect]] entity.
* **weapon_custom_user_effect**
  * The **Name** of a [[weapon_custom_user_effect|weapon_custom_user_effect]] entity.
* **weapon_custom_sound**
  * The **Name** of a [[weapon_custom_sound|weapon_custom_sound]] entity **OR** the path to a sound file. Only use a weapon_custom_sound entity name if you need to configure the sound.

## Type Modifiers:
* **X floats/integers**
  * Two or more basic values separated by spaces. For example, valid input for "_2 integers_" would be "**128 32**". If you see "_3 floats_", that's essentially the same thing as "_Vector_", and I just wrote it that way to be confusing.
* **List of ______s**
  * One or more values separated by semicolons ( **;** ). For example, valid input for "_List of weapon_custom_sounds_" would be:<br>"**my_custom_sound1;my_custom_sound2;weapons/cbar_hit1.wav**".<br>Make sure to **not** end the list with a semicolon, or else the script will assume there is another value there and set it to 0 or an empty string.
In this tutorial, you'll learn the basics of weapon_custom and create a simple weapon that shoots bullets.

## The First Step

Everything begins with the [[weapon_custom|weapon_custom]] entity. With this, you define a new weapon entity that you can then place somewhere in your map (or map.cfg, or a game_player_equip). It doesn't spawn or do anything on it's own, so it's more like a list of settings than an actual weapon.

Start off by creating a new [[weapon_custom|weapon_custom]] entity in your map. Most of the keyvalues in this entity have default values, so you only have to fill out the **Weapon Class** keyvalue for your weapon to be usable. Fill that out now. I called mine "weapon_best".

Next, create a new entity with the class name of "weapon_best" (or whatever you called your weapon). It will show up as a purple cube in hammer, but this will spawn your custom weapon in the game. Alternatively, you can create a mapname.cfg file and list your new weapon in there.

Now compile and run your map. If you placed your weapon as an entity, you should see the Half-Life MP5 on the ground. That's the default model for custom weapons. Go and pick up your weapon. You should see some confusing graphics in your 4th weapon slot.

![HUD error](https://github.com/wootguy/weapon_custom/blob/master/docs/hud_error.jpg)

This means that the HUD file for the weapon is missing. I don't want to bother creating brand new sprites for this weapon, so let's just copy the MP5 HUD file instead. First, make a new folder in "svencoop_addon/sprites" called "weapon_custom". Then, copy "svencoop/sprites/hl_weapons/weapon_hlmp5.txt" into this new folder, but rename it to "weapon_best.txt". Finally, restart your map.

![HUD OK](https://github.com/wootguy/weapon_custom/blob/master/docs/hud_ok.jpg)

Much better. Now, how did the weapon know to use that text file?

If you look at your weapon_custom entity, you will see a keyvalue labelled **HUD Sprite Info Folder**. This is the folder under "sprites" where the weapon will look for a HUD file. If it finds a .txt file with the same name as the weapon's class name, it will load that for the weapon's HUD. You can change the HUD folder to whatever you want, just remember to also move the HUD file.

## Make It Shoot

Now that the HUD problem is solved, we need to define what this weapon can do. Right now, literally nothing happens when you press any of the attack buttons. This is because we haven't hooked up any [[shoot entities|Shoot Entities]] to this weapon. We need at least one of those to have any fun.

To keep things simple, we'll use [[weapon_custom_bullet|weapon_custom_bullet]] as this weapon's primary fire. Create one and give it a name. I've called mine "best_primary". Next, copy this name into the **Primary Fire** keyvalue of your weapon custom entity. 

We're going to need some targets to shoot at, too. Go ahead and place a scientist somewhere in your map. A func_breakable or two would be nice as well. After you've done that, compile and test.

...

It's not much to get excited about. There's no shoot sound, the animation is wrong, and I don't think this guy knows how to hold a rifle:

![Bad gun hold](https://github.com/wootguy/weapon_custom/blob/master/docs/bad_gun_hold.jpg)

Did you try shooting the scientist? I didn't see any blood for all the pain he appeared to be in. This gun might as well be shooting candy <sub>(tutorial on that later)</sub>.

We've got a lot of problems here, so let's start from the top:

#### 1. No sounds
This one should be pretty straight-forward. We just need to fill out the **Shoot Sounds** keyvalue on our weapon_custom_bullet entity. If you look at the [[entity reference|Shoot Entities#shared-keyvalues]] for this keyvalue, you'll see that the value type is _List of weapon_custom_sounds_. If you then look at the [[Value Types|Value Types]] page, you'll see that this is an [[Entity Reference|Value-Types#entity-reference-types]] type, combined with the "**List of ______s**" [[Type Modifier|Value-Types#type-modifiers]]. Maybe this was a bit too much information, but now you know where to look if you forget how this type of keyvalue works. 

Anyway, let's keep it simple and write in a list of sound files instead of creating a bunch of weapon_custom_sound entities for this. I'll be writing this into my **Shoot Sounds** keyvalue:<br>
"**tfc/weapons/spike1.wav;tfc/weapons/spike2.wav**"

#### 2. The wrong animation is playing

It looks like the idle animation is playing when we shoot a bullet. Let's open up the model in [Solokiller's wonderful Model Viewer](http://forums.svencoop.com/showthread.php/43768-Half-Life-Model-Viewer-2-0-Beta?p=519362&viewfull=1#post519362) to see what we're dealing with. The file we want to open is "svencoop/models/hl/v_9mmar.mdl". Once opened, click on the "Sequences" tab and take a look at list of animations.

![MDL viewer](https://github.com/wootguy/weapon_custom/blob/master/docs/mdl_viewer.jpg)

What we're looking for is the "Sequence Number" of the shooting animation. As you can see, there are 3 shoot animations (shoot_1, shoot_2, and shoot_3). Make a list of each of these animation indexes and write that into the **Shoot Animations** keyvalue in your weapon_custom_bullet entity. In this case, the value should be:<br>
"**5;6;7**"

#### 3. Gordon thinks he's holding a pistol

This happens because the player model is set to use the wrong reference animations. All you have to do is find the **Player Animations** keyvalue on your weapon_custom entity and set it to the proper value. Since we're using the MP5 model, the **MP5** value would be appropriate here.

#### 4. No damage is dealt

What good is a weapon that doesn't deal any damage? Find the **Damage** keyvalue on your weapon_custom_bullet and crank it up to 99. While you're at it, set **Kickback** to "100", and **Cooldown** to "0.05". That should solve our power problem. 

...and with that, it's time to compile and test again.

![better gun](https://github.com/wootguy/weapon_custom/blob/master/docs/good_gun.jpg)

Now it feels like a real gun, and also kind of like a fire hose.

## What's next?

You probably noticed that our gun doesn't have an ammo counter. In fact, it doesn't use any ammo at all. That isn't necessarily a bad thing, but if you want this gun to be realistic, you can specify an ammo type for the **Primary Ammo Type** keyvalue in your weapon_custom entity. If you don't know what to write here, here's a list of all the possible ammo types:

* 357
* 556
* M40A1
* 9mm
* ARGrenades
* Buckshot
* Bolts
* Hand Grenade
* Hornets
* Health
* Rockets
* Satchel Charge
* Shock Charges
* Snarks
* SporeClip
* Trip Mine
* Uranium

You may also want to set a **Clip Size** or else your gun won't ever need to reload. 

Speaking of reloading, you'll need to set up the following keyvalues or else you'll have the same problems we had with shooting:
* **Reload Sound**
* **Reload Animation**
* **Reload Time**

<br>
### _~ Congratulations, you've made your first custom weapon. ~_
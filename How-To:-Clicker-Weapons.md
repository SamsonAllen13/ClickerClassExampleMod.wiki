This page walks you through the process of creating a clicker weapon.

**DISCLAIMER #1: This page takes for granted that you know how to mod items into the game, for the basics, read [this tml guide](https://github.com/tModLoader/tModLoader/wiki/Basic-Item).**

**DISCLAIMER #2: This page takes for granted that you followed the first steps to add mod compatibility to your mod, read [this](https://github.com/SamsonAllen13/ClickerClassExampleMod/wiki#first-steps).**

### Step By Step
#### Step 1:
Create a file and a `ModItem` class in it.

#### Step 2:
Override `SetStaticDefaults` in it and use the `RegisterClickerWeapon` method:
```cs
public override void SetStaticDefaults()
{
	//You NEED to call this in SetStaticDefaults to make it count as a clicker weapon. also sets the default tooltip
	ClickerCompat.RegisterClickerWeapon(this);

	DisplayName.SetDefault("Example Clicker");
}
```
What this does is make the game know it belongs to the clicker class archetype, and is also a clicker weapon. Without it, it won't behave like a clicker weapon (impacts too many things to list).

#### Step 3:
Override `SetDefaults` in it and use the `SetClickerWeaponDefaults` method:
```cs
public override void SetDefaults()
{
	//This call is mandatory as it sets common stats like useStyle which is shared between all clickers
	ClickerCompat.SetClickerWeaponDefaults(item);

	//Other item stats assigned here
}
```
What this does is make the weapon actually behave like all other clicker weapons (same use style, same animation time etc.), and most importantly, makes it spawn the regular "damaging" clicker projectile responsible for damage. You should usually follow this up with assigning width, height, damage, knockback etc. yourself.

#### Step 4:
To make the clicker weapon unique, you can modify certain stats in `SetDefaults` aswell, a full list can be found in the `ClickerCompat` class in the `Item Calls` region.
Example: `ClickerCompat.SetRadius(item, 0.3f);` will give the clicker a default radius of 30 pixels (in addition to the default 100 pixel radius the player has)

***

### Caveats
As of Version 1.2, adding custom "do x after y clicks" effects isn't possible. It also isn't possible to override the `Shoot` hook to make custom stuff happen when the clicker is clicked due to the way Clicker Class deals with the clicker weapons (and tml ordering of methods). Both of these things will be adressed in the future
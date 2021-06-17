Here are all currently available and newly added calls

Technical breakdown/listing can be found on the [main mod's repo](https://github.com/SamsonAllen13/ClickerClass/blob/master/ClickerModCalls.cs).

Any changes to existing calls will be documented here.

Documentation and call wrappers [here](https://github.com/SamsonAllen13/ClickerClassExampleMod/blob/master/ClickerCompat.cs) (possibly indated, navigate to branches, swap to tags, and pick the latest version if you need to)

## Version 1.2.6:
[Updated ClickerCompat](https://github.com/SamsonAllen13/ClickerClassExampleMod/blob/v1.2.6/ClickerCompat.cs):
* Fixes
    * Fixed some outdated calls not being handled properly

* Additions/Changes
    * `GetAccessory/SetAccessory` now accepts "GoldenTicket" and "PortableParticleAccelerator"
    * Added `SetDisplayMoneyGenerated`

## Version 1.2.4:
[Updated ClickerCompat](https://github.com/SamsonAllen13/ClickerClassExampleMod/blob/v1.2.4/ClickerCompat.cs):
* Fixes
    * Fixed several SetPlayerStat stat limits: `clickerCrit`, `clickerDamage`, `clickerBonus`, `clickerBonusPercent` and `clickerRadius`

* Additions/Changes
    * `RegisterClickEffect` accepts null for display name and description, useful if you wish to also use .lang for your mod
    * `GetClickEffectAsDict` changed `"InternalName"` representation, added `"Mod"` and `"UniqueName"` keys


## Version 1.2.2:
[Updated ClickerCompat](https://github.com/SamsonAllen13/ClickerClassExampleMod/blob/v1.2.2/ClickerCompat.cs):
* Fixes
    * Fixed `GetPlayerStat->clickAmountTotal` call not working at all, now also requires an effect name as a parameter

* Removals/Changes
     * *Reminder that all of these are still backwards compatible, you don't HAVE to update your mod immediately*
     * `SetAmount` is deleted
     * `SetEffect` is obsolete
     * `GetAccessory/SetAccessory`->`ChocolateChip/StickyKeychain` is obsolete

* Additions/Changes
     * Added `borderTexture` parameter for `RegisterClickerWeapon`
     * Added `GetPathToBorderTexture`
     * Added `RegisterClickEffect`, `IsClickEffect`, `AddEffect`, `GetAllEffectNames`, `GetClickEffectAsDict`, `EnableClickEffect` and `HasClickEffect`
     * Added `GetPlayerStat`->`clickerPerSecond`

Updated ClickerClassExampleMod:
* Added an advanced clicker weapon, with a custom outline, adding a custom effect which uses a custom clicker projectile
    * Revisit the weapon clicker guide on the wiki for updated instructions


## Version 1.2.1:
[Updated ClickerCompat](https://github.com/SamsonAllen13/ClickerClassExampleMod/blob/v1.2.1/ClickerCompat.cs)
- Fixed `ClickerCompat.GetClickAmount()` and `ClickerCompat.GetClickerAmountTotal()` returning float instead of int (**API Breaking**, update your mod if you were using that previously)

- Added Get and Set calls for accessory effects, and Get calls for armor sets:

    **GetArmorSet** options: Motherboard, Overclock, Precursor, Mice

    **GetAccesory** options: ChocolateChip, EnchantedLED, HandCream, StickyKeychain, GlassOfMilk, Cookie, ClickingGlove, AncientClickingGlove, RegalClickingGlove

    **SetAccessory** options: ChocolateChip, EnchantedLED, EnchantedLED2, HandCream, StickyKeychain, GlassOfMilk, Cookie, Cookie2, ClickingGlove, AncientClickingGlove, RegalClickingGlove


## Version 1.2:
[Initial release calls](https://github.com/SamsonAllen13/ClickerClassExampleMod/blob/v1.2/ClickerCompat.cs)

## Versions before 1.2:
No calls 

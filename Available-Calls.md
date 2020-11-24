Here are all currently available and newly added calls

Technical breakdown/listing can be found on the [main mod's repo](https://github.com/SamsonAllen13/ClickerClass/blob/master/ClickerModCalls.cs).

Any changes to existing calls will be documented here.

Documentation and call wrappers [here](https://github.com/SamsonAllen13/ClickerClassExampleMod/blob/master/ClickerCompat.cs)

## Version 1.2.1:
- Fixed `ClickerCompat.GetClickAmount()` and `ClickerCompat.GetClickerAmountTotal()` returning float instead of int (**API Breaking**, update your mod if you were using that previously)

- Added Get and Set calls for accessory effects, and Get calls for armor sets:

    **GetArmorSet** options: Motherboard, Overclock, Precursor, Mice

    **GetAccesory** options: ChocolateChip, EnchantedLED, HandCream, StickyKeychain, GlassOfMilk, Cookie, ClickingGlove, AncientClickingGlove, RegalClickingGlove

    **SetAccessory** options: ChocolateChip, EnchantedLED, EnchantedLED2, HandCream, StickyKeychain, GlassOfMilk, Cookie, Cookie2, ClickingGlove, AncientClickingGlove, RegalClickingGlove


## Version 1.2:
Initial release calls

## Versions before 1.2:
No calls 

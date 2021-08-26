## How do we interpret the colors and map icons of the items?

The color order is: Brown > Red > Orange > Yellow > Green > Blue > Purple > Cyan > Pink > White

Basically it goes from darkest to lightest, but the easiest way to remember it is to just follow the the rainbow.  Red through Purple are in the same order as in the rainbow.  Then you just need to know that brown is below red, and above purple are cyan, pink, and white.  

The minimap icons are as follows:

* ##### Diamond ---- All T1 drops
* ##### Hexagon ---- Currency, Splinters
* ##### Pentagon --- League Items, Maps, Scarabs
* ##### Star ------- T2 & T3 Uniques
* ##### Cross ------ All other Uniques
* ##### Kite ------- Veiled, Enchanted, Synthesized, Fractured, Influenced items
* ##### Square ----- Prophecies, Cards, Oils, Essences, Fossils, Incubators, etc.
* ##### Triangle --- Rare Gear, Rare Jewels
* ##### Circle ----- Gems, Flasks
* ##### Rain ------- Use this for user overrides (crafting, recepies, etc)

Aside from Diamond and Rain, more sides = more important, but color's still more important than the icon. (An item with a Green Circle is worth more than one with a Red Pentagon, etc.)

## How do we interpret the filter file names?

Here's the legend:

3.15-A-B-C-D-E-F-GG-HH

A - League: 0 = Standard SC, 1 = league SC
B - Filter strictness: 1-9 mean 1-9, 0 means 10.
C - Show grey items: 1 = True, 0 = False
D - Show Normal/Magic 6S items: 1 = True, 0 = False
E - Show Normal/Magic 5S items: 1 = True, 0 = False
F - Add +4 to all tiers: 1 = True, 0 = False
GG - Non-influenced/synthesized/etc Rare ilvl cutoff
HH - Unique item breakpoint

So, for example, a filter named: 3.15-1-8-1-0-0-0-76-10

... would be for 3.15, league, shows items down to Tier 8, shows grey items, does not show 5S or 6S normal/magic items, does not add 4+ tiers, the cutoff for non-special rares is ilvl 76, and the Unique item breakpoint is 10c.

## Why am I naming my filter files so strangely?

Two reasons:

1. Naming the file based on its settings means the file name doesn't change when you update the filter with new pricing.  The next time you open the game you don't need to select a new filter in the options menu, it just loads automatically.  If PoE's already running you only need to click the refresh button in the options tab, not find and select a completely new filter.

2. Once you know the naming convention you can swap between filters quickly without trying to remember what the differences are between filters.  You'll know exactly just by looking at the file name.
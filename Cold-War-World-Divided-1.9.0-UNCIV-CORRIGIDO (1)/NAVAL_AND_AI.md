# Cold War: World Divided — Naval & AI Expansion (0.4.0)

## Naval order of battle

The mod now includes Cold War carrier aviation, battleships, missile cruisers, destroyers, frigates, corvettes, missile boats, attack submarines (SS/SSK/SSN), ballistic-missile submarines (SSBN), amphibious assault ships, landing ships, mine-countermeasure ships, and fleet support vessels.

Named entries use historically documented ship classes and representative hull names in their Civilopedia descriptions. A class entry represents the class/platform, not every hull as a separate production button. Prototypes and post-1991 commissions are not silently treated as operational Cold War ships; the late-period Kuznetsov entry is explicitly noted.

### Important platforms represented
- United States: Essex, Midway, Forrestal, Kitty Hawk and Nimitz carriers; Iowa battleships; Ticonderoga, Spruance, Perry, Los Angeles, Sturgeon, Ohio and Benjamin Franklin classes.
- Soviet Union: Kiev, Moskva, Kirov, Slava, Sovremenny, Udaloy, Krivak, Akula, Victor III, Delta III, Typhoon, Foxtrot and Kilo classes.
- United Kingdom: Audacious, Centaur, Invincible, County, Type 42, Leander, Type 22, Trafalgar, Resolution and Oberon classes.
- France: Clemenceau, Suffren, Georges Leygues, Rubis and Redoutable classes.
- Other operators/builders: Japan, West Germany, Italy, Spain, Netherlands, China, India, Brazil, Sweden and Israel.

## AI and diplomacy

`Personalities.json` adds strategic profiles and AI decision weights for carrier groups, surface combatants, submarines, armor and aircraft. Each civilization in `Nations.json` is assigned a profile. Leader dialogue has been expanded for neutral contact, trade, threats, war, defeat and friendship.

**Engine limitation:** this is an extension mod, not a fork of the Unciv engine. It cannot add new diplomacy buttons or fully scripted diplomatic decision trees. It cannot make the AI autonomously schedule RIMPAC/Zapad-style exercises as a new action. Those exercises are represented as national projects/wonders; the new personalities guide build priorities using supported mod data. The Unciv documentation currently describes personality behavior fields such as War/Aggressive/Diplomacy as work in progress and warns they may make mods unplayable, so this release deliberately avoids those WIP fields.

## Visuals

No external sprites have been bundled in this release. Naval units use existing Unciv water-unit visuals until original or license-compatible class sprites are prepared.

## Validation status

All JSON files parse, and internal references to the mod's nations, resources, technologies (where reused), and unit names are checked for consistency. This is not a substitute for loading the mod in the current Unciv desktop/mobile app and running its Ruleset checker; balance and AI behavior require in-game tests.

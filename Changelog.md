# 1.1.0
## New Features
* Added support for conditions
* Added support for buffer hp

## Bugfixes
* Capping out corruption at 5, since it's the maximum a player can reach anyway
* Fixed typography where it was inconsistent (mainly headlines)
* Made readonly fields bold, so it's easier to see


# 1.0.3
## New Features
* Added Bonus Fields for max Coups and max Ideas

## Bugfixes
* Changes to Blessings and Corruption
  * Blessings and Corruption are now numeric field
  * Blessings can be any number between 0 and 5
  * The maximum amount of Blessings is reduced by the number of corruption
  * Gaining a Blessing reduces the amount of Rage now and vice versa
* Ambition is no longer reducing Rage and vice versa
* Imperviousness is now correctly added to the maximum HP
* Reflexes is now correctly added to the Initiative
* All Damage Types are now set to 0 initially by a sheet worker script
  * `Note that this will override currently set damage types. Unfortunately I can't automatically detect whether it's the initial Setting or set by the player.`

# 1.0.2
## Bugfixes
* Fixed the skill calculation of Hexenkunst

# 1.0.1
## New Features
* Added mechanic - Ambition and Rage
* Added skill - Hexenkunst

## Changed Features
* Difficulty is now a bit smarter
  * Piling up Malusschaden and additional Malus does not go below -5
  * Roll query now enumerated between -5 and +5 with the default being 0

# 1.0
## New Features
* Bonus HP are now available as extra field, but currently not automatically calculated
* Healing Factor markers are added to the combat tab

## Changed Features
* Hit points and initiative sections have been moved to the combat tab

## Bugfixes
* Hunter Powers are now correctly stored and not mirrored anymore
* Coups are now calculated from athletics [Ath] rather than power [Kkr]

## For Techies
* Build system now runs with pug.js as templating engine

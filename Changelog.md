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

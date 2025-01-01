## Release Notes – 12.2.3
Version 12.2.3 has been released effective 2024/12/31. This is a minor feature and bugfix release. The updates include:

* Improvements
   * Added Adventuring Equipment compendium from ACKS II
   * Added Clothing compendium pack from ACKS II
   * Minor UI updates
* Bugfixes
   * Fix drag & drop between actors
   * Change background of sheets tab to a solid color to fix obscure issue
   * Increased width of monster sheet
   * Better default values for some character data

## Release Notes – 12.2.2
Version 12.2.2 has been released effective 2024/12/25. This is a minor bugfix release.

The updates include:

* Fix regression and re-enable the attribute-generation roll dialog for new characters/monsters.

## Release Notes – 12.2.1
Version 12.2.1 has been released effective 2024/12/23, including bugfixes and usability enhancements suggested by the community.

This is a minor update and bugfix release - all notes from 12.2.0 are still valid.

The updates include:
* Fix for "Pay wages" button activation.
* Added user-configurable shortcut key for rolls (default is shift-click).
* Added ability to perform a Base Healing Rate (BHR) roll from character sheet.
* Revised character sheet layout to group the health and hit-point related together, and move the AC display underneath HP.
* Setting reasonable default stat values
* Fix to prevent Henchman from being assigned to itself.
* Remove incorrect tooltips
* Fix several item weights across various compendium entries.
* Added full integrated Polyglot support for the newly revised Language support recently added to the VTT (restored what used to work).

## Release Notes – 12.2.0

### New Features in 12.2.0
* ACKS II Character Sheet Updates
   * Many visual enhancements to the actor sheet
   * Favorites items
   * Proper saves name
   * Better organization of fields for efficient access
* ACKS II Hireling & Henchmen Support
   * New character sheet tab
   * Set this using the Tweaks menu
* ACKS II Coins and Money
   * Can track individual counts of each type of coin (cp, sp, gp, etc.)
   * Coins carried are tracked separately from coins in the bank
   * Allows adding user-defined money types
* ACKS II Languages
   * Added all languages from ACKS II Revised Rulebook
   * Languages are now separate Items to add to the character sheet
   * New Language compendium (in ACKS II Revised Rulebook / Setting)
* Active Effects
   * Added new character sheet tab for Active Effects.

### Improvements and Updates
* Compendium Organization
   * Sections reorganized to match ACKS II Rulebook structure
   * Most sections are still original content, not yet ACKS II
* Combat Tracker
   * Improved the initiative-order sorting for combat tracker
* Weight and Encumbrance
   * Now calculated in Stone and Item.
   * Converted all weights to stones.
   * Modified the weight tracking for consumables like arrows, spikes, torches.

### Data that is Automatically Migrated
This information will be automatically updated as part of the update.
* Character statistics
* Saving throws
* Weights
* Encumbrance
* Movement Rates

### Manual Updates – Things you need to do
After the upgrade, you will need to check and update the following.
* Languages – check if migrated
* Gold / Money
* Encumbrance
* Movement Rates – you may need to manually set if it’s not based on encumbrance.

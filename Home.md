# Adventurer Conqueror King System Imperial Imprint (ACKS II) for Foundry VTT

Welcome to the ACKS II core game system module for Foundry VTT! This game system provides character sheet and game system support for ACKS II.

This game system has essential rules mechanics and character sheets to make the judge's job easier for running ACKS games on the Foundry VTT. Also included is a world map of the Auran Empire (the default setting of ACKS). A number of compendiums with Monsters, Items, Spells, Proficiencies, Abilities and more are available either as part of the core game system module or as separate modules.

Below is a writeup for the release notes for the recent releases. You can also view the full list of releases on GitHub at this link: [https://github.com/AutarchLLC/foundryvtt-acks-core/releases](https://github.com/AutarchLLC/foundryvtt-acks-core/releases)

# ACKS II VTT Release Notes – version 12.2.2
Version 12.2.2 has been released effective 2024/12/25. This is a minor bugfix release.

The updates include:
* Fix regression and re-enable the attribute-generation roll dialog for new characters/monsters.

# ACKS II VTT Release Notes – version 12.2.1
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

# ACKS II VTT Release Notes – version 12.2.0

## Backup Before Updating!

Back up every ACKS game world before upgrading to the latest ACKS system. The update will change character sheets and items, so please make a backup before upgrading.

You will find backup instructions below. See section “Overview of Backup Process”.

## New Features in 12.2.0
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

## Improvements and Updates
* Compendium Organization
   * Sections reorganized to match ACKS II Rulebook structure
   * Most sections are still original content, not yet ACKS II
* Combat Tracker
   * Improved the initiative-order sorting for combat tracker
* Weight and Encumbrance
   * Now calculated in Stone and Item.
   * Converted all weights to stones.
   * Modified the weight tracking for consumables like arrows, spikes, torches.

## Data that is Automatically Migrated
This information will be automatically updated as part of the update.
* Character statistics
* Saving throws
* Weights
* Encumbrance
* Movement Rates

## Manual Updates – Things you need to do
After the upgrade, you will need to check and update the following.
* Languages – check if migrated
* Gold / Money
* Encumbrance
* Movement Rates – you may need to manually set if it’s not based on encumbrance.

## Overview of Backup Process

Back up your game world before updating the ACKS game system.
1. Shut down your game world
2. Back up your game world (any and all current worlds in use).
3. Update the server to the latest release.
4. Start your game world
5. Log in to the game world
6. Check that everything looks good
7. Manually update each character as per instructions.

### How to Perform a Backup
This section describes how to back up your existing game world. The instructions vary depending on whether you are running your own self-hosted copy of Foundry, or using a hosting provider like The Forge that has their own management interface.

**Self-Hosting Foundry VTT:** If you're running a standard installation of Foundry, either locally or hosted in the cloud, visit the Foundry VTT's documentation for "Backups and Snapshots", specifically the section for Creating a Package Backup at [https://foundryvtt.com/article/backups/](https://foundryvtt.com/article/backups/). 

**Forge Hosting Service:** If you're using the Forge hosting service, visit "How to Export Worlds and Compendium Modules from The Forge" at [https://forums.forge-vtt.com/t/how-to-export-worlds-and-compendium-modules-from-the-forge/5518](https://forums.forge-vtt.com/t/how-to-export-worlds-and-compendium-modules-from-the-forge/5518).

## Overview

In the Foundry Virtual Tabletop, a player character (and non-player characters) are called "Actors". This can be confusing because the Actor corresponds to your character sheet.

Note that FoundryVTT has a good tutorial on the general process of creating an actor, but it will not include any ACKS II system-specific customizations. See the FoundryVTT site at [https://foundryvtt.com/article/actors/](https://foundryvtt.com/article/actors/)

Notes about Actors:
* Actors in Foundry can be viewed, created, and managed in the Actors Directory sidebar.
* Like the Scenes, Items, and Journal Entries directories, this directory can contain folders to organize your world's actors.
* Only a Gamemaster or Assistant-level user can change or move folders.
* Any players with at least _Limited_ permissions on an actor can see the actor and the folder(s) containing it in the Directory.

## Creating a New Blank Character in Foundry VTT

To create a new player character or non-player character, you will create a new Actor as follows:

1. Login to Foundry VTT.
1. Navigate to the **Actors sidebar** tab by clicking the Actors icon, and click **Create Actor**.
1. This will display an initial dialog box that allows you to choose what kind of Actor you're creating.
   1. Enter a **Name** for the actor. If you leave the name blank, it will be given the name "New Actor (number)" where the number increments each time you create an actor.
   1. Choose the **Type** of actor to create, a Player Character / NPC, or a Monster.
   1. _(Optional)_ Choose a **Folder** to store the new actor. This option **will not appear** if there are no folders yet (use Create Folder to make one).
   1. Click the button **Create New Actor** to save the new actor, or select Close to cancel this action.
1. FoundryVTT will add your actor to the directory sidebar.
1. FoundryVTT will open the actor's character sheet for you to fill out.

_Congratulations!_ You now have a new, empty character sheet ready to fill out. You can continue with the steps **below**.
The other pages of this Wiki provide more detailed guidance for each individual tab.

Once you are done editing your actor you can close the character sheet window. The changes are automatically saved.

## Entering Your Character's Information

### Provide Basic Details

1. Enter or edit the information for Character Name, Alignment, Age, Fate Pts, Title, Class, Level, Experience, and Next Level.

### Generate Attributes

1. Open the newly created actor’s character sheet
1. Click the “Generate Scores” button (a dice icon) on the upper left of character sheet, just below the character image icon.
1. The Character Generator scree should pop up, with sections for attributes, computed values of sum/avg/standard deviation, and gold
1. Click the dice icon next to Strength to roll 3d6 and assign this value to the input section to the right of Strength
1. Click the same button next to each of the attributes
1. You can manually enter different values for each of the attributes in the input sections
1. Click the dice icon next to Gold to roll 3d6 x 10 for starting gold, and confirm the value is correct
1. Click the “Save Changes” button, and confirm that the values for all attributes are now entered on the left side of the character sheet
1. Confirm the values of the attribute bonuses, which are displayed in the circles in the upper right of each attribute value (for reference, 18 = bonus of 3, 16 – 17 = bonus of 2, 13 – 15 = bonus of 1, 9 – 12 = bonus of 0, 6 – 8 = bonus of -1, 4 – 5 = bonus of -2, 1 – 3 = bonus of -3)

### Tweaks - Additional Settings
These settings are more internal and modify how the game works. They are active at all times but not displayed directly on the character sheet.

1. From the character sheet, click the “</> Tweaks” button on the top of the window.
1. Make changes to each field in the Tweaks window, and click Save Changes at the bottom.
1. When changing fields like Initiative Bonus, this is reflected on the character sheet by the value increasing or decreasing by the amount entered in the Tweaks window.
1. Making similar changes to melee, missile, saving throws, and other rolls will include these new bonuses when rolls are made.
1. Checkboxes - these are on/off settings to enable functionality.
   1. **Spellcaster:** If the character is a spellcaster, indicate this by setting the Spellcaster checkbox to display the character sheet's Spells tab.  
   If _spellcaster_ is not set, the spells tab will not be displayed (even though you may still add spells to the character).  
   The default setting is **Off**.
   1. **Hireling:** If the character is a hireling, indicate this by setting the Hireling checkbox. Different fields will be displayed for Wage, Morale, Loyalty, and Category.  
   If hireling is not set, you will not be able to assign the character as a hireling of someone else.  
   The default setting is **Off**.
      1. Enter data into these fields. You can make test rolls for Morale and Loyalty to ensure that the correct results appear in the chat window for these rolls, taking into account the values of Morale and Loyalty.
   1. **Calculate Movement**: This setting controls whether the game system will auto-calculate your character's movement (speed) based on encumbrance (weight carried). Turn this setting Off to be able to manually enter custom movement rates.  
   The movement rates are dynamically calculated as the character's inventory changes.  
   The default setting is **On**. This enables calculation.

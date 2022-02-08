## Upcoming Features
Features that have been coded but are not yet released.

## Pending Features
Features that are still under consideration or in active development.
* **Improved Import** - Currently the import process for creatures, items, etc only compares whether the new item is Validated while the current item is not for overwriting, but I want to actually run comparisons to display to users what is different between one item version and another so they can select which one to keep. This will help with overwriting changed items so that users don't need to unmark an existing item as validated first to get the new import data.
* **Creature Letter Preview** - When adding creatures using the multiple-entity selection window, I would like for it to display what the expected token letter to go out to, since I use A-Z when adding tokens on Roll20 to help differentiate creatures during combat, but I usually end up having to count out the alphabet in my head to get the number in GAMMA, so I would like it to preview what letter the new additions would go out to
* **Check for Unsaved Data** - In conjunction with improved data comparisons for import, I would like to utilize that comparison when attempting to close the application to warn the user that there is unsaved data.
* **Damage Proclivity Collections** - Currently, damage proclivities (resistances, vulnerabilities, immunities) for creatures are each stored as individual strings for each damage type on a creature, and it would be a lot more efficient data-wise to instead create a collection for each and have damage types added to those as needed. This should drastically reduce the amount of text saved to the Creatures.xml save file.

## Shelved Features
Features that as of now are not planned to be implemented unless user interest provokes reconsideration.
* **Minion Initiative Rolling** - Creatures under the Minions collection for a player character currently do not have an initiative button available like what would be found under the Campaigns section. However, a Dexterity check is the same result, so I am unsure if this button will be added. [SHELVED] There are too few instances where a minion is required to roll initiative to make it a separate button that would require UI rework.
* **Homebrew Enabled Toggle** - I intend to add a checkbox setting under the Gameplay tab for whether or not the homebrew functions for GAMMA should be displayed, such as Fishing and Crafting Components. [SHELVED] It would be messy to incorporate across the Items and Characters sections without rework that ultimately isn't worth it, if you don't wanna use the homebrew stuff, don't

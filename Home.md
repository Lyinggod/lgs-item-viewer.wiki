## Welcome to Lyinggods Item Viewer Wiki!

The Item Viewer is a (mostly) system agnostic item viewer. It is designed to view items, actors, and journals in compendiums. It uses tabs and compendium folders as part of its organizational system. Due to this generic nature, some aspects must be defined in the module or through customized code. This wiki covers how to do both.

### Configuring the View (aka Defining Everything)

Due to the nature of different game system implementations in Foundry, each item and its fields need to be defined in the module. Additionally, the names of the tab and what items that appear within the module must be defined. See the sidebar for this section.

### Customizing Data

In come cases, it may be desirable to modify the data, such as adding "$" before the cost of an item converting data that is stored as TRUE / FALSE to YES / NO, or converting a special code such as "[di]" to an icon. This requires modifications to the systems file and the creation of a new setting file. See the sidebar for how to do this.

## Additional Functionality by System

**FFG Star Wars**

Add "range: X-Y" to its own line in an item's description or biography to show the range of X-Y as a price instead of an integer. 

Example: if an item has a price is set on the item as 1 but has a potential price range of 1 to 100 then adding "range: 1-100" will show a price of 1-100 instead of 1.

## Configuration Summary

For the viewer to work, some configuration must be performed. These are:

* Determine Category Tabs
* Define Compendium Folders
* Modify Category Tabs (optional)
* Defined Items and Fields
* Define Catalog Viewer Journal

## Determine Category Tabs

Tabs are used to group compendiums to aid with organization. 

There are 5 default tabs defined in the system. By default, the system assigns folders to these tabs of the same name.

* Talents
* Equipment
* Abilities

If you wish to use these default tabs, create compendium folders of the same name within the _Item Viewer_ folder.

If other organization is desired, such as by sourcebook or other means, determine that now.

The names of the folders inside the _Item Viewer_ folder does not matter, except that they must match the folder names defined in the module.

**Note:** Subfolder within the tab folders will not be recognized. 

## Compendium Folders

The first folder to be defined is the main compendium. It must be names "Item Viewer".

Inside this folder, create folders based on how you wish to organize your compendiums.

## Compendium Preparation

Proper configuration requires the creation of a compendium folder with the name _Item Viewer_. 

Inside this folder, will be placed one folder for each tab that will be defined. These folders may hold any type of compendium but only items that have been defined will appear in the item viewer. The folders within the Item Viewer folder are used to organize compendiums into logical groups.

### Tab Configuration

<img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/tab-configuration-dialogs.jpg" height=500>
<img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/compendium-folder-example.jpg" height=400>

The above images show the configuration of the tabs from _Configure Settings_ and the matching folder names in the compendium. All items in all compendiums in the folder will be combined by type and shown in tables when the tab is selected.

**Note**: The example shown for tab configuration shows tab names and folder names with the same name. Folder names may be given any name so long as the correct name is recorded correctly in the configuration dialog.

Before the item viewer can be used, it must be configured by assigning a tab name and the name of the folder that will show the tab contents.

**Tab Configuration Fields and Button Descrition**

- **+**: Add a new tab row
- **Tab Name**: The name of the tab as shown in the viewer.
- **Folder Name**: The name of the folder, inside the _Item Viewer_ Folder that is associated with the tab.
- **Hide Tab**: Hides the tab from players. The tab name will have a ban icon next to it in GM view.
- **Export Button**: Shows a dialog that contains the saved tab information.
- **Import Button**: Creates a dialog that allowed the exported data to be pasted into.
- **Tab Header**: Reveals a text field to add text or HTML that will appear at the top of the tab.

Drag and Drop rows to set the tab order.

### Item Configuration

Due to the agnostic nature of the viewer, tab names as well as items that will be viewed must be defined in the module via the _Define Fields_ button.

For the purposes of this module, an item is considered to be any actor or item such as PC or a weapon, or journal.

**Field Values**

Before an item can be defined, its type and desired fields must be determined. The following are suggestions on determining the field paths.

- If familiar with JSON, a (dummy) item can be exported and the contents examined.
- Use the macros from the <a href="https://github.com/Lyinggod/lgs-item-viewer/tree/main/macros">macros folder</a> to view actors and items: _Show Actor Info_ and _Show Item Info_.
  - The macros will read items placed in folder _Field Test_.
  - The macros show the field paths and values with items.
  - Use custom field values to help identify correct paths.
  - Click a path to selected it. Use CTRL+C to copy the path into memory and paste it into the _Object_ field.
- Journals are not shown in the macros as they are addressed below.

_Macro Example_

<img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/macro-example.jpg" width=400>

### Defining Items and Fields

<img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/configure-fields-dialog.jpg" width=400>

**+ Add Item Type** button - Adds a new item block

**Import Button** - Same function as in defining tabs

**Export Button** - Same function as in defining tabs

**item Type**: This name of the type such as _weapon_, _armor_, _talent_, _npcaction_, etc.

**Name**: The name of the field that the user will see. This can be anything.

**Object**: the full path of the field on the item. 
- For name, this will be _name_
- For journals, this is will be _journal_
- For everythig else, this will usually start with "system" and be similar to _system.description_ or _system.brawn.value_.

**Sort**: This sorts fields based on this number as the prioritiy for sorting. The assumption is that the name field will have a 1 and other rows will leave this blank.

**!Center**: aka _Not Centered_. In grid view, cells will be centered unless this is checked.

If a path is incorrect, the value _field?_ will be shown. 

## **Journals**

Journals only have one field, _Name_. Other fields that are automatically added should be deleted.

<img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/journal-field-example.jpg" width=400>

**Drag and Drop**

Rows in the _Configure Fields_ dialog may be dragged and dropped within their item type to determine the order they appear in the viewer, except for description or biography. These will always appear after all other fields defined in this dialog regardless of their order in the item list.

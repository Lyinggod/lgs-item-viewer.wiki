## Configuration Summary

For the viewer to work, some configuration must be performed. These are:

* Define Compendium Folders
* Modify Category Tabs (optional)
* Defined Items and Fields
* Define Catalog Viewer Journal

## Defining Compendium Folders

Item Viewer compendium folders contains the compendiums that are associated with a tab. The item viewer defaults to the following tabs and folders in Configure Settings. To use the default defined folders, create the following folders in the compendiums tab as the module does not create any compendium folders.

* Archetype
* Career
* Abilities
* Talents
* Equipment

These folders do not need to be organized in any particular way but it is recommended that they be placed in a master folder such as _Item Viewer_ folder. 

When customizing folder names, the only restriction is that they must match the folder names defined in the module.

**Note:** Subfolder within the tab folders will not be recognized. 

### Tab Configuration

<img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/tab-configuration-dialogs.jpg" height=500>
<img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/compendium-folder-example.jpg" height=400>

The above images show the configuration of the tabs from _Configure Settings_ and the matching folder names in the compendium. All items in all compendiums in the folder will be combined by type and shown in tables when the tab is selected.

**Note**: The example shown for tab configuration shows tab names and folder names with the same name. Folder names may be given any name so the name in the Folder Name column matches the name of the folder in the _Item Viewer_ folder.

**Tab Configuration Fields and Button Description**

- **+**: Add a new tab row
- **Tab Name**: The name of the tab as shown in the viewer.
- **Folder Name**: The name of the folder, inside the _Item Viewer_ folder that is associated with the tab.
- **Hide Tab**: Hides the tab from players. The tab name will have a ban icon next to it in GM view.
- **Export Button**: Shows a dialog that contains the saved tab information.
- **Import Button**: Creates a dialog that allowed the exported data to be pasted into.
- **Tab Header**: Reveals a text field to add text or HTML that will appear at the top of the tab.

Drag and Drop rows to set the tab order.

Due to the agnostic nature of the viewer, tab names as well as items that will be viewed must be defined in the module via the _Define Fields_ button.

For the purposes of this module, an item is considered to be any actor or item such as PC or a weapon, or journal.

**Field Values**

Before an item can be defined, its type and desired fields must be determined. The following are suggestions on determining the field paths.

- If familiar with JSON, either:
  - View the object in the browser console by getting the uuid from the title bar (left side button) and using ``await fromUuid(uuid)`` to view the item object in console.
  - Export a (dummy) item and explore the contents examined.
- Use the macros from the <a href="https://github.com/Lyinggod/lgs-item-viewer/tree/main/macros">macros folder</a> to view actors and items: _Show Actor Info_ and _Show Item Info_.
  - The macros will read items placed in folder _Field Test_.
  - The macros show the field paths and values with items.
  - Use custom field values to help identify correct paths.
  - Click a path to selected it. Use CTRL+C to copy the path into memory and paste it into the _Object_ field.
- Journals are not shown in the macros as they are addressed below.

_Macro Example_

<img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/macro-example.jpg" width=400>

The viewer shows the item name with the item type in parentheses. It then shows the fields available to that item that are stored as simple integers or text. 

This example shows the first item as _Language (Language)_, which indicated that the item is named "Language" and of the item type "language", in parentheses, with 3 fields. 

Values in the macro can be selected by dragging the mouse over the field name; ie. _system.description.value_

**Note:** It is frequently advantageous to place as extreme dummy value into a field to easily identify the desired field in the macro.

### Defining Items and Fields

Games systems use different items names and different field names, internally, to store their data. These must be determined and defined within the viewer.

The _Configure Fields_ button is used to import or define items and fields.

**Available System**

Some systems are already defined. These are:

- FFG Star Wars
- Conan 2d20

They may be found in the <a href="https://github.com/Lyinggod/lgs-item-viewer/tree/main/setting%20files"> Settings</a> folder. To use these, click on the file (or download) and copy the contents into memory. Then paste the contents into the _Import_ Button in the _Configure Fields_ dialog.

**Other Systems**

For other systems, this will need to be done manually by adding items and fields.

The following image shows an example of stored items and their fields. 

<img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/configure-fields-dialog.jpg" width=400>

- **+ Add Item Type** button - Adds a new item block
- **Import Button** - Same function as in defining tabs
- **Export Button** - Same function as in defining tabs
- **item Type**: This name of the type such as _weapon_, _armor_, _talent_, _npcaction_, etc. If using the macro, this is the value in parenthesis.
- **Name**: The name of the field that the user will see. This can be anything.
- **Object**: the full path of the field on the item. 
  - For name, this will be _name_
  - For everything else, this will usually start with "system" and be similar to _system.description_ or _system.brawn.value_. Using the macro image above, if defining the description field, this would be "system.description.value", as shown in the macro.
- **Sort**: This sorts fields based on this number as the priority for sorting. The assumption is that the name field will have a 1 and other rows will leave this blank.
- **!Center**: aka _Not Centered_. In grid view, cells will be centered unless this is checked.

If a path is incorrect, the value _field?_ will be shown in the viewer. 

## **Journals**

Journals are not required to be defined.

**Drag and Drop**

Rows in the _Configure Fields_ dialog may be dragged and dropped within their item type to determine the order they appear in the viewer, except for description or biography. These will always appear after all other fields defined in this dialog regardless of their order in the item list.
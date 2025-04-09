# Creating a Custom System for LGS Item Viewer

## Introduction

The LGS Item Viewer module for Foundry VTT allows users to view and interact with various items in their game systems. Different game systems structure their data in unique ways, and the Item Viewer needs to understand how to display this information correctly.

This guide will show you how to customize the Item Viewer to properly display information for a custom system called "Sample System". We'll address these specific customization needs:

1. Adding a "$" prefix to cost values
2. Displaying "(R)" for restricted items or "-" for unrestricted items
3. Replacing special codes in text with HTML representations (as an extension). This is optional as not all systems use special codes that are converted to symbols.

By implementing these customizations, you'll ensure that items from your system displays correctly in the LGS Item Viewer, enhancing the player experience and making information more readable.

## Part 1: Basic Field Processing 

In this part, we'll focus on implementing the cost formatting and restriction status display.

### Step 1: Create the Basic File Structure

Create a new file called `sample-system.js` in the existing `systems` directory.

```javascript
/**
 * sample-system.js
 * 
 * This file contains field processors for the Sample System in LGS Item Viewer.
 * It customizes how specific item data fields are displayed in the viewer.
 */

// We'll add our field processing functions first
// Then we'll export the fieldProcessors object at the end of the file
```

This initial file establishes our working space. The comment at the top documents the file's purpose, and we've noted our plan to add processing functions and then export them.

### Step 2: Add the Cost Formatter Function

First, we'll create a function to add a "$" prefix to any cost values:

```javascript
/**
 * Format cost by adding a "$" prefix
 * 
 * @param {Object} item - The complete item object (contains all item data)
 * @param {*} cost - The raw cost value from item.system.cost
 * @returns {string} Formatted cost with "$" prefix
 */
function formatCost(item, cost) {
  // Handle cases where cost might be undefined or null
  if (cost === undefined || cost === null) {
    return '';
  }
  
  // Convert cost to string if it's a number and add "$" prefix
  return `$${cost}`;
}
```

This function:
- Takes two parameters: the complete item object and the specific cost value
- Checks if the cost is undefined or null, returning an empty string in those cases
- Adds a "$" prefix to any valid cost value
- Returns the formatted string

We've included detailed comments to explain the function's purpose and parameters, which is important for maintainability.

### Step 3: Add the Restriction Formatter Function

Next, we'll create a function to display "(R)" for restricted items:

```javascript
/**
 * Format restriction status for items
 * 
 * @param {Object} item - The complete item object
 * @param {boolean} isRestricted - Boolean value indicating restriction status
 * @returns {string} "(R)" if restricted, "-" otherwise
 */
function formatRestriction(item, isRestricted) {
  // Convert the boolean value to a user-friendly display string
  return isRestricted === true ? "(R)" : "-";
}
```

This function:
- Takes the item object and a boolean restriction status
- Returns "(R)" when the item is restricted (true)
- Returns "-" when the item is not restricted (false)
- Uses a ternary operator for clean, concise code

The formatting helps players quickly identify which items have usage restrictions.

### Step 4: Configure the Field Processors Export

Now that we have our processing functions, we need to tell the system which fields they should be applied to and for which item types:

```javascript
/**
 * Export the field processors object
 * 
 * This object maps field paths to processor functions based on item types.
 * The structure is:
 * {
 *   'field.path': {
 *     'itemType': processorFunction,
 *     '*': wildcardProcessorFunction
 *   }
 * }
 */
export const fieldProcessors = {
  // Process item costs for all item types
  'system.cost': {
    // The '*' wildcard means this processor applies to all item types
    '*': formatCost
  },
  
  // Process restriction status for specific item types
  'system.rarity.isrestricted': {
    // Only process for gear, weapon, and armor types
    'gear': formatRestriction,
    'weapon': formatRestriction,
    'armor': formatRestriction
  }
};
```

The `fieldProcessors` object:

1. Maps field paths (like 'system.cost') to nested objects
2. These nested objects map item types to specific processor functions
3. The special '*' wildcard applies a processor to all item types
4. For 'system.rarity.isrestricted', we only process specific item types that we know have this field

This structure gives you fine-grained control over which fields are processed for which item types, allowing you to handle complex data structures.

### Step 5: Complete Basic File

The complete basic `sample-system.js` file should look like this:

```javascript
/**
 * sample-system.js
 * 
 * This file contains field processors for the Sample System in LGS Item Viewer.
 * It customizes how specific item data fields are displayed in the viewer.
 */

/**
 * Format cost by adding a "$" prefix
 * 
 * @param {Object} item - The complete item object (contains all item data)
 * @param {*} cost - The raw cost value from item.system.cost
 * @returns {string} Formatted cost with "$" prefix
 */
function formatCost(item, cost) {
  // Handle cases where cost might be undefined or null
  if (cost === undefined || cost === null) {
    return '';
  }
  
  // Convert cost to string if it's a number and add "$" prefix
  return `$${cost}`;
}

/**
 * Format restriction status for items
 * 
 * @param {Object} item - The complete item object
 * @param {boolean} isRestricted - Boolean value indicating restriction status
 * @returns {string} "(R)" if restricted, "-" otherwise
 */
function formatRestriction(item, isRestricted) {
  // Convert the boolean value to a user-friendly display string
  return isRestricted === true ? "(R)" : "-";
}

/**
 * Export the field processors object
 * 
 * This object maps field paths to processor functions based on item types.
 * The structure is:
 * {
 *   'field.path': {
 *     'itemType': processorFunction,
 *     '*': wildcardProcessorFunction
 *   }
 * }
 */
export const fieldProcessors = {
  // Process item costs for all item types
  'system.cost': {
    // The '*' wildcard means this processor applies to all item types
    '*': formatCost
  },
  
  // Process restriction status for specific item types
  'system.rarity.isrestricted': {
    // Only process for gear, weapon, and armor types
    'gear': formatRestriction,
    'weapon': formatRestriction,
    'armor': formatRestriction
  }
};
```

### Step 6: Register Your System in system-variations.js

After creating your custom system file with field processors, you need to integrate it into the module's core functionality by registering it in `system-variations.js`. This is a crucial step that connects your custom code to the module's processing pipeline.

#### Understanding system-variations.js

The `system-variations.js` file acts as the central hub or registry for all supported systems. It:

1. Collects processors from individual system files
2. Maintains registries that map system IDs to their processors
3. Provides generic functions that the main module can call without knowing system details
4. Dispatches processing to the appropriate system-specific code based on the active game system

Think of it like a telephone switchboard that routes calls (processing requests) to the right department (your system's code).

#### Importing Your System

First, you need to add an import statement at the top of `system-variations.js` to make your code available:

```javascript
// --- System-Specific Imports ---
// Import processors from existing supported systems
import { fieldProcessors as starWarsFFGProcessors, replaceSymbols as starWarsFFGReplacer } from './systems/ffg-star-wars.js';
import { fieldProcessors as conan2d20Processors } from './systems/conan-2d20.js';

// Import the fieldProcessors from our Sample System file
import { fieldProcessors as sampleSystemProcessors } from './systems/sample-system.js';
```

This import statement:
- Imports your `fieldProcessors` object from `sample-system.js`
- Renames it to `sampleSystemProcessors` for clarity in the registry
- Makes it available to use elsewhere in the `system-variations.js` file

#### Registering Your Processors

Next, you need to register your processors in the `SYSTEM_PROCESSORS` registry. Find the `SYSTEM_PROCESSORS` constant, which will look something like this:

```javascript
/**
 * System field processors registry.
 * Maps system IDs (lowercase) to their `fieldProcessors` object.
 */
const SYSTEM_PROCESSORS = {
  // Star Wars FFG system
  'starwarsffg': starWarsFFGProcessors,

  // Conan 2d20 system
  'conan2d20': conan2d20Processors,

  // Add more systems here as needed:
  // 'dnd5e': dnd5eProcessors,
};
```

Add your system to this registry by adding a new entry:

```javascript
const SYSTEM_PROCESSORS = {
  // Star Wars FFG system
  'starwarsffg': starWarsFFGProcessors,

  // Conan 2d20 system
  'conan2d20': conan2d20Processors,

  // Sample System
  'samplesystem': sampleSystemProcessors,

  // Add more systems here as needed:
  // 'dnd5e': dnd5eProcessors,
};
```

The key points to understand here:
- The key (`'samplesystem'`) **must** match your Foundry VTT system's ID exactly
- This key is what the module uses to detect the current system and apply the right processors
- The value is your imported `sampleSystemProcessors` object
- Each system gets its own entry in this registry

#### How System Detection Works

When the module processes an item for display, it:

1. Calls `getCurrentSystem()` to get the current game system ID from Foundry
   ```javascript
   export function getCurrentSystem() {
     // game.system.id is the standard way Foundry provides the active system's ID
     return game.system.id;
   }
   ```

2. Uses this ID to look up the appropriate processors in `SYSTEM_PROCESSORS`
   ```javascript
   const systemId = getCurrentSystem();
   const systemProcessorSet = SYSTEM_PROCESSORS[systemId];
   ```

3. If matching processors are found, they're applied to the relevant fields

This means that your system ID in the registry **must** match the ID that Foundry returns from `game.system.id`. You can verify your system's ID by opening the browser console (F12) in Foundry and typing `game.system.id`.

#### Finding Your System ID

To ensure you're using the correct system ID:
1. Open Foundry VTT with your system active
2. Press F12 to open the browser's developer console
3. Type `game.system.id` and press Enter
4. Use the exact string that's returned as your key in the registry

For example, if `game.system.id` returns `"samplesystem"`, then your registry entry should be:
```javascript
'samplesystem': sampleSystemProcessors
```

#### Testing Your Registration

After registering your system, reload the module and verify:
1. Open an item in your system that has fields you've defined processors for
2. Check if your formatting is being applied:
   - Costs should show with "$" prefix
   - Restricted items should show "(R)"
3. If formatting isn't applied, check the browser console for errors

Common registration issues include:
- Mismatched system ID (case-sensitive)
- Import path errors (check for typos in the import statement)
- Incorrect exports in your system file

By properly registering your system, you connect your custom formatting logic to the module's processing pipeline, enabling your system-specific display rules to take effect whenever the module displays items from your system.
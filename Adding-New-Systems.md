# Creating a Custom System for LGS Item Viewer

## Introduction

The LGS Item Viewer module for Foundry VTT allows users to view and interact with various items in their game systems. Different game systems structure their data in unique ways, and the Item Viewer needs to understand how to display this information correctly.

This guide will show you how to customize the Item Viewer to properly display information for a custom system called "Sample System". For this tutorial the following customizations will be applied to certain fields in objects:

### Tutorial Sections

There are two sections to this tutorial. The first section covers configuring the module to customize the data found in object fields (e.g.: item cost).

**Section 1**

This section will demonstration how to set up the module to apply the following data modifications.

1. Adding a "$" prefix to cost values
2. Displaying "(R)" for restricted items or "-" for unrestricted items

**Section 2**

This section is option and covers implement the use of special codes that some system used in descriptions and journals to become special symbols. This section is optional.

# Section 1: Implement Field Processing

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

********************************************************************************

# Section 2: Adding Symbol Replacement to Your System in LGS Item Viewer

This guide walks you through implementing symbol replacement functionality for your custom system in the LGS Item Viewer module. Many game systems use special symbols or icons in their text, and this feature allows you to convert text codes like `[dmg]` into properly formatted HTML that displays these symbols.

## Understanding Symbol Replacement

When a game system uses special icons or symbols in text (like dice symbols, damage types, or status effects), these are often implemented as HTML spans with specific CSS classes. The `replaceSymbols` function converts simple text codes into the proper HTML needed to display these icons.

**Example:**
Conan 2d20 uses "CD" to represent damage dice. The user would enter "Does XCD damage" in the journal or item description which would be converted, in normal eviewing, to <img src="https://github.com/Lyinggod/lgs-item-viewer/blob/main/images/symbol.jpg" width=100>.

### Journals and Symbol Replacement

Journals do not require special configuration. Any journals viewed through the Item Viewer will automatically be processed for symbol replacement, if symbol replacement has been defined.

## Step 1: Examine Your System's Symbol Implementation

Before you can implement symbol replacement, you need to understand how your system displays symbols. Follow these steps:

1. Open a journal entry or item description in your game system that contains special symbols
2. Right-click on a symbol and select "Inspect Element" (or press F12 and use the inspector tool)
3. Look at the HTML used to create the symbol

For example, upon inspection, you might discover that your system displays a damage symbol using:

```html
<span class="damageSymbol">c</span>
```

Note the class name (`damageSymbol`) and the character used (`c`). These will be important for your implementation.

## Step 2: Create the replaceSymbols Function

Open your system file (e.g., `your-system.js`) and add the `replaceSymbols` function:

```javascript
/**
 * Replace system-specific symbol codes with HTML representations
 * 
 * This function searches for predefined codes in text (like [dmg]) and
 * replaces them with the proper HTML spans to display special symbols.
 * 
 * @param {string} text - The text possibly containing symbol codes
 * @returns {string} The text with symbol codes replaced by HTML
 */
export function replaceSymbols(text) {
  // Safety check: only process strings
  if (!text || typeof text !== 'string') {
    return text;
  }
  
  // Replace [dmg] with damage symbol HTML (case insensitive)
  text = text.replace(/\[dmg\]/gi, '<span class="damageSymbol">c</span>');
  
  // You can add more replacements here as needed
  // text = text.replace(/\[hit\]/gi, '<span class="hitSymbol">h</span>');
  // text = text.replace(/\[crit\]/gi, '<span class="critSymbol">!</span>');
  
  return text;
}
```

Key points about this function:

1. We export it so it can be imported in `system-variations.js`
2. We perform a safety check to ensure we're working with a string
3. We use regular expressions with the `gi` flags:
   - `g` for global (replace all occurrences)
   - `i` for case-insensitive (match [DMG], [dmg], [Dmg], etc.)
4. We replace each matched code with the HTML span needed to display the symbol
5. You can add more replacements as needed for different symbols

## Step 3: Add a Description Processor Function

Now add a function to process text fields that might contain symbol codes:

```javascript
/**
 * Process text fields to replace symbol codes
 * 
 * @param {Object} item - The item object
 * @param {string} text - The raw text that might contain symbol codes
 * @returns {string} The processed text with symbols replaced
 */
function processText(item, text) {
  // Safety check: only process strings
  if (!text || typeof text !== 'string') {
    return text;
  }
  
  // Replace any symbol codes in the text
  return replaceSymbols(text);
}
```

## Step 4: Update Your Field Processors

Make sure your `fieldProcessors` export includes entries for any text fields that might contain symbol codes:

```javascript
export const fieldProcessors = {
  // ... your existing processors
  
  // Process item descriptions for symbol replacement
  'system.description': {
    '*': processText
  },
  
  // Process item notes for symbol replacement (if your system uses them)
  'system.notes': {
    '*': processText
  },
  
  // Add more text fields as needed
};
```

You should add processors for all fields in your system that might contain symbol codes. The `'*'` wildcard applies the processor to items of all types.

## Step 5: Register Your Symbol Replacer in system-variations.js

Now you need to register your symbol replacer in `system-variations.js`:

1. Update your import statement to include the `replaceSymbols` function:

```javascript
// Import both fieldProcessors and replaceSymbols from your system file
import { fieldProcessors as yourSystemProcessors, replaceSymbols as yourSystemReplacer } from './systems/your-system.js';
```

2. Add your system to the `SYSTEM_SYMBOL_REPLACERS` registry:

```javascript
const SYSTEM_SYMBOL_REPLACERS = {
  // Existing systems...
  'starwarsffg': starWarsFFGReplacer,
  
  // Your system
  'yoursystemid': yourSystemReplacer,
  
  // Other systems...
};
```

Make sure to replace `'yoursystemid'` with your actual system ID as returned by `game.system.id` in Foundry.

## Step 6: Understanding How Symbol Replacement Works

When the LGS Item Viewer displays text content:

1. For field-specific content:
   - The module processes each field using your field processors
   - Your `processText` function calls `replaceSymbols` to replace symbol codes

2. For other text content:
   - The module calls `replaceSystemSymbols(text)` in system-variations.js
   - This function finds the appropriate replacer in `SYSTEM_SYMBOL_REPLACERS`
   - It calls your registered `replaceSymbols` function on the text

This two-part approach ensures symbols are replaced consistently wherever they appear.

## Step 7: Testing Your Symbol Replacement

To test your implementation:

1. Create a test item or journal entry with your symbol codes (e.g., "[dmg]")
2. View it in the LGS Item Viewer
3. The code should be replaced with the proper symbol
4. If it doesn't work:
   - Check the browser console for errors
   - Verify your system ID matches in the registry
   - Confirm your regular expressions are correct

## Adding Multiple Symbol Replacements

You can expand your `replaceSymbols` function to handle multiple symbol types:

```javascript
export function replaceSymbols(text) {
  if (!text || typeof text !== 'string') return text;
  
  // Damage symbol
  text = text.replace(/\[dmg\]/gi, '<span class="damageSymbol">c</span>');
  
  // Critical hit symbol
  text = text.replace(/\[crit\]/gi, '<span class="critSymbol">!</span>');
  
  // Success symbol
  text = text.replace(/\[success\]/gi, '<span class="successSymbol">✓</span>');
  
  // Failure symbol
  text = text.replace(/\[fail\]/gi, '<span class="failSymbol">✗</span>');
  
  return text;
}
```

## Advanced: Handling Complex Symbol Sets

Some systems have many symbols or complex replacement needs. Here's how to handle these scenarios:

### Method 1: Object-Based Symbol Mapping

```javascript
export function replaceSymbols(text) {
  if (!text || typeof text !== 'string') return text;
  
  // Define symbol mapping
  const symbols = {
    'dmg': { class: 'damageSymbol', char: 'c' },
    'crit': { class: 'critSymbol', char: '!' },
    'success': { class: 'successSymbol', char: '✓' },
    'fail': { class: 'failSymbol', char: '✗' }
  };
  
  // Process each symbol in the mapping
  Object.entries(symbols).forEach(([code, data]) => {
    const regex = new RegExp(`\\[${code}\\]`, 'gi');
    text = text.replace(regex, `<span class="${data.class}">${data.char}</span>`);
  });
  
  return text;
}
```

This approach makes it easier to maintain a large set of symbols.

### Method 2: Using HTML Entities for Special Characters

If your symbols use special Unicode characters, you might need to use HTML entities:

```javascript
export function replaceSymbols(text) {
  if (!text || typeof text !== 'string') return text;
  
  // Replace using HTML entities for special characters
  text = text.replace(/\[heart\]/gi, '<span class="heartSymbol">&#10084;</span>');
  text = text.replace(/\[arrow\]/gi, '<span class="arrowSymbol">&#10132;</span>');
  
  return text;
}
```

## Conclusion

By implementing a `replaceSymbols` function and registering it properly, you've enhanced your system's integration with the LGS Item Viewer. Players can now use simple text codes in their item descriptions, notes, and other text fields, and these will be automatically converted to the proper visual symbols when viewed through the module.

Remember to document the available symbol codes for your system's users so they know what options they have when writing descriptions.
# Adding a New System to LGS Item Viewer Module

This guide will walk you through adding support for a new game system to the LGS Item Viewer module for Foundry VTT v12.

## Prerequisites

- Basic understanding of JavaScript
- Foundry VTT module development environment
- Access to the module source code

## Steps

1. **Create the System File:**
   * Navigate to the `lgs-item-viewer` module directory within your Foundry `modules` folder.
   * Inside the `lgs-item-viewer` directory, create a new sub-directory named `systems` if it doesn't already exist.
   * Inside the *`systems`* directory, create a new file named *`sample-system.js`*.

2. **Define the Processing Logic:**
   * Open the newly created `sample-system.js`.
   * Add the following code to the file:

```javascript
/**
 * sample-system.js
 * Field processors for the Sample System in LGS Item Viewer
 */

/**
 * Format a cost value by adding a "$" prefix
 * @param {Object} item - The item object
 * @param {number|string} cost - The cost value to format
 * @returns {string} The formatted cost
 */
function formatCost(item, cost) {
  // Handle undefined or null cost
  if (cost === undefined || cost === null) {
    return '';
  }
  
  // Convert to string if it's a number
  const costStr = typeof cost === 'string' ? cost : String(cost);
  
  // Return with "$" prefix if cost exists
  return costStr ? `$${costStr}` : '';
}

/**
 * Format the restriction status of an item
 * @param {Object} item - The item object
 * @param {boolean} isRestricted - Whether the item is restricted
 * @returns {string} "(R)" if restricted, "-" otherwise
 */
function formatRestriction(item, isRestricted) {
  return isRestricted === true ? "(R)" : "-";
}

/**
 * Process description text by replacing custom dice symbols
 * @param {Object} item - The item object
 * @param {string} description - The description text
 * @returns {string} The processed description with symbols replaced
 */
function processDescription(item, description) {
  // If description is not a string or is empty, return as is
  if (!description || typeof description !== 'string') {
    return description;
  }
  
  // Replace dice symbols in the description
  return replaceSymbols(description);
}

/**
 * Replace system-specific symbols in text
 * @param {string} text - The text containing symbols to replace
 * @returns {string} The text with symbols replaced
 */
export function replaceSymbols(text) {
  // Replace combat dice symbol [cd] (case insensitive)
  return text.replace(/\[cd\]/gi, '<span class="combatDice">c</span>');
}

/**
 * Export the field processors object that maps field paths to processor functions
 */
export const fieldProcessors = {
  // Process item costs
  'system.cost': {
    // Process cost for all item types
    '*': formatCost
  },
  
  // Process restriction status
  'system.rarity.isrestricted': {
    // Only process for gear, weapon, and armor types
    'gear': formatRestriction,
    'weapon': formatRestriction,
    'armor': formatRestriction
  },
  
  // Process description to replace dice symbols
  'system.description': {
    // Process description for all item types
    '*': processDescription
  }
};
```

3. **Import Your System into system-variations.js:**
   * Open the `system-variations.js` file in the module's root directory.
   * Add the import statement for your new system file:

```javascript
// Import the fieldProcessors and replaceSymbols from the Sample System file
import { fieldProcessors as sampleSystemProcessors, replaceSymbols as sampleSystemReplacer } from './systems/sample-system.js';
```

4. **Register Your System in the Processors Registry:**
   * In the same `system-variations.js` file, find the `SYSTEM_PROCESSORS` constant.
   * Add your system to the registry:

```javascript
const SYSTEM_PROCESSORS = {
  // Star Wars FFG system
  'starwarsffg': starWarsFFGProcessors,

  // Conan 2d20 system
  'conan2d20': conan2d20Processors,

  // Sample System
  'samplesystem': sampleSystemProcessors,

  // Add more systems here as needed
};
```

5. **Register Your Symbol Replacer (if applicable):**
   * Find the `SYSTEM_SYMBOL_REPLACERS` constant in `system-variations.js`.
   * Add your system's symbol replacer:

```javascript
const SYSTEM_SYMBOL_REPLACERS = {
  'starwarsffg': starWarsFFGReplacer,
  // 'conan2d20': conanReplacer, // If Conan ever needed one

  // Add the sample system symbol replacer
  'samplesystem': sampleSystemReplacer,

  // Add more systems here if they have a replaceSymbols function
};
```

## How It Works

### Field Processing
The module processes fields through these steps:

1. When an item is viewed, the module calls `processSystemVariations(item, field, value)` for each field.
2. This function checks if the current system has registered processors for that field.
3. If a processor exists for the item's type (or a wildcard `'*'`), it calls that function.
4. The processor formats the value and returns it for display.

### Symbol Replacement
For text fields that may contain custom symbols:

1. The module calls `replaceSystemSymbols(text)` on the field's value.
2. This function finds the symbol replacer for the current system.
3. The replacer converts text codes like `[cd]` into HTML that displays special symbols.

## Testing Your System

1. Ensure your system ID in Foundry matches what you registered in the module (`samplesystem`).
2. Create test items with the fields you've defined processors for:
   * Items with a `system.cost` value
   * Gear, weapons, or armor with `system.rarity.isrestricted` set to true/false
   * Items with `[cd]` in their descriptions
3. View these items in the LGS Item Viewer to verify your formatting is applied correctly.

## Troubleshooting

If your processors aren't being applied:

- Check console for errors (F12 in Foundry)
- Verify system ID matches between Foundry and your registration
- Confirm field paths match exactly how they appear in your system's data
- Test with simple processors first before adding complex logic

## Additional Notes

- Remember that the system ID is case-sensitive
- Field paths must match exactly how they appear in your system's data structure
- Use the wildcard (`'*'`) for processors that should apply to all item types
- Specific item type processors take precedence over wildcards
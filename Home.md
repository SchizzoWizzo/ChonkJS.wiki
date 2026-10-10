# Welcome to the ChonkJS wiki

### ChonkJS provides the ability to attach data to the chunk's own NBT via neoforge attachments, loading and unloading with the chunk itself. 
### The data is stored in the form of keys with a label and a value, the type declared in the method.

### This is a list of examples for each use with some edge cases for demonstration. All methods must be provided with the level, the chunk's x coordinate, the chunk's y coordinate, the key label and the key value.

### ChonkJS.putInt(level, 0, 0, 'apples', 42)        // true
### ChonkJS.getInt(level, 0, 0, 'apples')            // 42
### ChonkJS.getInt(level, 0, 0, 'beef')               // 0

### ChonkJS.putDouble(level, 0, 0, 'difficulty', 0.75)      // true
### ChonkJS.getDouble(level, 0, 0, 'difficulty')              // 0.75
### ChonkJS.getDouble(level, 0, 0, 'gitgud')            // 0.0

### ChonkJS.putString(level, 0, 0, 'book', 'cursed') // true
### ChonkJS.getString(level, 0, 0, 'book')           // "cursed"
### ChonkJS.getString(level, 0, 0, 'enchantments')            // ""

### ChonkJS.putBoolean(level, 0, 0, 'alive', true)    // true
### ChonkJS.getBoolean(level, 0, 0, 'alive')           // true
### ChonkJS.getBoolean(level, 0, 0, 'dead')           // false

### ChonkJS.putLong(level, 0, 0, 'cheese', 112233)    // true
### ChonkJS.getLong(level, 0, 0, 'cheese')            // 112233

### ChonkJS.putIntArray(level, 0, 0, 'stacks', [64, 70, 72])   // true
### ChonkJS.getIntArray(level, 0, 0, 'stacks')                // [64, 70, 72]
### ChonkJS.getIntArray(level, 0, 0, 'amounts')                 // []

### ChonkJS.putLongArray(level, 0, 0, 'positions', [123, 456]) // true
### ChonkJS.getLongArray(level, 0, 0, 'positions')              // [123, 456]

### ChonkJS.putDoubleArray(level, 0, 0, 'weights', [0.1, 0.9])   // true
### ChonkJS.getDoubleArray(level, 0, 0, 'weights')              // [0.1, 0.9]

### ChonkJS.putStringArray(level, 0, 0, 'cats', ['alice', 'bob'])  // true
### ChonkJS.getStringArray(level, 0, 0, 'cats')               // ["pop", "bob"]

### ChonkJS.putBooleanArray(level, 0, 0, 'flags', [true, false, true])  // true
### ChonkJS.getBooleanArray(level, 0, 0, 'flags')               // [true, false, true]

### ChonkJS.isLoaded(level, 0, 0)          // true
### ChonkJS.has(level, 0, 0, 'moss')      // true
### ChonkJS.remove(level, 0, 0, 'moss')    // true
### ChonkJS.has(level, 0, 0, 'moss')      // false
### ChonkJS.keys(level, 0, 0)                   // ["book", "positions", "apples", ...]

### //As specificed on the notes, unloaded chunks are not readable nor writable, even if data actually exists in them
### ChonkJS.isLoaded(level, 10000, 10000)            // false
### ChonkJS.putInt(level, 10000, 10000, 'x', 5)       // false
### ChonkJS.getInt(level, 10000, 10000, 'x')         // 0 
### ChonkJS.keys(level, 10000, 10000)                 // []


## Notes: 
## -Provided x and z coords must be chunk coordinates, not block coordinates. Necessary to mention, since big numbers can easily cross the world's limits if not careful
## -Trying to get a non-existent pair will return fallback values such as 0, "", [], ... etc, which can be confused. Make sure to use ChonkJS.has where read when non-existent or read after remove could happen
## -Trying to read a pair via incorrect type getter will also return fallback values
## -Unloaded chunks will cause setters to return false and getters to give back fallback values, make sure to use ChonkJS.isLoaded first before any read or write
## -Not only overwriting a value is allowed:
##     ChonkJS.putInt(level, 0, 0, 'fish', 42)   // true
##     ChonkJS.putInt(level, 0, 0, 'fish', 99)   // true
##     ChonkJS.getInt(level, 0, 0, 'fish')       // 99

## BUT also type replacing:
##     ChonkJS.putInt(level, 0, 0, 'bear', 42)            // true
##     ChonkJS.putString(level, 0, 0, 'bear', 'hello')    // true
##     ChonkJS.getInt(level, 0, 0, 'bear')               // 0
##     ChonkJS.getString(level, 0, 0, 'bear')             // "hello"



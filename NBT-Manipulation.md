This page serves as documentation for NBT manipulation in tweakers. All sample code is in JavaScript. Article currently WIP.

## Creating tags
LibCD adds a helper to create new NBT tags from a scripting environment. This can be accessed as `var Nbt = libcd.import("libcd.util.Nbt");`. It provides the following functions for creating new tags:
- `newCompound()` - Creates and returns a new empty compound tag.
- `newList()` - Creates and returns a new empty list tag.
- `listOf(...items)` - Passed either an array of items or any number of items separated by commas, creates and returns a new list tag filled to match the array or vararg passed in.
- `listOf(items)` - Passed a java `List`, creates and returns a new list tag filled to match the java `List` passed in.

## Manipulating tags
The primary tags you can manipulate are Compound and List tags. All other types of tags hold primitives, so must be set or gotten inside a compound or list.

### Compound tag
Compound tags are key-value storage of NBT tags. They have the following methods:
- `getKeys()` - Returns an array of all the key names stored in this tag.
- `getType(key)` - Returns the string name of the tag type stored at this key.
- `hasTag(key)` - Returns true if the compound has a tag with this key name.
- `hasTag(key, type)` - Returns true if the compound has a tag with this key name, and the tag is of the type specified.
- `getTag(key)` - Returns the tag stored at this key value.
- `getByte(key)` - Returns the byte stored at this key value, or 0.
- `putByte(key, value)` - Stores the specified byte value at this key.
- `getBoolean(key) - Returns the boolean stored at this key value, or false.
- `putBoolean(key, value)` - Stores the specified boolean value at this key.
- `getShort(key)` - Returns the short stored at this key value, or 0.
- `putShort(key, value)` - Stores the specified short value at this key.
- `getInt(key)` - Returns the int stored at this key value, or 0.
- `putInt(key, value)` - Stores the specified int value at this key.
- `getLong(key)` - Returns the long stored at this key value, or 0.
- `putLong(key, value)` - Stores the specified long value at this key.
- `hasUuid(key)`- Returns true if there is a UUID stored at this key value.
- `getUuid(key)` - Returns the string form of the UUID at this key.
- `putUuid(key, value)` - Stores the specified UUID value at this key.
- `getFloat(key)` - Returns the float at this key value, or 0.
- `putFloat(key, value)` - Stores the specified float value at this key.
- `getDouble(key)` - Returns the double at this key value, or 0.
- `putDouble(key, value)` - Stores the specified double value at this key.
- `getByteArray(key)` - Returns the byte array at this key value, or [0].
- `putByteArray(key, value)` - Stores the specified byte array value at this key.
- `getString(key)` - Returns the string at this key value, or "".
- `putString(key, value)` - Stores the specified string value at this key.
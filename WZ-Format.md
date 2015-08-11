# WZ File
WZ files are the 'filesystem' files of the game MapleStory. They contain `Directory`s and `Object`s entries. `Objects` on the `Directory` level are always `Property`s. Setting them to a different kind of `Object` is undefined.

## History
Originally Wizet had plain `.img` files (serialized `Object`s) on the filesystem, built in a tree structure, with all having a main directory name (such as Character, Map, Etc and String).

At some point in time, Wizet decided to make files with the extension `wz`. These files contains the tree structure and its files.

An other thing they added was the support for encryption. They made `List.wz` (that is, ironically, no real wz file at all) with URI's to encrypted strings. If `PCOM.dll` finds this file, it'll initialize a list of these strings. This list will be checked everytime a string is being de/encoded. Each string that is 'inside' a URI (that is: a URI inside the list is the prefix of the URI of node of the string), it'll be en/decrypted.

### File format

#### WZ Header

```
50 4B 47 31 - "PKG1", file header/identifier
UINT64 - File size
INT32 - Absolute position of WZ content
NULL-TERMINATED STRING - File description, such as 'Package file v1.0 Copyright 2002 Wizet, ZMS'
```

## Contents
Note: starts at `Absolute position of WZ content`

```
UINT16 - Encrypted version number
Directory - Root directory
```

## Directory
Internal name: `Package`

Directories contain both sub `Directory` and `Object`s.

```
WZ-INT - Amount of entries
for i < Amount of entries; i++ {
  UINT8 - Type (if & 1 then its a Directory, else its an Object)
  SERIALIZED-STRING - Name
  WZ-INT - Size
  WZ-INT - Checksum
  WZ-OFFSET - Entry data position in file
}
```

### WZ-OFFSET
Internal function name: `LoadPos`


This value is pretty weird. It's a UINT32.
To calculate the offset, you have to do this:
```
uint32 currentPos = (current position in wzfile)
uint32 offset = (currentPos - Absolute position of WZ content) ^ 0xFFFFFFFF
offset *= WZ File version hash
offset -= 0x581C3F6D
offset = rotl(offset, (byte)(offset & 0x1F))

uint32 encryptedOffset = ReadUINT32()
offset ^= encryptedOffset
offset += (Absolute position of WZ content) * 2
return offset
```

## Other datatypes

### WZ-INT
Read a signed byte first. If its -128, read INT32. Else, return signed byte as INT32

```
sbyte possibleSize = ReadINT8()
if (possibleSize == -128) {
  return ReadINT32()
} else {
  return INT32(possibleSize)
}
```

### WZ-LONG
Read a signed byte first. If its -128, read INT64. Else, return signed byte as INT64

```
sbyte possibleSize = ReadINT8()
if (possibleSize == -128) {
  return ReadINT64()
} else {
  return INT64(possibleSize)
}
```


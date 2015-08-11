# WZ File
WZ files are the 'filesystem' files of the game MapleStory. They contain `Directory`s and `Object`s entries. `Objects` on the `Directory` level are always `Property`s. Setting them to a different kind of `Object` is undefined.

## History
Originally Wizet had plain `.img` files (serialized `Object`s) on the filesystem, built in a tree structure, with all having a main directory name (such as Character, Map, Etc and String).
These files were read using the DLL's `PCOM.dll`, `Canvas.dll`, `Sound_DX8.dll` and `Shape2D.dll`.
- PCOM.dll handles parsing `Object`s, `Property`s, `List`s (unused?), `UOL`s,


These files probably had issues regarding updating them, so they built the 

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
Directories contain both sub `Directory` and `Object`s.

```
WZ-INT - Amount of entries
for i < Amount of entries; i++ {
  BYTE - Entry type
  SERIALIZED-STRING - Entry name
  WZ-INT - Entry size
  WZ-INT - Unknown, reported as checksum
  WZ-OFFSET - Entry data offset in file
}
```

### WZ-OFFSET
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

## Image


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


Playlists


Directory location

Windows
```
C:\Users\Public\Documents\ROLI\Equator\Factory Library\Playlists
```

Extension: .equatorplaylist

Description:
These files are an XML file containing a list of 1 or more banks of patches to use.

Structure:
```
<?xml version="1.0" encoding="UTF-8"?>

<EQUATOR_PLAYLIST version="1.9.0.5f1afcc" uuid="unique...">
  <Playlist>
    <Entry Index="1,2,3" Uuid="The patches unique id."/>
  </Playlist>
</EQUATOR_PLAYLIST>
```

Duplicate entrys are ignored (Probably over-written).
Order of entrys in file does not appear to matter.

The index position and what it is for.
  0 is the Bank index.
  1 is unknown.
  2 is the instrument order in the bank.

I do not yet know what the index's mean.


Entry Uuid matches that of a sound.
If the Uuid was not found as a loaded sound then the program will display "!!! Preset Missing !!!"


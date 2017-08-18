Samples

Directory location

Windows
```
C:\Users\Public\Documents\ROLI\Equator\Factory Library\Samples
```

Each "Sample" is a directory containing many .roliaudio files and a .roliinstrument.

One .rolinstrument per sample directory is assumed so far but not proven yet.

The roliaudio files are named like so.
```<SampleName> <SampleNote>.roliaudio```
or like this
```<SampleName>-<UnknownA>-<UnknownB>-<SampleNote>.roliaudio```
Where A and B are three digits long padded to 3 on left with 0.
Not sure what that is for, could be pressure or volume the samples play at?

# .roliinstrument

This file is made up of

Header
```52 4F 4C 49 01 00 00 00``` Example: ```ROLI``` + Document Version Number as unsigned int?
Sample Uuid a text string NULL delimited Total length 33.

```
struct ROLIInstrument {
  char ROLI[4]; // ROLI
  unsigned int Version; // 1
  char Uuid[33]; // [UUID on wikipedia.](https://en.wikipedia.org/wiki/Universally_unique_identifier)
  ROLIInstrumentSample[ (TotalFileSize - 41) / ((44 * SampleCount) + TotalSumFileNameLengths) ]; // Yeah... basically just parse the file looking for NULL terminated sample file name. Keep reading data until you have nothing left to read.
}

// Size is 44 without sample file name.
struct ROLIInstrumentSample {
  string SampleFileName; // NULL delimited.
  unsigned int Unknown1;
  unsigned int Unknown2; // Velocity? (127 in most) 
  unsigned int Unknown2; // Velocity? (127 in most) 
}
```

Every sample record appears to end with this so far. ```00 00 80 3F```

Sample record data without filename appears to be consistently 44 bytes in length and that is all the data in the file.

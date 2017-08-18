Playlists


Directory location

Windows
```
C:\Users\Public\Documents\ROLI\Equator\Factory Library\Presets
```

Extension: .equatorpreset

Description:
These files are an XML file containing configuration for the Synth, Modulation Panel, Effects etc.

Structure:
```
<?xml version="1.0" encoding="UTF-8"?>

<EQUATOR_PRESET version="1.9.0" uuid="Preset UUID" tags="Comma Delimited tags"
                soundDialIndex="-1,-1">
  <MODMATRIX>
    <CONNECTION source="SourceName:Index" dest="DestName:Index" weight="1" mapping="0"/>
  </MODMATRIX>
  <PARAM id="Parameter ID" value="Parameter Value (Decimal)"/>
  <KEYTRACKING mode="2">
    <NODE pitch="0" amount="1"/>
    <NODE pitch="0.71" amount="1"/>
    <NODE pitch="0.82" amount="0.44"/>
    <NODE pitch="1" amount="0.46"/>
  </KEYTRACKING>
  <KEYTRACKING2/>
  <KEYTRACKING3/>
  <KEYTRACKING4 mode="2">
    <NODE pitch="0" amount="0"/>
    <NODE pitch="0.027" amount="0"/>
    <NODE pitch="1" amount="1"/>
  </KEYTRACKING4>
  <STRIKE0/>
  <STRIKE1/>
  <STRIKE2/>
  <STRIKE3/>
  <BEND0>
    <Point X="-1" Y="1" Coefficient="0"/>
    <Point X="0" Y="0" Coefficient="0"/>
    <Point X="1" Y="1"/>
  </BEND0>
  <BEND1/>
  <BEND2/>
  <BEND3/>
  <RISEY0>
    <Point X="-1" Y="-1" Coefficient="0"/>
    <Point X="0" Y="0" Coefficient="0.15"/>
    <Point X="0.65" Y="0.93" Coefficient="0"/>
    <Point X="1" Y="1"/>
  </RISEY0>
  <RISEY1/>
  <RISEY2/>
  <RISEY3/>
  <PRESS0>
    <Point X="0" Y="0" Coefficient="-0.375"/>
    <Point X="0.69" Y="0.90" Coefficient="0.4375"/>
    <Point X="1" Y="1" Coefficient="0"/>
  </PRESS0>
  <PRESS1/>
  <PRESS2/>
  <PRESS3/>
  <LIFT0/>
  <LIFT1/>
  <LIFT2/>
  <LIFT3/>
  <MacroToAliasState>
    <MAPPING MacroID="Macro:Index" AliasID="Alias ID"/>
  </MacroToAliasState>
  <MacroValues>
    <Macro:0 Value="0"/>
    <Macro:1 Value="0"/>
    <Macro:2 Value="0"/>
    <Macro:3 Value="0"/>
    <Macro:4 Value="0"/>
  </MacroValues>
  <SAMPLER>
    <Module_0>
      <Instrument UUID="Instrument UUID" Name="Name Shown"/>
    </Module_0>
    <Module_1>
      <Instrument UUID="Instrument UUID" Name="Name Shown"/>
    </Module_1>
  </SAMPLER>
  <PARAM id="Identifier"/>
  <TouchDimensionsConfiguration>
    <Sensitivities>
      <Strike Value="1"/>
      <Glide Value="1"/>
      <Slide Value="1"/>
      <Press Value="1"/>
      <Lift Value="1"/>
    </Sensitivities>
  </TouchDimensionsConfiguration>
</EQUATOR_PRESET>
```
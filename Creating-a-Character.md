# The Character
- Character files are found in `data/characters/<file>.xml`
- If a piece of information is not given, the engine will auto-assign the Default Value,
    - Ex. Missing option `isPlayer` will automatically give the character `dad` information.
```lua
-- EXAMPLE CHARACTER XML DATA FILE
<!DOCTYPE codename-engine-character>
<character isPlayer="false" isGF="false" x="0" y="0" camx="0" camy="0" holdTime="4" flipX="false" icon="charNAME" scale="1" antialiasing="true" sprite="charNAME">
    <anim name="idle"      anim="BF idle dance"   fps="24" loop="false" x="-5" y="0"/>
    <anim name="danceLeft" anim="GF Dancing Beat" fps="24" loop="false" x="0"  y="-9" indices="30,0,1,2,3,4,5,6,7,8,9,10,11,12,13,14" />
</character>
```

# Character Options
| Variable | Default Value | Information |
| --- | --- | --- |
| `isPlayer` | false | Determines whether the Character is meant to act like Boyfriend |
| `isGF` | false | Determines whether the Character is meant to act like Girlfriend |
| `x` | ??? | Global X Positional offset |
| `y` | ??? | Global Y Positional offset |
| `camx` | ??? | Global X Camera offset |
| `camy` | ??? | Global Y Camera offset |
| mhm | mhm |
| mhm | mhm |
| mhm | mhm |
| mhm | mhm |
| mhm | mhm |
| mhm | mhm |
| mhm | mhm |
| mhm | mhm |
| mhm | mhm |
| mhm | mhm |

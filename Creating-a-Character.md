wip one sec

making a template file so that you can see all of the shit, note some of them are optional

ill explain this stuff later


```lua
-- EXAMPLE CHARACTER XML DATA FILE

<!DOCTYPE codename-engine-character>
<character isPlayer="false" isGF="false" x="0" y="0" camx="0" camy="0" holdTime="4" flipX="false" icon="charNAME" scale="1" antialiasing="true" sprite="charNAME">
    <anim name="idle"      anim="BF idle dance"   fps="24" loop="false" x="-5" y="0"/>
    <anim name="danceLeft" anim="GF Dancing Beat" fps="24" loop="false" x="0"  y="-9" indices="30,0,1,2,3,4,5,6,7,8,9,10,11,12,13,14" />
</character>
```
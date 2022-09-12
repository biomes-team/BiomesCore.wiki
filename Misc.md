### CompRuinedWithoutWater

`BiomesCore.CompProperties_RuinedWithoutWater` is a comp that can replace the vanilla `CompProperties_TemperatureRuinable`. It functions the same way, except that items with this comp will also gradually ruin if left outside of water.

This can be used for eggs of aquatic creatures, requiring them to be stored in water.

```xml
<comps>
  <li Class="BiomesCore.CompProperties_RuinedWithoutWater">
	<minSafeTemperature>-1</minSafeTemperature>
	<maxSafeTemperature>32</maxSafeTemperature>
	<progressPerDegreePerTick>0.00001</progressPerDegreePerTick>
  </li>
</comps>
```

### CompDamageImmunities and CompHediffImmunities
Comps adding damage/hediff immunities to pawns, with an option to toggle text motes:

```xml
<comps>
  <li Class="Immunities.CompProperties_DamageImmunities">
    <throwText>true</throwText>
    <textColor>(255,200,200)</textColor>
    <textDuration>3</textDuration> <!-- In seconds -->
    <damageDefs>
      <li>AcidScratch</li>
      <li>AcidBurn</li>
    </damageDefs>
  </li>
  <li Class="Immunities.CompProperties_HediffImmunities">
    <throwText>true</throwText>
    <textColor>(0,255,0)</textColor>
    <textDuration>3</textDuration> <!-- In seconds -->
    <hediffDefs>
      <li>HedExt_Acid</li>
      <li>HedExt_AcidBurn</li>
    </hediffDefs>
  </li>
</comps>
```
Preview:

![vgy.me](https://i.vgy.me/OAdhxN.gif)
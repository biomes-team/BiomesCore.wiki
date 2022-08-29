### CompRuinedWithoutWater

`BiomesCore.CompProperties_RuinedWithoutWater` is a comp that can replace the vanilla `CompProperties_TemperatureRuinable`. It functions the same way, except that items with this comp will also gradually ruin if left outside of water.

This can be used for eggs of aquatic creatures, requiring them to be stored in water.

```
<comps>
  <li Class="BiomesCore.CompProperties_RuinedWithoutWater">
	<minSafeTemperature>-1</minSafeTemperature>
	<maxSafeTemperature>32</maxSafeTemperature>
	<progressPerDegreePerTick>0.00001</progressPerDegreePerTick>
  </li>
</comps>
```
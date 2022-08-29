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

### CompPackHunter

`BiomesCore.CompProperties_PackHunter` makes predators hunt in groups. Specifically, when one of them starts hunting, all other pawns of the same type within configurable range will join the hunt.

```
<comps>
  <li Class="BiomesCore.CompProperties_PackHunter">
	<joinHuntRange>24</joinHuntRange>
  </li>
</comps>
```

### CompEvolveAtFixedAge

`BiomesCore.CompProperties_EvolveAtFixedAge` can be used to make a creature turn into another creature or thing at a given biological age.
Either set `evolveIntoPawnKindDef` if it should evolve into a living creature (pawn), or `evolveIntoThingDef` if it should evolve into an inanimate object. In the former case, faction and gender will be carried over to the new pawn, but nothing else.

```
<comps>
  <li Class="BiomesCore.CompProperties_EvolveAtFixedAge">

	<!-- only use one of these two: -->
	<evolveIntoPawnKindDef>SomePawnKindDef</evolveIntoPawnKindDef>
	<evolveIntoThingDef>SomeThingDef</evolveIntoThingDef>

	<ageInDays>600</ageInDays>
	<carryOverAge>false</carryOverAge>

	<filthAmount>10</filthAmount>
	<filthDef>Filth_AmnioticFluid</filthDef>
	<evolveSound>Hive_Spawn</evolveSound>

	<inspectionStringKey>SomeTranslationKey</inspectionStringKey>
  </li>
</comps>
```

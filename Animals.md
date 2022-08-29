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

### Animal Control
`Animal control allows for making a creature feed on blood from living creatures or off of terrain. When a creature feeds on the blood of another, it does not cause them to aggro. The latter is best used for creatures too small to feasily harm a plant or that would eat things too small to see in game, such as bugs.
<Defs>
	<JobDef>
		<defName>BC_BottomFeeder</defName>
		<driverClass>BiomesCore.JobDriver_BottomFeeder</driverClass>
		<reportString>eating.</reportString>
		<allowOpportunisticPrefix>true</allowOpportunisticPrefix>
	</JobDef>

	<JobDef>
		<defName>BC_BloodDrinking</defName>
		<driverClass>BiomesCore.JobDriver_BloodDrinking</driverClass>
		<reportString>blood drinking from TargetA.</reportString>
		<allowOpportunisticPrefix>true</allowOpportunisticPrefix>
	</JobDef>
</Defs>
```

### Filth Eating
`Allows for a creature to eat filth and gain hunger upon doing so. Great for anything that likes to eat detritus or gross stuff!


### CompAnimalThingSpawner
This comp is made for animals that spawn items. Items dropped by wild animals outside the home area are forbidden, items spawned in the home area or by tame animals are not.
```
<li Class="BiomesCore.ThingComponents.CompProperties_AnimalThingSpawner">
	<thingToSpawn>BMT_DinoFeather</thingToSpawn>
	<spawnCount>10</spawnCount>
	<spawnIntervalRange>750000~900000</spawnIntervalRange>
	<saveKeysPrefix>DinoFeather</saveKeysPrefix>
</li>
```
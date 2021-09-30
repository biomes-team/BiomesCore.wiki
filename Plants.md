Add this modExtension to the plant ThingDef to enable custom plant control! These are the defaults:

```
<modExtensions>
	<li Class="BiomesCore.DefModExtensions.Biomes_PlantControl">
	<!-- How the plant grows -->
		<needsRest>true</needsRest>
		<growingHours>0.25~0.8</growingHours>
		
	<!-- Where the plant grows -->
		<allowOnLand>false</allowOnLand>
		<allowInBoggy>false</allowInBoggy>
		<allowOnDry>false</allowOnDry>
		<allowInSandy>false</allowInSandy>
		
		<allowInCave>false</allowInCave>
		<allowInBuilding>false</allowInBuilding>
		<allowOutside>true</allowOutside>
		 
		<allowOnDry>true</allowOnDry>
		
		<!-- Water plants -->
		<allowInWater>false</allowInWater>
		<allowInFresh>false</allowInFresh>
		<allowInSalty>false</allowInSalty>
		<allowInShallow>false</allowInShallow>
		<allowInDeep>false</allowInDeep>
		<allowInChestDeep>false</allowInChestDeep>
	</li>
</modExtensions>
```
# Islands

Add this to your BiomeDef to make it generate as an island:

```
<modExtensions>
<li Class="BiomesCore.DefModExtensions.BiomesMap">
        <isIsland>true</isIsland>
	<islandShapes>
		<li>Smooth</li>
		<li>Rough</li>
		<li>Crescent</li>
		<li>Pair</li>
	</islandShapes>
        <allowBeach>false</allowBeach>
	<hasScatterables>true</hasScatterables>	
</li>
</modExtensions>
```

`BiomesCore.DefModExtensions.BiomesMap` is the modExtension that gives you access to the map generating tools.

`<isIsland>true</isIsland>` generates your map as an island. It does this using the fertility grid, with higher "fertility" values towards the center. See the terrainsByFertility section in any Biomes! Islands biome for an example of how this works.

`<islandShapes>` is a list of shapes you want to use. By default, all island shapes are included and randomized. Your options are:
Large single island: Smooth, Rough, and Crescent
Multiple islands: Pair, Cluster, and Broken

`<allowBeach>false</allowBeach>` stops the vanilla map generation from pasting a beach onto coastal maps or island maps

`<hasScatterables>true</hasScatterables>` Vanilla map generation will disable ruins, ancient dangers, and steam geysers on maps that are out in the ocean below sea level. Set true to re-enable these if needed. 
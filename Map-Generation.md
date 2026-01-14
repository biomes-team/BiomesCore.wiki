# Islands

Add this to your BiomeDef to make it generate as an island:

```xml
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
* Large single island: [Smooth](https://imgur.com/eA4hSmX), [Rough](https://imgur.com/iCTf1xv), and [Crescent](https://imgur.com/XJJmyCX)
* Multiple islands: [Pair](https://imgur.com/L3HEXlx), [Cluster](https://imgur.com/2I6OC1h), and [Broken](https://imgur.com/Yo9UsWL)

`<allowBeach>false</allowBeach>` stops the vanilla map generation from [pasting a beach](https://imgur.com/vwnCqLJ) onto coastal maps or island maps

`<hasScatterables>true</hasScatterables>` Vanilla map generation will disable ruins, ancient dangers, and steam geysers on maps that are out in the ocean below sea level. Set true to re-enable these if needed. 

# Oasis

```xml
<modExtensions>
<li Class="BiomesCore.DefModExtensions.BiomesMap">
        <isOasis>true</isOasis>
</li>
</modExtensions>
```

Same modExtension as before, this time with the Oasis tag. This will generate a large shape in the center for a lake, and will push hills slightly towards the edges of the map.

[Example maps](https://imgur.com/E428jZR)

BiomesMap modextension:
removed isOasis flag
added tags: oasisOuterTerrain, oasisShoreTerrain, oasisShallowTerrain, oasisDeepTerrain
added tag oasisCtrVarPct: % of map from center, that the center of the oasis can be. 50% would allow the oasis to be at the edge of the map, 0 would require that it's centered.
added tag oasisSizeMapPct: approx % of map size the oasis can be. It's a range.

GenSteps:
split GenStep_Oasis into GenStep_OasisElevation and GenStep_OasisTerrain
added defs for both of those gensteps

Example of new Oasis modextension:
```xml
<modExtensions>
    <li Class="BiomesCore.DefModExtensions.BiomesMap">

        <oasisOuterTerrain>Soil</oasisOuterTerrain>
        <oasisShoreTerrain>SoilRich</oasisShoreTerrain>
        <oasisShallowTerrain>WaterShallow</oasisShallowTerrain>
        <oasisDeepTerrain>WaterDeep</oasisDeepTerrain>

        <oasisCtrVarPct>15</oasisCtrVarPct>
        <oasisSizeMapPct>40~70</oasisSizeMapPct>
        
        <overlayTexturePath>BMT_Oasis/World/MapGraphics/Oasis</overlayTexturePath>
    </li>
</modExtensions>
```
It's still the BiomesMap modextension but using all the new tags
```xml
<extraGenSteps>
  <li>BMT_GenstepOasisElevation</li>
  <li>BMT_GenstepOasisTerrain</li>
</extraGenSteps>
``` 
New gensteps used like this
BMT_GenstepOasisElevation - makes mountains lower inside the oasis and slightly higher outside the oasis
BMT_GenstepOasisTerrain - generates the terrain of the oasis 
The 2 gensteps are linked, so the center point and size will be shared between them for any given map


# Caverns

```xml
<modExtensions>
<li Class="BiomesCore.DefModExtensions.BiomesMap">
	<isCavern>true</isCavern>
	<cavernShapes>
		<li>Vanilla</li>
		<li>TunnelNetwork</li>
		<li>Smooth</li>
		<li>Tubes</li>
		<li>LargeChambers</li>
		<li>SmallChambers</li>
	</cavernShapes>
</li>
</modExtensions>
```

Cavern maps will be fully roofed. Toxic Fallout and Eclipse are blocked from occurring on Cavern maps.

The "vanilla" cavern shape option will generate a vanilla map with vanilla mountains, but roofed. Here are what the other shape options look like: https://imgur.com/a/zHGelkW

# Misc

This mod extension can be added to ore, to limit what biomes it can spawn in
```xml
<modExtensions>
<li Class="BiomesCore.DefModExtensions.BiomesMap">
	<allowedBiomes>
		<li>TemperateForest</li>
		<li>TemperateSwamp</li>
	</allowedBiomes>
</li>
</modExtensions>

Special terrain in Biomes! Core:
Lava, Def name is "Terrain_NaturalTerrain", properties are heat and light production, damage to anything within 1 tile, and setting fire to flammable things within 1 tile.
```
# Terrain Control

This system precisely controls which terrain a plant may grow on. It allows plants to be restricted to any type of terrain, in any combination.
It works through a string list added to both the terrain def and the plant def with a modextension.

Let's start with terrain:
```xml
<Operation Class="PatchOperationAddModExtension">
  <xpath>/Defs/TerrainDef[defName = "WaterShallow"]</xpath>
  <value>
  <li Class="BiomesCore.DefModExtensions.Biomes_PlantControl">
    <terrainTags>
      <li>Water</li>
      <li>Shallow</li>
      <li>Fresh</li>
    </terrainTags>
  </li>
  </value>
</Operation>
```
In the above patch, we add the `Biomes_PlantControl` modextension to the terrain `WaterShallow`.
Inside the modextension, we add the `terrainTags` list, which then in turn is given the tags `Water`,`Shallow`, and `Fresh`.
Worth noting here is that `terrainTags` will accept literally any string.

After that, we need to add the modextension to our plant. To understand how that works, let's look at the xml def for the lilypad in the chromatic oasis biome:
```xml
    <modExtensions>
        <li Class="BiomesCore.DefModExtensions.Biomes_PlantControl">
			<terrainTags>
				<li>Water</li>
				<li>Fresh</li>
				<li>Shallow</li>
				<li>ChestDeep</li>
				<li>Deep</li>
			</terrainTags>
        </li>
    </modExtensions>
```
Since the lilypad is a new plant, we add the modextension directly to the plant def. However, you can of course also patch it like we did with the terrain.
The modextension is once again `Biomes_PlantControl`, which once again contains `terrainTags`. The important thing here is that the lilypad must have all the tags that the shallow water does. As we can see, the tags on the lilypad are `Water`, `Fresh`, `Shallow`, `ChestDeep`, and `Deep`.
All the needed tags are present, as well as a few others. Once again, remember that you can give the terrain literally any string as a tag, and so long as the plant has a matching tag, it will be able to grow on that terrain.

You can use this system to define terrains outside the "standard" tags we use in Biomes!, which are currently:
```xml
Water
Soil
Deep
ChestDeep
Shallow
Fresh
Salty
Sandy
Boggy
Muddy
Rocky
Loose
Solid
Icy
```

# Other Plant Control
`<growingHours>0.25~0.8</growingHours>` This tag controls when your plant grows and when its rest period is. If you leave out this tag, it will default to vanilla growing hours. Use this for nocturnal plants!

`<needsRest>true</needsRest>` Controls whether your plant has a resting period at all.

# ThingComps

### CompPlantGraphicPerBiome

Plants with this comp can have different graphics in different biomes.

```xml
<li Class="BiomesCore.ThingComponents.CompProperties_CompPlantGraphicPerBiome">
	<graphicsPerBiome>
		<li Class="BiomesCore.ThingComponents.BiomeGraphics">
			<biomes>
				<li>BMT_CrystalCaverns</li>
				<li>BMT_FungalForest</li>
				<li>BMT_EarthenDepths</li>
			</biomes>
			<graphicPath>BMT_Caverns/Things/Plant/Gauranlen/GauranlenMushroomPod</graphicPath>
			<sowingGraphicPath>Things/Plant/CornPlant_Immature</sowingGraphicPath>
			<leaflessGraphicPath>Things/Plant/Ambrosia_Leafless</leaflessGraphicPath>
			<immatureGraphicPath>Things/Plant/Ambrosia_Immature</immatureGraphicPath>
			<pollutedGraphicPath>Things/Plant/ShrubLow_Polluted</pollutedGraphicPath>
		</li>
		<li Class="BiomesCore.ThingComponents.BiomeGraphics">
			<biomes>
				<li>TemperateForest</li>
				<li MayRequire="biomesteam.biomesislands">BiomesIslands_TemperateIsland</li>
			</biomes>
			<graphicPath>BMT_Caverns/Things/Plant/Gauranlen/GauranlenTemperatePod</graphicPath>
		</li>
	</graphicsPerBiome>
</li>
```
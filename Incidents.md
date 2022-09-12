Biomes! Core includes code for several incidents, which you can access and customize through xml.

# Plant Sprout

An incident similar to Ambrosia Sprout, but customizable. The incident def is the same as a vanilla incident def, but with 3 added tags. Here is an example def: 

```xml
<PlantSproutIncidentDef>
	<plant>BMT_Ambrosyx</plant>
	<amount>10~20</amount>
	<ignoreSeason>true</ignoreSeason>

	<defName>AmbrosyxSprout</defName>
	<label>ambrosyx sprout</label>
	<category>Misc</category>
	<targetTags>
		<li>Map_PlayerHome</li>
	</targetTags>
	<workerClass>BiomesCore.IncidentWorker_PlantSprout</workerClass>
	<baseChance>1.0</baseChance>
	<letterLabel>Ambrosyx sprout</letterLabel>
	<letterText>A grove of the mysterious ambrosia bush has sprouted nearby! If you wait for the plants to grow, you'll be able to harvest the delicious, pleasurable, and slightly addictive fruit.</letterText>
	<letterDef>PositiveEvent</letterDef>
	<allowedBiomes>
		<li>BMT_FungalForest</li>
		<li>BMT_ShallowCave</li>
	</allowedBiomes>
</PlantSproutIncidentDef>

```


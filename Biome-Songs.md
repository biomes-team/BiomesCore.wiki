# Biome Specific Songs

In order to generate songs that will only play on specific biomes, one needs to add the `BiomesCore.DefModExtensions.Song_MapRestrictions` extension to their song. This will enable the ability to restrict the biomes a song is automatically played in. Below is an example song that only plays on tropical type biomes.

```
  <SongDef>
    <clipPath>TropicThunder</clipPath>
    <allowedTimeOfDay>Day</allowedTimeOfDay>
    <modExtensions>
        <li Class="BiomesCore.DefModExtensions.Song_MapRestrictions">
            <biomeDefNameRestrictions>
                <li>TropicalSwamp</li>
                <li>TropicalRainforest</li>
                <li>BiomesIslands_TropicalIsland</li>
                <li>BiomesIslands_TropicalArchipelago</li>
            </biomeDefNameRestrictions>
        </li>
    </modExtensions>
  </SongDef>
```
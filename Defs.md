### BMT_GeneDef

GeneDef allows you to set a custom background. Supports up to 4 background variations: Endogene, Xenogene, Archite Endogene, and Archite Xenogene.

By default, `backgroundEndogenePath`, `backgroundXenogenePath`, `backgroundArchiteEndogenePath`, and `backgroundArchiteXenogenePath` are used. If `backgroundPath` is specified, they are ignored.

`backgroundPath` - Allows to set a general background ignoring the gene type.

`backgroundEndogenePath` - Natural endogene.
`backgroundXenogenePath` - Natural xenogene.
`backgroundArchiteEndogenePath` - Archite endogene.
`backgroundArchiteXenogenePath` - Archite xenogene.

```xml
  <BiomesCore.Defs.BMT_GeneDef>
	<defName>NewGene</defName>
	<label>GENE WITH BACKGROUND</label>
	<description>TEST</description>
	<!-- custom background path. Used for all type genes (endogene/xenogene/archite) -->
	<backgroundPath>UI/Xenotype/GeneBackground_Mushkin</backgroundPath>
	<!-- Used if backgroundPath is empty -->
	<!-- <backgroundEndogenePath>UI/Xenotype/GeneBackground_Mushkin</backgroundEndogenePath> -->
	<!-- <backgroundXenogenePath>UI/Xenotype/GeneBackground_Mushkin</backgroundXenogenePath> -->
	<!-- <backgroundArchiteEndogenePath>UI/Xenotype/GeneBackground_Mushkin</backgroundArchiteEndogenePath> -->
	<!-- <backgroundArchiteXenogenePath>UI/Xenotype/GeneBackground_Mushkin</backgroundArchiteXenogenePath> -->
	<!-- Used if backgroundPath is empty -->
	<iconPath>UI/Gene/NewGene</iconPath>
  </BiomesCore.Defs.BMT_GeneDef>
```

Example `backgroundPath` (PL and Mushkins):

<img width="502" height="386" alt="image" src="https://github.com/user-attachments/assets/7ebbb953-d2ee-45d0-a982-db84b4543164" />
 
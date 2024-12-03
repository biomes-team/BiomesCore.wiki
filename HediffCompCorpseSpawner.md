Spawns creatures upon pawn death. Example XML below to show usage

`  <HediffDef>
    <defName>TEST_beaveritis</defName>
    <label>beaveritis</label>
    <description>spawns beaver on death</description>
	<hediffClass>HediffWithComps</hediffClass>
    <defaultLabelColor>(0.9, 1.0, 0.35)</defaultLabelColor>
    <comps>
      <li Class="CorpseExploder.HediffCompProperties_CorpseSpawner">
        <pawn>Alphabeaver</pawn> <!-- must be set to a pawnkinddef -->
		<pawnCountRange>3~8</pawnCountRange> <!-- default 1 -->
		<bloodCountRange>16~30</bloodCountRange> <!-- default 3~6 -->
		<bloodRadius>3</bloodRadius> <!-- default 2 -->
		<forceParentFaction>false</forceParentFaction> <!-- default false -->
		<bloodDef>Filth_Blood</bloodDef> <!-- default Filth_Blood -->
      </li>
    </comps>
  </HediffDef>
`
## Stamper ##

Supports IIngredient for the input. Supports any IIngredient as valid ingredient for <stamp> now.
`mods.embers.Stamper.add(<output>,<liquid>,<stamp>,<input>);`  
`mods.embers.Stamper.remove(<output>);`

## Mixer ##

Important thing to note is that there's only 4 inputs on the centrifuge, but JEI only shows 3 inputs.
`mods.embers.Mixer.add(<outputfluid>,[<inputfluid1>,<inputfluid2>,<inputfluid3>,...]);`  
`mods.embers.Mixer.remove(<outputfluid>);`

## Melter ##

Supports OreDict.
`mods.embers.Melter.add(<outputfluid>,<input>);`  
`mods.embers.Melter.remove(<input>);`
`mods.embers.Melter.remove(<outputfluid>);`

## Dawnstone Anvil ##

Supports IIngredient. Bin underneath can catch only one of the outputs!
`mods.embers.DawnstoneAnvil.add([<output1>,<output2>,...],<inputBottom>,<inputTop>);`

## Exchange Tablet ##

Supports any IIngredient now.
aspect1, aspect2, ... must be String. (ex: `"iron"`)
range1, range2, ... must be IntRange! (ex: `14 to 64`) 
(Consult CraftTweaker documentation for more information on zenscript types)  
`mods.embers.Alchemy.add(<output>,[<inputCenter>,<inputSide1>,<inputSide2>,<inputSide3>,<inputSide4>],{<aspect1>:<range1>,<aspect2>:<range2>,...});`  
`mods.embers.Alchemy.remove(<output>);`

## Alchemical Mixer ##

Ash is not consumed.
Important thing to note is that there's only 4 inputs on the centrifuge, JEI properly shows all 4 inputs.
aspect1, aspect2, ... must be String. (ex: `"iron"`)
range1, range2, ... must be IntRange! (ex: `14 to 64`) 
(Consult CraftTweaker documentation for more information on zenscript types)
`mods.soot.AlchemicalMixer.add(<outputfluid>,[<inputfluid1>,<inputfluid2>,<inputfluid3>,...],{<aspect1>:<range1>,<aspect2>:<range2>,...});`  
`mods.soot.AlchemicalMixer.remove(<outputfluid>);`
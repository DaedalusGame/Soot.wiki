## Stamper ##

Supports OreDict for the input. Only supports Embers stamps as valid itemstacks for <stamp>.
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

Does not support IOreDictEntry! But I believe it will check the stack oredict.
iron,copper,lead,silver,dawnstone must be IntRanges! (ex: `14 to 64`) 
(Consult CraftTweaker documentation for more information on zenscript types)  
`mods.embers.Alchemy.add(<output>,[<inputCenter>,<inputSide1>,<inputSide2>,<inputSide3>,<inputSide4>],iron,copper,lead,silver,dawnstone);`  
`mods.embers.Alchemy.remove(<output>);`

## Alchemical Mixer ##

Ash is not consumed.
Important thing to note is that there's only 4 inputs on the centrifuge, JEI properly shows all 4 inputs.
iron,copper,lead,silver,dawnstone must be IntRanges! (ex: `14 to 64`) 
(Consult CraftTweaker documentation for more information on zenscript types)
`mods.soot.AlchemicalMixer.add(<outputfluid>,[<inputfluid1>,<inputfluid2>,<inputfluid3>,...],iron,copper,lead,silver,dawnstone);`  
`mods.soot.AlchemicalMixer.remove(<outputfluid>);`
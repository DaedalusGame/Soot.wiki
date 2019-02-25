## Alchemical Mixer ##

Ash is not consumed.
Important thing to note is that there's only 4 inputs on the centrifuge, JEI properly shows all 4 inputs.
aspect1, aspect2, ... must be String. (ex: `"iron"`)
range1, range2, ... must be IntRange! (ex: `14 to 64`) 
(Consult CraftTweaker documentation for more information on zenscript types)
`mods.soot.AlchemicalMixer.add(<outputfluid>,[<inputfluid1>,<inputfluid2>,<inputfluid3>,...],{<aspect1>:<range1>,<aspect2>:<range2>,...});`  
`mods.soot.AlchemicalMixer.remove(<outputfluid>);`
## Theme
You wake up in a white room and you do not know how you got there. The room has six exits but someones are blocked. Every some actions, you feel that the room has been moved. 

The player are closed inside a big 3x3 cube with nine mini cubes/rooms inside it in movement (every some inputs). The big one only has an exit and the little ones have 6 exits.

Your goal is to get out of the big cube.

## Map

There are nine rooms inside a big 3x3 cube connected as showed above:

<blockquote class="imgur-embed-pub" lang="en" data-id="wspZMBe"><a href="//imgur.com/wspZMBe"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

## Gameplay
You will start in the C room and you have to go to the H room, where there is the exit, but the rooms change its position. Every three inputs, the rooms change its position with other rooms accordingly with the following scheme:

A -> B -> C -> A  
D -> E -> F -> D  
G -> H -> I -> G  

After three movements all return to their starting position. So, the rooms has a code formed by nine numbers. With that numbers and with the number of times that the rooms have changed, you can know which is your position inside the 3x3 cube. Assuming room A on the (0,0,0) position. 

Moreover, some rooms have traps and items to avoid die with that traps. So, you can use the following commands to get to the exit. 

`help` -> To print the possible commands and its description.  
`info` -> To print information which might give some idea of what the game is about.  
`quit` or `q` -> To ask whether you wish to continue playing.  
`inventory` or `i` -> To list the objects in your possession.  
`look` or `l` -> To print a description of your surroundings.  
`diagnose` -> To report your status.  
`take someObject` -> To put someObject on your inventory.  
`equip someObject` -> To equip an object from your inventory. You can only equip one item.  
`unequip` -> To unequip the equiped item and put it in your inventory again.  
`drop someObject` -> To drop someObject from your inventory in the current room.  
`goto [north|east|west|south|up|down]` -> To show the identification of the room that you want to go and ask whether you are sure to go to that room.  
`open someObject` -> To open someObject in the actual room.  
`use someObject` -> To consume someObject from your inventory.  
`put someObject1 inside someObject2` -> To put the someObject1 inside the someObject2.  
 








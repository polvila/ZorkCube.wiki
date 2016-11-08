# ZORKCUBE

## Theme
You wake up in a white room and you do not know how you got there. The room has six exits but someones are blocked. Every some actions, you feel that the room has been moved. 

The player are closed inside a big 3x3 cube with nine mini cubes/rooms inside it in movement (every some inputs). The big one only has an exit and the little ones have 6 exits.

Your goal is to get out of the big cube.

## Map

There are nine rooms inside a big 3x3 cube connected as showed above:



## Gameplay
You will start in the C room and you have to go to the H room, where there is the exit, but the rooms change its position. Every three inputs, the rooms change the position with other rooms accordingly with the following scheme:

A -> B -> C -> A  
D -> E -> F -> D  
G -> H -> I -> G  

After three movements all return to their starting position. So, the rooms has a code formed by nine numbers. With that numbers and with the number of times that the rooms have changed, you can know which is your position inside the 3x3 cube. Assuming room A on the (0,0,0) position. 

Moreover, some rooms have traps and items to avoid die with that traps. So, you can use the following commands to get to the exit. 

`help` -> To show the possible commands.
`look` or `l` -> To see all the elements in the room.





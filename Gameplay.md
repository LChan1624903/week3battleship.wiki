# Gameplay 
### Written by Alec Bramham

Each grid will be 10x10 squares, as has been the case for many Battleship games. The grid references will be A-J on the X axis, and 1-10 on the Y axis. Ships have to be placed fully inside the grid. There cannot be one or two segments of a ship outside the grid. Firing shots will be done by either clicking the mouse on the square you wish to target, or typing in a grid reference (eg. F5).

When a player selects a square to target, the game will run an if statement. (pseudocode below)
> If the targeted square intersects with an enemy ship,  
> change the state of that square to "Red"  
> else if the targeted square does not intersect with an enemy ship  
> change the state of that square to "White"  
> else if the targeted square already has state "Red" or "White"
> tell the user that their selection is invalid  
> else tell the user that their selection is invalid.


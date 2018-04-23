# Planet Demo
The planet demo is a demo for our integration between the main game and planets.

## Why?
it allows us to free up load time, an simplify the design proccess of all of the components before we merge it into the main game. it also allows you to experiment and give feedback on what you think should change.

## How do you use it?
controls are as follows:  
**W,A,S,D** > Movement  
**SPACE** > Jump  
**Left Mouse** > Destroy  
**Right Mouse** > Place  
**CAPSLOCK** > Toggle Placement Mode  
**1-7** > Block Selection  

## What are the currently implemented blocks?
Currently, there are 7 different blocks implemented. here they are, in a list, ordered from 1-7. they are also visible at the bottom left of the screen, numbered accordingly:  
### Conveyor
Does what you would expect a conveyor to do... push things. the direction you are facing when you place it is the direction it will push things.
### Crate (Trash-Can)
This block destroys any physics object that touches it.
### Structure Block
This block is purely for building structures for your factory blocks to go on to.
### Light
Lights things up. cant explain it any simpler than that
### Ore Spawner
This block spawns ores directly under it. **Warning, do not place alot of these facing into blocks, it will lag the game out eventually**
### Furnace
This block smelts things. its use is explained further down below in the recipes section. input is from the left, output is from the right. **Do not overflow input with objects, objects will start flying into space after a certain point**
### Ore
this is a place-able ore block, for testing your conveyor belts. can be destroyed.
## How do you craft things?
at the moment, there are only two crafting recipes, both consisting of smelting. here is a tree representing them.  
**ORE -> INGOT -> PLATE**
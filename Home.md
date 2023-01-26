# Welcome to the Owl wiki!

## Introduction
Owl is the concept for a real-time, tactical strategy game. With a battle system somewhere between Final Fantasy Tactics, Dota, and Starcraft. This is combined with complex invisible RPG character development.

## Setting
The game doesn't have a decided setting, but the current criteria for the setting are:
- Follows/Controls a team of characters
- Team has battles with AI controlled groups of enemies, trains, buys in towns/settlements/villages

## Mechanics

### Battles
The current idea for battle mechanics is "Real time, long cooldowns". This concept is supposed to lend some of the feel of tactical positional strategy but also take on some of the fluidity of RTS games.
Current criteria for mechanics are:
- Simple RTS movement: right click where you want a unit to go
- Cooldown after movement to perform other actions
- Cooldown after attacking
- Movement/attacking uses generic "Energy"
- Energy can be regained by standing still and not acting
- Details of attack such as miss chance, damage, etc. are decided by character's stats but are invisible to the player except by the outcome.

### Town
In between battles, the player has the opportunity to train their characters. Right now the idea is to simply assign them to a place in the town. At that place they will spend some time based on stats and other things. In that place, they will gain stats whose numbers are invisible to the player but should be intuitive based on the type of place. 
Example:
The player assigns a character to an archery range.
The character gains aim and dexterity for every unit time spent their
The character leaves after 2 hours, a number based on their patience stat
All of these numbers are invisible to the player except upon going into battle and noticing an improvement in hit chance

### Stats
Characters' abilities in battle and in the town as well are decided by a large number of Stats. These stats have complex interactions to result in concrete numbers such as Move Speed or Learning Coefficient.

## Vertical Slice Game Loop
1. Click Start Game
2. Introduced to 4 team members through a simple bio with some gun/armor info. No numbers.
3. Click go to first battle
4. First battle is somewhat predictable, easy, should show controls.
5. Upon Victory: Awarded Money: GOTO 7
6. Upon Loss: Go to Start Game Screen
7. In Town for 60 seconds. Drag teammates to buildings. They stay for a certain amount of time then pop out when done. Can also buy some basic armor/guns
8. Equip phase: Equip characters with available items (Time limited?)
9. Second battle more random, harder. Should showcase things trained for somehow?
10. Awarded Money and one random item.
11. In Town again for limited time.
12. Equip phase
13. Third and final battle. Should be a randomly high stat character serving as a boss.
14. On win: Congrats
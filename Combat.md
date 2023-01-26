# Introduction
Combat in Owl is intended to have the positioning and strategy of turn based, tactical games, but have some of the fluidity of real time games such as Dota or starcraft. It should accomplish this through cooldowns of actions and energy depletion/regeneration. This will limit the mechanical focus of the game while opening up strategy.

# Setting
Combat is to take place in areas with a similar feeling of scale as a chess board. Similar in that everyone's in fairly close range of each other, dissimilar in that there won't be discrete movement. It is currently supposed to be a "Complete information" system in that there's no fog of war.

## Obstacles/Cover
It is likely that there will be various obstacles in these battle areas providing cover and preventing movement. A decision that needs to be made as far as how many states of cover there will be. In some games you're either in cover from a particular enemy and nothing he can do outside of moving will affect that, or you're not. In some games there's partial cover which gives a 50% miss chance. 
One, rather complex idea is to shoot a random ray from the enemy to the covered character. If it hits, call it a hit.
Another idea is to give objects flat cover probability multipliers.

Deployable cover is an interesting idea to disrupt state mid game.

# Enemies
Enemy concepts are not very developed but this is a place to put thoughts of possibilities.

- Randomized traits, changing speed, damage, size?
- Stationary enemies?
- Vertical axis? Underground? Above?

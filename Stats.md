# Introduction

Stats are what differentiate characters. They are hidden numbers representing character/physical traits of the character. Stats should correspond to intuitive, "fundamental" human traits such as Patience or Strength. These should all interact together in different ways to affect the way the character interacts with the world around it. The player should learn about the character through these interactions, not through the numbers.

Stats, in most cases should be 1.0 for average case and deviate from that based on training etc. The idea is that they can be used as generic normalized multipliers.

# Primary Stats

Primary Stats are the building blocks of behavior affecting numbers. For instance, things that are directly evident in the game, such as move speed, should be a result of combining Primary Stats such as Move Speed = Agility*Energy/Size.
Current theorized Primary Stats:

- Agility: concept is self explanatory, but should affect general speed of doing things
- Dexterity: should affect fidgety, small, precise things
- Strength: should affect Character's effectiveness in being forceful
- Intelligence: should affect character's learning, teaching
- Patience: should affect character's ability to stick to something, teaching
- Friendliness: should affect general interactions with others
- Base Size: should affect character's visibility and movement
- Stamina: should affect character's ability to do physical things for longer times
- Age: should scale other stats. possibly make physical stats worse and mental stats better.
- Temperature Sensibility: should scale other stats based on temperature
- Magic: should affect character's ability to learn/do magic
- Pride: should affect learning, interacting with others
- Anxiety: should affect character's stats in stressful situations
- Observation: should affect character's general effectiveness
- Energy: current fraction of stamina available

# Secondary Stats

Secondary Stats are resultant calculations of primary stats that the game uses to decide things for the character

- Anxiety Coefficient: Should be 0-1 representation of degradation of ability from anxiety
  - Could be affected by number of enemies, number of teammates, amount of reward?
- Temperature Coefficient: Should be 0-1. In ideal temperatures for character, should be 1.
  - 1/abs((Ideal Temperature) - (Current Temperature) + 1)
- Move Speed: should be affected by temperature, and by energy only a little
  - Agility*(Temperature Coefficient)*pow(Energy, 0.2)/(Equipment Size Coefficient)
- Melee Attack Speed: should be affected by temperature, and by energy only a little
  - Agility*Strength*(Temperature Coefficient)*pow(Energy, 0.2)/(Equipment Size Coefficient)
- Ranged Attack Speed: should be affected by temperature, and by energy only a little
  - Agility*Dexterity*(Temperature Coefficient)*pow(Energy, 0.2)*(Anxiety Coefficient)
- Size
  - (Base Size)*Strength*(Armor Size Coefficient)
- Learning Coefficient
  - Patience*Intelligence*Observation/(Pride*Temper)
- Teaching Coefficient of STAT
  - Patience*Intelligence*Observation*Friendliness*STAT/temper
- Max Health
  - Strength*Stamina
- Cooldown after movement:
  - 1/(Stamina*Dexterity*(Anxiety Coefficient)*pow(Energy, X))
- Energy regen:
  - Strength*(Stamina/100.0)*(Temperature Coefficient)


# Training
Stats can be increased through usage in battle or by training in town. The rate at which traits are trained is a little different for each skill but most "learning curves" (very literal in this context) are based on a sigmoid function. The idea is that something is slow/hard to learn at first, then as you pass a certain comfort threshold you learn a lot and get better fast. As you approach the skill ceiling you start to learn slower. So generally skills scale with (time increment)*(1 - sigmoid(current_skill_value)). This should be applied for small increments in time.


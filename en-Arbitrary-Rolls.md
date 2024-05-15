# Arbitrary Rolls 

Usually rolls in Earthdawn are either Actions or Effects. Most of those rolls will be triggered by abilities, attributes or other optionas, but sometimes it might be necessary to roll a certain step outside of the character context. There are several different options and use cases to roll those arbitrary rolls

## Dice symbol [#400](https://github.com/patrickmohrmann/earthdawn4eV2/issues/400)

by clicking the dice symbol above the chat command window, a small roll prompt will appear with only four options to enter ( step, difficulty, karma and devotion). For Karma and devotion, the step can be chosen as usual, but is set to step 4 for Karma and 3 for devotion by default.

![image](https://github.com/patrickmohrmann/earthdawn4eV2/assets/76265425/2cb06474-337f-4d32-b106-3325b897ec33)

## Journal Rolls [#402](https://github.com/patrickmohrmann/earthdawn4eV2/issues/402)

it is possible to create arbitrary Rolls inside a journal. This can be used to prepare adventures ahead.
by entering 

@Roll(/s <STEP>)(<DESCRIPTION>)

an entry is created in the journal page indicating that it is a clickable arbitrary roll

![image](https://github.com/patrickmohrmann/earthdawn4eV2/assets/76265425/da7cd787-638a-4794-a87f-9eebab981ee4)

clicking this roll will create a roll and a chat message. there will not be a roll prompt but instead the roll will be executed directly. The Description will be shown in the chat message as part of the content.

Journal Rolls do not have a difficulty

## Chat Rolls [#401](https://github.com/patrickmohrmann/earthdawn4eV2/issues/401)

the third option to create an arbitrary roll is by entering a step command into the chat command window. 

/s <STEP>

this will create a roll with the entered step.

Chat Rolls do not have a difficulty.
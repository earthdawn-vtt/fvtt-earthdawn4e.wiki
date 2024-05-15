# Chat Commands

In addition to the chat commands of Foundry VTT the following enhancements are done:

Chat commands:

- /help
- /s
- /char

## Help ${\color{red}/help}$ 

the **/help** command will show a list of all chat commands possible as a chat message.

## Roll from Chat ${\color{red}/s}$ [#401](https://github.com/patrickmohrmann/earthdawn4eV2/issues/401)

it is possible to trigger the roll of any step via the chat command: 

/s <STEP> (e.g. /s 14)

for further information on arbitrary rolls, please check out [arbitrary Rolls](https://github.com/patrickmohrmann/earthdawn4eV2/wiki/en-Arbitrary-Rolls)

## Character Creation ${\color{red}/char}$

the chat command **/char** will trigger the character generation for actors of type Characters. This option requires the user to have the right to create new actors (see [foundry vtt user permissions](https://foundryvtt.com/article/users/) )

# Chat messages 

## Messages (WIP)

each chat message triggered by the system has some basic components:
- image (see [system settings - chat avatar](https://github.com/patrickmohrmann/earthdawn4eV2/wiki/en-System-Settings) )
- name who executed the message
- Content (see below)

### Content

the Content of a chat message contains everything relevant. This content looks different based on the type of message. The following content options show the different parts available in the message content
- information: this part informs the user about the reason for the action or contains information.
- Roll overview: contains Target difficulty, Result and Successes
- step modifiers: extendable option to show all modifiers for this roll
- target modifiers: extendable option showing 
- Dice Formula: clickable
- action buttons: see blow

#### action buttons (WIP)

based on the message and action, several action buttons appear in the message content
- roll damage
- assign damage
- assign effect
- Reaction

## Message Options

## Roll Messages [#403](https://github.com/patrickmohrmann/earthdawn4eV2/issues/403)
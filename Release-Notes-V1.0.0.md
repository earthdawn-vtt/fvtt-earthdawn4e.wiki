# Basics

## Rolls

The Earthdawn system supports three different ways of dice rolling, these are action-, effect and arbitrary tests. The dice used for every step are defined by the step table selection in the **system settings** (first, classic, third or fourth edition). the Fourth Edition setting is the default.

### Action Tests

### Effect Tests

### Arbitrary tests

arbitrary tests can be rolled using three options:
- from the chat using **`/s`** and any step number.
- from the dice symbol, which opens up a small roll prompt 
- from a journal entry by entering **`@Roll(/s <ANYSTEP>)(<DESCRIPTION>)`**

### General Roll information

all rolls will generate success and extra success information if a difficulty is set for the roll. If a difficulty is set, the chat will also indicate success or failure by coloring the background of the roll result in green or red. The **Rule of One** is although supported and will show it in the chat message.
In addition all dice in Earthdawn will explode.

### Modifications

the system supports two types of modifications, increasing or decreasing the step or adding additional dice (like karma) to the roll.

# Actors

## General information

The Earthdawn System has 10 different types of actors:
- Characters (Player Actors)
- NPCs
- Creatures
- Spirits
- Horrors
- Dragons
- Vehicles
- Groups
- Traps
- Loot

All actors share the same sheet set up. The image on the top left, next to Characteristics. below this is the main area with different tabs for different types of items, abilities etc. The bottom of each sheet holds a few buttons for general actions this actor type has available. A few sheets although have flags on the left and right side of the sheet for conditions and global bonuses.

## Characters (Player Actors)

### Token settings

Character token have the following settings per default:
- has vision = yes
- linked to actor = yes
- show name on hover = yes
- type = friendly
- top bar = karma 
- bottom Bar = unconscious rate (from 0 to max with coloring from green to red)

## NPCs

## Creatures

## Spirits

## Horrors

## Dragons

## Vehicles

## Groups

## Traps

## Loot

# Items

## General information

## Physical Items

### General information

#### equipment state

Every physical item (armor, equipment, shield or weapon) has a status which defines the equipped state. the following states are possible:

- owned
- carried
- equipped
- main hand
- off hand
- two hands
- tail

armor, equipment and shields have the first three status options available, where the equipped status triggers calculations for:

- encumbrance
- Armor
- defense
- initiative

weapons on the other hand have all 7 states available. the 7th status is limited only to namegivers with a tail though. based on the equipped status for the weapon, this weapon will be used for attack (or similar actions) which require a weapon. Melee weapons for example will check if there is a two handed weapon, if not it will take the main hand equipped weapon to attack. Second weapon on the other hand can only work if there is a weapon in the off hand etc.

some items might be carried together with other items, this will be explained in detail on their particular section (see below)

the equipment status can be changed using several mouse click options.

left-click & right-click (change the item status up or down one position) 
shift-left-click (change the item status to carried)
middle-click (change the item status to owned)

### Armor

#### Piecemeal Armor

#### Living Armor

### Equipment

#### Ammunition

#### Usable items

### Shields

#### Shields and Bows

#### Living Shields

### Weapons

#### Tail Weapons

#### Bows and Crossbows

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

# Settings

the following chapter will describe all system settings

## Step Tables 

this system setting defines which step Tables are used

default: fourth edition

Affects: World

## Talent divider 

this setting allows the talents to be either in one table in the actors view or separated by talent categories (discipline, free, optional, other)

default: split

Affects: World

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

### Actor Sheet Tabs

#### Information:

##### Editor:

The Editor is meant to note down any information or the actor.

##### Languages:

the Information tab has the option to choose languages which are known to speak and/or to write and read. The number of languages able to select is **not** restricted by any system functionality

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

Every Actor can wear one piece of armor at any given time. Wearing Armor affects initiative, physical armor and mystical armor.

#### Piecemeal Armor

usually only one set of armor can be worn at any given time. This does not count for piecemeal armor. For a piecemeal armor there there is a setting in the details tab showing **piecemeal armor** and if this is checked, another field appears for the piecemeal armor size (which can range from one to three). any Actor can carry only one piece of piecemeal armor of the same size, and no more than a total of the added size of 5

#### Living Armor

Namegiver with the **living armor only** option checked will not be able to equip armor without the option **living** (this check is a system setting)

### Equipment

#### Ammunition

#### Usable items

### Shields

Every Actor can wear one shield at any given time. Wearing Shield affects initiative, physical defense and mystical defense.

#### Shields and Bows

some shields can be carried together with bows, even though bows are considered a to be two handed. an option in the details tab **bow usage** enables this feature

#### Living Shields

Namegiver with the **living armor only** option checked will not be able to equip shields without the option **living** (this check is a system setting)

### Weapons

Every Actor can carry only one weapon at the time in his main hand (this includes two handed weapons), one in this off hand and maybe another one attached to his tail. Off hand weapons cannot be carried together with a two handed weapon of course.

#### Tail Weapons

Tail weapons are restricted to weapons of size 1 or 2. In addition to the size, this option is only available for Actors with a namegiver with the **tail attack** option checked.

#### Bows and Crossbows

Bows and crossbows always count as two handed weapons, therefore they are handled like a two handed weapon regardless of their size.

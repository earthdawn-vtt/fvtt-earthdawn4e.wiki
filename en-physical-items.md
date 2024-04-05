Physical Items are **Armor**, **Equipment**, **Shields** and **Weapons**, those items have several values in common.
* weight
* * weight Multiplier 
* * weight Calculated check box
* * Tailor to Namegiver button
* Availability
* Amount
* Blood Magic Damage
* Usable item check box
* * arbitrary Step
* * action
* * recovery value
* Equipped status

## Weight and encumbrance

each item has a weight, Actors of type Character have a carrying capacity and an encumbrance value. each item which is _carried_ will add its weight to the encumbrance. If the system setting **Encumbrance** is set to true by the GM (see [system Settings](https://github.com/patrickmohrmann/earthdawn4eV2/wiki/en-system-settings) ) the character will become encumbered ( based on the encumbrance rules from the Players Guide p. XXX). A bar on the actor sheet indicates the current status and based on the encumbrance the Actor will have an Active effect (lightly encumbered, heavily encumbered or full encumbered)

## Amount and usable items

the amount of items will be tracked if the _Ammo tracking_ system setting is active (see [system Settings](https://github.com/patrickmohrmann/earthdawn4eV2/wiki/en-system-settings) ). In this case all items with the field **consumable** checked (see details tab) will reduce the amount by 1 each time the item is used (or in case of Missile weapons, if the missle weapon is used).

all physical items have a field **usable** which enables the item to be rolled like an Ability. If this field is checked, a few additional options appear:
* arbitrary step (the basic step used for the roll)
* action (the type of action the activation costs)
* recovery type (for abilities and healing potions, this menu provides different options (see below).

the Recovery type has a value from 0 to 6, this are the effects behind the numbers:

| recovery property Value  | description/example | Recovery required | Step | roll type|
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 0  | not a healing item | no  | no  | none  |
| 1  | pure healing  | no | arbitrary step  | recovery |
| 2  | Booster Potion  | yes  | arbitrary step + Toughness  | recovery  |
| 3  | Healing Potion | yes/no | arbitrary step + Toughness or arbitrary step  | recovery   |
| 4  | Fire blood  | yes | ability test  | recovery ability |
| 5 | Wood skin  | yes  | ability test  | ability  |


Owned Items cover the following use cases:

* [UC_ActorEquipments-itemStatus](#UC_ActorEquipments)
* [UC_ActorEquipments-encumbrance](#UC_ActorEquipments-encumbrance)


<a name="UC_ActorEquipments-itemStatus"></a>
### UC_ActorEquipments-itemStatus

This use case covers all armor-, equipment-, shield- and weapon-items (further referenced as physical items). Items can be dragged & dropped from the world and/or compendium onto any actor using the foundry core function [_onDropItem](https://foundryvtt.com/api/classes/client.ActorSheet.html#_onDropItem). Physical items can be hold by almost any actor type (except Groups).
Every physical item has an equipped status. This status can be changed by the user in the equipment tab by right- or left-click on the status icon. 

#### Diagram
```mermaid
stateDiagram-v2
    state1: not carried
    state2: carried
    state3: equipped
    state4: main hand
    state5: off hand
    state6: both hands
    state7: tail
    state8: unequip other items
    state9: trigger status change
    state10: change new status
    state11: validate current status
   
    state Rotate {
        
        state1 --> state2
        state2 --> state3
        state3 --> state4
        state4 --> state5 
        state5 --> state6
        state6 --> state7
        state7 --> state1
    }

    [*] --> state9
    state9 --> state11
    state11 --> Rotate
    Rotate --> state11
    Rotate --> state10 : status from Rotate + 1
    state10 --> state8  
    state8 --> [*]
```

##### Related User Functions
* [UF_ActorEquipments-rotateItemStatus](#UF_ActorEquipments-rotateItemStatus)
* [UF_ActorEquipments-_updateItemStates](#UF_ActorEquipments-_updateItemStates)
* [UF_ActorEquipments-addUnequipItemUpdate](#UF_ActorEquipments-addUnequipItemUpdate)
* [_onDropItem](https://foundryvtt.com/api/classes/client.ActorSheet.html#_onDropItem)

#### Test Coverage 

* [Test item rotation of Equipments](https://github.com/patrickmohrmann/earthdawn4eV2/issues/802)
* [Test item rotation of Armor](https://github.com/patrickmohrmann/earthdawn4eV2/issues/803)
* [Test item rotation of Shields](https://github.com/patrickmohrmann/earthdawn4eV2/issues/804)
* [Test item rotation of Weapons](https://github.com/patrickmohrmann/earthdawn4eV2/issues/805)
* [Test automatic unequip of armor](https://github.com/patrickmohrmann/earthdawn4eV2/issues/806)
* [Test automatic unequip of Shields and Weapons](https://github.com/patrickmohrmann/earthdawn4eV2/issues/807)



<a name="UC_ActorEquipments-XXXXX"></a>
### UC_ActorEquipments-XXXXX

#### Diagram

##### Related User Functions
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)


<a name="UC_ActorEquipments-XXXXX"></a>
### UC_ActorEquipments-XXXXX

#### Diagram

##### Related User Functions
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)


<a name="UC_ActorEquipments-XXXXX"></a>
### UC_ActorEquipments-XXXXX

#### Diagram

##### Related User Functions
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)
* [UF_ActorEquipments-XXXX](#UF_ActorEquipments-XXXX)


# User Functions

<a name="UF_ActorEquipments-rotateItemStatus"></a>
## UF_ActorEquipments-rotateItemStatus

this user function is responsible for stepping through the different equipment status. This function is calling [UF_ActorEquipments-_updateItemStates](#UF_ActorEquipments-_updateItemStates) directly.
This user function changes the item status per click (left as shown in the diagram, right reverse) one step further. the first three status are available for all physical items (Armor, Equipment, Shield and Weapon) the last 4 are only available for Weapons.
A weapon can only get status *tail* if the namegiver item of the actor has the related check active. 
The weapon size in combination with the namegiver item values for one and two handed sizes define if a weapon can get the next status, if not, the next status is skipped.


<a name="UF_ActorEquipments-_updateItemStates"></a>
## UF_ActorEquipments-_updateItemStates

this user function checks if the next item status in line is possible for the equipment and will change the item status of that equipment. This function is calling [UF_ActorEquipments-addUnequipItemUpdate](#UF_ActorEquipments-addUnequipItemUpdate) directly

<a name="UF_ActorEquipments-addUnequipItemUpdate"></a>
## UF_ActorEquipments-addUnequipItemUpdate

this user function sets equipments which are not able to be hold any more back to the carried status (e.g. it is only possible to hold one two handed weapon, or on shield etc.). Shields have the option to be worn together with bows. If the check is set for a shield, this shield will not be set to carried if a bow is equipped but stays in status equipped. Armor items have the option to be piecemeal armor items. If that is the case, combination of armor pieces are possible according to the rules in mystic paths.

<a name="UF_ActorEquipments-XXXX"></a>
## UF_ActorEquipments-XXXX

<a name="UF_ActorEquipments-XXXX"></a>
## UF_ActorEquipments-XXXX

<a name="UF_ActorEquipments-XXXX"></a>
## UF_ActorEquipments-XXXX


Take Damage Workflow for Actors covers the following use cases:
* [UC_Actor-takeDamage](#UC_Actor-takeDamage)


each one of the above will be described in detail in the following chapters.

<a name="UC_Actor-takeDamage"></a>
### UC_Actor-takeDamage

The Use Case UC_Actor-takeDamage covers the user option to take damage for an actor. Each Actor has several buttons at the bottom of the sheet, including one named "Damage". By clicking this button, a small dialog is opened with a few options:
* Damage Amount
* Armor Type (Physical or Mystical)
* Ignore Armor (checkbox)
* Damage Type (Physical or Stun)

This functionality allows users to assign damage to actors they control outside of any encounter situation with related chat options.

#### Diagram
```mermaid
stateDiagram-v2
state1: Take Damage Button
state2: Take Damage Dialog
state3: evaluate Dialog
state4: assign Damage

[*] --> state1
state1 --> state2
state2 --> state3: fill Dialog
state3 --> state4: evaluate Dialog input
state4 --> [*]
```


##### Related User Functions

* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)


# User Functions

<a name="UF_<TOPIC>-<UFAME>"></a>
## UF_<TOPIC>-<UFAME>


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
state5: wound
state6: knock down test
state7: assign Damage

state wound <<choice>>
state knockdown <<choice>>


[*] --> state1
state1 --> state2
state2 --> state3: fill Dialog
state3 --> state4: evaluate Dialog input
state4 --> wound
wound --> state7: no wound
wound --> state5: damage causes wound
state5 --> state7: no knock down test
state5 --> state6: knock down test is triggered
state6 --> state7
state7 --> [*]
```


##### Related User Functions

* [UF_Actor-getPrompt](#UF_Actor-getPrompt)
* [UF_Actor-takeDamage](#UF_Actor-takeDamage)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)


# User Functions

<a name="UF_<TOPIC>-<UFAME>"></a>
## UF_<TOPIC>-<UFAME>

<a name="UF_Actor-getPrompt"></a>
## UF_Actor-getPrompt

the User Function getPrompt is related to several Use Cases. It is responsible for creating a specific Dialog from the **PromptFactory** class based on the input. 

<a name="UF_Actor-takeDamage"></a>
## UF_Actor-takeDamage

This User Function is responsible for assigning damage to an Actor. Several parameter decide the conditions of the damage:
* is the damage strain damage? (this always ignores Armor)
* is it physical or stun damage?
* is the damage of physical or mystical nature (which armor protects)?
* is armor ignored?
all those above mentioned parameter define the damage value the actor takes. 
in addition to this damage it is although possible, that the actor is taking **one** wound if the damage is equal or higher than the wound threshold of that actor.

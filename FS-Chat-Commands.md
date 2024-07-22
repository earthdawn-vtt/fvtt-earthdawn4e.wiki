
XTOPICX covers the following use cases:
* [UC_ChatCommands-triggerCharGen](#UC_ChatCommands-triggerCharGen)
* [UC_ChatCommands-triggerCoinAward](#UC_ChatCommands-triggerCoinAward)
* [UC_ChatCommands-triggerCrCalc](#UC_ChatCommands-triggerCrCalc)
* [UC_ChatCommands-triggerHelp](#UC_ChatCommands-triggerHelp)
* [UC_ChatCommands-TriggerLpAward](#UC_ChatCommands-TriggerLpAward)
* [UC_ChatCommands-triggerRollStep](#UC_ChatCommands-triggerRollStep)



each one of the above will be described in detail in the following chapters.

<a name="UC_ChatCommands-triggerCharGen"></a>
### UC_ChatCommands-triggerCharGen

the chat command **/char** triggers the actor creation. To do so, it is essential for the player to be able to create actors (see #829 ). 

#### Diagram


##### Related User Functions

* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)

##### Test Coverage

* [LINK-Name](Link ISSUE)
* [LINK-Name](Link ISSUE)

<a name="UC_ChatCommands-triggerCoinAward"></a>
### UC_ChatCommands-triggerCoinAward

**Not implemented Yet**

The chat command **/coin** triggers a prompt to provide wealth to selected actors. The prompt shows all configured coinage with a value field. In addition selection fields for actors are available for selection. All selected Actors will receive the same amount of wealth.

#### Diagram


##### Related User Functions

* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)

##### Test Coverage

* [LINK-Name](Link ISSUE)
* [LINK-Name](Link ISSUE)



<a name="UC_ChatCommands-triggerCrCalc"></a>
### UC_ChatCommands-triggerCrCalc

**Not implemented Yet**

this chat command **/group** triggers an encounter calculator. A Dialog appears with several options. one option is to select a player group out of actors of type character. Based on the selection a calculated Challenging Rate is calculated, which can be adapted by the GM to increase or decrease the difficulty. Another Option to select the environment the encounter shall take place. Based on the Challenging Rate and the environment a dedicated Rolltable will be rolled and a suggetion for an encounter will be provided. Another selection offers a list of all Scenes availble in the world. A button in this Dialog **create Encounter** adds the selected Actors on the selected scene. 

#### Diagram


##### Related User Functions

* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)

##### Test Coverage

* [LINK-Name](Link ISSUE)
* [LINK-Name](Link ISSUE)

<a name="UC_ChatCommands-triggerHelp"></a>
### UC_ChatCommands-triggerHelp

the chat command **/h** or **/help** creates a chat message with all availabel chat commands and a related description. 

The chat commands in this chat message can be clicked to trigger the command ( see #830)

#### Diagram


##### Related User Functions

* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)

##### Test Coverage

* [LINK-Name](Link ISSUE)
* [LINK-Name](Link ISSUE)

<a name="UC_chatCommands-TriggerLpAward"></a>
### UC_ChatCommands-TriggerLpAward

the chat command **/lp** triggers a dialog to assign legend points to actors. An input field for Legend points and a description can be filled. This dialog will show all actors which are either
* configured for an active player
* configured for an inactive player
* owned by a player

configured Actors for an active player are preselected. All selected actor will receive the legend points with the description on confirmation. 

#### Diagram
```mermaid
stateDiagram-v2
    state1: trigger Lp Award
    state2: Assign Lp Dialog
    state3: choose actors
    state4: choose amount & Description
    state5: assign Lp



    [*] --> state1: chat command /lp
    state1 --> state2
    state3 --> state2
    state4 --> state2
    state2 --> state5: create LpTransactionData (earnings)
```

##### Related User Functions

* [UF_chatCommand-triggerLPAward](#UF_chatCommand-triggerLPAward)
* [UF_AssignLpPrompt-assignLp](#UF_AssignLpPrompt-assignLp)
* [Foundry Core _prepareContext](https://foundryvtt.com/api/classes/foundry.applications.api.ApplicationV2.html#_prepareContext)
* [UF_AssignLpPrompt-onFormSubmission](#UF_AssignLpPrompt-onFormSubmission)
* [UF_AssignLpPrompt-assignLpPrompt](#UF_AssignLpPrompt-assignLpPrompt)
* [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction) <--LINK


##### Test Coverage

* [LINK-Name](Link ISSUE)
* [LINK-Name](Link ISSUE)

<a name="UC_ChatCommands-triggerRollStep"></a>
### UC_ChatCommands-triggerRollStep

The Use Case UC_XXXXXX covers ... .

#### Diagram


##### Related User Functions

* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)

##### Test Coverage

* [LINK-Name](Link ISSUE)
* [LINK-Name](Link ISSUE)

# User Functions

<a name="UF_<TOPIC>-<UFAME>"></a>
## UF_<TOPIC>-<UFAME>

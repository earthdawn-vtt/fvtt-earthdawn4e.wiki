This document describes every Use case and the related user functions. In addition it contains links to the related wiki entries for the user guidance as well as information for developers to add or use functionality.



# Use Cases

## Foundry Specifics

## Character Generation

## Action Tests

## Effect Tests

## ...

## Building your own Legend

Building your own legend covers the following use cases:
* [UC_LpTracking-Attributes](#UC_LpTracking-Attributes)
* [UC_LpTracking-Abilities](#UC_LpTracking-Abilities)
* [UC_LpTracking-Knacks](#UC_LpTracking-Knacks)
* [UC_LpTracking-Spells](#UC_LpTracking-Spells)
* [UC_LpTracking-Classes](#UC_LpTracking-Classes)
* [UC_LpTracking-History](#UC_LpTracking-History)
* [UC_LpTracking-Threads](#UC_LpTracking-Threads)

each one of the above will be described in detail in the following chapters.

<a name="UC_LpTracking-History"></a>
### UC_LpTracking-History

The Use Case UC_LpTracking-History covers the tracking of Legend points of an actor, every add, edit or deletion will be tracked. Three different overviews are available in the History prompt, showing an History of all earned legend Points, another History shows all spendings of legend Points. The third overview is a combination which is not changeable.

#### Diagram
```mermaid
flowchart TD
   UC_LpTracking-History{{UC_LpTracking-History}} --> UF_LpTracking-legendPointHistorySpend(History Spend)
   
   UC_LpTracking-History{{UC_LpTracking-History}} --> UF_LpTracking-legendPointHistoryLog(History Log)
   UC_LpTracking-History{{UC_LpTracking-History}} --> UF_LpTracking-legendPointHistoryEarned(History Earned)
   UF_LpTracking-assignLp(Assign LP) --> UF_LpTracking-addLpTransaction(add Lp Transaction)
   UF_LpTracking-addLpTransaction(add Lp Transaction) --> UC_LpTracking-History{{UC_LpTracking-History}}
   USERINTERACTION(User interaction / Trigger) -.-> UF_LpTracking-addLpTransaction(add Lp Transaction)
   USERINTERACTION(User interaction / Trigger) -.-> UF_LpTracking-assignLp(Assign LP)
   UF_LpTracking-editLegendPointHistoryEarned(Edit History) --> UF_LpTracking-legendPointHistoryEarned(History Earned)
   UF_LpTracking-deleteLegendPointHistoryEarned(Delete History) --> UF_LpTracking-legendPointHistorySpend(History Spend)
```

##### Related User Functions

* [UF-LpTracking_assignLp](#UF-LpTracking_assignLp)
* [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction)
* [UF_LpTracking-legendPointHistoryLog](#UF_LpTracking-legendPointHistoryLog)
* [UF_LpTracking-legendPointHistorySpend](#UF_LpTracking-legendPointHistorySpend)
* [UF_LpTracking-legendPointHistoryEarned](#UF_LpTracking-legendPointHistoryEarned)
* [UF_LpTracking-deleteLegendPointHistoryEntries](#UF_LpTracking-deleteLegendPointHistoryEntries)
* [UF_LpTracking-editLegendPointHistoryEntries](#UF_LpTracking-editLegendPointHistoryEntries)


<a name="UC_LpTracking-Attributes"></a>
### UC_LpTracking-Attributes


#### Diagram


##### Related User Functions

* [UF-LpTracking_assignLp](#UF-LpTracking_assignLp)
* [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction)
* [UF_LpTracking-legendPointHistoryLog](#UF_LpTracking-legendPointHistoryLog)
* [UF_LpTracking-legendPointHistorySpend](#UF_LpTracking-legendPointHistorySpend)
* [UF_LpTracking-legendPointHistoryEarned](#UF_LpTracking-legendPointHistoryEarned)
* [UF_LpTracking-deleteLegendPointHistoryEntries](#UF_LpTracking-deleteLegendPointHistoryEntries)
* [UF_LpTracking-editLegendPointHistoryEntries](#UF_LpTracking-editLegendPointHistoryEntries)
* [UF_LpTracking-XXXXXX](#UF_LpTracking-XXXXXX)

<a name="UC_LpTracking-Abilities"></a>
### UC_LpTracking-Abilities


#### Diagram


##### Related User Functions

* [UF-LpTracking_assignLp](#UF-LpTracking_assignLp)
* [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction)
* [UF_LpTracking-legendPointHistoryLog](#UF_LpTracking-legendPointHistoryLog)
* [UF_LpTracking-legendPointHistorySpend](#UF_LpTracking-legendPointHistorySpend)
* [UF_LpTracking-legendPointHistoryEarned](#UF_LpTracking-legendPointHistoryEarned)
* [UF_LpTracking-deleteLegendPointHistoryEntries](#UF_LpTracking-deleteLegendPointHistoryEntries)
* [UF_LpTracking-editLegendPointHistoryEntries](#UF_LpTracking-editLegendPointHistoryEntries)
* [UF_LpTracking-XXXXXX](#UF_LpTracking-XXXXXX)

<a name="UC_LpTracking-Knacks"></a>
### UC_LpTracking-Knacks


#### Diagram


##### Related User Functions

* [UF-LpTracking_assignLp](#UF-LpTracking_assignLp)
* [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction)
* [UF_LpTracking-legendPointHistoryLog](#UF_LpTracking-legendPointHistoryLog)
* [UF_LpTracking-legendPointHistorySpend](#UF_LpTracking-legendPointHistorySpend)
* [UF_LpTracking-legendPointHistoryEarned](#UF_LpTracking-legendPointHistoryEarned)
* [UF_LpTracking-deleteLegendPointHistoryEntries](#UF_LpTracking-deleteLegendPointHistoryEntries)
* [UF_LpTracking-editLegendPointHistoryEntries](#UF_LpTracking-editLegendPointHistoryEntries)
* [UF_LpTracking-XXXXXX](#UF_LpTracking-XXXXXX)

<a name="UC_LpTracking-Spells"></a>
### UC_LpTracking-Spells


#### Diagram


##### Related User Functions

* [UF-LpTracking_assignLp](#UF-LpTracking_assignLp)
* [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction)
* [UF_LpTracking-legendPointHistoryLog](#UF_LpTracking-legendPointHistoryLog)
* [UF_LpTracking-legendPointHistorySpend](#UF_LpTracking-legendPointHistorySpend)
* [UF_LpTracking-legendPointHistoryEarned](#UF_LpTracking-legendPointHistoryEarned)
* [UF_LpTracking-deleteLegendPointHistoryEntries](#UF_LpTracking-deleteLegendPointHistoryEntries)
* [UF_LpTracking-editLegendPointHistoryEntries](#UF_LpTracking-editLegendPointHistoryEntries)
* [UF_LpTracking-XXXXXX](#UF_LpTracking-XXXXXX)

<a name="UC_LpTracking-Classes"></a>
### UC_LpTracking-Classes


#### Diagram


##### Related User Functions

* [UF-LpTracking_assignLp](#UF-LpTracking_assignLp)
* [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction)
* [UF_LpTracking-legendPointHistoryLog](#UF_LpTracking-legendPointHistoryLog)
* [UF_LpTracking-legendPointHistorySpend](#UF_LpTracking-legendPointHistorySpend)
* [UF_LpTracking-legendPointHistoryEarned](#UF_LpTracking-legendPointHistoryEarned)
* [UF_LpTracking-deleteLegendPointHistoryEntries](#UF_LpTracking-deleteLegendPointHistoryEntries)
* [UF_LpTracking-editLegendPointHistoryEntries](#UF_LpTracking-editLegendPointHistoryEntries)
* [UF_LpTracking-XXXXXX](#UF_LpTracking-XXXXXX)

<a name="UC_LpTracking-Threads"></a>
### UC_LpTracking-Threads


#### Diagram


##### Related User Functions

* [UF-LpTracking_assignLp](#UF-LpTracking_assignLp)
* [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction)
* [UF_LpTracking-legendPointHistoryLog](#UF_LpTracking-legendPointHistoryLog)
* [UF_LpTracking-legendPointHistorySpend](#UF_LpTracking-legendPointHistorySpend)
* [UF_LpTracking-legendPointHistoryEarned](#UF_LpTracking-legendPointHistoryEarned)
* [UF_LpTracking-deleteLegendPointHistoryEntries](#UF_LpTracking-deleteLegendPointHistoryEntries)
* [UF_LpTracking-editLegendPointHistoryEntries](#UF_LpTracking-editLegendPointHistoryEntries)
* [UF_LpTracking-XXXXXX](#UF_LpTracking-XXXXXX)

<a name="UC_<TOPIC>-<UCNAME>"></a>
### UC_<TOPIC>-<UCNAME>


#### Diagram


##### Related User Functions

* [UF_<TOPIC>-<UFAME>](#UF_<TOPIC>-<UFAME>)
* [UF_<TOPIC>-<UFAME>](#UF_<TOPIC>-<UFAME>)
* [UF_<TOPIC>-<UFAME>](#UF_<TOPIC>-<UFAME>)
* [UF_<TOPIC>-<UFAME>](#UF_<TOPIC>-<UFAME>)
* [UF_<TOPIC>-<UFAME>](#UF_<TOPIC>-<UFAME>)


# User Functions

<a name="UF_<TOPIC>-<UFAME>"></a>
## UF_<TOPIC>-<UFAME>

<a name="UF_LpTracking_assignLp"></a>
## UF-LpTracking_assignLp

this functionality is triggered by the chat command /lp (GM only) and will create a prompt with a field for the Legend Points, another field for a dedicated description, and the option to assign Actors of type Character. 

The Actors shown in this list are:
* all Actors which are configured to an active user (selected by default)
* all Actors which are configured to an inactive user 
* all Actors which are owned by a player but are not configured yet.

confirming the prompt will create one TransactionData for every selected Actor (see [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction) )

<a name="UF_LpTracking-addLpTransaction"></a>
## UF_LpTracking-addLpTransaction

this functionality creates an entry in either actor.system.lp.earnings or actor.system.lp.spendings. In addition every entry of either paths will as well be create an entry in actor.system.lp.log. 

Each entry contains the following data:
amount
date
lpBefore
lpAfter
description

spendings have a few **additional** data:
type
name
value.before
value.after
itemUuid


<a name="UF_LpTracking-legendPointHistoryLog"></a>
## UF_LpTracking-legendPointHistoryLog

keeps the LpTransactionData organized by date. it is a combination of type "earnings" and "spendings"

<a name="UF_LpTracking-legendPointHistorySpend"></a>
## UF_LpTracking-legendPointHistorySpend

all LpTransactionData with the type "earnings" sorted by date.

<a name="UF_LpTracking-legendPointHistoryEarned"></a>
## UF_LpTracking-legendPointHistoryEarned

all LpTransactionData with the type "spendings" sorted by date and grouped by itemUuid (or name if no uuid is available. e.g. attributes)

<a name="UF_LpTracking-deleteLegendPointHistoryEntries"></a>
## UF_LpTracking-deleteLegendPointHistoryEntries

reverts the selected History entry (only for spendings). it is only possible to delete the last entry per itemUuid (or name if no uuid is available. e.g. attributes). the revert creates another LpTransactionData entry in [UF_LpTracking-addLpTransaction](#UF_LpTracking-addLpTransaction) which has the type "log". this entry shows the reverted data for:
* amount
* value.before
* value.after

description has the entry "revert"

<a name="UF_LpTracking-editLegendPointHistoryEntries"></a>
## UF_LpTracking-editLegendPointHistoryEntries

it is possible to edit legend Point history entries in earnings. Description and Amount can be edited.
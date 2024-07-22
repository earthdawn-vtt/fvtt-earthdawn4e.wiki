this page is a list of all user functions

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

<a name="UF_LpTracking-upgradeAttribute"></a>
## UF_LpTracking-upgradeAttribute

upgrade an attribute value

<a name="UF_LpTracking-lpValidationPrompt"></a>
## UF_LpTracking-lpValidationPrompt

every process upgrading or adding and item or value of an actor of type character will trigger the **Validation Prompt** to enable the user to upgrade the chosen item or value and provide all necessary information about that increase. In addition it provides the option to add or increase as free.

<a name="UF_LpTracking-lpValidationPrompt"></a>
## UF_LpTracking-versatilityCheck

this function creates a simple prompt for the user to check if he wants to add this ability as a versatility talent or not.
**Note** this option shall only appear if the actor has an ability with the ed-id **versatility**

<a name="UF_LpTracking-lpValidationPrompt"></a>
## UF_LpTracking-addAbility

this function adds a new ability to the actor with rank 0 by default. if this ability was added during an advancement process the rank will be set to 1 instead causing the [UC_LpTracking-upgradeAbility](#UC_LpTracking-upgradeAbility) process.


<a name="UF_LpTracking-upgradeAbility"></a>
## UF_LpTracking-upgradeAbility

upgrading devotions, skills or talents as well as checking for the maximum rank

<a name="UF_LpTracking-addKnack"></a>
## UF_LpTracking-addKnack

add a knack to the actor beneath the source Talent

<a name="UF_LpTracking-addKnack"></a>
## UF_LpTracking-evaluateSourceTalent

to add a knack to the actor, it has to be checked if:
1. the actor owns a talent with the same source Talent id
2. the rank of that talent has to be at least equal to the min Rank of the knack
3. the source talent has less than its ranks in related knacks

<a name="UF_LpTracking-upgradeDiscipline"></a>
## UF_LpTracking-upgradeDiscipline

This functionality upgrades the discipline items if:
1. talents are at the right level (see [UF_Setting-lpTrackingAllTalents](#UF_Setting-lpTrackingAllTalents) )
2. enough LP are available to at least increase the discipline Talent to rank 1


<a name="UF_LpTracking-upgradePath"></a>
## UF_LpTracking-upgradePath

This functionality upgrades the paths items if the linked path Talent rank is at least one level higher then the current path level.


<a name="UF_LpTracking-upgradeQuestor"></a>
## UF_LpTracking-upgradeQuestor

This functionality upgrades the questors items if the linked questor devotion rank is at least one level higher then the current questor level.

<a name="UF_LpTracking-checkDuplicateAbilityName"></a>
## UF_LpTracking-checkDuplicateAbilityName

the choices to the user of the optional Talents or devotions available at each level of a class item shall filter out already chosen abilities (no matter the parent discipline, path or questor item).

<a name="UF_LpTracking-upgradeFreeTalents"></a>
## UF_LpTracking-upgradeFreeTalents

free talents shall always be on the same level as the discipline level. this functionality upgrades those items.
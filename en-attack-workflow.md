attacks are ability tests which have a Target and require a defense. There are physical, mystical and social attacks. All attacks will be triggered by clicking an ability (talents, skills, devotions, powers, attacks etc.) with a token targeted. 

every ability has settings for target defenses (see wiki page for respective items like [talent](https://github.com/patrickmohrmann/earthdawn4eV2/wiki/en/talents) )

the ability is rolled like an ability roll (see [ability workflow](https://github.com/patrickmohrmann/earthdawn4eV2/wiki/en/ability-workflow) ), with the exception, that the difficulty is one of the defenses of the target. Which defense is used is based on the ability and / or connected item (in terms of weapon attacks, these might e.g. target mystical defense instead of physical defense). If an item connected to an ability, the target defense of the item will win over the target defense of the ability. The Target defense will show up in the roll prompt created by the triggered ability, but can be changed in the defense tab.

the target defense is by default not visible to players (they have the option to find out about certain characteristics with other abilities). A warning will appear if not target is selected. 

By acknowledging the roll prompt the roll is executed and a chat message is created with information about successes etc. In addition to these information, an reaction Button will be available (clickable only for gms or the target(s)). The Reaction workflow is triggered.

If there is no reaction, or the reaction is not successful a chat message is created to roll damage, assign effects etc.



The Chapter Token covers the following use cases:
* [UC_TokenResources](#UC_TokenResources)


each one of the above will be described in detail in the following chapters.

<a name="UC_TokenResources"></a>
### UC_TokenResources

The Use Case UC_Token-Resources covers all token related Resources functionality.

#### Diagram
none yet needed... or somehow possible in my mind

##### Related User Functions

* [UF_TokenResource-drawHealthBar](#UF_TokenResource-drawHealthBar)
* [UF_TokenResource-drawKarmaBar](#UF_TokenResource-drawKarmaBar)
* [UF_TokenResouces-preCreate](#UF_TokenResouces-preCreate)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)
* [UF_YYYYYY](#UF_YYYYYY)


# User Functions

<a name="UF_<TOPIC>-<UFAME>"></a>
## UF_<TOPIC>-<UFAME>

<a name="UF_TokenResource-Health"></a>
## UF_TokenResource-drawHealthBar

The health bar is the first default bar for actors. The Bar starts with 0 as healthy going up a number equal to the death rating of the actor. The damage value is being tracked.

<a name="UF_TokenResource-drawKarmaBar"></a>
## UF_TokenResource-drawKarmaBar

The karma bar is the second default bar for actors. The Bar resembles the current karma points. 

<a name="UF_TokenResouces-preCreate"></a>
## UF_TokenResouces-preCreateCharacter

the preCreate function of the actor sets the following settings for actors of type Character:
- sight: enabled
- token linked to Actor.
- Friendly
- displays Health bar always
- displays karma bar always


# General

## Sheet mode
- light mode
- dark mode (immersive mode)

# Actor

## Structure
- Character
- NPC
- creature
- Spirit
- Horror
- dragon
- Group
- loot (may be)
- trap
- Vehicle

## Sheet
- game and play mode
- automatic calculated characteristics (for characters only)
- LP tracking (for characters only)
- quick enhancement option for characteristics etc (+/- option)
- Take damage button
- Resources (Karma, devotions, recovery)
- Button for the karma ritual
- option to always use karma
- button for recovery tests
- 5 movement types 
- jump up and knockdown button
- attributes rolls hold attribute test-, half magic test- and substitute test-option
- big favorite area
- Dedicated area for Talents, skills and Devotions
- Spell tab is differentiated between spellcaster types and an area for matrices
- Equipment is divided into the four major groups.
- carrying capacity overview
- area in the legend tab for Namegiver, disciplines, paths, questors, languages, special abilities and notes
- connections tab to show all threads 
- specials tab to hold all Earthdawn active effects

## Token
- Health bar based on damage(low = good/green -> high = bad/red)
- Karma bar
- Earthdawn Token effects

# Workflows
## Character generation
The system has a character generation. The Char Gen requires items to be available either in the World or in compendia and the user has to have the right to create actors.

## Attribute workflow
every attribute has three roll options:
- Attribute Roll
- half magic roll
- Substitute Roll (skills which fallback to an attribute - see skill section in the players guide)

## Ability workflow
ability workflows cover a lot of ground. based on the selected rolltype in the details tab of an ability (devotion, skill, talent, knack ability) the item is part of a dedicated Workflow. based on the Roll type selections there might be additional options available.

### Roll types:
- Ability (roll against a target)
- Attack (checks equipped weapon - if required - and uses it for further actions like damage. It also allows reactions to be triggered directly from the chat message
- damage (substitute or replacement of damage step)
- thread weaving (used for all thread weaving purposes, like thread items, spell threads, etc.)
- spellcasting (well... spellcasting)
- knockdown (these items will be options if the actor has to roll a knockdown test)
- jump up (these items will be options if the actor has to roll a jump up test)
- initiative (these items will show up in the initiative roll prompt each round)
- reaction (these items will show up in the chat message as reactions depending on the attack
- recovery (any healing abilities) --> already supported???

## attack workflow

## attunement workflow

## casting workflow

## LP Tracking workflow

## Quick in-/decrease options

## Item status

## tailored to namegiver

## Damage workflow

## Knockdown workflow

## Jump up workflow

## Recovery workflow

# Items

## Structure
- Physical Items
    - armor
    - Equipment
    - Shields
    - Weapons
- Abilities
    - Devotions
    - Skills
    - Talents
- Spells
- Knacks
    - Ability Knacks 
    - Special maneuver
    - Karma knacks
    - Spell knacks
- Vocations
    - Discipline
    - Path
    - Questor
- special abilities
- namegiver
- binding secrets
- thread
- mask
- powers
- maneuver
- poison/diseases
- curses/horror mark
- ship weapons

## General information
- all items have a header section with a short description and an image
- all items have a general tab showing all game term relevant data
- all items have a details tab with settings relevant for the system to work properly
- all items have an effects tab for active effects
- Disciplines, Paths and questor have an advancement tab showing all circle / ranks of that vocation
- Physical items have the option to have a true pattern showing all rank information of the thread item.

# Scene
- astral pollution 

# Chat
## Chat commands and their functions
- /LP (assign LP to actors)
- /Char (start Character Generation)
- /Help (see all chat command options)
- /s (roll step x)

## Roll messages
- clear roll information
- target information
- difficulty information
- success information
- difficulty modifier
- step modifier
- individual dice results

### chat buttons from different workflows
- assign effect
- assign damage
- roll effect
- execute Script ??? yes? 

# Rolls
roll Dialog supports:
- karma
- devotions
- step information
- modifier information

 
# Encounter
- Initiative prompt
- keep initiative setting for encounter (and reset option)
- keep initiative result for whole encounter

# Journals
- roll step x from journal with content

# compendium
- system compendium with some basic items required by the system
- system compendium with a manual

# Earthdawn Active Effects (EAE)
- assign to target
- assign to owner
- assign to item
- different duration options
- prefilled attributes (human readable)
- wildcards (@rank, @circle etc) working for durations and values
- script execution based on combat rounds

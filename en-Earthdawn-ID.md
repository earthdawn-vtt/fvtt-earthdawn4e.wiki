The Earthdawn System ID (or short EDID) is a semi-unique string in item documents (details tab). This string allows the system to identify an item to be relevant for a specific workflow (e.g. EDID = Thread Weaving will mark an talent as thread weaving talent responsible for the spellcasting workflow). 
The EDID itself is a [strictly slugged string](https://itnext.io/whats-a-slug-f7e74b6c23e0), so Thread Weaving becomes thread-weaving, Kampfgebrüll becomes kampfgebrull etc.

### For Users:
All item documents have the EDID, which can be seen and edited in the details tab. Changing the name in that dialog might break references to this item, so please be cautious.

For Developers
The EDID can be found under item.system.edid. By default the EDID is undefined for newly created items.


For Developers
The swid can be found under item.system.swid. Should you want to generate a SWID yourself you can do so via the provided game.swade.util.slugify method.
The system will automatically assign a SWID to a newly created Item if none was provided in the initial creation data.
The SwadeActor class provides two utility functions for retrieving items via their swid, both functions take a swid as the first argument and optionally a type (such as skill or edge).

game.actors.get("<ACTORID>").getItemsByEdid("thread-weaving", "talent") returns all talents with the thread-weaving id

game.actors.get("<ACTORID>").getSingleItemByEdid("thread-weaving", talent) returns the first talent with the thread-weaving id

the IDs for relevant workflows can be found in the system settings under Earthdawn - Fourth Edition System

![image](https://github.com/patrickmohrmann/earthdawn4eV2/assets/76265425/e1a08cd6-e8b7-428a-b401-f3be47cbe7a9)

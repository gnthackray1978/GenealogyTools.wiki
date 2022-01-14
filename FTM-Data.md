### What is it?
The FTM DB typically will contain numerous family trees. 

### What am I doing with it?
Extracting the people from those trees. Looking up and caching information about them. Such as which of them are duplicates, the lat and long of where they were born/died, aswell as things like which tree they belonged to originally.

### What's going on behind the scenes
There are 2 sqlite efcore contexts. Which for performance reasons have been 'enhanced' by sqlite commands for updates and deletes. 

FTMakerContext contains decrypted ftm data.

FTMakerCacheContext contains parsed FTM data.
It has 5 tables FTMPersonOrigins TreeRecords DupeEntries FTMPersonView FTMPlaceCache .

FTMPersonOrigins TreeRecords DupeEntries FTMPersonView are all cleared down at the start of every new data import. FTMPlaceCache is never cleared down. We only add missing entries to it and update any changed locations.
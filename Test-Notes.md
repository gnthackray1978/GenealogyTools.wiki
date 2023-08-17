**Basic Smoke Tests Plan**

**Setup**   

Go in the MSGConfigHelper class and find out where the db files are kept.   

There are 2 :    
cacheData.db   
placeDB.db

Make a backup of them.

Delete cacheData.db   
**DO NOT** Delete placeDB.db


**9 areas need testing**

_Persons, Events and Groups_   
1. Import persons and marriages  
2. Assign tree names to persons
3. Assign persons to groups
4. Create dupe list
5. Fill out tree record table

_Places and Geocoding_   
1. Add missing places to cache
2. Geocode unknown places 
3. Update meta data in place cache (set county country etc )   

_Exports_   
1. Export to Azure



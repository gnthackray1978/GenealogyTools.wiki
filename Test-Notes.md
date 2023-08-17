**Basic Smoke Tests Plan**

**Setup**   

Go in the MSGConfigHelper class and find out where the db files are kept.   

There are 2 :    
cacheData.db   
placeDB.db

Make a backup of them.

Delete cacheData.db   
**DO NOT Delete placeDB.db**


**9 areas need testing**

1. Add missing places to cache
2. Geocode unknown places 
3. Update meta data in place cache (set county country etc )
4. Import persons and marriages  
5. Assign tree names to persons
6. Assign persons to groups
7. Create dupe list
8. Fill out tree record table
9. Export to Azure



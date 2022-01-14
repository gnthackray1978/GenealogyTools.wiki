### Dnaged
dnaged is a program that downloads the trees of ancestrydna matches and stores them in sqlite db.

### Overview
To extract useful information from those trees. 

### Parse out subset of relevant data.

DNAGedImporter contains a ImportDataStore object. This has a bunch of collections related to what's in the dnaged sqlite db. It also has DNAGEDContext which a EFCore context for the genDB.db sqlite db.

importation process broken down into stages

first stage reads dnaged data into SQLliteTrees ICWs MatchDetails MatchGroups Profiles

subsequent stages import that data into genDB.db

read/write is mostly handled by SqlLiteCommands as EFCore turned out to be extremely slow.

whole thing is started by calling DNAGedImporter.Import();

### Search for dupes and group together potentially similar people from the trees. 

PersonDupeLib tries to find potential dupes in the genDB.db.
Quite a lot of clean up is required on the data because birth and death locations are never entered in a uniform way.
Following the clean up it, works by comparing birthyear christianname surname birthcounty and grouping people together if all 4 things are the same.

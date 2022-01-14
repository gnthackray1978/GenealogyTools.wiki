## What is dnaged
dnaged is a program that downloads the trees of ancestrydna matches and stores them in sqlite db.

## What I am using it for
Extracting useful information from those trees. 

## How am I doing that

### Part 1 - extracting subset of relavent data.

DNAGedImporter contains a ImportDataStore object. This has a bunch of collections related to what's in the dnaged sqlite db. It also has DNAGEDContext which a EFCore context for the genDB.db sqlite db.

importation process broken down into stages

first stage reads dnaged data into SQLliteTrees ICWs MatchDetails MatchGroups Profiles

subsequent stages import that data into genDB.db

read/write is mostly handled by SqlLiteCommands as EFCore turned out to be extremely slow.

whole thing is started by calling DNAGedImporter.Import();

### Part 2 - looking for dupes.


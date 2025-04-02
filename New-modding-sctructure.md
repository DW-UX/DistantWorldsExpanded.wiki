Expansion mod implements new mod structure via SQLite database to allow install of multiple mods.

Now mod contains empty template database with tables that corresponds to txt files (with some changes) and this database fills with SQL commands every time games launches. That allows modders to change values from others mods. 
For example in txt files structure if you want to add new research in other mod then you need to install other mod and change relevant files, and do that every time that mod updates. Now you can just add SQL command to change relevant values depending on filter or adding new one without changing original mod files.

To convert txt files to new structure you need to do few steps:
1. Convert txt files to SQL commands that will insert relevant data in database. Use **name** util to do that
2. Copy converted files to AdvMods\ExpansionMod\Patches\ folder
3. Enable use of new structure in AdvMods\ExpansionMod\ExapnsionModSettings.json file. Set UseDbFiles to true

In case you want to add your mod then this is **example link** file that removew all resources from DWUR mod and replacte them with two resources: metal and energy (Total Annihilation style). 
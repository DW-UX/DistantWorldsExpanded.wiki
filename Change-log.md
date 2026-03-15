# [14.04.2023]

## Version 1.0

https://drive.google.com/file/d/1hVM8ic-Wto0_vYOdB-HiGnz98kmCglnv/view?usp=share_link

Hotkeys change available via HotKeysMappingFile.json file. (In-game remapping planned)

Resource planner:

1. Planet list have additional column to sort by resource rarity (C - common, R - rare, VR - very rare)

2. Combobox to filter out planets with resource below selected % ("All resources" filter out total % of resources. Selected filter by selected resource)

Game start minor speed up.

.net version changed to 4.8



# [18.04.2023]

## Version 1.01

https://drive.google.com/file/d/1q4t75GSw6yBGehSw2aVMPm7K2AUJvoIk/view?usp=share_link

Added x64 support, now exe use AnyCPU and should be usable on both platforms.

Fixed bug that crashed game in ## Version 1.0

Added new menu in Alt+Shift+RMB BaconMod list to check energy collection by EnergyCollector component in this coordinates (for now only for tier one component with energy collection of 24 units)



Additional changes:

New steam wrapper Facepunch.Steamworks.Win.dll (x86\64 folder), I struggled to port old DW_Steam.dll and decided to change wrapper altogether.

New steam_api.dll + steam_api64.dll for Facepunch.Steamworks.Win.dll (source 2.3.2 release version)

Graphics from Microsoft.XNA no longer supported and don't have x64 version, so I swapped it for MonoGame (link).

Sound from Microsoft.DirectX.DirectSound swapped with SlimDX.dll (x86\64 folder,link)



# [01.06.2023]

## Version 1.03

https://drive.google.com/file/d/1HmCtES6yevGG4FCcxguA6rjEB3r2aKCA/view?usp=drive_link

In-game hotkeys

Fixed image errors in history window

Fixed MiningShip using GasMiningShip image (BaconMod)

Construction ship queue editor

Some text position fixed in design window

Fixed BaconMod ignoring float value settings in BaconSettings.txt in case when current windows decimal separator is not dot (BaconMod)

Fixed sound bug

UPS counter



# [03.06.2023]

## Version 1.04

https://drive.google.com/file/d/1QhvncCzGMaiecNZ1bztOvJRHZ5k89fke/view?usp=drive_link

Fixed weapon sounds bug



# [03.06.2023]

## Version 1.05

https://drive.google.com/file/d/1XBXfOgmYH1zKyZGyDHx_w8XmSllPg4hj/view?usp=drive_link

Tutorial bug fixed (BaconMod)



# [04.06.2023]

## Version 1.06

https://drive.google.com/file/d/17-uPTdeh3vtg22WJozcPRkpPR8sTrodp/view?usp=drive_link

Game start major speed improvement, load times on my PC with large graphic\content mod and clean game (BM - BaconMod, EM - ExpansionMod) :



DWUR mod:

EM - ~30s

BM - ~220s

Orig - ~240s



No mods:

EM - ~16-18

BM - ~52

Orig - ~47



# [04.06.2023]

## Version 1.06.01

https://drive.google.com/file/d/1JzSxkFv4YAZ25JHJfuyrTJ_6KPnbqlRr/view?usp=drive_link

Fixed planets cloud overlay



# [04.06.2023]

## Version 1.06.02

https://drive.google.com/file/d/1T1hIZ4tLkU-dlWWD-v2XnqbYz9HxHEs2/view?usp=drive_link

Fixed troops load bug



# [04.06.2023]

## Version 1.06.03

https://drive.google.com/file/d/1Q2siRyeU-hjvQpeK_y_aYO-M-zDpLmH4/view?usp=drive_link

Reverted some improvements as they messed up images



# [06.06.2023]

## Version 1.06.04

https://drive.google.com/file/d/1Kyd-BaJ-Rs6agmZaRw_kc8oG1Qwj3-gr/view?usp=drive_link

Fixed symbol icons bug from 1.06.x versions

Updated energy collection popup to use highest researched components (zero if none or out of system bounds)



# [10.06.2023]

## Version 1.07

https://drive.google.com/file/d/1yOU2YDhuObskKMgmR3HXTfbnHx5Y9zaH/view?usp=drive_link

Changed behavior of BaconMod assign mission commands (passenger, cargo, mining):

    1)Now work with state ship and for private ship may be disabled (to disable private ships change AllowPrivateShipAssigment to false in BaconSettings.txt)

    2)Added UI to select from\to\auto

    3)Setting target\destination via hotkeys removed (default Alt 1,2)

Updated Ctrl+E (ship\base finder) to use case insensitive culture invariant text comparison.(BaconMod)

Added warning to ship design window if mining roles have extractors above and belove maximum mining limit.(Known issue: text clipped)

Fixed group 1 assign not working (default Ctrl+1)

Fix of Travel Vectors that leads to upper left corner. (BaconMod)



Beware, if you changed settings in BaconSettings.txt and don't want to loose them with overwriting then add a new property to your file. (AllowPrivateShipAssigment=true)

Do not update “AdvMods” folder if you want to preserve your hotkeys settings.



Command behavior will be described in the help file in later versions.



# [10.06.2023]

## Version 1.07.01

https://drive.google.com/file/d/19iNATEV2UMGhMgRHGXSIYBCT9GjubNBP/view?usp=drive_link

Fixed crush if no hotkeys added to target



# [10.06.2023]

## Version 1.07.02

https://drive.google.com/file/d/111gOZbfvzADVG9EUWMrByzXFfSq8B_7D/view?usp=drive_link

Fixed crush on construction query editor open (default J)

Increased font size for editor and assigned mission UI.



# [18.06.2023]

## Version 1.08

https://drive.google.com/file/d/1eeFcQrRsQFHqOlwqYitRDlxLXJC8Zj0c/view?usp=drive_link

Fixed bad interaction between hotkeys and mouse

Fixed using of minor\major ship set images for empire designs (BaconMod)



# [07.07.2023]

## Version 1.08.01

https://drive.google.com/file/d/1IMDIQgvhxlmc0jFOTXFDd1JMDbSU1MF6/view?usp=drive_link

Fixed missing resort bases in "Ship and Bases" if they were built via colony screen (BaconMod)



# [29.07.2023]

## Version 1.09

https://drive.google.com/file/d/1UNEkmEFNXET7m7e9rKLcAteg_FfsC8CS/view?usp=drive_link

Repair templates to change repair priority on components (See pdf for details)

EM inits on startup instead of new game start or saved game load

Pdf with explanation on what differs from BM and what new features are



# [01.08.2023]

## Version 1.09.02

https://drive.google.com/file/d/1jX-7syKsykg7Dw_vEKJw61UOnevZJcMk/view?usp=drive_link

White background for comboboxes in EM forms and assign mission BM.

Fixed bug with wrong text in info panel for raided base (BaconMod)

BaconSettings.txt now support both . and , decimal separators (BaconMod)



# [01.08.2023]

## Version 1.09.03

https://drive.google.com/file/d/1M5S_t_1I17d3EClojMUte1IMKEt1S7Dv/view?usp=drive_link

Fixed crash with unlimited family shipset when no theme selected or "Distant Worlds Universe" folder with game settings is missing (EM 1.09)



# [03.08.2023]

## Version 1.09.04

https://drive.google.com/file/d/1MPdt-scbgoTA4gv85LjLrdGkuDnzKUJZ/view?usp=drive_link

Fixed bug with wrong design image that AI empire sometime select (BM)

Thanks to Retreat1970 for help with finding bug



# [02.09.2023]

## Version 1.09.05

https://drive.google.com/file/d/1y-WlG34pmGbPkAsqo6QuRWRK8SUl1q0L/view?usp=drive_link

Fixed bug with rush state ships command (shift+R) (BM)

Trade screen should load much faster now. Send me a save file if you have to wait more than 5 seconds.



# [08.12.2023]

## Version 1.09.06

https://drive.google.com/file/d/1DK05KUDGvaP65FS6A-61gQrCR2luaqcZ/view?usp=drive_link

Fixed bug with indefinite hanging on application loading. Thanks to dev of DW2 TylerIN for help with finding and fixing bug.



# [20.12.2023]

## Version 1.09.07

https://drive.google.com/file/d/1u6BF6s7yEnIWZsuItxzMpffYgautrCYf/view?usp=drive_link

Fixed error with mods that don’t have ships image customization.



# [17.02.2024]

## Version 1.10.01

https://drive.google.com/file/d/1T8jxLv76IEURypzE0rcfbxrTbH29Rbg9/view?usp=drive_link

Removed limit on various txt files: raceFamilies.txt, plagues.txt, governments.txt, facilities.txt, resources.txt, components.txt, research.txt, fighters.txt.

Removed game protection, should help with anti-viruses.

Replaced pop-up message box mod version with loading screen text EM mod version.



If anyone has a problem with false positive detection then send me a message with info about your AV so I can send them a false positive report.

# [02.04.2025]

## Version 2.0-beta

See main page description about beta changes

# [02.04.2025]

## Version 2.0.0.1-beta

Fix for loading legendary pirates images

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.0.0.1-beta

# [02.04.2025]

## Version 2.0.0.2-beta

Fix for bug with missing legendary images.
Fix bug that left game running after critical bug that closed main window.

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.0.0.2-beta

# [03.04.2025]

## Version 2.0.0.3-beta

Bug fix for wiki race bug
Support for remapping pan arrow keys

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.0.0.3-beta


# [11.04.2025]

## Version 2.0.0.04-beta

Fix for critical error on revolution with less then 4 allowed Gov types

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.0.0.04-beta

# [13.04.2025]

## Version 2.0.0.04-beta

Fixed rare critical bug on start menu load
Improvement for performance of fighters and ships in view
Change of logic for -- prefix for bases, now you need to use new hotkey for that to work

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.0.0.5-beta

# [15.04.2025]

## Version 2.1.0.0-beta

Added new base type - Outpost. Main purpose would be providing med and rec boost to colonies.

EM saves no longer compatible with with Original game.

Support for Outpost images. Support for designs.

Support for new fields in txt files:
ConstructionOutpostColonyPopulationThreshold
DesignUpgradeOutpost

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.0-beta

# [16.04.2025]

## Version 2.1.0.1-beta

Fixed error on missing outpost image, not smallport image used instead if outpost img missing

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.1-beta

# [19.04.2025]

## Version 2.1.0.2-beta

Bug fix for components. If new component reuse old image instead of adding new then game ignore that and give error about missing image.

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.2-beta

# [16.08.2025]

## Version 2.1.0.3-beta

Empires change name on revolution
Bugfix for scroll hiding some controls in Empire Policy screen

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.3-beta

# [19.08.2025]

## Version 2.1.0.4-beta

Fixed error starting game with PowerToys PowerRun

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.4-beta

# [05.09.2025]

## Version 2.1.0.5-beta

Possible fix for crash on some events with beta version effect player.

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.5-beta

# [08.09.2025]

## Version 2.1.0.6-beta

Fix for TroopLoad multi-threading bug.

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.6-beta

# [09.09.2025]

## Version 2.1.0.7-beta

Fix for LoadTroops and hotFix for 2.1.0.6

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.7-beta

# [14.09.2025]

## Version 2.1.0.8-beta

Possible fix for edge case bug on ship leaving fleet

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.8-beta

# [08.01.2026]

## Version 2.1.0.9-beta

Fix for wrong warning message for Extractor count in mods that haven't updated Value2 to indicate maximum mining amount

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.9-beta

## Version 2.1.0.9.1-beta

Fix for wrong warning message for Extractor count in mods that haven't updated Value2 to indicate maximum mining amount

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.0.9.1-beta

# [11.01.2026]

## Version 2.1.1.1-beta

MessageBox on wrong target for fighter\bomber hotkeys
Give to Private Sector option
Attempt to bug fix

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.1.1-beta

# [13.01.2026]

## Version 2.1.1.2-beta

Bug fix for multi threading error during resort build or rare processing moment

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.1.1.1-beta

# [31.01.2026]

## Version 2.2.1.1-alpha

Shakturi and Guardians now use max tech, like unmodded vanilla.
Super pirates use current top tech lvl + increment every time they are destroyed.

Added new race types - Bonus Adaptation, this race types will increase or decrease current race bonuses depending on what races they have as population in their empire.
To change race type add "RaceType;1" to race txt file.

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.2.1.1-alpha

# [04.02.2026]

## Version 2.2.1.2-alpha

Diplomacy Academy facility
New race type(Adaptation to empire pop bonus)
Super pirates use current top researched across galaxe excluding Shakturi\Guadrians
Shakturi\Guardians use max tech lvl

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.2.1.2-alpha

# [05.02.2026]

## Version 2.2.1.3-alpha

Super pirates start with strength of current top pirate empire

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.2.1.3-alpha

# [15.03.2026]

## Version 2.2.1.4

BugFix for fleet formation cropped in Empire Policy screen

https://github.com/DW-UX/DistantWorldsExpanded/releases/tag/2.2.1.4
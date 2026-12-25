 Kenshi CITADEL
 A fully configured, optimization-focused roleplay modpack for Kenshi.

Kenshi CITADEL is a curated 109-mod configuration built for players who want to turn their outpost into a living, breathing hub of trade, industry, and regional influence. The pack focuses on three pillars: performance, settlement building, and a reactive economy. It includes deep optimization patches, expanded city and outpost assets, social and faction overhauls, and logistics tools that make your city actually work as an economic artery rather than a static base. Everything is pre-sorted into categories and a tested load order so the mods do not fight each other.

=====================================================
 REQUIREMENTS
=====================================================
Some components cannot be installed through Steam Workshop. You must install them manually before importing the mod list.
1. BEEP Kenshi Mod Manager
   - Required to import the category and load order configuration.
https://www.nexusmods.com/kenshi/mods/1927

2. RE_Kenshi
   - Download and run the installer from GitHub or Nexus Mods.
   - Point it to kenshi_x64.exe.
   - Launch the game once and confirm the RE_Kenshi version appears in the main menu.

3. Local NEXUS mods / Just follow instructions, download them and drop into the mods folder
https://www.nexusmods.com/kenshi/mods/847
https://www.nexusmods.com/kenshi/mods/1216
https://www.nexusmods.com/kenshi/mods/2014
https://www.nexusmods.com/kenshi/mods/833
https://www.nexusmods.com/kenshi/mods/762


============================================================
 HOW TO INSTALL
============================================================
1. Subscribe to all mods in the Steam Workshop Collection.
https://steamcommunity.com/sharedfiles/filedetails/?id=3863118715

2. Download kenshiCITADELmodp.txt

3. Open BEEP Kenshi Mod Manager.


4. Use "Import List" into the manager and select kenshiCITADELmodp.txt.


5. Verify that categories and load order are restored correctly.


6. Install the manual mods listed in REQUIREMENTS.


7. Launch Kenshi through BEEP or Steam.


8. Confirm RE_Kenshi loads in the main menu.


9. Load your save and perform Import Game (Esc -> Import -> Import Game).


============================================================
 COMMON ISSUES
============================================================
- Mods not loading or wrong order: make sure you imported the list through BEEP, not manually copied mods.cfg.
- Game crashes on startup: verify RE_Kenshi is installed and VC++ Redistributable is up to date.
- Performance Fix not working: run FixALL.bat again and check that the data folder was patched.
- Cities look broken or overlapping: Towns Expansion is disabled on purpose because Ultimate Cities Towns Merge already contains its content. Do not enable both.
- World reactivity conflict: LivingWorld is disabled. Use Reactive World only.
- Textures or particles conflict: Nice textures collection and Particle fix are disabled to avoid conflicts with Compressed Textures Project and KPM_Performance_Particles.
- Minimap not appearing: check KenshiMinimap.log next to the DLL.
- If something still breaks: make a backup save, disable the last added category, and re-import the list.

============================================================
 LOAD ORDER NOTES
============================================================
The list is ordered from low priority to high priority:
- Optimization Core first, so texture, weather, particle, and heightmap fixes are not overwritten.
- UI, graphics, animations, races, animals, game starts in the middle.
- Buildings, armor, overhauls, patches, and economy at the bottom, so settlement and economic mods apply last.
- DO NOT ACTIVATE contains intentionally disabled mods.

============================================================
 CREDITS
============================================================
Thanks to the authors of RE_Kenshi, BEEP, Performance Fix, Fiefdom, PZA's Supply Lines, Reactive World, Ultimate Cities Towns Merge, and every modder whose work made this configuration possible.

============================================================
Enjoy the wasteland. Build something worth defending.
============================================================
# Unity Faction

## Currently finished
* Reading and unpacking VPP files
* Reading RFL files
* Building static geometry
* Building movers and moving geometry

## In progress
* Building triggers & events
* Including basic clutter (switches)
* Handling rooms and lighting
* Building skyboxes
* Providing entity functionalty
* Recreating multiplayer player controls

## Guide
_Say that you have a Unity project, and you wish to make a scene that contains your Red Faction map..._
1. Download Unity Faction and merge the assets folder with the folder of your project.
2. Now that Unity Faction is installed, you should see a new menu option "UnityFaction" at the top of the Unity editor.
3. Open this menu and select "Import RF Source", now navigate to your Red Faction folder, the one that contains the .exe and some vpp files. After selecting it, Unity Faction will import all default Red Faction assets into Unity, so that they can be used appropriately.
4. Do UnityFaction > Unpack VPP to unpack the level file you wish to import. Put the contents in a folder where you can find them.
5. Now, do UnityFaction > Build Level, navigate to the RFL file that was unpacked in the previous step.
6. This should have opened an editor window in Unity, showing the contents of the RFL file. Mash the buttons at the bottom of this window until you are as close as possible to the desired level. (This functionality is still under construction, so you might have to wait for your intended features)
7. Modify the scene in Unity in whatever way you please.


There are **two ways** to add music to CCM: Config-based and Folder-based.

### Folder-based
Folder-based is the simplest. You'll notice that after installation there are a number of folders included in the zip file that will now be under `Outward\Mods\CCM Project`. These folder simply denote what environments a track can play in. It's fairly self-explanatory:
> * Ambient: Tracks that play generally outdoors when roaming the countryside
> * Day: Tracks that play during daytime
> * Night: Tracks that play during nightime
> * Town: Tracks that play when inside a town
> * Dungeon: Tracks that play when inside a dungeon

So for clarification, if I want a song to play while out adventuring in the country but only during the daytime, I could put in in the `Ambient Day Tracks` folder. If I want it to play day or night but still while only outside of town, I would place it in the `Ambient Tracks` folder.



## NOTES:
* CCM currently only supports `.ogg` audio files in order to keep file size down and stream the audio from the disk.
* When playing in multiplayer and synchronized music is desired, every player that wants to be synched to the host _needs_ to have all the same filenames located in **THE SAME** folders that the host has. Otherwise, music will be looked up and not found at the proper file path and therefore will not play. You DO NOT need to have the same `CCM Config.xml` as only the host's is used. 

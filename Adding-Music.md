### Default Music Pack
CCM's default music pack can be found at this link https://drive.google.com/file/d/1zZwvbSoBhyZii-Zn3zz30aoBseuu1l4u/view?usp=sharing or on the Nexus downloads page. 

## How To Add Music
There are **two ways** to add music to CCM: Config-based and Folder-based. CCM only supports `.ogg` (see notes below)

# Folder-based
Folder-based is the simplest. You'll notice that after installation there are a number of folders included in the zip file that will now be under `Outward\Mods\CCM Project`. These folders simply denote what environments a track can play in. It's fairly self-explanatory:
> * Ambient: Tracks that play generally outdoors when roaming the countryside
> * Day: Tracks that play during daytime
> * Night: Tracks that play during nightime
> * Town: Tracks that play when inside a town
> * Dungeon: Tracks that play when inside a dungeon
> * Combat: Tracks that play during combat

So for clarification, if I want a song to play while out adventuring in the country but only during the daytime, I would place it in the `Ambient Day Tracks` folder. If I want it to play day or night but still only while outside of towns in the open world, I would place it in the `Ambient Tracks` folder. Lastly, if I wanted a track to play during the daytime (while inside a town or outside roaming) I would put it in the `Day Tracks` folder.

# Config-based
You'll also notice that there is a `Tracks` folder located in the same directory mentioned above. This is where music files go that you want to be configed. 

Why would you config music? In rare cases, you may want to have a track that can play in multiple circumstances outside of what the folder-based version offers.

Let's say I want a track (named `myMusic_1`) that will play during day, night, while in towns, but also while out of towns. However, I do not want it to play in combat or dungeons.
1. I place the `myMusic_1.ogg` file in the `Outward\Mods\CCM Project\Tracks` folder.
2. Open up the the CCM config file that is located in `Outward\Mods\CCM Project`. Any text editor will do (such as Notepad).
3. Navigate to the `<tracks>` section. You'll find a couple of commented out example entries that you can copy and paste
```xml
<tracks>


<!-- 
  <track>
    <filename> myFilename.ogg </filename>
    <track_types>
      <track_type> TownDay </track_type>
      <track_type> TownNight </track_type>
      <track_type> AmbientDay </track_type>
      <track_type> AmbientNight </track_type>
      <track_type> Dungeon </track_type>
      <track_type> Combat </track_type>
    </track_types>
  </track>
-->
<!-- 
  <track>
    <filename> myFilename2.ogg </filename>
    <track_types>
      <track_type> TownDay </track_type>
      <track_type> TownNight </track_type>
      <track_type> AmbientDay </track_type>
      <track_type> AmbientNight </track_type>
      <track_type> Dungeon </track_type>
      <track_type> Combat </track_type>
    </track_types>
  </track>
-->
</tracks>
```
4. Copying one of the examples, I remove the XML comment notations (`<!--` & `-->`), change the filename property line, and remove the dungeon and combat track type definitions
```xml
<tracks>
<!-- 
  <track>
    <filename> myFilename.ogg </filename>
    <track_types>
      <track_type> TownDay </track_type>
      <track_type> TownNight </track_type>
      <track_type> AmbientDay </track_type>
      <track_type> AmbientNight </track_type>
      <track_type> Dungeon </track_type>
      <track_type> Combat </track_type>
    </track_types>
  </track>
-->

<!-- 
  <track>
    <filename> myFilename2.ogg </filename>
    <track_types>
      <track_type> TownDay </track_type>
      <track_type> TownNight </track_type>
      <track_type> AmbientDay </track_type>
      <track_type> AmbientNight </track_type>
      <track_type> Dungeon </track_type>
      <track_type> Combat </track_type>
    </track_types>
  </track>
-->

  <track>
    <filename> myMusic_1.ogg </filename>
    <track_types>
      <track_type> TownDay </track_type>
      <track_type> TownNight </track_type>
      <track_type> AmbientDay </track_type>
      <track_type> AmbientNight </track_type>
    </track_types>
  </track>


</tracks>
```

That's all there is to config-based music; just save the file and profit. Now this track will play day and night while in or out of town.


# How can I convert to .Ogg?
The simplest method for this is to download the free audio editor [Audactiy](https://www.audacityteam.org/). Then just drag and drop the music you want to convert into the editor (make sure each piece of music has its own track line so you can batch convert them). Go to `File` -> `Export Multiple`, then just adjust the export format to `Ogg Vorbis Files`.

## NOTES:
* Duplicate filenames will be thrown out and only the first entry found added to music lists.
* Any music placed in the `Tracks` folder and NOT configed properly will be assumed to be allowed to play under _all_ circumstances (e.g. combat, ambient, daytime, nighttime, etc.)
* CCM currently only supports `.ogg` audio files in order to keep file size down and stream the audio from the disk.
* When playing in multiplayer and synchronized music is desired, every player that wants to be synched to the host _needs_ to have all the same filenames located in **THE SAME** folders that the host has. Otherwise, music will be looked up and not found at the proper file path and therefore will not play. You DO NOT need to have the same `CCM Config.xml` as only the host's is used for track configurations.
* Filenames **must not contain any special characters** in them, such as `&`s. This is because when they are passed to other players through the network solution Photon, these characters are replaced with a `_` which results in an improper lookup of the track. In general stick to using `,`s and `-`s.

There are a couple more config settings in CCM then just the config-based music.

## Track Spacing
Track spacing simply allows users to define a whitespace between tracks. This is done on a track type basis. This is what the default entries look like:
```xml
<track_spacing>

    <trackSpacing_townDay>
      <min>1</min>
      <max>1</max>
    </trackSpacing_townDay>

    <trackSpacing_townNight>
      <min>1</min>
      <max>1</max>
    </trackSpacing_townNight>

    <trackSpacing_ambientDay>
      <min>1</min>
      <max>1</max>
    </trackSpacing_ambientDay>

    <trackSpacing_ambientNight>
      <min>1</min>
      <max>1</max>
    </trackSpacing_ambientNight>

    <trackSpacing_dungeon>
      <min>1</min>
      <max>1</max>
    </trackSpacing_dungeon>

    <trackSpacing_combat>
      <min>1</min>
      <max>1</max>
    </trackSpacing_combat>

</track_spacing>
```

There is only 1 second of silence between tracks. If, for example, I feel like ambient day tracks should play less frequently and there should be some silent time between tracks. I would adjust `<trackSpacing_ambientDay>` entry in my `CCM Config.xml`:
```xml
<track_spacing>

    <trackSpacing_townDay>
      <min>1</min>
      <max>1</max>
    </trackSpacing_townDay>

    <trackSpacing_townNight>
      <min>1</min>
      <max>1</max>
    </trackSpacing_townNight>

    <trackSpacing_ambientDay>
      <min>20</min>
      <max>30</max>
    </trackSpacing_ambientDay>

    <trackSpacing_ambientNight>
      <min>1</min>
      <max>1</max>
    </trackSpacing_ambientNight>

    <trackSpacing_dungeon>
      <min>1</min>
      <max>1</max>
    </trackSpacing_dungeon>

    <trackSpacing_combat>
      <min>1</min>
      <max>1</max>
    </trackSpacing_combat>

</track_spacing>
```

The min/max is simply to have a randomization. The time between each track will bee randomly selected when a new song is queued. So in the example above, there will always be at least 20 seconds of silence but not more then 30 for ambient day tracks. If you want the time to the same ever time, make `min` and `max` the same.
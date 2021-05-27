By default CCM is set to automatically synch music across all players. However, if a client and/or host do not want this functionality a config change can untether the two.

### Change Online Synch:
1. Navigate to the `CCM Config.xml` in the `Outward\Mods\CCM Project` folder and open it with a text editor.
2. Find the `<syncOnline>` settings entry and change the text from `ON` to `OFF`:
* BEFORE 
```xml 
<syncOnline>ON</syncOnline>
```
* After
```xml 
<syncOnline>OFF</syncOnline>
```

## NOTES:
* All clients **MUST** have the _same_ filenames in the _same_ folders as the host in order for music to properly play on clients when synchronized.
* If the host adjusts their setting to `OFF` without clients doing so, it will cause music to not play for the clients. However, if a client adjusts their setting, it will not affect the host. Basically, **if the host turns off online synch, everyone needs to.**
* When music is synched. The state of the host is what is considered when deciding what music plays. The best example of this is when the host gets knocked out during combat (but others are still fighting) and then non-combat music starts playing for everyone that is synched. This is because the HOST is no longer considered to be in combat.
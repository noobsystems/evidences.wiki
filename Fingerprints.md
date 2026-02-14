### Leaving fingerprints
By default, players don't leave fingerprints when wearing gloves. If you have custom clothing on your server, you need to add the ids of hands without gloves to the exceptions-list in `config.lua`:
```lua
config.isPedWearingGloves = function()
    local handsVariation = GetPedDrawableVariation(cache.ped, 3)
    local exceptions = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 112, 113, 114, 184, 196, 198}
    
    return not lib.table.contains(exceptions, handsVariation)
end
```
> [!IMPORTANT]
>  Fingerprints are **_only_** created if the function **_returns false_**! This means you can add further conditions, which have to be fulfilled in order for a player not to leave any fingerprints.

#### Fingerprints on vehicles
Players leave fingerprints on

- **vehicle doors** when interacting with them (entering or leaving) or
- on the whole **vehicle** if it has no doors (e.g. boats and bikes).

By targetting the door or vehicle, players can remove the fingerprints from it if they got `hydrogen_peroxide` in their inventory. 
Permitted players (as defined in `config.lua`) may collect fingerprints from vehicle doors or vehicles in case they have a `fingerprint_brush` item with them. They receive a `fingerprint_taken` item that is required to analyse the fingerprint.
```lua
config.permissions = {
    collect = { -- Allowed jobs and their minimum grades required to collect evidence
        police = 0,
        fib = 0
    }
}
```

<p align="center">
    <img width="60%" height="auto" alt="fingerprint_at_vehicle_door" src="https://github.com/user-attachments/assets/8c12ef86-88a4-4ca9-84ca-dd808b8322c8" />
</p>

#### Fingerprints on weapons
Players leave fingerprints on **weapon items** when equipping them.
Using `hydrogen_peroxide` while the weapon is equipped removes the fingerprint from its surface. Police do not need to collect fingerprints from weapons separately. It is sufficient to seize the weapon itself in order to analyse the fingerprint on it.

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/3b256361-d209-43ba-90ea-0d428de33faa" />
</p>

<br>
<br>

### Analysing fingerprints using the Fingerprint App
1. Place an [`evidence_laptop`](TODO).
2. Open the 🫆 Fingerprint App.
3. Have an item in your inventory that holds a fingerprint (`fingerprint_taken` or weapon with fingerprint on it).
4. On the left side of the app, all those items in your inventory and in [`evidence boxes`](TODO) are displayed. By selecting an item from the sidebar, you can apply changes to the crime scene, time of collection and additional information (this data is always pre-filled on evidences that you collect).
    If a database record exists for the fingerprint on the selected item, it is displayed on the lower half of the app and can be edited; otherwise, a new record can be created. The `fingerprint_scanner` can be helpful in registering player's fingerprints in the database for the first time.
    Furthermore, the item can be labeled with a tag containing all the displayed data as you can see here:
    <p align="center">
        <img width="80%" height="auto" src="https://github.com/noobsystems/evidences/raw/main/.github/assets/fingerprint_app.gif" />
    </p>

<br>
<br>

### Fingerprint scanner
The item `fingerprint_scanner` allows you to check whether a player is registered in the database using their fingerprint.
- If a match is found: The person holding the scanner will see the registered player's name and date of birth. (Note: This information may be inaccurate if the fingerprint was assigned to the wrong person.)
- If no match is found: The holder will be notified that no entry exists in the database.

> [!NOTE]
> This item is only for checking existing fingerprints. It cannot be used to register new fingerprints. To register a new fingerprint, see [this link](https://github.com/noobsystems/evidences/wiki/Fingerprints/_edit#).

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/70483b07-3b97-454d-96b3-551335179346" />
</p>
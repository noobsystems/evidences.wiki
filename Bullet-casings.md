### Leaving bullet casings

#### Bullet casings on ground
When firering a weapon, players drop bullet casings on the ground. 
By targetting the casing, players can remove it.
Permitted players (as defined in `config.lua`) may collect them from the ground in case they have a `forensic_kit` item with them. They receive a `collected_casing` item.
```lua
config.permissions = {
    collect = { -- Allowed jobs and their minimum grades required to collect evidence
        police = 0,
        fib = 0
    }
}
```

<p align="center">
    <img width="45%" height="auto" src="https://github.com/user-attachments/assets/2f8c03b5-8ca0-41aa-8565-9e3730dd2b76" />
</p>

<br>

#### Bullet casings inside vehicles
Players drop casings into the footwell of their current vehicle's seat. By targetting while sitting on that vehicle seat, players can remove the casing. Permitted players (as defined in config.lua) may collect the casing in case they have a `forensic_kit` item with them. They receive a `collected_casing`.

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/23f01843-9dfd-40ec-b741-c4887311c0c2" />
</p>

<br>

### Analysing bullet casings
1. Place an [`evidence_laptop`](https://github.com/noobsystems/evidences/wiki/Evidence-Laptops).
2. Open the **<img height="20px" src="https://github.com/noobsystems/evidences/blob/main/html/dui/laptop/src/assets/app_icons/ballistics.png" /> Ballistics Analysis App**.
3. Have an `collected_casing` item in your inventory.
4. On the left side of the app, all those bullet casing items in your inventory and in [`evidence boxes`](https://github.com/noobsystems/evidences/wiki/Evidence-Boxes) are displayed. By selecting a bullet casing item from the sidebar, the corresponding information will be displayed on the right side. In the upper section, you can see detailed information about the evidence (crime scene, time of collection). You also have the option to add additional notes if needed. In the lower section, you can analyze the bullet casing. After a short processing time the app will display the firearm registry entry of a registered weapon that matches the serial number microstamped into the bullet casing. If no entry is found or if the bullet casing isn't holding a microstamp (microstamping can be prohibited by scratching off the serial number using a `steel_file` item before firing), you can select a weapon from your inventory to compare with the evidence item, resulting in one the following outcomes:
    - ✅ exact match (the bullet casing originates from the selected weapon, either because of the microstamped serial number or imperfections of the weapon's material)
    - 〰️ weapon type match (the bullet casing originates from a weapon of the same type as the selected weapon)
    - ❌ no match

<p align="center">
    <img width="70%" height="auto" src="https://github.com/user-attachments/assets/30ea6749-db99-48a5-bf06-e9a7ba68d1c0" />
</p>
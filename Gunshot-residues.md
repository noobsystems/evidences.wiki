### Leaving gunshot residues

#### Gunshot residues on players
When a player fires a weapon, gunshot residues will be left on the player's body and clothes. By targetting the player, other players can remove the residues. Permitted players (as defined in `config.lua`) may collect them from the player's body in case they have a `forensic_kit` item with them. They receive a `collected_gunshot_residue` item.
```lua
config.permissions = {
    collect = { -- Allowed jobs and their minimum grades required to collect evidence
        police = 0,
        fib = 0
    }
}
```

<p align="center">
    <img width="45%" height="auto" src="https://github.com/user-attachments/assets/65570598-daee-49c9-b5d5-f5fdc8f1b4a9" />
</p>

<br>

### Analysing gunshot residues
1. Place an [`evidence_laptop`](https://github.com/noobsystems/evidences/wiki/Evidence-Laptops).
2. Open the **<img height="20px" src="https://github.com/noobsystems/evidences/blob/main/html/dui/laptop/src/assets/app_icons/ballistics.png" /> Ballistics Analysis App**.
3. Have an `collected_gunshot_residue` item in your inventory.
4. On the left side of the app, all those gunshot residue items in your inventory and in [`evidence boxes`](https://github.com/noobsystems/evidences/wiki/Evidence-Boxes) are displayed. By selecting an gunshot residue item from the sidebar, the corresponding information will be displayed on the right side. In the upper section, you can see detailed information about the evidence (crime scene, time of collection). You also have the option to add additional notes if needed. In the lower section, you can analyze the gunshot residue. After a short processing time the app will display the type of the weapon fired by the gunshot residues' source and the time of that event.
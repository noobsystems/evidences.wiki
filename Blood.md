### Leaving blood

#### Blood on ground
Player's blood is left on ground if they loose more then 5 hp.
By targetting the blood on the ground, players can remove it if they got `hydrogen_peroxide` in their inventory.
Permitted players (as defined in `config.lua`) may collect blood from the ground in case they have a `forensic_kit` item with them. They receive a `collected_blood` item that is required to analyse the blood later on.
```lua
config.permissions = {
    collect = { -- Allowed jobs and their minimum grades required to collect evidence
        police = 0,
        fib = 0
    }
}
```

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/afe46161-7380-4758-a5d1-7450df46f55e" />
</p>

#### Blood inside vehicles
If the damaged player is inside a vehicle the blood is left at their current **seat in that vehicle**. 
By targetting while sitting on that car seat, players can remove the blood from it if they got `hydrogen_peroxide` in their inventory. 
Permitted players (as defined in `config.lua`) may collect blood from the vehicle seat in case they have a `forensic_kit` item with them. They receive a `collected_blood` item that is required to analyse the blood later on.

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/f3c871a4-2a19-4eb0-b591-dcbed88b1555" />
</p>

#### Blood on melee weapons
Player's blood is left on every **weapon item** used to attack them in a melee.
Using `hydrogen_peroxide` while the weapon is equipped removes the blood from its surface. Police do not need to collect blood from weapons separately. It is sufficient to seize the weapon itself in order to analyse the blood on it.

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/10828a5c-0e96-4df3-b59e-fbaf26efb77b" />
</p>

<br>

### Analysing DNA using the DNA App
1. Place an [`evidence_laptop`](https://github.com/noobsystems/evidences/wiki/Evidence-Laptops).
2. Open the **🧬 DNA Analysis App**.
3. Have an item in your inventory that holds DNA (`collected_blood`, a weapon with blood on it or `collected_saliva`).
4. On the left side of the app, all those items in your inventory and in a [`evidence_box`](https://github.com/noobsystems/evidences/wiki/Evidence-Boxes) are displayed. By selecting an item from the sidebar, you can apply changes to the crime scene, time of collection and additional information (this data is always pre-filled on evidences that you collect).
    If a database record exists for the DNA extracted from the blood on the selected item, it is displayed on the lower half of the app and can be edited; otherwise, a new record can be created. 
    <p align="center">
        <img width="60%" height="auto" src="https://github.com/user-attachments/assets/05b1bb26-7877-480d-a900-14d4de9dc84e" />
    </p>
    Furthermore, the item can be labeled with a tag containing all the displayed data as you can see here:
    <p align="center">
        <img width="327" height="214" src="https://github.com/user-attachments/assets/993e413a-8d6c-46a1-a317-a83811933422" />
    </p>

<br>

### Taking and linking saliva from a player
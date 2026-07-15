### Leaving weapon magazines

#### Magazines on ground
When reloading their weapon, players drop their old magazine on the ground. 
By targetting the magazine, players can remove it.
Permitted players (as defined in `config.lua`) may collect them from the ground in case they have a `forensic_kit` item with them. They receive a `collected_magazine` item.
```lua
config.permissions = {
    collect = { -- Allowed jobs and their minimum grades required to collect evidence
        police = 0,
        fib = 0
    }
}
```

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/2e586073-e001-4223-8eea-ddfc57be32ae" />
</p>

#### Magazines inside vehicles
Players drop their old magazines into the footwell of their **current vehicle's seat**.
By targetting while sitting on that vehicle seat, players can remove the magazine. 
Permitted players (as defined in `config.lua`) may collect the magazine in case they have a `forensic_kit` item with them. They receive a `collected_magazine`.

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/7edcd3c9-d14a-41ed-b005-4fa3fb9ee62d" />
</p>

<br>

### Analysing magazines
1. Place an [`evidence_laptop`](https://github.com/noobsystems/evidences/wiki/Evidence-Laptops).
2. Open the **<img height="20px" src="https://github.com/noobsystems/evidences/blob/main/html/dui/laptop/src/assets/app_icons/ballistics.png" /> Ballistics Analysis App**.
3. Have an `collected_magazine` item in your inventory.
4. On the left side of the app, all those magazine items in your inventory and in [`evidence boxes`](https://github.com/noobsystems/evidences/wiki/Evidence-Boxes) are displayed. By selecting an magazine item from the sidebar, the corresponding information will be displayed on the right side. In the upper section, you can see detailed information about the evidence (crime scene, time of collection). You also have the option to add additional notes if needed. In the lower section, you can analyze the magazine. After a short processing time the app will display the type of the weapon the selected magazine was attached to.
<p align="center">
    <img width="80%" height="auto" src="https://github.com/user-attachments/assets/4b2f2c24-964c-41c1-80b3-580191819f8b" />
</p>
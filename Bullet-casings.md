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

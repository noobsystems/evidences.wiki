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
A collected `collected_magazine` doesn't need to be analyzed as the serial number and name of the associated weapon will be attached to its description:

<p align="center">
    <img width="299" height="188" alt="grafik" src="https://github.com/user-attachments/assets/3c24f289-300f-43e3-bb22-cbdda7a9273e" />
</p>
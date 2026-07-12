### Leaving bullets

### Bullets on ground
When firering a weapon, they leave a bullet on the impact location. 
By targetting the bullet, players can remove it.
Permitted players (as defined in `config.lua`) may collect them from the ground in case they have a `forensic_kit` item with them. They receive a `collected_bullet` item. These players are also provided with a line that shows the trajectory of the bullet. This allows getting an idea of where the bullet came from.
```lua
config.permissions = {
    collect = { -- Allowed jobs and their minimum grades required to collect evidence
        police = 0,
        fib = 0
    }
}
```

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/0206e34e-1d31-46e5-9ea9-a54e669fd8b7" />
</p>

<br>

### Bullets on entities
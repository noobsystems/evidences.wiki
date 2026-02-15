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

### Analysing blood and saliva
1. Place an [`evidence_laptop`](https://github.com/noobsystems/evidences/wiki/Evidence-Laptops).
2. Open the **🧬 DNA Analysis App**.
3. Have an item in your inventory that holds DNA (`collected_blood`, a weapon with blood on it or `collected_saliva`).
4. On the left side of the app, all those items in your inventory and in [`evidence boxes`](https://github.com/noobsystems/evidences/wiki/Evidence-Boxes) are displayed. By selecting an item from the sidebar, the corresponding information will be displayed on the right side. In the upper section, you can see detailed information about the evidence (crime scene, time of collection). You also have the option to add additional notes if needed. In the lower section, you can analyze the item. After a short processing time, the app will either display the identified person from the citizen app or show an error message if no match was found. DNA assignments to a person are managed through the Citizen App. See more [here](https://github.com/noobsystems/evidences/wiki/Citizens-App#linking-fingerprint-and-dna-to-a-citizen).
<p align="center">
   <img width="80%" height="auto" src="https://github.com/user-attachments/assets/5a680cc6-a1b9-4c50-b803-277767b6ac9b" />
</p>

<br>

### Taking and linking saliva from a player
If you want to collect a player’s DNA — either to register them in the system or to identify someone who has lost their ID card — you can target the person using your interaction eye while carrying a `forensic_kit`. The targeted player will then receive an option to either accept or decline providing their DNA. If the person is cuffed or dead, you can take their DNA without their consent.

> [!NOTE]
> The implementation and the checks for whether a player is dead or cuffed depend on the framework or police script you are using. You can adjust both checks in the `config.lua` by modifying them to use your own exports. If something is not working correctly, please make sure to review and adapt these configuration settings accordingly.

<p align="center">
    <img width="30%" height="auto" src="https://github.com/user-attachments/assets/82423e03-beb3-4b38-b3f3-74c66eb011d3" />
    <img width="30%" height="auto" src="https://github.com/user-attachments/assets/a460a8ca-85b5-40e0-a116-bc2197a77f9f" />
</p>

Once the DNA is collected (either by consent or by force), you will receive an `collected_dna` item. This item can be analyzed in the DNA App or used to link the dna to a person in the Citizen App. You can find more information about the linking process [here](https://github.com/noobsystems/evidences/wiki/Citizens-App#linking-fingerprint-and-dna-to-a-citizen).
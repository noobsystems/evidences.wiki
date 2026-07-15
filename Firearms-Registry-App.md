The Firearms Registry app provides you with an overview of all registered firearms.
The police is supposed to register firearms of citizens by creating a new entry in the registry.

<p align="center">
    <img width="40%" height="auto" src="https://github.com/user-attachments/assets/1fb7114f-a0c0-46af-9ce3-c3b8d54c6a67" />
    <span>&nbsp;&nbsp;&nbsp;</span>
    <img width="45%" height="auto" src="https://github.com/user-attachments/assets/f4a05f28-1b23-4b1d-90df-f40746c6b3d7" />
</p>

To register a firearm, you first have to select a firearm from your inventory in the dropdown. After that, select the citizen which should is the owner of the firearm (you can search for the citizen's name too). The last step is writing an optional note and selecting an appropriate status for the firearm. After you filled out every field and clicked on the save button, a new entry in the register containing the details of the weapon will be created. You can edit or delete the entry later on.

Note that it is not possible to register a weapon that already has an entry in the registry again.

### Setup

The firearms registry app is enabled by default, but you can disable it in `config.lua`:

```lua
config.firearmsRegistry = {
    enabled = true -- set to false to disable the app
}
```
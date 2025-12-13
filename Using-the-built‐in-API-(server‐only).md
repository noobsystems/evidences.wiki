### Get a player's biometric data (server-only)
Fingerprints are uniquely generated strings for each player that look like "CBFEE5589A51C081". The API function returns this fingerprint string and generates a new one if the player does not already have one.
```lua
exports.evidences:getFingerprint(playerId)
```
A player's DNA is also a uniquely generated string from the letters T, G, C and A representing the [four nucleotide bases](https://en.wikipedia.org/wiki/Nucleotide_base) (e.g. "TGGTTAGGGACGATAT"). The API function returns the player’s DNA string and generates a new one if the player does not already have one.
```lua
exports.evidences:getDNA(playerId)
```

<br>
<br>

### Create or delete evidences (and implement custom scenarios)
Start by getting a `EvidenceHolder` object from the API:
```lua
---@param evidenceType Evidence|string The class of the evidence or the name of that class (by default "FINGERPRINT", "BLOOD", "MAGAZINE")
---@param owner number|string The serverId of the related player or the owner of the evidence (fingerprint, dna key, weapon serial number)
local evidenceHolder <const> = exports.evidences:get(evidenceType, owner)
```
Those objects represet **a player's fingerprint** or **a player's DNA** or **a weapon's serial number** and provide the necessary functions to bind the respective **fingerprint** or **DNA** or **serial number** to an entity, vehicle seat, vehicle door, player, item or a specific location.


#### Bind the evidence to an entity
You can bind the evidence to an entity. It can be destroyed or collected by targetting the entity. While destroying the evidence triggers the `removeFromEntity()` function, collecting the evidence also transfers it to an item created for that purpose.
```lua
---@param entity number The netId of the entity the evidence should be bound to
---@param metadata? table
evidenceHolder:atEntity(entity, metadata)
evidenceHolder:removeFromEntity(entity)
```

#### Bind the evidence to a vehicle seat
You can bind the evidence to a seat of a vehicle. Targetting the evidence requires the player to sit on this seat inside the vehicle.
```lua
---@param vehicle number The netId of the vehicle the evidence should be bound to
---@param seatId number The id of the seat (look at https://docs.fivem.net/natives/?_0x22AC59A870E6A669 for a list of seat indices)
---@param metadata? table
evidenceHolder:atVehicleSeat(vehicle, seatId, metadata)
evidenceHolder:removeFromVehicleSeats(vehicle, seatIds)
```

#### Bind the evidence to a vehicle door
You can bind the evidence to a door of a vehicle. If `0 < vehicle door count ≤ 4` targetting the evidence requires the player to look at exactly that door otherwise targetting the vehicle is sufficient.
```lua
---@param vehicle number The netId of the vehicle the evidence should be bound to
---@param doorId number The id of the door (look at https://docs.fivem.net/natives/?_0x93D9BD300D7789E5 for a list of door indices)
---@param metadata? table
evidenceHolder:atVehicleDoor(vehicle, doorId, metadata)
evidenceHolder:removeFromVehicleDoors(vehicle, doorIds)
```

#### Bind the evidence to a player
Binds the evidence to a player. It can be destroyed or collected by targetting the player. While destroying the evidence triggers the `removeFromPlayer()` function, collecting the evidence also transfers it to an item created for that purpose.
```lua
---@param playerId number The serverId of the player the evidence should be bound to
---@param metadata? table
evidenceHolder:atPlayer(playerId, metadata)
evidenceHolder:removeFromPlayer(playerId)
```

#### Bind the evidence to the ground
You can create an collectable evidence at specific coords. While destroying the evidence triggers the `removeFromCoords()` function, collecting the evidence also transfers it to an item created for that purpose.
```lua
---@param coords vector3 The coords of for that evidence
---@param metadata? table
evidenceHolder:atCoords(coords, metadata)
evidenceHolder:removeFromCoords(coords)
```

#### Bind the evidence to an item
You can bind the evidence to an item. Items can hold only one evidence of each type at a time. The currently stored evidence of this type on the item is overwritten. **Items holding evidences are listet in the DNA and fingerprint app on the evidence laptop.** Items holding magazine type evidences are labeled with some of the given data.
```lua
---@param inventory table|string|number The inventory of the item holding the evidence (cf. https://coxdocs.dev/ox_inventory/Functions/Server#additem)
---@param slot number The slot of the item in the inventory
---@param data? table
evidenceHolder:atItem(inventory, slot, data)
evidenceHolder:atLastUsedItemOf(playerId, data) -- Binds the evidence to the last item a player used
evidenceHolder:atWeaponOf(attacker, data) -- Binds the evidence to the current weapon of a player

evidenceHolder:removeFromItem(inventory, slot)
```

<br>
<br>

### Create your own evidence type
You can even create your own evidence type, although this requires a little more effort:
1. Navigate to `server/evidences/classes/` (and if the new evidence type is based on DNA `dna/`) and create a new lua-file with the name of your evidence type. Note: Only DNA and fingerprint based evidences can be analyzed in the evidence laptop!
4. Add the following template code to the newly created file, read the comments and fill all placeholders:
    ```lua
    -- The parent class is located at server/evidences/classes/evidence
    -- or server/evidences/classes/dna/dna if this evidence type is based on DNA
    local parentClass <const> = require "path to the parent class"

    local EVIDENCE_TYPE = lib.class("EVIDENCE_TYPE", parentClass)
    
    function EVIDENCE_TYPE:constructor(owner)
        self:super(owner)
    end
    
    EVIDENCE_TYPE.superClassName = "EVIDENCE_TYPE" -- or "DNA"
    return EVIDENCE_TYPE
    ```
5. Navigate to `server/evidences/api.lua`. Add your newly created file to this list:
    ```lua
    5     api.evidenceTypes = {
    6         FINGERPRINT = require "server.evidences.classes.fingerprint",
    7         BLOOD = require "server.evidences.classes.dna.blood",
    8         MAGAZINE = require "server.evidences.classes.magazine",
              -- register your new evidence type here, e.g.
              -- EVIDENCE_TYPE = require "server.evidence.classes.(dna.)evidence_type"
    9     }
    ```
6.  Finally, you have to register your evidence_type at `/common/evidence_types.lua`. There you can choose messages, conditions for collecting and destroying evidences and decide how your evidence should be visualized when created "atCoords".
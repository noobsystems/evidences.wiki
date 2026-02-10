The wirteap app allows you to intercept phone calls and radio communication between other players. Moreover, you can listen to spy microphones. While observing, cops can write a protocol. Every taken action and the corresponging protocol are getting logged so everyone can check if an action was taken and if it was justified.


### Setup

1. The wiretap app requires [pma-voice](https://github.com/AvarianKnight/pma-voice) to work! If it isn't installed on your server, the app won't show on the evidence laptop.
2. When the dependency is installed, the app is enabled by default, but you can disable it in `config.lua`:
   ```lua
   config.wiretap = {
       enabled = true, -- set to false to disable the app
       ...
   }
   ```
   However, before disabling the entire app, you should consider turning off only specific sections by withholding permissions for them. This can be achieved by setting the required permissions for the section to an empty table. For example, phone call interceptions can be disabled by doing this:
   ```lua
   config.wiretap = {
       calls = {
           ...,
           permissions = {}
       }
   }
   ```
3. Decide under what circumstances the police should be allowed to intecept phone calls and radio channels or place spy microphones on your roleplay server. Maybe they need to apply for a court order before taking actions? If players open the app the frist time they have to consent to these rules. Change the default alert message to meet your considerations in the language file (`locales/language_code.json`) at lines 183-185:
   ```json
   {
       "laptop": {
           "desktop_screen": {
               "wiretap_app": {
                   "warning_popup": {
                       "title": "Important Notice",
                       "warning": "Phone or radio communication may be intercepted only pursuant to a wiretap warrant. Actions may be taken without a court order in exigent circumstances.",
                       "accept_button": "Acknowledge"
                   }
               }
           }
       }
   }
   ```

   <p align="center">
       <img width="60%" height="auto" src="https://github.com/user-attachments/assets/44cd0059-2c85-4b05-ae6e-39949a9c9c86" />
   </p>

<br>
<br>

### Intercepting phone calls
If you have one of the configured jobs and your grade in that job meets or exceeds the minimum required, you see all currently active calls in the phone calls section. The list shows the names of the participants in the call. In the config, you can also set the system to display their phone numbers instead (does currently only work if you use `roadphone`, `npwd`, `lb-phone` or `yphone`) as seen below.
Please note that we were unable to test `roadphone`, `lb-phone`, and `yphone` integration because we do not own these resources.
```lua
config.wiretap = {
    ...,
    calls = {
        -- If you have npwd, roadphone, lb-phone or yphone installed on your server you can choose between phone numbers or player names
        displayPhoneNumbers = false,

        -- Allowed jobs and their minimum grades required to intercept phone calls.
        -- If permissions = {} the phone call section is disabled for everyone.
        permissions = {
            police = 0,
            fib = 0
        }
    },
    ...
}
```

Clicking on a call starts the interception. You hear what the call participants are talking.

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/adc085ad-bf9a-4a86-8752-4666fcb4d3fe" />
</p>

You can also set up notifications whenever a specific person joins a phone call. To do this, simply click on the bell icon in the phone calls section and then, depending on what is configured in `config.lua` (see above), enter the phone number or full name of that person:

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/bbb86fc6-8d67-4b01-b363-cf9270a5b186" />
</p>

<br>
<br>

### Intercepting radio channels 
Authorized players can enter a radio frequency in the lower-left corner of the app to listen in discreetly. A protocol can also be created here to make it easier to recall what was said later on.

<br>
<br>

### Spy microphones
Spy microphones can be placed anywhere on the map. To do this, a player must use the `spy_microphone` item, select a location, and label the microphone. All spy microphones are displayed under this label in the wiretap app.

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/772114d1-8c23-48e4-9df6-bf92eedd03ee" />
</p>

By clicking on the respective name, players with the required job and minimum grade can listen to everything that is said within a radius, specified in `config.lua` around the microphone:
```lua
config.wiretap = {
    ...,
    spyMicrophones = {
        radius = 5,

        -- Allowed jobs and their minimum grades required to listen to spy microphones. If they destroy them, they get the spy microphone item back into their inventory.
        -- If permissions = {} the spy microphones section is disabled for everyone.
        permissions = {
            police = 0,
            fib = 0
        }
    },
    ...
}
```

The spy microphones can be discovered by criminals and destroyed using the target. Furthermore, the microphones disappear after each server restart.

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/61cd078b-3b3a-4008-bb59-8b1b67b7567b" />
</p>

<br>
<br>

### Latest actions and protocols
All actions are logged and displayed on the right side of the program. On the one hand, this should prevent players from misusing the app's functions. In addition, by clicking on the action, you can view the protocol that the interceptor has written down.
In the config, you can set whether and after what period of time the logs should be automatically deleted:
```lua
config.wiretap = {
    ...
    -- Every action inside the wiretap app gets logged so everyone can check if the action was taken without justification.
    -- How long should these logs keep stored before deleting them on server start? (in milliseconds)
    -- Set to -1 to keep the actions logged forever.
    actionStorageDuration = 1000 * 60 * 60 * 24 * 7, -- default: one week in millis
    ...
}
```

<p align="center">
    <img width="60%" height="auto" src="https://github.com/user-attachments/assets/f8190515-8b6c-43a0-ac80-ceecc5d7ceeb" />
</p>
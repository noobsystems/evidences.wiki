The logger module logs certain events of the evidence script, so you know what players are doing.
By default it is deactivated.
You can choose which events to log and where the logs should be uploaded to by either choosing `ox_lib` or `discord` as the logging service.

Please have a look at the `loggerConfig` in `server/logger.lua`:
```lua
local loggerConfig <const> = {
    enabled = false,

    -- By default every event is logged.
    -- You can disable logging for specific events here.
    loggedEvents = {
        ["Evidences cleared"] = true,
        ["Biometric data taken"] = true,
        ["Biometric data linked to citizen"] = true,
        ["Citizen created"] = true,
        ["Citizen updated"] = true,
        ["Citizen deletion requested"] = true,
        ["Note created"] = true,
        ["Note edited"] = true,
        ["Note deletion requested"] = true,
        ["Evidence destroyed"] = true,
        ["Evidence collected"] = true,
        ["Fingerprint scanned"] = true,
        ["Observation started"] = true,
        ["Observation ended"] = true,
        ["Spy microphone placed"] = true,
        ["Spy microphone picked up"] = true,
        ["Firearm registered"] = true,
        ["Firearm unregistering requested"] = true
    },

    -- Define which logging service you want to use if enabled.
    -- You can choose between "ox_lib" (it supports Datadog, Grafana Loki and Fivemanage, see https://overextended.dev/docs/ox_lib/Logger/Server) and "discord".
    service = "discord",

    -- If the logging service is set to "discord", you have to define a webhook url and your txAdmin web interface url.
    -- Refer to https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks.
    webhook = "https://discord.com/api/webhooks/YOUR-WEBHOOK-ID/YOUR-WEBHOOK-TOKEN",
    txAdminUrl = "https://YOUR-IP.NET:40120/players?playerModal="
}
```
Glide comes with a custom notification system. This page will show you how to use it and provide some examples.

![Notification shown when entering a car](images/notification_headlights.png)

## ![CLIENT](images/realm_client.png)`Glide.Notify`

The simplest way to show a notification is by calling ![CLIENT](images/realm_client.png)`Glide.Notify` like this:

```lua
Glide.Notify( { text = "Hello world!" } )
```

![Notification example](images/notification_hello_world.png)

### Properties

If you want to change properties of the notification, like icon, duration or the sound, you can do this:

```lua
Glide.Notify( {
    text = "Heeeey brotherrr, There's an endless road to rediscoverrr...",
    icon = "icon16/music.png",
    sound = "glide/ui/phone_notify.wav",
    lifetime = 5 -- Stay on screen for 5 seconds
} )
```

![Notification example](images/notification_params1.png)

| Property | Type | Description
|----------|------|------------
| text | `string` | The body of the notification. Supports some formatting options, see below.
| icon | `string` | Path to a `.png` or `.jpg` file for the icon.
| sound | `string` | Path to a sound file or a [sound script](https://wiki.facepunch.com/gmod/Structures/SoundData)
| lifetime | `number` | How long the notification stays on screen. If not set, it will be calculated based on the `text` length.
| immediate | `boolean` | Notifications are shown one at a time, but if this is `true`, shows the notification immediately.

### Text formatting

Because Glide notifications use ![CLIENT](images/realm_client.png)[`markup.Parse`](https://wiki.facepunch.com/gmod/markup.Parse), you can use a few HTML-like formatting options.

```lua
-- Multiline string
local text = [[<font=ChatFont>Heeeey brotherrr,</font>
There's an endless road to rediscoverrr...

<color=255,0,255,255>Heeeey sisterrr,</color>
Know that water's sweet, but blood is thicker...]]

Glide.Notify( {
    icon = "icon16/music.png",
    text = text
} )
```

![Notification example](images/notification_params2.png)

## Sending notifications from the server

You can use ![SERVER](images/realm_server.png)[`Glide.SendNotification`](API-Globals#-glidesendnotification-player-target-table-data-) to send notifications to one or more players from the server.

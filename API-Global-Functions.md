This page lists all functions that are accessible from the `Glide` global table.

### ![Shared](images/realm_shared.png) `Glide.Print( string str, varargs ... )`

Prints a message to console, prefixed by a blue `[Glide]` tag. Allows for formatting strings as well.

```lua
Glide.Print( "I've got %i items from the %s marketplace.", 3, "Steam" )
```

***
### ![Shared](images/realm_shared.png) `Glide.PrintDev( string str, varargs ... )`

Same as ![Shared](images/realm_shared.png) `Glide.Print`, but only prints if the `developer` console variable is set to 1 or greater.

***
### ![CLIENT](images/realm_client.png) `Glide.GetLanguageText( string phrase )`

This is a wrapper for [`language.GetPhrase`](https://wiki.facepunch.com/gmod/language.GetPhrase), adding `glide.` at the start of the phrase you want to lookup.

***
### ![CLIENT](images/realm_client.png) `Vector, Angle = Glide.GetLocalViewLocation()`

Get the cached position/angle of the local player's last rendered view. Unlike calling [`EyePos`](https://wiki.facepunch.com/gmod/Global.EyePos) or [`EyeAngles`](https://wiki.facepunch.com/gmod/Entity:EyeAngles), this can be called at any point without being affected by [`render.RenderView`](https://wiki.facepunch.com/gmod/render.RenderView). It will always return what the local player sees on their screen.

***
### ![Shared](images/realm_shared.png) `boolean = Glide.IsUnderWater( Vector pos )`

Checks if a position is under water.

***
### ![Shared](images/realm_shared.png) `boolean = Glide.HasBaseClass( Entity ent, string class )`

Checks if a certain entity is a children of another entity class, no matter how deep it sits on the inheritance chain.

***
### ![Shared](images/realm_shared.png) `boolean = Glide.IsAircraft( Entity vehicle )`

Checks the vehicle's [`VehicleType`](API-Global-Constants#-glidevehicle_type), returns `true` if it's an plane or helicopter.

***
### ![Shared](images/realm_shared.png) `Glide.HideEntity( Entity ent, boolean hide )`

Hides an entity without using `SetNoDraw`. `SetNoDraw` can cause the entity to not exist on `Entity:GetChildren` clientside, so use this when you need to hide wheels, seats, or other parts of the vehicle.

***
### ![Shared](images/realm_shared.png) `Glide.ExpDecay( number a, number b, number decay, number dt )`

If you ever need Gmod's [`Lerp`](https://wiki.facepunch.com/gmod/Global.Lerp) function, use this instead. `Lerp` is not consistent on different framerates/tickrates.

***
### ![Shared](images/realm_shared.png) `Glide.ExpDecayAngle( number a, number b, number decay, number dt )`

Same as [`Glide.ExpDecay`](API-Global-Functions#-glideexpdecay-number-a-number-b-number-decay-number-dt-), but works with numbers between 0 and 360, wrapping when necessary.

***
### ![SERVER](images/realm_server.png) `Entity = Glide.GetClosestFlare( Vector pos, Vector dir, number radius )`

Try to find the closest flare entity ahead of `dir`, within the specified `radius`. This is faster than finding flares manually with `ents.FindByClass( "glide_flare" )`.

***
### ![SERVER](images/realm_server.png) `Glide.SetupPlayerInput( Player ply, table data )`

> ⚠ Warning: This function is used internally. Although you can use it, only do so if you know what you're doing.

Validate and set the input action binds for a specific player.

***
### ![SERVER](images/realm_server.png) `Glide.ActivateInput( Player ply, Vehicle vehicle, number seatIndex )`

> ⚠ Warning: This function is used internally. Although you can use it, only do so if you know what you're doing.

Starts listening to input events from this player, then forward those inputs to the specified `vehicle` as long as it exists.

***
### ![SERVER](images/realm_server.png) `Glide.DeactivateInput( Player ply )`

> ⚠ Warning: This function is used internally. Although you can use it, only do so if you know what you're doing.

Stop listening to input events from this player.

This page lists all constants that are accessible from the `Glide` global table.

### ![Shared](images/realm_shared.png) `Glide.MAX_SEATS`

Returns the max. amount of seats that `Vehicle:CreateSeat` will allow.

***
### ![Shared](images/realm_shared.png) `Glide.MAX_EXPLOSION_DISTANCE`

When explosions happen, the network event will only be transmitted to clients that are nearby (closer than this constant). This does not apply to the attacker, who will always see explostions that they are responsible for.

***
### ![Shared](images/realm_shared.png) `Glide.EXPLOSION_TYPE`

Used on ![SERVER](images/realm_server.png) `Glide.CreateExplosion` and ![CLIENT](images/realm_client.png) `Glide.CreateExplosion`.

| Key | Value | Description
| --- | ----- | -----------
| `Glide.EXPLOSION_TYPE.MISSILE` | 0 | Default explosion, can be heard from very far away.
| `Glide.EXPLOSION_TYPE.VEHICLE` | 1 | A larger version of `Glide.EXPLOSION_TYPE.MISSILE`, alos plays a metalic-like sound.
| `Glide.EXPLOSION_TYPE.TURRET` | 2 | A small explosion, plays a very short sound, meant to happen in quick succession.

***
### ![Shared](images/realm_shared.png) `Glide.VEHICLE_TYPE`

These are values returned from `Vehicle.VehicleType`. It hints the type of vehicle that you're dealing with.

| Key | Value | Description
| --- | ----- | -----------
| `Glide.VEHICLE_TYPE.UNDEFINED` | 0 | This vehicle uses `base_glide` as the base class, or has not defined a type.
| `Glide.VEHICLE_TYPE.CAR` | 1 | This vehicle uses `base_glide_car` as the base, or has defined itself as a car.
| `Glide.VEHICLE_TYPE.MOTORCYCLE` | 2 | This vehicle uses `base_glide_motorcycle` as the base, or has defined itself as a motorcycle.
| `Glide.VEHICLE_TYPE.HELICOPTER` | 3 | This vehicle uses `base_glide_heli` as the base, or has defined itself as a helicopter.
| `Glide.VEHICLE_TYPE.PLANE` | 4 | This vehicle uses `base_glide_plane` as the base, or has defined itself as a plane.
| `Glide.VEHICLE_TYPE.TANK` | 5 | This vehicle uses `base_glide_tank` as the base, or has defined itself as a tank.

***
### ![Shared](images/realm_shared.png) `Glide.DANGER_TYPE`

Used on ![SERVER](images/realm_server.png) `Glide.SendMissileDanger` to notify clients about incoming lock-on/missiles.

| Key | Value | Description
| --- | ----- | -----------
| `Glide.DANGER_TYPE.LOCK_ON` | 1 | The target player just got locked-on, plays 3 short bleeps.
| `Glide.DANGER_TYPE.MISSILE` | 2 | The target player tracks the incoming missile, bleeps get shorter and shorter as the missile approaches.

***
### ![Shared](images/realm_shared.png) `Glide.LOCKON_WHITELIST`

A table containing class names as keys and `true` as values. Used by ![SERVER](images/realm_server.png) `Glide.FindLockOnTarget` to filter which entities can be locked-on.

***
### ![Shared](images/realm_shared.png) `Glide.MOUSE_FLY_MODE`

Used by the input system to handle mouse input while flying aircraft.

| Key | Value | Description
| --- | ----- | -----------
| `Glide.MOUSE_FLY_MODE.AIM` | 0 | Point-to-aim
| `Glide.MOUSE_FLY_MODE.DIRECT` | 1 | Control movement directly
| `Glide.MOUSE_FLY_MODE.CAMERA` | 2 | Free camera (Use keyboard only)

***
### ![SERVER](images/realm_server.png) `Glide.SURFACE_GRIP`

A table containing [surface material numbers](https://wiki.facepunch.com/gmod/Enums/MAT) as keys and numbers as values. These values are use by wheels to change the grip multiplier depending on which surface they are in contact with.

***
### ![SERVER](images/realm_server.png) `Glide.SURFACE_RESISTANCE`

A table containing [surface material numbers](https://wiki.facepunch.com/gmod/Enums/MAT) as keys and numbers as values. These values are use by wheels to slow down the vehicle depending on which surface they are in contact with.

***
### ![Shared](images/realm_shared.png) `Glide.DEFAULT_HEADLIGHT_COLOR`

Default color for headlights. Used by some of the default cars included in the base, on their `Vehicle.LightSprites` and `Vehicle.Headlights` entity variables.

***
### ![CLIENT](images/realm_client.png) `Glide.CAMERA_TYPE`

Vehicle camera types. Used to return a value on ![CLIENT](images/realm_client.png) `Vehicle:GetCameraType`.

| Key | Value | Description
| --- | ----- | -----------
| `Glide.CAMERA_TYPE.CAR` | 0 | Orbit camera. Always stays upright. Shakes on high speeds.
| `Glide.CAMERA_TYPE.TURRET` | 1 | Orbit camera. Always stays upright. Does not auto-center.
| `Glide.CAMERA_TYPE.AIRCRAFT` | 2 | Orbit camera. Will rotate with the vehicle when using [`Glide.MOUSE_FLY_MODE.CAMERA`](#-glidemouse_fly_mode).

***
### ![CLIENT](images/realm_client.png) `Glide.ROLL_MARK_SURFACES`

A table containing [surface material numbers](https://wiki.facepunch.com/gmod/Enums/MAT) as keys and `true` as values. Used by wheels to do tire roll marks on certain surfaces.

***
### ![CLIENT](images/realm_client.png) `Glide.WHEEL_SOUNDS`

A table of tables, containing data about sound file paths for each surface material, for different situations (slipping sideways, slipping forwards, rolling slowly, and rolling fast).

***
### ![CLIENT](images/realm_client.png) `Glide.THEME_COLOR`

A value containing the main theme color for Glide.

> ⚠ Warning: Some UI panels may modify the alpha value of this color. If you use it directly to draw things, they might appear transparent or invisible. Change the color's alpha value or copy only the RGB values if necessary.

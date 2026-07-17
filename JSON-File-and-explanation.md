# Server Configuration

RaG Immersive Vehicles generates its configuration under the server profile at:

```text
RaG_Core/Configs/RaG_Immersive_Vehicles/RaG_Immersive_Vehicles.json
```

Boolean settings use `0` for disabled and `1` for enabled. The example below is the supplied live server file and matches the analyzed version 1 source defaults.

> [!IMPORTANT]
> Stop the server and back up the file before editing. Keep `Version` unchanged, preserve exact key names, validate the JSON, and then restart the server.

## Supplied configuration

```json
{
    "Version": 1,
    "RequireCarJackWheelChange": 1,
    "PlayerInCarCanBeTargetedByAI": 1,
    "EnableSlidingForNonOffroadCars": 1,
    "EnableAnimalDamageOnContact": 1,
    "EnableInfectedDamageOnContact": 1,
    "WheelDamageRoad": 0.0020000000949949028,
    "WheelDamageOffroad": 0.004000000189989805,
    "OffroadVehicles": [
        "Offroad_02",
        "OffroadHatchback",
        "rag_landrover_110_base",
        "rag_zil_130_base",
        "mtvr_base",
        "rag_jeep_willys_base",
        "rag_hummer_Armored_base",
        "rag_gaz69",
        "rag_atv_base",
        "Bicycle_Base",
        "Expansion_Landrover_Base",
        "Snowmobile_Base",
        "Techs_ATV_base",
        "Techs_Hilux_base"
    ],
    "WheelException": [
        "vg7_scorpion",
        "Snowmobile_Base",
        "ExpansionHelicopterScript",
        "Raft",
        "RFFSHeli_base",
        "RFMosquito_mod",
        "Bicycle_Base"
    ],
    "HeatingException": [
        "rag_jeep_willys_base",
        "rag_gaz69",
        "rag_derby_car_base",
        "rag_baja_base",
        "rag_atv_base",
        "vg7_scorpion",
        "Snowmobile_Base",
        "Raft",
        "Bicycle_Base"
    ]
}
```

The long wheel-damage decimals are normal serialized 32-bit float values. They represent source defaults of `0.002` and `0.004`.

## General settings

| Setting | Supplied | Behavior |
| --- | ---: | --- |
| `Version` | `1` | Configuration schema version. Do not edit it. |
| `RequireCarJackWheelChange` | `1` | Requires a raised RaG jack before an unlocked, non-spare wheel can be released from a supported vehicle. Wheel exceptions use inherited behavior. |
| `PlayerInCarCanBeTargetedByAI` | `1` | Enables the custom targeting path for occupants whose seat door is not closed, including explicit infected attack handling. |
| `EnableSlidingForNonOffroadCars` | `1` | Enables random traction impulses on diggable surfaces when rain is at least 0.50 and the vehicle is not in `OffroadVehicles`. |
| `EnableAnimalDamageOnContact` | `1` | Allows animal impacts at 6 km/h or faster to damage the vehicle. Bears and cows use the heavy-animal damage cap. |
| `EnableInfectedDamageOnContact` | `1` | Allows infected impacts at 6 km/h or faster to damage the vehicle. |
| `WheelDamageRoad` | `0.0020000000949949028` | Road-surface multiplier used by the two-second RPM-based wheel-wear calculation. |
| `WheelDamageOffroad` | `0.004000000189989805` | Diggable/off-road surface multiplier used by the same wheel-wear calculation. |

## Class lists

Each array contains base class names. Matching uses `IsKindOf`, so derived vehicle classes inherit the listed behavior.

| Array | Purpose |
| --- | --- |
| `OffroadVehicles` | Excludes matching classes from the wet off-road sliding impulse. It does not disable wheel wear. |
| `WheelException` | Excludes matching classes from custom wheel wear, random wheel fall-off, jack/removal restrictions, and the mod's 100-second damaged-engine stall check. Use it for boats, helicopters, bicycles, snowmobiles, and unusual wheel systems. |
| `HeatingException` | Removes the heating action from matching classes. Use it for open cabins, ATVs, boats, bicycles, and vehicles that should not provide enclosed-cabin heat. |

## List migration behavior

The configuration loader ensures each array exists, then inserts every missing built-in default. It saves the file if it added anything. Consequences:

- you can safely add third-party base classes;
- removing a shipped default is not persistent because it will be restored on the next load;
- spelling and capitalization must match the DayZ class name;
- duplicate inheritance entries are unnecessary.

The old wiki used nested objects such as `VehiclesOffroad.VehicleList`. That shape does not match the current source. Use the direct arrays shown above.

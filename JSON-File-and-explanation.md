# Server Configuration

The mod generates a JSON configuration for server owners. Boolean settings use `0` for disabled and `1` for enabled.

> [!IMPORTANT]
> Back up your working configuration before editing it. Keep `version` unchanged, validate the JSON after every edit, and restart the server to load the new values.

## Complete example

```json
{
    "version": 1.0,
    "RequireCarJackWheelChange": 1,
    "PlayerInCarCanBeTargetedByAI": 1,
    "EnableSlidingForNonOffroadCars": 1,
    "EnableAnimalDamageOnContact": 1,
    "EnableInfectedDamageOnContact": 1,
    "WheelDamageRoad": 0.002,
    "WheelDamageOffroad": 0.004,
    "VehiclesOffroad": {
        "VehicleList": [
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
        ]
    },
    "WheelException": {
        "VehicleList": [
            "vg7_scorpion",
            "Snowmobile_Base",
            "ExpansionHelicopterScript",
            "Raft",
            "RFFSHeli_base",
            "RFMosquito_mod",
            "Bicycle_Base"
        ]
    },
    "HeatingException": {
        "VehicleList": [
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
}
```

## General settings

| Setting | Type | Default | Description |
| --- | --- | ---: | --- |
| `version` | Number | `1.0` | Configuration-version check. Do not change it. |
| `RequireCarJackWheelChange` | Boolean | `1` | Requires the hydraulic car jack before tires can be removed or changed. |
| `PlayerInCarCanBeTargetedByAI` | Boolean | `1` | Allows infected and animals to hit an occupant when that occupant's door is open or missing. |
| `EnableSlidingForNonOffroadCars` | Boolean | `1` | Allows non-off-road vehicles to briefly lose traction on off-road surfaces when rain intensity reaches at least 50%. |
| `EnableAnimalDamageOnContact` | Boolean | `1` | Applies vehicle damage after collisions with animals. Large animals, including bears and cows, can cause serious damage. |
| `EnableInfectedDamageOnContact` | Boolean | `1` | Applies vehicle damage after collisions with infected. |
| `WheelDamageRoad` | Float | `0.002` | Base wheel-wear value for paved roads. Actual wear also depends on speed and other factors. |
| `WheelDamageOffroad` | Float | `0.004` | Base wheel-wear value for off-road surfaces. Actual wear also depends on speed and other factors. |

## Vehicle lists

| List | Purpose |
| --- | --- |
| `VehiclesOffroad.VehicleList` | Classes treated as off-road vehicles. These vehicles are excluded from the wet off-road sliding behavior. |
| `WheelException.VehicleList` | Classes excluded from normal wheel fall-off handling. Use this for boats, helicopters, bicycles, and other vehicles that need special handling. |
| `HeatingException.VehicleList` | Classes excluded from interior player heating, such as open-cabin vehicles, ATVs, boats, and bicycles. |

You normally only need to add a vehicle's base class to a list. Derived vehicle classes inherit the behavior when the base class is known.

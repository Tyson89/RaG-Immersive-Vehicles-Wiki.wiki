# JSON file for Server Owners:

```json
{
    "RequireCarJackWheelChange": 1,
    "PlayerInCarCanBeTargetedByAI": 1,
    "EnableSlidingForNonOffroadCars": 1,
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


# JSON explanations:


```json
"RequireCarJackWheelChange": 1,	bool; 0 = false; 1 = true. Enable/Disable the requirement of the Car Jack to change out Tires.
```

```json
"PlayerInCarCanBeTargetedByAI": 1, bool; 0 = false; 1 = true. If enabled, Infected or Animals can hit players if their respective door is opened or missing. For example a Driver can only be hit, if the Driver Door is missing or opened.
```

```json
"WheelDamageRoad": 0.002, float; How much percentage of the Wheel Health should get applied when driving on Paved roads. Info: This is not the actual consistent damage a wheel will receive. The actual damage applied will vary off of this value as it will depend on how fast a Vehicle will drive and other factors.
```

```json
"WheelDamageOffroad": 0.004, float; How much percentage of the Wheel Health should get applied when driving on offroad surfaces. Info: This is not the actual consistent damage a wheel will receive. The actual damage applied will vary off of this value as it will depend on how fast a Vehicle will drive and other factors.
```

```json
"VehicleList": array; Vehicle types which are considered as Offroad Vehicles. Humvee, ADA or Landrovers for example. Non-Offroad Vehicles will randomly loose traction when driving offroad while its rain intensity is atleat 50% or more.
```
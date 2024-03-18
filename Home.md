![](https://i.postimg.cc/zBDLvgKY/Immersive-Vehicles-Main-Title.png)

# Features

* Working Oil fluid
* Interior light if any Door is open
* Wheels wear out over time - also depending on surface and speed
* If any vital attachment (spark plug, glow plug, car battery or truck battery) is damaged or badly damaged, then you might need to try a few times until the engine starts
* If the engine is in damaged state or worse, oil fluid will leak
* Smoke particles when oil is missing or too low
* Vehicles will have a random chance to slightly slide when it's raining on offroad surfaces. Offroad Vehicles are not affected, such as Ada or Humvee.
* Vehicle attachments will fall off when ruined (if not locked with a Lug Wrench)
* Wheels will not fall off when ruined. This was made, because it's currently not possible to mod class CarWheel to make exceptions if wheel is locked or not.
* Lowered heating players in Vanilla Vehicles to max 25 degrees (was 30)
* Lowered Battery Energy consumption on Vehicle start to 8 (Default 15)
* Lowered Battery charging when Engine running
* Infected and animals will attack passengers now inside vehicles, if the respective door is open or missing
* You can turn heating on/off inside Vehicles (Driver and CoDriver only!)
* Custom heating fan interior sound
* Fixed Vanilla sounds when Engine is missing certain Attachments such as Spark Plug or Battery or empty Fuel Tank
* You can turn on low beam or high beam on all Vehicles now! (Press L = low beams; Hold L = High Beams)
* Added Engine Oil UI Icon (Driver only) to Display Engine Oil Quantity (Yellow, Red)
* Added a Hydraulic Car Jack
* You can only detach Wheels, if the Vehicle is in a liftet state with the Hydraulic Car Jack (if enabled in json file)
* Wheels have a possibility to fall off, if not locked with a Lug Wrench
* Engine has a possibility to randomly stop if damaged state or worse
* Increased the Engine Sound range from 50 to 200 meter (Vanilla Cars only)

# Vehicles will not heat players if:

* Car Door is open or missing
* Hood does not count
* Any Window of a Car Door is ruined
* Any Window of the Car is ruined
* Trunk does count as Car Door, because depending on the Vehicle type, it would realistically let air inside if open or missing.

# Directly supported Mods:

* RaG_Vehicle_Pack
* Red Falcon Helicopters and Boats
* DayZ Bicycles
* Expansion Vehicles, Helicopters and Boats
* Raft
* Savage Snowmobiles
* Blackouts Scorpion

# JSON file for Server Owners:

```json
{
    "RequireCarJackWheelChange": 1,
    "PlayerInCarCanBeTargetedByAI": 1,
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
            "rag_atv_base"
        ]
    }
}
```

# Immersive Vehicles Showcase Video

[Youtube](https://www.youtube.com/watch?v=CEXnwykb5_4)
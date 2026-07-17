# Vehicle-Modding Guide

RaG Immersive Vehicles is designed for broad compatibility, but a vehicle needs the expected selections, memory points, and configuration values for every feature to work correctly.

Use the following preprocessor definition when you need conditional compatibility without making your mod depend directly on RaG Immersive Vehicles:

```c
#define RAG_IMMERSIVE_VEHICLES
```

## Compatibility checklist

| Feature | Vehicle requirement | Fallback behavior |
| --- | --- | --- |
| Interior light | Add a `light_interior` point to the Memory LOD. | Uses `dmgZone_roof`; if that is also missing, uses position `0 1.564 -0.098`. |
| Oil refill | Add the `Engine` selection to the View Geometry and Fire Geometry. | Oil cannot be refilled when the selection is missing. |
| Interior-fan sound | Provide the vanilla `dmgZone_windowFront` memory point. | Uses `GetPosition()` (`0 0 0`), which can place the sound incorrectly. |
| Oil capacity | Do not unintentionally override the inherited `CarScript` value. | An incorrect override can require far too many oil bottles. |

## Interior-light position

Add a memory point named `light_interior` to the desired position in the vehicle's Memory LOD. The lookup order is:

1. `light_interior`
2. `dmgZone_roof`
3. Fallback vector `0 1.564 -0.098`

The fallback vector suits many cars but may be wrong for trucks or unusually shaped vehicles.

## Oil capacity

Avoid copying every `CarScript` property into a derived class. Override only the values your vehicle actually changes; otherwise, the derived class can overwrite values supplied by RaG Immersive Vehicles.

If a vehicle requires too many oil bottles, verify that its effective configuration uses:

```c
oilCapacity = 1;
```

Vanilla has historically used `4`, and some vehicle mods repeat that value in their own `CarScript` configuration.

## Oil-refill selection

Oil refill uses the vanilla `Engine` selection. The selection must exist in both the vehicle's View Geometry and Fire Geometry. A vehicle without it cannot be refilled with oil.

## Interior-fan sound position

The fan sound uses the vanilla `dmgZone_windowFront` memory point. If the point is absent, the sound falls back to `GetPosition()` (`0 0 0`) and may appear to come from the wrong location.

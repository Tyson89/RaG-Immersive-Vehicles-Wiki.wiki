# Modding

> RaG Immersive Vehicles is made in a way to be universally compatible.
> However, certain things need to be modded in order to be 100% functional.

You can use the #define RAG_IMMERSIVE_VEHICLES to not make your Mod dependend on RaG Immersive Vehicles.

## Here are a few examples on what you can do to make your custom or public Vehicles compatible:

### Don't want wheels to fall off or degradate?

```c
#ifdef RAG_IMMERSIVE_VEHICLES
modded class VehicleClassName
{
	override bool IsWheelException()
	{
		return true;
	}
};
#endif
```

### Don't want Interior Heating to be available for players on specific Vehicles (ATV's or other open Vehicles for example)

```c
#ifdef RAG_IMMERSIVE_VEHICLES
modded class VehicleClassName
{
	override bool IsHeatingException()
	{
		return true;
	}
};
#endif
```

# Additional Informations and Troubleshooting:

### Interior Light is off or position doesn't look right? 

> Simply add a memory point named `light_interior` in your Memory-LOD to the position you want.
> By default the "light_interior" memory point will always be preferred. If this Memory point is not present, it will use `dmgZone_roof` ( ToLower() ).
> If both of the above mentioned Memory Points are **not** present, vector `"0 1.564 -0.098"` will be used which should fit most Vehicles if they aren't a Truck or similar.

### Why do i need so many Oil Bottles to refill?

> Make sure to NOT override `oilCapacity` in class CarScript. Vanilla default is `4` and got changed quite a few times over the last years. Some Mods override CarScript and add all entries again, causing issues, because it will override the value added by RaG Immersive Vehicles again. General advice is: Only override what you want to change. The correct entry should be `oilCapacity=1;`

### Why can't i refill Oil?

> Oil refill selection is `"Engine"`. This selection is a required Vanilla selection which all Vehicles should have. If you encounter issues refilling Oil, it means the Vehicle does not have that selection in its View and Fire Geometry. In this case, it needs to be added.

### Car Fan sound position sounds off

> Make sure the Vehicle has a Memory Point called `"dmgZone_windowFront"`. This Memory point is a required Vanilla memory point to localize Damage Zones. If this Memory point is not present, vector `GetPosition()` which is `0 0 0` will be used.
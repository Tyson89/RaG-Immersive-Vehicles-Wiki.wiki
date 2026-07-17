# RaG Immersive Vehicles

RaG Immersive Vehicles adds maintenance, damage, handling, lighting, heating, and passenger-survival mechanics to vanilla and compatible modded DayZ vehicles.

## Start here

- [Server configuration](JSON-File-and-explanation) — complete JSON example and setting reference.
- [RaG Core configuration](https://github.com/Tyson89/RaG_Core_Wiki/wiki/Server-Configuration) — shared dependency and logging settings.
- [Vehicle-modding guide](Modding) — compatibility requirements for vehicle creators.
- [Showcase video](https://www.youtube.com/watch?v=CEXnwykb5_4)

## Maintenance and vehicle condition

- Functional engine-oil system with an oil-level UI indicator for the driver.
- Oil leaks and smoke effects when the engine is damaged or oil is too low.
- Damaged vital attachments can make the engine require multiple start attempts.
- A damaged engine can stop unexpectedly.
- Wheels wear according to speed and driving surface.
- A hydraulic car jack can be required before wheels can be removed.
- Unsecured wheels can fall off; use a lug wrench to secure them.
- Ruined vehicle attachments fall off when applicable. Ruined wheels remain attached.
- Admins using VPP Admin Tools or Community Online Tools can lock all attached wheels at once.

## Driving and collision behavior

- Non-off-road vehicles can briefly lose traction on off-road surfaces when rain intensity reaches at least 50%.
- Infected and animals can damage vehicles on impact when enabled.
- Bears and cows can cause serious vehicle damage.
- Vanilla engine-sound range is increased from 50 to 200 meters.
- Vanilla sound behavior is corrected when required engine attachments or fuel are missing.

## Lights, heating, and passengers

- Interior lights react to open doors.
- Drivers and front passengers can switch vehicle heating on or off.
- The maximum vanilla-vehicle player-heating temperature is reduced from 30°C to 25°C.
- Vehicle heating uses a custom interior-fan sound.
- Infected and animals can attack occupants through an open or missing door when enabled.
- All supported vehicles provide low and high beams:
  - Press **L** for low beams.
  - Hold **L** for high beams.

### When heating is disabled

A vehicle does not heat its occupants when:

- A relevant door is open or missing.
- A door window is ruined.
- Another vehicle window is ruined.
- The trunk is open or missing on a vehicle where it exposes the passenger compartment.

The hood does not count as a passenger-compartment door.

## Other changes

- Vehicle batteries consume **8 energy** when starting instead of the vanilla value of **15**.
- Battery charging while the engine is running is reduced.

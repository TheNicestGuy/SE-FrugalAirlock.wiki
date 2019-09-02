This is the complete reference to the INI elements that TNG's Frugal Airlock script will recognize when they are included in a block's CustomData. Whenever CustomData is changed, run a [`rediscover`](Command-Reference#rediscover) command on the controller to apply the changes.

# Sections

## `[TNGFrugalAirlock]`

This section marks a block as participating in an airlock. The keys and values that follow define exactly how.

This section is not used on the airlock controller itself. It is also not used on blocks that act as triggers to operate the airlock, because those are not self-configuring.

# Keys

## `Airlock=`

Defines the name of the airlock that the block belongs to. Using exactly the same value across blocks binds those blocks to work together as a unified airlock. Using different values will create separate airlocks that are operated independently by a single controller.

**Section**: `[TNGFrugalAirlock]`

**Use on**: All blocks that have a functional role in an airlock, but _not_ the blocks that will be used to trigger airlock operation.

**Value**: Any single value you want. The name value can include white space characters, without enclosing it in quotes. However, the same value does need to be quoted when using it as a command argument.

At this time, it is not possible to include a single block in multiple or all airlocks. This may change in the future to reduce redundancy.

## `Role=`

Defines the role the block will serve within its airlock.

**Section**: `[TNGFrugalAirlock]`

**Use on**: All blocks that have a functional role in an airlock, but _not_ the blocks that will be used to trigger airlock operation. Each possible value has different types of block that it can apply to, detailed below.

`Role` may only be defined once for each block. However, any role may be given to multiple blocks within a single airlock. Blocks with the same role will be operated in concert.

**Value**: The recognized values are listed below. Any other value will cause an error.

* `DrainTank`: **Required.** Must be an Oxygen Tank. It is conveyor-connected to `DrainVent` blocks _and nothing else_.

* `DrainVent`: **Required.** Must be an Air Vent. It faces into the Chamber and is conveyor-connected _only to `DrainTank` blocks_.

* `FillVent`: **Required.** Must be an Air Vent. It faces into the Chamber and is conveyor-connected to an ample supply of oxygen.

* `HabitatBarometer`: **Required.** Must be an Air Vent. It faces into the Habitat. The controller uses these to read the pressure in the Habitat and otherwise does not affect them.

* `InnerDoor`: **Required.** An airtight door that separates the Habitat from the Chamber. "Door", "Sliding Door", and "Airtight Hangar Door" are the eligible block types.

* `OuterDoor`: **Required.** Same as `InnerDoor` except that it separates the Chamber from the Vacuum.

* `PressureLight`: Optional. May be any type of lighting block. Changes color to indicate the pressure status in the chamber.

* `VacuumBarometer`: **Required.** Must be an Air Vent. It faces into the Vacuum. The controller uses these to read the pressure in the Vacuum and otherwise does not affect them.
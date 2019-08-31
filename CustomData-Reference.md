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

**Value**: One of the below.

* OuterDoor: An airtight door that separates the Vacuum from the Chamber. "Door", "Sliding Door", and "Airtight

## "Inner Door"

A door that provides an airtight seal between the Habitat
   and the Airlock when closed and allows engineers (or vehicles) to pass when
   open.

## "Fill Vent"

An Air Vent block that faces into the Airlock and is
   conveyor-connected to an ample supply of oxygen (e.g., main tanks that
   pressurize the Habitat).

## "Drain Vent"

An Air Vent that faces into the Airlock and is
   conveyor-connected ONLY TO THE DRAIN TANK.

## "Drain Tank"

An Oxygen Tank that is conveyor-connected to the Drain
   Vent AND NOTHING ELSE. Multiple Drain Vents and Drain Tanks per airlock are
   allowed, and the duplicates may be interconnected into one drain system per
   airlock. However, as a whole, each airlock's drain system MUST be fully
   isolated from any other conveyor network.

   Drain Tanks are a crucial feature, as they are what makes the airlock
   "frugal". It's important that Drain Tanks start completely empty when an
   airlock is first operated. It's also a good idea that the number of Drain
   Tanks provided for an airlock is sufficient to hold considerably more oxygen
   than the airlock space itself can hold at 100% pressure. You can calculate
   this roughly with these figures:

   One large ship grid space is 15.625 cubic meters
   One small ship grid space is 0.125 cubic meters
   One large ship Oxygen Tank holds 100,000 cubic meters of oxygen (6,400 grid spaces or about 18 x 18 x 18)
   One small ship Oxygen Tank holds 50,000 cubic meters of oxygen (400,000 grid spaces or about 73 x 73 x 73)

# Optional features

None of these is absolutely required, but they can be configured to make your
airlocks easier to use or more efficient.

   a. Buttons or sensors to trigger airlock operations. If sensors are used,
   their sensing ranges are one of the few things you must set up manually.

   b. Lights for at-a-glance indications of airlock status. The script will
   automatically handle color changes.

   c. LCD panels for more detailed readouts of airlock status. The script will
   intelligently choose how much to display based on the sizes used.

   d. Oxygen tanks for Habitat life support. Of course, most Habitat designs
   will include these anyway, but it is strongly recommended to also configure
   them to be recognized by the airlock script. This way an airlock's
   depressurize cycle can prioritize filling these tanks first, if they happen
   not to be at full capacity. They would naturally need to be
   conveyor-connected to airlock Fill Vents (NOT Drain Vents!) for this to
   work.

# What about existing CustomData?

If a block needs TNGFrugalAirlock config, but it also needs other CustomData
for some other reason, this will fall in one of three situations.

  a. The existing data are in INI format.

  The CustomData used by TNG's Frugal Airlock script is in a simple,
  standardized format known as "INI". It's easy to recognize, as it generally
  looks like:
<pre>[SectionName]
PropertyName=PropertyValue
...
; This is an informational comment because of the semicolon.</pre>

  If the existing CustomData is also INI format, there's a very good chance
  that all of this config data can live together in harmony. Just add the
  airlock config data to the top, adding line breaks as needed to ensure that
  any existing `[SectionNames]` fall at the start of a line.

  b. The existing data are freeform, but not used by any scripts.

  If the old CustomData is merely informational, but you want to keep it, then
  paste the `[TNGFrugalAirlock]` section at the top, and separate it from the
  old text with a few blank lines. Put three hyphens ("`---`") at the beginning
  one of those lines. Everything after the hyphens will be ignored by the
  airlock script, and also by any other script that parses INI-based
  CustomData.

  Another alternative, if you insist that the old text appears at the top, is
  to add a semicolon to the start of every line of old text so the script will
  treat it all as commentary. Then paste the `[TNGFrugalAirlock]` section below,
  ensuring that "`[TNGFrugalAirlock]`" falls at the start of a line.

  c. The existing data are freeform, and scripts are counting on them.

  This will depend entirely on how the other scripts function. Contact me
  and/or the other script authors for guidance.
Listed here are the commands that the TNG's Frugal Airlock script will obey. If the script works perfectly as intended, you won't need these, but they can be useful for troubleshooting, and for integrating with other systems in ways I didn't anticipate.

To issue a command, just perform a Run action on the Programmable Block that serves as the airlock controller, providing the command and any of its arguments as the Argument of the Run action. This can be done manually from the controller's terminal screen (with the Argument field and the Run button), or from anywhere else that actions are triggered (e.g., hotkeys, Timer Blocks, Sensors, other Programmable Blocks).

The format of a command is always `commandname argument1 argument2 ... -switch1 -switch2 ...` The order of arguments matters. Switches may appear anywhere. Each command's description will denote non-mandatory arguments and switches with square brackets: `[optionalargument]`.

# Airlock Modes

Some commands take an airlock "mode" as an argument, which specifies one of several standard states an airlock can be in. The names and meanings of the modes are:

* `OpenToHabitat` - Pressure-match the airlock chamber to the Habitat. Open the Inner Doors. Close and lock the Outer Doors.
* `OpenToVacuum` - Pressure-match the airlock chamber to the Vacuum. Open the Outer Doors. Close and lock the Inner Doors.
* `Lockdown` - This is largely a defensive option, or a "keep out extreme danger" option, not a normal airlock operation. Close and lock all doors. Completely depressurize the airlock. Disable all airlock operation controls that were automatically configured. `Lockdown` cannot be overridden by any of an airlock's "built-in" controls that were configured by the script itself. You would need to change modes by issuing a command from elsewhere, such as directly from the airlock controller.

# `forcemode`

Usage: `forcemode mode airlockname`

Instructs one airlock to _immediately_ transition to a specified mode, regardless of its current state. The controller will attempt to do this as gracefully as possible, but it may prioritize frugality over safety in some situations. Nearby engineers should beware.

`forcemode` also clears any upcoming modes that were queued with [`queuemode`](#queuemode). Once the forced mode is completely reached, the airlock will be on full standby.

`mode` - The new mode to apply. See [Airlock Modes](#Airlock-Modes).

`airlockname` - Name of the single target airlock. Surround in double quotes if the name contains whitespace.

# `queuemode`

Usage: `queuemode mode airlockname [gracedelay] [-cutinline]`

Instructs one airlock to transition to a specified mode. If the airlock is already in transition, it will wait for that transition to complete first, then begin transitioning to the new mode. Contrast with [`forcemode`](#forcemode) .

`mode` - The new mode to apply. See [Airlock Modes](#Airlock-Modes).

`airlockname` - Name of the single target airlock. Surround in double quotes if the name contains whitespace.

`gracedelay` - Number of seconds to pause between mode transitions. If the airlock is _not_ currently in transition (i.e., it is standing by), then `queuemode` will always cause an immediate transition to the new mode, regardless of `gracedelay`. If `gracedelay` is not specified, and the airlock _is_ in transition, it will begin the new transition immediately upon completion of the old one.

However, if `gracedelay` is specified, then the airlock will pause this number of seconds between the end of its original transition and the beginning of the queued one. This can be very useful to minimize interference between multiple engineers using a single airlock.

For example, imagine Engineer Wang is already in the airlock chamber, waiting to exit to the vacuum. The airlock is in transition to the `OpenToVacuum` mode. At the same time, Engineer Johnson wants to enter the airlock from the habitat, so he does something that sends a `queuemode OpenToHabitat "Cox Station Main Airlock"` command. With no `gracedelay`, the airlock would finish depressurizing, open the Outer Doors, but then immediately close them and start repressurizing, giving Wang no chance to get out. If the command were instead `queuemode OpenToHabitat "Cox Station Main Airlock" 5`, then Wang has five seconds to get out, and Johnson has five extra seconds to contemplate the vast emptiness of the cosmos and double check that his visor is down.

`-cutinline` - By default, if the airlock already has a new mode queued up, this command will not queue an additional mode  change. It will emit a warning and do nothing. However, if the `-cutinline` switch is specified, this command will _replace_ the existing queued mode. To be clear, in all cases an airlock will never have more than one mode change queued.

# `rediscover`

Usage: `rediscover [airlockname]`

Forces the script to completely forget, then rediscover, one or all airlocks. The `airlockname` argument specifies the airlock to rediscover. With no argument, all airlocks are affected.

It's advisable to always surround `airlockname` in double quotes (`rediscover "My First Airlock"`), since names are allowed to contain whitespace. If the script has never heard of `airlockname` before, then `rediscover` will skip the "forget" step, but it will still attempt to discover a new airlock with that name.

Run this command whenever you've made any of the following changes, because the script will generally not recognize them otherwise. (However, performing a Recompile on the airlock controller will accomplish this as well.)
* Changed anything in the `[TNGFrugalAirlock]` section of the CustomData of a functional airlock component
* Added or removed functional components in an airlock
* Added or removed an entire airlock

It's also very useful as an initial troubleshooting step when something is going wrong that you don't yet understand.

_Warning:_ `rediscover` is not mindful of an airlock's current state. If it affects an airlock while the airlock is in the middle of some function, the results are not entirely predictable. Nearby engineers should beware. However, `rediscover` will attempt to reset affected airlocks to their safest mode (i.e., pressure-matched with habitat and closed against vacuum) when it is done with discovery.
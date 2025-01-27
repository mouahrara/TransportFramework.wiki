← [Back to Home](Home)

This document details the Station **Events** property.

**For other information, refer to the [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md).**

## Contents
* [Overview](#overview)
* [Event properties](#event-properties)
* [Script commands](#script-commands)
  * [Event properties](#script-eventproperties)
  * [Actors](#script-actors)
  * [Temporary sprites](#script-temporarysprites)
  * [Sounds](#script-sounds)
  * [Control flow](#script-controlflow)
* [See also](#see-also)

## Overview
The `Events` property allows modders to define [events](https://stardewvalleywiki.com/Modding:Event_data) associated with the station that trigger when the player travels from or to that station. In the context of this framework, a station sprite includes a type, an id, a script, a location, and an event filter.

## Event properties
An Event is defined by its properties, some of which are mandatory and others optional. To effectively integrate events into your station, it is essential to understand the purpose of each property. The table below lists each one, specifying their type and default value. An overview of each property is also provided, describing its purpose, offering relevant information, and including usage examples to illustrate how it should be implemented.

<table>
<tr>
<th>Property</th>
<th>Type</th>
<th>Default value</th>
<th>Overview</th>
</tr>
<tr>
<td>

`Type` *(optional)*

</td>
<td>

`string`

</td>
<td>

`Departure`

</td>
<td>
<a id="event-properties-type"></a>

The `Type` property defines the event type, which can be either `Departure` or `Arrival`. When traveling from station A to station B, the departure events of station A are triggered in the listed order, followed by the arrival events of station B in the listed order.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Events":
			[
				{
					"Type": "Departure",
					// ...
				},
				{
					"Type": "Arrival",
					// ...
				}
			]
		}
	]
}
```

In this example, the first event is a **departure** event, triggered by traveling from this station, and the second is an **arrival** event, triggered by traveling to this station.

</td>
</tr>
<tr>
<td>

`Id` *(optional if **Script** is defined)*

</td>
<td>

`string`

</td>
<td>

`StationID_Event_IndexOfTheEvent/`

</td>
<td>
<a id="event-properties-id"></a>

The `Id` property is the [event's unique identifier](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Event_ID_changes). Its purpose depends on whether it is used with or without the Script property.

If the `Script` property is not defined, the `Id` specifies the event to be triggered. The event must be registered in the location defined by the event's `Location` property.

If the `Script` property is defined, the `Id` specifies the identifier for the event created by the script, and must begin with `YourManifestUniqueID`, followed by a unique event name and any applicable [preconditions](https://stardewvalleywiki.com/Modding:Event_data#Event_preconditions).

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Events":
			[
				{
					"Id": "YourManifestUniqueID_NameOfFirstEvent/"
				},
				{
					"Script": "..."
				},
				{
					"Id": "YourManifestUniqueID_NameOfThirdEvent/w sunny",
					"Script": "..."
				}
			]
		}
	]
}
```

In this example, the first event will trigger the event with the identifier `YourManifestUniqueID_NameOfFirstEvent/`. The second event, with the generated identifier `YourManifestUniqueID_Station_0_Event_1/`, will execute its script. The last event, identified by `YourManifestUniqueID_NameOfThirdEvent/`, will only execute its script if the precondition `w sunny` is satisfied, i.e., when the weather is sunny.

</td>
</tr>
<tr>
<td>

`Script` *(optional if **Id** is defined)*

</td>
<td>

`string` *([tokenizable](tokens))*

</td>
<td>

*None*

</td>
<td>
<a id="event-properties-script"></a>

The `Script` property is a [tokenizable string](tokens#overview) composed of multiple commands separated by '/' characters. These commands specify what happens during the event, such as lighting, music, NPC movement, dialogue, etc. They can include any [basic game script commands](https://stardewvalleywiki.com/Modding:Event_data#Event_scripts) as well as [script commands provided by the framework](#script-commands).

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Events":
			[
				{
					"Type": "Departure",
					"Id": "-78765/",
					"Script": "none/follow/Willy 6 12 0/.../end"
				}
			]
		},
	]
}
```

In this example, the station replicates the departure event of the boat station at Willy's back room in the base game.

</td>
</tr>
<tr>
<td>

`Location` *(optional)*

</td>
<td>

`string`

</td>
<td>

Station `Location` property

</td>
<td>
<a id="event-properties-location"></a>

The `Location` property defines the event's location, which must be the unique name of either a [base game location]((https://stardewvalleywiki.com/Modding:Location_data#Location_names)) or a custom location added by a mod.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Location": "UniqueLocationIdentifier1",
			"Events":
			[
				// ...
				{
					"Type": "Departure",
					"Script": "continue/follow/? 0 0 0/.../end"
				},
				{
					"Type": "Arrival",
					"Id": "YourManifestUniqueID_NameOfSecondEvent/",
					"Location": "UniqueLocationIdentifier2"
				}
			]
		}
	]
}
```

In this example, departure from the station will trigger the first event at location `UniqueLocationIdentifier1`, and arrival at the station will trigger the second event with identifier `YourManifestUniqueID_NameOfSecondEvent/`, registered at location `UniqueLocationIdentifier2`.

</td>
</tr>
<tr>
<td>

`Filter` *(optional)*

</td>
<td>

`EventFilter`

</td>
<td>

`null`

</td>
<td>
<a id="event-properties-filter"></a>

The `Filter` property defines additional filters to be applied to events, ensuring that only those matching the filters are triggered. It consists of the following sub-properties:
- `IncludeStations`: A list of stations for which the event should be triggered. If specified, the event will **only** trigger if the station associated with the event (either the departure or arrival station, depending on the event type) is in this list.
  - For a **departure event**, this means the event will **only** trigger if the arrival station is in the list.
  - For an **arrival event**, this means the event will **only** trigger if the departure station is in the list.
- `ExcludeStations`: A list of stations for which the event should not be triggered. If specified, the event will **not** trigger if the station associated with the event (either the departure or arrival station, depending on the event type) is in this list.
  - For a **departure event**, this means the event will **not** trigger if the arrival station is in the list.
  - For an **arrival event**, this means the event will **not** trigger if the departure station is in the list.
- `TravelCount`: The number of travels for which the event will trigger.

> [!NOTE]
> The base game stations are identified by the following Ids:
> - `Bus_BusStop`
> - `Bus_Desert`
> - `Boat_BoatTunnel`
> - `Boat_IslandSouth`
> - `Minecart_Bus`
> - `Minecart_Quarry`
> - `Minecart_Mines`
> - `Minecart_Town`
> - `ParrotExpress_Volcano`
> - `ParrotExpress_Archaeology`
> - `ParrotExpress_Farm`
> - `ParrotExpress_Forest`
> - `ParrotExpress_Docks`

The filter system operates based on priority. If an event matches a higher-priority filter, any events with lower-priority filters will be ignored. The priority order for filters is as follows::
1. `IncludeStations`/`ExcludeStations` + `TravelCount`
2. `TravelCount`
3. `IncludeStations`/`ExcludeStations`
4. *None*

> [!TIP]
> Filters are applied after [preconditions](https://stardewvalleywiki.com/Modding:Event_data#Event_preconditions). Therefore, even if a higher-priority event matches the filters, it will be ignored if it does not satisfy its preconditions.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Events":
			[
				// ...
				{
					"Type": "Departure",
					"Script": "continue/follow/? 0 0 0/.../end",
					"Filter":
					{
						"IncludeStations": [ "UniqueStationIdentifier" ],
						"TravelCount": 1
					}
				},
				{
					"Type": "Departure",
					"Script": "continue/follow/? 0 0 0/.../end",
					"Filter":
					{
						"TravelCount": 1
					}
				},
				{
					"Type": "Departure",
					"Script": "continue/follow/? 0 0 0/.../end",
					"Filter":
					{
						"IncludeStations": [ "UniqueStationIdentifier" ]
					}
				},
				{
					"Type": "Departure",
					"Script": "continue/follow/? 0 0 0/.../end"
				},
			]
		}
	]
}
```

In this example:
- The first event will be triggered if it is **the first** travel to **the station** `UniqueStationIdentifier`.
- The second event will be triggered if it is **the first** travel to **any station other than** `UniqueStationIdentifier`.
- The third event will be triggered if it is **not the first** travel to **the station** `UniqueStationIdentifier`.
- The last event will be triggered if it is **not the first** travel to **any station other than** `UniqueStationIdentifier`.

</td>
</tr>
</table>

## Script commands
The framework introduces new event script commands that are particularly useful for creating travel event scripts. These commands can be used to modify event properties, adjust actor behavior, manage temporary sprites and sounds, and control script execution flow.

> [!NOTE]
> Unlike the base game event commands, the event commands introduced by the framework use a separate temporary sprite list, which contains only the temporary sprites added during the event. This approach simplifies event creation and ensures full determinism. Similarly, sounds triggered by the framework are managed in a distinct sound list. However, unlike temporary sprites, these sounds can only be stopped by the framework's event commands.

*If you have any suggestions for improvements or new commands, please inform me so that I can incorporate them!*

<h3 id="script-eventproperties">Event properties</h3>
The following commands define the event properties. By default, events created using the `Script` property have the following values:

- **showActiveObject**: false
- **showGroundObjects**: true
- **showWorldCharacters**: true
- **ignoreObjectCollisions**: false

<table>
<tr>
<th>Command</th>
<th>Overview</th>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_hideActiveObject**

</td>
<td>
<a id="script-eventproperties-hideactiveobject"></a>

This command hides the object held by the player.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_showActiveObject**

</td>
<td>
<a id="script-eventproperties-showactiveobject"></a>

This command shows the object held by the player.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_hideGroundObjects**

</td>
<td>
<a id="script-eventproperties-hidegroundobjects"></a>

This command hides ground objects.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_showGroundObjects**

</td>
<td>
<a id="script-eventproperties-showgroundobjects"></a>

This command shows ground objects.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_hideWorldCharacters**

</td>
<td>
<a id="script-eventproperties-hideworldcharacters"></a>

This command hides non-actor NPCs.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_showWorldCharacters**

</td>
<td>
<a id="script-eventproperties-showworldcharacters"></a>

This command shows non-actor NPCs.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_ignoreObjectCollisions**

</td>
<td>
<a id="script-eventproperties-ignoreobjectcollisions"></a>

This command enables ignoring collisions between actors and objects.

It mainly affects actor movements when using the **mouahrara.TransportFramework_moveTo** command.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_considerObjectCollisions**

</td>
<td>
<a id="script-eventproperties-considerobjectcollisions"></a>

This command enables considering collisions between actors and objects.

It mainly affects actor movements when using the **mouahrara.TransportFramework_moveTo** command.

</td>
</tr>
</table>

<h3 id="script-actors">Actors</h3>
The following commands are related to event actors.

<table>
<tr>
<th>Command</th>
<th>Overview</th>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_moveTo**

</td>
<td>
<a id="script-actors-moveto"></a>

This command automatically moves an actor to a specific tile, with optional arguments for speed and duration limit.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

actor

</td>
<td>

The unique name of the actor to be moved.

</td>
</tr>
<tr>
<td>

1-2

</td>
<td>

tile

</td>
<td>

The tile, in the form `<x>` `<y>`, to which the actor should be moved.

</td>
</tr>
<tr>
<td>

3

</td>
<td>

direction

</td>
<td>

The final facing direction of the actor. This supports case-insensitive direction names (`down`, `left`, `right`, or `up`) or [numeric values](https://stardewvalleywiki.com/Modding:Event_data#Directions).

</td>
</tr>
<tr>
<td>

4

</td>
<td>

added-speed *(optional)*

</td>
<td>

The additional speed for the actor. The higher the value, the faster the actor will move. If the actor is a player, a value greater than 0 will result in the player running.

</td>
</tr>
<tr>
<td>

5

</td>
<td>

duration-limit *(optional)*

</td>
<td>

The maximum duration in milliseconds for the actor’s movement. If the duration exceeds this limit, the actor will be instantly warped to the target tile.

> [!NOTE]
> If the player is blocked for more than 3 seconds, warping will be enforced regardless of the duration limit.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_moveTo farmer 12 9 up 1` moves the player by running to the tile coordinates (`12`, `9`) with the final facing direction being **up**, without a duration limit.

> [!NOTE]
> This command is incompatible with the `beginSimultaneousCommand` command, meaning only one actor can be moved at a time.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_hideActor**

</td>
<td>
<a id="script-actors-hideactor"></a>

This command hides an actor.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

actor

</td>
<td>

The unique name of the actor to be hidden.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_hideActor farmer` hides the player.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_showActor**

</td>
<td>
<a id="script-actors-showactor"></a>

This command shows an actor.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

actor

</td>
<td>

The unique name of the actor to be shown.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_showActor farmer` shows the player.

> [!NOTE]
> The command internally modifies the actor's `drawOffset`. If it was previously set using commands like `positionOffset`, you will need to reapply it to restore the offset.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_disableShadowOffset**

</td>
<td>
<a id="script-actors-disableshadowoffset"></a>

This command disables the shadow offset of an actor.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

actor

</td>
<td>

The unique name of the actor whose shadow offset is to be disabled.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_disableShadowOffset farmer` disables the shadow offset of the player.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_enableShadowOffset**

</td>
<td>
<a id="script-actors-enableshadowoffset"></a>

This command enables the shadow offset of an actor.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

actor

</td>
<td>

The unique name of the actor whose shadow offset is to be enabled.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_enableShadowOffset farmer` enables the shadow offset of the player.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_beginSyncWithTemporarySprite**

</td>
<td>
<a id="script-actors-beginsyncwithtemporarysprite"></a>

This command synchronizes the position of an actor with a temporary sprite, which is useful for aligning an actor's movement with a vehicle or other moving object.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

actor

</td>
<td>

The unique name of the actor to be synchronized.

</td>
</tr>
<tr>
<td>

1

</td>
<td>

index *(optional)*

</td>
<td>

The zero-based index of the temporary sprite to synchronize with the actor. If no index is specified, it will be synchronized with the last temporary sprite.

> [!NOTE]
> A negative index can be used to select a temporary sprite counting backward from the last one.

</td>
</tr>
<tr>
<td>

2

</td>
<td>

type *(optional)*

</td>
<td>

Determines whether the synchronization is based on the actor’s **position** (default) or **offset**.

> [!NOTE]
> If the synchronization is based on the actor’s offset, the actor’s shadow offset will be automatically enabled.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_beginSyncWithTemporarySprite farmer -1` synchronizes the player with the last temporary sprite.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_endSyncWithTemporarySprite**

</td>
<td>
<a id="script-actors-endsyncwithtemporarysprite"></a>

This command ends the synchronization of an actor.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

actor

</td>
<td>

The unique name of the actor for which to end synchronization.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_endSyncWithTemporarySprite farmer` ends player synchronization.

</td>
</tr>
</table>

<h3 id="script-temporarysprites">Temporary sprites</h3>
The following commands are related to temporary sprites.

<table>
<tr>
<th>Command</th>
<th>Overview</th>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_temporaryAnimatedSprite**

</td>
<td>
<a id="script-temporarysprites-temporaryanimatedsprite"></a>

This command creates a temporary animated sprite.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

texture name

</td>
<td>

The asset name of the texture to be drawn.

</td>
</tr>
<tr>
<td>

1-4

</td>
<td>

source rectangle

</td>
<td>

The pixel area within the texture to be drawn, in the form `<x>` `<y>` `<width>` `<height>`.

</td>
</tr>
<tr>
<td>

5

</td>
<td>

interval

</td>
<td>

The duration in milliseconds for each frame in the animation.

</td>
</tr>
<tr>
<td>

6

</td>
<td>

animation length

</td>
<td>

The number of frames in the animation.

</td>
</tr>
<tr>
<td>

7

</td>
<td>

number of loops

</td>
<td>

The number of times to repeat the animation.

</td>
</tr>
<tr>
<td>

8-9

</td>
<td>

position

</td>
<td>

The tile position at which to draw the sprite, in the form `<x>` `<y>`

</td>
</tr>
<tr>
<td>

10

</td>
<td>

flicker

</td>
<td>

Determines whether to draw the sprite only during odd-numbered frames of its animation (`true` or `false`).

</td>
</tr>
<tr>
<td>

11

</td>
<td>

flip

</td>
<td>

Determines whether to flip the sprite horizontally when it's drawn (`true` or `false`).

</td>
</tr>
<tr>
<td>

12

</td>
<td>

layer depth

</td>
<td>

The tile Y position to use in the layer depth calculation, which determines which sprite is drawn on top when sprites overlap.

</td>
</tr>
<tr>
<td>

13

</td>
<td>

alpha fade

</td>
<td>

The alpha fade applied to the sprite. The higher the value, the faster the sprite fades out. The formula is: `alpha -= alpha_fade * ((!time_based_motion) ? 1 : time.ElapsedGameTime.Milliseconds)`

</td>
</tr>
<tr>
<td>

14

</td>
<td>

color

</td>
<td>

The [standard color](https://stardewvalleywiki.com/Modding:Common_data_field_types#Color) to apply to the sprite. To display the sprite in its original colors, set it to `White`.

</td>
</tr>
<tr>
<td>

15

</td>
<td>

scale

</td>
<td>

A multiplier applied to the sprite size (in addition to the normal 4x pixel zoom).

</td>
</tr>
<tr>
<td>

16

</td>
<td>

scale change

</td>
<td>

The scale change applied to the sprite. The formula is: `scale += scale_change * ((!time_based_motion) ? 1 : time.ElapsedGameTime.Milliseconds)`.

</td>
</tr>
<tr>
<td>

17

</td>
<td>

rotation

</td>
<td>

The rotation applied to the sprite, measured in radians.

</td>
</tr>
<tr>
<td>

18

</td>
<td>

rotation change

</td>
<td>

The rotation change applied to the sprite. The formula is: `rotation += rotation_change`.

</td>
</tr>
<tr>
<td>

19+

</td>
<td>

flags *(optional)*

</td>
<td>

Any combination of these space-delimited flags:
- **texture_name** `<texture_name>`: Alternative to field 0.
- **source_rectangle** `<x>` `<y>` `<width>` `<height>`: Alternative to fields 1-4.
- **interval** `<interval>`: Alternative to field 5.
- **interval_change** `<interval_change>`: The interval change applied to the sprite, adjusting the interval between sprite animation frames. The formula is: `interval += interval_change * ((!time_based_motion) ? 1 : time.ElapsedGameTime.Milliseconds);`.
- **interval_variation** `<interval_variation>`: The interval variation applied to the sprite, randomly adjusting the interval between sprite animation frames. The formula is: `timer += RandomFloat(-interval_variation, interval_variation) * ((!time_based_motion) ? 1 : time.ElapsedGameTime.Milliseconds);`.
- **animation_length** `<animation_length>`: Alternative to field 6.
- **number_of_loops** `<number_of_loops>`: Alternative to field 7.
- **position** `<x>` `<y>`: Alternative to fields 8-9.
- **flicker** `<flicker>`: Alternative to field 10.
- **flip** `<flip>`: Alternative to field 11.
- **vertical_flip** `<vertical_flip>`: Determines whether to flip the sprite vertically when it's drawn (`true` or `false`).
- **layer_depth** `<layer_depth>`: Alternative to field 12.
- **alpha_fade** `<alpha_fade>`: Alternative to field 13.
- **color** `<color>`: Alternative to field 14.
- **time_based_motion** `<time_based_motion>`: Determines whether sprite changes (movement, acceleration, etc.) are time-based (`true` or `false`).
- **motion** `<x>` `<y>`: The motion applied to the sprite, measured in pixels. The formula is: `position += motion * ((!time_based_motion) ? 1 : time.ElapsedGameTime.Milliseconds)`.
- **acceleration** `<x>` `<y>`: The acceleration applied to the sprite, measured in pixels. The formula is: `motion += acceleration * ((!time_based_motion) ? 1 : time.ElapsedGameTime.Milliseconds)`.
- **acceleration_change** `<x>` `<y>`: The acceleration change applied to the sprite, measured in pixels. The formula is: `acceleration += acceleration_change`.
- **stop_accelerating_when_velocity_is_zero** `<stop_accelerating_when_velocity_is_zero>`: Determines whether to stop sprite motion, acceleration and acceleration change when velocity is zero (`true` or `false`).
- **scale** `<scale>`: Alternative to field 15.
- **scale_change** `<scale_change>`: Alternative to field 16.
- **scale_change_change** `<scale_change_change>`: The scale change change applied to the sprite. The formula is: `scale_change += scale_change_change * ((!time_based_motion) ? 1 : time.ElapsedGameTime.Milliseconds)`.
- **rotation** `<rotation>`: Alternative to field 17.
- **rotation_change** `<rotation_change>`: Alternative to field 18.
- **rotation_change_change** `<rotation_change_change>`: The rotation change change applied to the sprite. The formula is: `rotation_change += rotation_change_change * ((!time_based_motion) ? 1 : time.ElapsedGameTime.Milliseconds)`.
- **stop_rotating_when_velocity_is_zero** `<stop_rotating_when_velocity_is_zero>`: Determines whether to sprite rotation change and rotation change change when rotational velocity is zero (`true` or `false`).
- **shake_intensity** `<intensity>`: The shake intensity applied to the sprite, measured in pixels, randomly adjusting the sprite position.
- **shake_intensity_change** `<intensity_change>`: The shake intensity change applied to the sprite, measured in pixels. The formula is: `shake_intensity += shake_intensity_change * time.ElapsedGameTime.Milliseconds`.
- **sway** `<starting_x>` `<starting_y>` `<ending_x>` `<ending_y>` `<multiplier_x>` `<multiplier_y>` `<speed_x>` `<speed_y>` `<function_X>` `<function_Y>` `<axis>` `<sway_offset>`: The sway applied to the sprite.
  - **starting_x**: The starting tile position on the X-axis.
  - **starting_y**: The starting tile position on the Y-axis.
  - **ending_x**: The ending tile position on the X-axis.
  - **ending_y**: The ending tile position on the Y-axis.
  - **multiplier_x**: A multiplier for swaying in the X-axis (in addition to the normal 4x pixel zoom).
  - **multiplier_y**: A multiplier for swaying in the Y-axis (in addition to the normal 4x pixel zoom).
  - **speed_x**: The speed of the swaying motion along the X-axis.
  - **speed_y**: The speed of the swaying motion along the Y-axis.
  - **function_X**: The mathematical function used to calculate the swaying motion on the X-axis, must be one of `default`, `sin`, or `cos`. If set to `default`, the sine function will be used.
  - **function_Y**: The mathematical function used to calculate the swaying motion on the Y-axis, must be one of `default`, `sin`, or `cos`. If set to `default`, the cosine function will be used.
  - **axis**: The axis on which to apply swaying, must be one of `default`, `x`, `y`, or `xy`. If set to `default`, swaying will be applied to both the X and Y axes.
  - **sway_offset**: The offset in swaying motion, must be one of `default` or a floating-point number. If set to `default`, a random floating-point number between 0 and 100 will be used.
- **light** `<color>` `<radius>`: The light source added to the sprite, with the specified [standard color](https://stardewvalleywiki.com/Modding:Common_data_field_types#Color) and radius. Note that the light is not centered but is attached to the top-left corner pixel (0, 0) of the sprite.
- **tick_before_animation_start** `<ticks>`: The number of game ticks before the animation starts.
- **delay_before_animation_start** `<milliseconds>`: The number of milliseconds before the animation starts.
- **start_sound** `<sound>`: The sound to play at the start of the animation. Note that this requires the **delay_before_animation_start** to be greater than 0.
- **end_sound** `<sound>`: The sound to play when the sprite is unloaded.
- **frame_sound** `<sound>` `<index>`: The sound to play when a specific animation frame (specified by the index) is drawn.
- **ping_pong** `<ping_pong>`: Determines whether to replay the animation in reverse from the last frame back to the first frame at the end of the animation (`true` or `false`).
- **hold_last_frame** `<hold_last_frame>`: Determines whether to freeze the last frame as long as the sprite is drawn, after playing the animation once (`true` or `false`).
- **draw_above_always_front** `<draw_above_always_front>`: Determines whether to draw the sprite above the always-front layer (`true` or `false`).

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_temporaryAnimatedSprite LooseSprites\\Cursors 288 1311 16 38 70 6 1 12 7.625 false false 10.0 0 1 0 0 0 hold_last_frame` creates a temporary animated sprite that plays a six-frame animation once. The animation's first frame is sourced from the `LooseSprites\\Cursors` texture file (`288`, `1311`, `16`, `38`), corresponding to the first frame of the bus door closing animation. The sprite is drawn at tile position (`22`, `7.625`), and it holds the last frame, i.e., the closed door frame, after completing the animation.

> [!NOTE]
> The sprites are updated every game tick (≈60 times per second).

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_changeTemporaryAnimatedSprite**

</td>
<td>
<a id="script-temporarysprites-changetemporaryanimatedsprite"></a>

This command changes the flags of a temporary animated sprite when the specified sprite position conditions are satisfied.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

change index

</td>
<td>

The zero-based index of the temporary animated sprite to be changed.

> [!NOTE]
> A negative index can be used to select a temporary animated sprite counting backward from the last one.

</td>
</tr>
<tr>
<td>

1

</td>
<td>

compare index

</td>
<td>

The zero-based index of the temporary animated sprite to be compared.

> [!NOTE]
> A negative index can be used to select a temporary animated sprite counting backward from the last one.

</td>
</tr>
<tr>
<td>

2

</td>
<td>

operator x

</td>
<td>

The operator for comparing the X tile position of the sprite (`none`, `<`, `<=`, `!=`, `==`, `>` or `>=`).

</td>
</tr>
<tr>
<td>

3

</td>
<td>

x

</td>
<td>

The reference value for comparing the X tile position of the sprite.

</td>
</tr>
<tr>
<td>

4

</td>
<td>

operator y

</td>
<td>

The operator for comparing the Y tile position of the sprite (`none`, `<`, `<=`, `!=`, `==`, `>` or `>=`).

</td>
</tr>
<tr>
<td>

5

</td>
<td>

y

</td>
<td>

The reference value for comparing the Y tile position of the sprite.

</td>
</tr>
<tr>
<td>

6

</td>
<td>

delay

</td>
<td>

The delay in milliseconds after the conditions are satisfied, before the changes are applied.

</td>
</tr>
<tr>
<td>

7+

</td>
<td>

flags

</td>
<td>

See the description of the **flags** field of the **mouahrara.TransportFramework_temporaryAnimatedSprite** command.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_changeTemporaryAnimatedSprite -1 -1 none 0 < 9.75 500 motion 0 0 acceleration 0 -0.1` changes the motion and acceleration of the last temporary animated sprite 500 milliseconds after its Y tile position falls below 9.75.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_removeTemporarySprites**

</td>
<td>
<a id="script-temporarysprites-removetemporarysprites"></a>

This command removes temporary sprites whose properties match the specified arguments.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

texture name *(optional)*

</td>
<td>

The texture name of the sprites to be removed.

</td>
</tr>
<tr>
<td>

1-4

</td>
<td>

source rectangle *(optional)*

</td>
<td>

The source rectangle of the sprites to be removed, in the form `<x>` `<y>` `<width>` `<height>`.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_removeTemporarySprites LooseSprites\Cursors` removes all temporary sprites with the texture name **LooseSprites\\Cursors**.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_removeTemporarySpritesRange**

</td>
<td>
<a id="script-temporarysprites-removetemporaryspritesrange"></a>

This command removes a range of temporary sprites.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

index *(optional)*

</td>
<td>

The zero-based starting index of the range of temporary sprites to be removed. The default value is `-1`.

> [!NOTE]
> A negative index can be used to select a temporary sprite counting backward from the last one.

</td>
</tr>
<tr>
<td>

1

</td>
<td>

count *(optional)*

</td>
<td>

The number of elements to be removed. The default value is `1`.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_removeTemporarySpritesRange -3 3` removes the last 3 temporary sprites.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_destroyObjectsOnCollision**

</td>
<td>
<a id="script-temporarysprites-destroyobjectsoncollision"></a>

This command adds a collision box to a temporary sprite, destroying objects on collision.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

index *(optional)*

</td>
<td>

The zero-based index of the temporary sprite to which to add the collision box. If no index is specified, the collision box will be added to the last temporary sprite.

> [!NOTE]
> A negative index can be used to select a temporary sprite counting backward from the last one.

</td>
</tr>
<tr>
<td>

1-4

</td>
<td>

collision box *(optional)*

</td>
<td>

The collision box to be added to the temporary sprite, in the form `<x>` `<y>` `<width>` `<height>`, where the tile position `<x>` `<y>` is relative to the sprite position. If not specified, the collision box will cover the entire sprite.

> [!NOTE]
> For consistency, the collision box is automatically scaled according to the sprite's scale.

</td>
</tr>
<tr>
<td>

5

</td>
<td>

show destroyed object *(optional)*

</td>
<td>

Determines whether to show object destruction particles (`true` or `false`). The default value is `true`.

</td>
</tr>
<tr>
<td>

6

</td>
<td>

play sound *(optional)*

</td>
<td>

Determines whether to play destruction sounds (`true` or `false`). The default value is `true`.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_destroyObjectsOnCollision -3 0 1.5 8 2.25 true true` adds a collision box to the third-to-last temporary sprite, offset by 1.5 tiles on the y-axis and covering an area of 8 tiles in width and 2.25 tiles in height.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_preserveObjectsOnCollision**

</td>
<td>
<a id="script-temporarysprites-preserveobjectsoncollision"></a>

This command removes collision boxes of a temporary sprite, preserving objects on collision.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

index *(optional)*

</td>
<td>

The zero-based index of the temporary sprite from which to remove collision boxes. If no index is specified, collision boxes of the last temporary sprite will be removed.

> [!NOTE]
> A negative index can be used to select a temporary sprite counting backward from the last one.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_preserveObjectsOnCollision -3` removes collision boxes from the third-to-last temporary sprite.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_temporaryFarmerSprite**

</td>
<td>
<a id="script-temporarysprites-temporaryfarmersprite"></a>

This command adds a temporary farmer sprite to the event. It is a **specialized command** that does not rely on temporary sprites internally, so related commands do not apply. Understanding how [farmer sprites](https://stardewvalleywiki.com/Modding:Farmer_sprite) work is necessary to correctly use this command.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

frame index

</td>
<td>

The frame index of the texture to be drawn.

</td>
</tr>
<tr>
<td>

1-4

</td>
<td>

source rectangle

</td>
<td>

The pixel area within the texture to be drawn, in the form `<x>` `<y>` `<width>` `<height>`.

</td>
</tr>
<tr>
<td>

5-6

</td>
<td>

position

</td>
<td>

The tile position at which to draw the sprite, in the form `<x>` `<y>`.

</td>
</tr>
<tr>
<td>

7

</td>
<td>

facing direction *(optional)*

</td>
<td>

The farmer's facing direction. This supports case-insensitive direction names (`down`, `left`, `right`, or `up`) or [numeric values](https://stardewvalleywiki.com/Modding:Event_data#Directions).

> [!WARNING]
> The final rendering will be inconsistent if the player's direction doesn't match that of the sprite, so it's **strongly recommended** to set this field.

</td>
</tr>
<tr>
<td>

8

</td>
<td>

flip *(optional)*

</td>
<td>

Determines whether to flip the sprite horizontally when it's drawn (`true` or `false`).

</td>
</tr>
<tr>
<td>

9

</td>
<td>

hide secondary arm *(optional)*

</td>
<td>

Determines whether to hide the secondary arm (`true` or `false`).

</td>
</tr>
<tr>
<td>

10

</td>
<td>

hide arms *(optional)*

</td>
<td>

Determines whether to hide arms (`true` or `false`).

</td>
</tr>
<tr>
<td>

11

</td>
<td>

layer depth *(optional)*

</td>
<td>

The tile Y position to use in the layer depth calculation, which determines which sprite is drawn on top when sprites overlap.

</td>
</tr>
<tr>
<td>

12

</td>
<td>

color *(optional)*

</td>
<td>

The [standard color](https://stardewvalleywiki.com/Modding:Common_data_field_types#Color) to apply to the sprite. To display the sprite in its original colors, set it to `White`.

</td>
</tr>
<tr>
<td>

13

</td>
<td>

scale *(optional)*

</td>
<td>

A multiplier applied to the sprite size (in addition to the normal 4x pixel zoom).

</td>
</tr>
<tr>
<td>

14

</td>
<td>

rotation *(optional)*

</td>
<td>

The rotation applied to the sprite, measured in radians.

</td>
</tr>
<tr>
<td>

15-16

</td>
<td>

offset *(optional)*

</td>
<td>

The pixel offset applied to the sprite, in the form `<x>` `<y>`.

</td>
</tr>
<tr>
<td>

17

</td>
<td>

sprite index *(optional)*

</td>
<td>

The zero-based index of the temporary sprite to synchronize with the farmer sprite. If no index is specified, it will be synchronized with the last temporary sprite.

> [!NOTE]
> A negative index can be used to select a temporary sprite counting backward from the last one.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_temporaryFarmerSprite 117 48 608 16 32 21.0625 7.6875 3 true true false 9.99` adds a temporary farmer sprite with a frame index of 117 and a source rectangle of (`48`, `608`, `16`, `32`) at tile position (`21.0625`, `7.6875`), setting the farmer's facing direction to the left, with the sprite flipped horizontally, the second arm hidden, and a layer depth of 9.99.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_removeTemporaryFarmerSprites**

</td>
<td>
<a id="script-temporarysprites-removetemporaryfarmersprites"></a>

This command removes temporary farmer sprites whose properties match the specified arguments.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

frame index *(optional)*

</td>
<td>

The frame index of the temporary farmer sprites to be removed.

</td>
</tr>
<tr>
<td>

1-4

</td>
<td>

source rectangle *(optional)*

</td>
<td>

The source rectangle of the temporary farmer sprites to be removed, in the form `<x>` `<y>` `<width>` `<height>`.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_removeTemporaryFarmerSprites 117` removes all temporary farmer sprites with the frame index **117**.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_removeTemporaryFarmerSpritesRange**

</td>
<td>
<a id="script-temporarysprites-removetemporaryfarmerspritesrange"></a>

This command removes a range of temporary farmer sprites.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

index *(optional)*

</td>
<td>

The zero-based starting index of the range of temporary farmer sprites to be removed. The default value is `-1`.

> [!NOTE]
> A negative index can be used to select a temporary farmer sprite counting backward from the last one.

</td>
</tr>
<tr>
<td>

1

</td>
<td>

count *(optional)*

</td>
<td>

The number of elements to be removed. The default value is `1`.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_removeTemporaryFarmerSpritesRange` removes the last temporary farmer sprite.

</td>
</tr>
</table>

<h3 id="script-sounds">Sounds</h3>
The following commands are related to sounds.

<table>
<tr>
<th>Command</th>
<th>Overview</th>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_playSound**

</td>
<td>
<a id="script-sounds-playsound"></a>

This command plays a sound.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

name

</td>
<td>

The name of the [sound](https://stardewvalleywiki.com/Modding:Audio#Sound) to be played.

</td>
</tr>
<tr>
<td>

1

</td>
<td>

volume *(optional)*

</td>
<td>

The volume at which the sound should be played, specified as a number between `0` and `100`. The default value is `100`.

</td>
</tr>
<tr>
<td>

2

</td>
<td>

volume change *(optional)*

</td>
<td>

The volume change applied to the sound. The formula is: `volume += volume_change`.

</td>
</tr>
<tr>
<td>

3

</td>
<td>

pitch *(optional)*

</td>
<td>

The pitch of the sound, specified as a number between `0` and `2400`. The default value is `1200`.

</td>
</tr>
<tr>
<td>

4

</td>
<td>

pitch change *(optional)*

</td>
<td>

The pitch change applied to the sound. The logic is:

```csharp
float new_pitch = pitch + pitch_change;

if (new_pitch < pitch_min || pitch_max < new_pitch)
{
	if (loop_pitch)
	{
		new_pitch = pitch_min + Math.Abs((new_pitch - pitch_min) % (pitch_max - pitch_min + 1));
	}
	else
	{
		new_pitch = (new_pitch < pitch_min) ? pitch_min : pitch_max;
	}
}
pitch = new_pitch;
```

</td>
</tr>
<tr>
<td>

5

</td>
<td>

pitch min *(optional)*

</td>
<td>

The minimum pitch of the sound, specified as a number between `0` and `2400`. The default value is `0`.

</td>
</tr>
<tr>
<td>

6

</td>
<td>

pitch_max *(optional)*

</td>
<td>

The maximum pitch of the sound, specified as a number between `0` and `2400`. The default value is `2400`.

</td>
</tr>
<tr>
<td>

7

</td>
<td>

loop_pitch *(optional)*

</td>
<td>

Determines whether the pitch should be looped when the minimum or maximum pitch is reached (`true` or `false`). The default value is `true`.

</td>
</tr>
<tr>
<td>

8

</td>
<td>

position *(optional)*

</td>
<td>

The tile position where the sound should be played. If omitted, the sound will be heard regardless of the player's position.

</td>
</tr>
<tr>
<td>

9

</td>
<td>

sound context *(optional)*

</td>
<td>

The context of the sound (`NPC` or `Default`). The default value is `Default`.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_playSound trainLoop 80 0.25` plays the sound trainLoop at a volume of 80, with a volume change of 0.25.

> [!NOTE]
> The sounds are updated every game tick (≈60 times per second).

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_changeSound**

</td>
<td>
<a id="script-sounds-changesound"></a>

This command changes the properties of a currently playing sound.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

index

</td>
<td>

The zero-based index of the sound to be changed.

> [!NOTE]
> A negative index can be used to select a sound counting backward from the last one.

</td>
</tr>
<tr>
<td>

1

</td>
<td>

volume *(optional)*

</td>
<td>

See the description of the **volume** field of the **mouahrara.TransportFramework_playSound** command.

</td>
</tr>
<tr>
<td>

2

</td>
<td>

volume change *(optional)*

</td>
<td>

See the description of the **volume change** field of the **mouahrara.TransportFramework_playSound** command.

</td>
</tr>
<tr>
<td>

3

</td>
<td>

pitch *(optional)*

</td>
<td>

See the description of the **pitch** field of the **mouahrara.TransportFramework_playSound** command.

</td>
</tr>
<tr>
<td>

4

</td>
<td>

pitch change *(optional)*

</td>
<td>

See the description of the **pitch change** field of the **mouahrara.TransportFramework_playSound** command.

</td>
</tr>
<tr>
<td>

5

</td>
<td>

pitch min *(optional)*

</td>
<td>

See the description of the **pitch min** field of the **mouahrara.TransportFramework_playSound** command.

</td>
</tr>
<tr>
<td>

6

</td>
<td>

pitch max *(optional)*

</td>
<td>

See the description of the **pitch max** field of the **mouahrara.TransportFramework_playSound** command.

</td>
</tr>
<tr>
<td>

7

</td>
<td>

loop pitch *(optional)*

</td>
<td>

See the description of the **loop pitch** field of the **mouahrara.TransportFramework_playSound** command.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_changeSound -1 none -0.25` changes the **volume change** of the last sound.

> [!TIP]
> The keyword `none` can be used to ignore a parameter and leave it unchanged.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_stopSounds**

</td>
<td>
<a id="script-sounds-stopsounds"></a>

This command stops sounds whose properties match the specified arguments.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

name *(optional)*

</td>
<td>

The name of the sounds to be removed.

</td>
</tr>
<tr>
<td>

1

</td>
<td>

audio stop options *(optional)*

</td>
<td>

Determines how the sound should be stopped (`Immediate` or `AsAuthored`). The default value is `Immediate`.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_stopSounds trainLoop` stops all sounds with the name **trainLoop**.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_stopSoundsRange**

</td>
<td>
<a id="script-sounds-stopsoundsrange"></a>

This command stops a range of sounds.

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

index *(optional)*

</td>
<td>

The zero-based starting index of the range of sounds to be removed. The default value is `-1`.

> [!NOTE]
> A negative index can be used to select a sound counting backward from the last one.

</td>
</tr>
<tr>
<td>

1

</td>
<td>

count

</td>
<td>

The number of elements to be removed. The default value is `1`.

</td>
</tr>
<tr>
<td>

2

</td>
<td>

audio stop options *(optional)*

</td>
<td>

See the description of the **audio stop options** field of the **mouahrara.TransportFramework_stopSounds** command.

</td>
</tr>
</table>

For example, the command `mouahrara.TransportFramework_stopSoundsRange -3 3` removes the last 3 sounds.

</td>
</tr>
</table>

<h3 id="script-controlflow">Control flow</h3>
The following commands are related to the control flow.

<table>
<tr>
<th>Command</th>
<th>Overview</th>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_query**

</td>
<td>
<a id="script-controlflow-query"></a>

This command conditions the execution of subsequent commands based on the result of a [game state query](https://stardewvalleywiki.com/Modding:Game_state_queries).

Here are the command arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

0

</td>
<td>

query

</td>
<td>

The query used to condition the next commands.

</td>
</tr>
<tr>
<td>

1

</td>
<td>

n1

</td>
<td>

The number of commands to execute if the query is **true**.

</td>
</tr>
<tr>
<td>

2

</td>
<td>

n2 *(optional)*

</td>
<td>

The number of commands to execute if the query is **false**.

</td>
</tr>
</table>

For example, the following script replicates the departure event of the boat station at Willy's back room in the base game.

```json
{
	// ...
	"Script":	"...
				/mouahrara.TransportFramework_query \"RANDOM 0.2\" 3
				/mouahrara.TransportFramework_query \"RANDOM 0.5\" 1 1
				/textAboveHead Willy \"[LocalizedText Strings\\Locations:BoatTunnel_willyText_random0]\"
				/textAboveHead Willy \"[LocalizedText Strings\\Locations:BoatTunnel_willyText_random1]\"
				..."
}
```

In this example, the command `textAboveHead Willy \"[LocalizedText Strings\\Locations:BoatTunnel_willyText_random0]\"` has a 0.1 probability (0.2 x 0.5) of being executed, the command `textAboveHead Willy \"[LocalizedText Strings\\Locations:BoatTunnel_willyText_random1]\"` also has a 0.1 probability (0.2 x (1 - 0.5)) of being executed, and there is a 0.8 probability (1 - 0.2) that none of these commands will be executed.

</td>
</tr>
</table>

## See also
* [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md) for other information

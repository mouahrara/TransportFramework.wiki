← [Back to Home](Home)

This document lists various tools available for identifying and resolving issues within your content pack.

**For other information, refer to the [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md).**

## Contents
* [Schema validator](#schema-validator)
* [Console commands](#console-commands)
  * [`tf_summary`](#tf_summary)
  * [`tf_show`](#tf_show)
  * [`tf_update`](#tf_update)
  * [`tf_template_summary`](#tf_template_summary)
  * [`tf_template_show`](#tf_template_show)
* [See also](#see-also)

## Schema validator
The schema validator is an online tool that allows you to automatically validate the structure of your `content.json` and `manifest.json` files to detect common issues. However, it is still **strongly recommended** to test your content pack in-game before releasing it, as the validator wont catch all issues.

To validate:
1. Go to [smapi.io/json](https://smapi.io/json).
2. Set the format to 'Manifest' (for `manifest.json`) or 'None' (for `content.json`).
3. Drag & drop the JSON file onto the textbox, or paste in the text.
4. Click the button to generate a validation summary.

Troubleshooting tips
* Ensure your content pack uses the latest format version, especially after updates.
* `Unexpected character` errors indicate syntax issues in JSON. Try checking the line mentioned (or the one above it) for a missing comma, bracket, etc.

## Console commands
Transport Framework adds several console commands for testing and troubleshooting. Enter `help` directly in the SMAPI console to display the list of available commands and `help [command]` for more information about a command.

### `tf_summary`
This command lists stations.

Usage: tf_summary [manifestsUniqueId = "all"] [location = "all"] [network = "all"]\
Lists stations that match the provided command arguments. The "all" keyword matches all stations.
- manifestsUniqueId: The unique ID of a mod's manifest.
- location: The name of a location.
- network: The name of a network.

For example:
```
tf_summary
[Transport Framework] List of 13 stations found:

mouahrara.TransportFramework
- Bus_BusStop
- Bus_Desert
- Boat_BoatTunnel
- Boat_IslandSouth
- Minecart_Bus
- Minecart_Quarry
- Minecart_Mines
- Minecart_Town
- ParrotExpress_Volcano
- ParrotExpress_Archaeology
- ParrotExpress_Farm
- ParrotExpress_Forest
- ParrotExpress_Docks
```

Another example:
```
tf_summary all BusStop
[Transport Framework] List of 2 stations found:

mouahrara.TransportFramework
- Bus_BusStop
- Minecart_Bus
```

### `tf_show`
This command shows detailed information about a station.

Usage: tf_show [stationId = "all"]\
Shows the detailed information about the station that matches the provided command argument. The "all" keyword shows detailed information about all stations.
- stationId : The station identifier.

For example:
```
tf_show Minecart_Bus
[Transport Framework] List of 1 stations found:

=== mouahrara.TransportFramework ===
Id: Minecart_Bus
DisplayName: [LocalizedText Strings\Locations:MineCart_Destination_BusStop]
LocalizedDisplayName: Bus Stop
Location: BusStop
Tile:
{
	X: 14,
	Y: 4
}
Direction: down
DirectionAsInt: 2
Price: 0
Network: Minecart
ConditionsCache: True
ConditionsLockedMessageCache: null
Sprites: null
Conditions:
[
	{
		Cache: True,
		Query: PLAYER_HAS_MAIL Host ccBoilerRoom Received,
		LockedMessage: [LocalizedText Strings\Locations:MineCart_OutOfOrder],
		Update: OnDayStart
	}
]
Events: null
Sound: null
Include: null
IncludeDeparture: null
IncludeArrival: null
Exclude: null
ExcludeDeparture: null
ExcludeArrival: null
IgnoreConditions: null
IgnoreConditionsDeparture: null
IgnoreConditionsArrival: null
```

### `tf_update`
This command updates a station and displays whether its conditions are satisfied.

Usage: tf_update [stationId = "all"]\
Updates the station that matches the provided command argument. The "all" keyword updates all stations.
- stationId: The station identifier.

For example:
```
tf_update
[Transport Framework] List of 13 stations found:

mouahrara.TransportFramework
- Bus_BusStop: True
- Bus_Desert: True
- Boat_BoatTunnel: True
- Boat_IslandSouth: True
- Minecart_Bus: True
- Minecart_Quarry: False
- Minecart_Mines: True
- Minecart_Town: True
- ParrotExpress_Volcano: False
- ParrotExpress_Archaeology: False
- ParrotExpress_Farm: False
- ParrotExpress_Forest: False
- ParrotExpress_Docks: False
```

### `tf_template_summary`
This command lists templates.

Usage: tf_template_summary [manifestsUniqueId = "all"]\
Lists templates that match the provided command arguments. The "all" keyword matches all templates.
- manifestsUniqueId: The unique ID of a mod's manifest.

For example:
```
tf_template_summary
[Transport Framework] List of 4 templates found:

mouahrara.TransportFramework
- Minecart
- Bus_left
- Bus_right
- ParrotExpress
```

### `tf_template_show`
This command shows detailed information about a template.

Usage: tf_template_show [templateId = "all"]\
Shows the detailed information about the template that matches the provided command argument. The "all" keyword shows detailed information about all templates.
- templateId : The template identifier.

For example:
```
tf_template_show Minecart
[Transport Framework] List of 1 templates found:

=== mouahrara.TransportFramework ===
Id: Minecart
Price: 0
Network: Minecart
AccessTiles:
[
	{
		X: 0,
		Y: -1
	}
]
Sprites: null
Conditions:
[
	{
		Query: PLAYER_HAS_MAIL Any ccBoilerRoom Received,
		LockedMessage: [LocalizedText Strings\Locations:MineCart_OutOfOrder],
		Update: OnDayStart
	}
]
Events: null
Sound: null
```

## See also
* [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md) for other information

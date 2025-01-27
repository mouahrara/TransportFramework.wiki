← [Back to Home](Home)

This document details the Station **Conditions** property.

**For other information, refer to the [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md).**

## Contents
* [Overview](#overview)
* [Condition properties](#condition-properties)
* [Queries](#queries)
* [See also](#see-also)

## Overview
The `Conditions` property allows modders to define conditions that must be satisfied for a station to be accessible and usable. In the context of this framework, a station condition includes a type, a [game state query](https://stardewvalleywiki.com/Modding:Game_state_queries), a message to be displayed if the condition is not met, and an update interval.

## Condition properties
A Condition is defined by its properties, some of which are mandatory and others optional. To effectively integrate conditions into your station, it is essential to understand the purpose of each property. The table below lists each one, specifying their type and default value. An overview of each property is also provided, describing its purpose, offering relevant information, and including usage examples to illustrate how it should be implemented.

<table>
<tr>
<th>Property</th>
<th>Type</th>
<th>Default value</th>
<th>Overview</th>
</tr>
<tr>
<td>

`Query`

</td>
<td>

`string`

</td>
<td>

*None*

</td>
<td>
<a id="condition-properties-query"></a>

The `Query` property is a string in [query format](https://stardewvalleywiki.com/Modding:Game_state_queries#Query_format), which determines whether the station is accessible and usable. This can include any [basic game state queries](https://stardewvalleywiki.com/Modding:Game_state_queries#Built-in_queries) as well as [game state queries provided by the framework](conditions#queries).

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Conditions":
			[
				{
					"Query": "PLAYER_HAS_MAIL Any ccBoilerRoom Received"
				}
			]
		}
	]
}
```

In this example, the station will only be accessible and usable if the minecarts have been unlocked.

</td>
</tr>
<tr>
<td>

`LockedMessage` *(optional)*

</td>
<td>

`string`

</td>
<td>

`null`

</td>
<td>
<a id="condition-properties-lockedmessage"></a>

The `LockedMessage` property defines the message to be displayed if the player attempts to access the station when the condition is not satisfied.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Conditions":
			[
				{
					"Query": "PLAYER_HAS_MAIL Any ccVault Received",
					"LockedMessage": "[LocalizedText Strings\\Locations:MineCart_OutOfOrder]"
				},
				{
					"Query": "ANY \"mouahrara.TransportFramework_CanDriveYourselfToday\" \"mouahrara.TransportFramework_IsCharacterAtTileForDeparture Pam 21 10\"",
					"LockedMessage": "[LocalizedText Strings\\Locations:BusStop_NoDriver]"
				}
			]
		}
	]
}
```

In this example, the first condition checks if the bus has been repaired, displaying the localized message `Strings\\Locations:MineCart_OutOfOrder` if the condition is not satisfied. The second condition checks if the player can drive the bus himself today or if Pam is at tile (21, 10), displaying the localized message `Strings\\Locations:BusStop_NoDriver` if the condition is not satisfied.

> [!TIP]
> The conditions are checked in the listed order. Therefore, the displayed message is the one from the first unsatisfied condition.

</td>
</tr>
<tr>
<td>

`Update` *(optional)*

</td>
<td>

`string`

</td>
<td>

`OnDayStart`

</td>
<td>
<a id="condition-properties-update"></a>

The `Update` property defines the interval at which the condition is checked. The possible values are `OnDayStart` (default) and `OnInteract`. The value `OnDayStart` means the condition will be checked at the start of the day, while `OnInteract` means the condition will be checked whenever the player interacts with the station.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Conditions":
			[
				{
					"Query": "PLAYER_HAS_MAIL Any ccVault Received",
					"LockedMessage": "[LocalizedText Strings\\Locations:MineCart_OutOfOrder]",
					"Update": "OnDayStart"
				},
				{
					"Query": "ANY \"mouahrara.TransportFramework_CanDriveYourselfToday\" \"mouahrara.TransportFramework_IsCharacterAtTileForDeparture Pam 21 10\"",
					"LockedMessage": "[LocalizedText Strings\\Locations:BusStop_NoDriver]",
					"Update": "OnInteract"
				}
			]
		}
	]
}
```

In this example, the first condition checks if the bus has been repaired at the start of the day, displaying the localized message `Strings\\Locations:MineCart_OutOfOrder` if the condition is not satisfied. The second condition checks if the player can drive the bus himself today or if Pam is at tile (21, 10) whenever the player interacts with the station, displaying the localized message `Strings\\Locations:BusStop_NoDriver` if the condition is not satisfied.

</td>
</tr>
</table>

## Queries
The framework introduces new queries that are particularly useful when conditioning transport stations.

*If you have any suggestions for improvements or new queries, please inform me so that I can incorporate them!*

<table>
<tr>
<th>Query</th>
<th>Overview</th>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_IsCharacterAtTileForDeparture**

</td>
<td>
<a id="queries-ischaracterattilefordeparture"></a>

This query checks if a character is on the specified tile and will always be considered true when checked from another station.

Here are the query arguments:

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

character

</td>
<td>

The unique name of the character.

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

The tile position, in the form `<x>` `<y>`, on which the character must be to satisfy the query.

</td>
</tr>
</table>

For example, the query `mouahrara.TransportFramework_IsCharacterAtTileForDeparture Pam 21 10` is true if `Pam` is on tile (`21`, `10`) of the station's location or if the station the player is interacting with is not this station.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_IsCharacterAtTileForArrival**

</td>
<td>
<a id="queries-ischaracterattileforarrival"></a>

This query checks if a character is on the specified tile and will always be considered true when checked from this station.

Here are the query arguments:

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

character

</td>
<td>

The unique name of the character.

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

The tile position, in the form `<x>` `<y>`, on which the character must be to satisfy the query.

</td>
</tr>
</table>

For example, the query `mouahrara.TransportFramework_IsCharacterAtTileForArrival Pam 21 10` is true if `Pam` is on tile (`21`, `10`) of the station's location or if the station the player is interacting with is this station.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_IsCharacterAtTile**

</td>
<td>
<a id="queries-ischaracterattile"></a>

This query checks if a character is on the specified tile.

Here are the query arguments:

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

character

</td>
<td>

The unique name of the character.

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

The tile position, in the form `<x>` `<y>`, on which the character must be to satisfy the query.

</td>
</tr>
</table>

For example, the query `mouahrara.TransportFramework_IsCharacterAtTile Pam 21 10` is true if `Pam` is on tile (`21`, `10`) of the station's location.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_CanDriveYourselfToday**

</td>
<td>
<a id="queries-candriveyourselftoday"></a>

This query checks whether the world state field **canDriveYourselfToday** is **true**, i.e., whether the player can drive the bus himself without waiting for Pam today.

</td>
</tr>
</table>

## See also
* [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md) for other information

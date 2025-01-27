← [Back to README](https://github.com/mouahrara/TransportFramework/blob/master/README.md)

This document serves as a comprehensive guide for mod authors interested in creating a content pack for the Transport Framework.

**For other information, refer to the [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md).**

> [!NOTE]
> As a non-native English speaker, I appreciate your understanding regarding any grammar, spelling, or typographical errors in this document. Please feel free to [submit a pull request](https://github.com/mouahrara/TransportFramework/pulls) to improve this documentation.

## Contents
* [Introduction](#introduction)
  * [What is Transport Framework?](#what-is-transport-framework)
  * [What does a content pack look like?](#what-does-a-content-pack-look-like)
* [Get started](#get-started)
  * [Create the content pack](#create-the-content-pack)
  * [Format version](#format-version)
  * [Stations](#stations)
  * [Station properties](#station-properties)
  * [Templates](#templates)
  * [Template properties](#template-properties)
  * [Examples](#examples)
* [Troubleshoot](#troubleshoot)
* [FAQs](#faqs)
  * [How often are conditions checked?](#how-often-are-conditions-checked)
  * [Are Transport Framework updates backwards-compatible?](#are-transport-framework-updates-backwards-compatible)
* [See also](#see-also)

## Introduction
### What is Transport Framework?
The Transport Framework is designed to provide mod authors with a flexible and efficient way of creating transport stations in Stardew Valley using only JSON files. Since JSON is a simple text format, no programming experience is required.

### What does a content pack look like?
A content pack is essentially a folder containing two text files: `manifest.json` (which includes information such as your mod name) and `content.json` (informing Transport Framework about the transport stations you want to add). The folder may also contain images, which are usually in an `assets` subfolder by convention, as well as translation files, which are placed in an `i18n` subfolder:
```
📁 Mods/
	📁 [TF] YourModName/
		🗎 content.json
		🗎 manifest.json
		📁 assets/
			🗎 example.png
		📁 i18n/
			🗎 default.json
			🗎 de.json
			🗎 es.json
			🗎 fr.json
			🗎 hu.json
			🗎 it.json
			🗎 ja.json
			🗎 ko.json
			🗎 pt.json
			🗎 ru.json
			🗎 tr.json
			🗎 zh.json
			...
```

For example, here's a sample `content.json` which adds an extra minecart station to the beach:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Location": "Beach",
			"Tile": { "X": 40, "Y": 1 },
			"Direction": "down",
			"Network": "Minecart",
			"AccessTiles":
			[
				{ "X": 40, "Y": 0 }
			],
			"Conditions":
			[
				{
					"Query": "PLAYER_HAS_MAIL Any ccBoilerRoom Received",
					"LockedMessage": "[LocalizedText Strings\\Locations:MineCart_OutOfOrder]"
				}
			]
		}
	]
}
```

You can achieve _much_ more with Transport Framework using sprites, conditions, events, and more. This guide goes into more detail below.

## Get started
### Create the content pack
1. Install [SMAPI](https://www.nexusmods.com/stardewvalley/mods/2400) and [Transport Framework](https://www.nexusmods.com/stardewvalley/mods/29911).
2. Create an empty folder in your `Mods` folder, and name it `[TF] YourModName`. Replace `YourModName` with a unique name for your mod.
3. Create a `manifest.json` file with this content:
	```json
	{
		"Name": "Your Mod Name",
		"Author": "Your Name",
		"Version": "1.0.0",
		"Description": "One or two sentences about the mod.",
		"UniqueID": "YourName.YourModName",
		"UpdateKeys": [], // when you release the mod, see https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Update_checks
		"ContentPackFor": {
			"UniqueID": "mouahrara.TransportFramework"
		}
	}
	```
4. Change the `Name`, `Author`, `Description`, and `UniqueID` values to describe your mod. (Don't change the `UniqueID` under `ContentPackFor`!)
5. Create a `content.json` file with this content:
	```json
	{
		"Format": "1.0.1",
		"Stations":
		[
			// your stations will go here
		]
	}
	```

That's it! You now have a working Transport Framework content pack, though it doesn't do anything yet.

> [!NOTE]
> This documentation will often refer to the `UniqueID` of your `manifest.json` as `YourManifestUniqueID`.

### Format version
The `Format` field specifies the version of Transport Framework for which your content pack is designed. This is used to keep your content pack compatible with future versions of the framework.

You should always use the latest format version (currently `1.0.1`) to enable the latest features, avoid obsolete behavior, and reduce startup time.

### Stations
The `Stations` field defines the transport stations you want to add to the game. Each entry in this list represents a station and describes its properties, such as its name, location, tile, access tiles, etc. You can list any number of stations within the same file (they'll be added one after another in the order listed).

### Station properties
A station is defined by its properties, some of which are mandatory and others optional. To effectively integrate stations into your mod, it is essential to understand the purpose of each property. The table below lists each one, specifying their type and default value. An overview of each property is also provided, describing its purpose, offering relevant information, and including usage examples to illustrate how it should be implemented.

<table>
<tr>
<th>Property</th>
<th>Type</th>
<th>Default value</th>
<th>Overview</th>
</tr>
<tr>
<td>

`TemplateId` *(optional)*

</td>
<td>

`string`

</td>
<td>

*None*

</td>
<td>
<a id="station-properties-templateid"></a>

The `TemplateId` property is the identifier of the template on which the station is based.

> [!NOTE]
> The base game templates are identified by the following Ids:
> - `Minecart`
> - `Bus_left`
> - `Bus_right`
> - `ParrotExpress`
>
> <table>
> <tr>
> <th>Id</th>
> <th>Price</th>
> <th>Network</th>
> <th>AccessTiles</th>
> <th>Sprites</th>
> <th>Conditions</th>
> <th>Events</th>
> <th>Sound</th>
> </tr>
> <tr>
> <td>
>
> `Minecart`
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L28)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L29)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L30-L33)
>
> </td>
> <td>
>
> X
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L34-L42)
>
> </td>
> <td>
>
> X
>
> </td>
> <td>
>
> X
>
> </td>
> </tr>
> <tr>
> <td>
>
> `Bus_left`
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L47)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L48)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L49-L52)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L53-L81)
>
> </td>
> <td>
>
> X
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L82-L158)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L159)
>
> </td>
> </tr>
> <tr>
> <td>
>
> `Bus_right`
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L164)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L165)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L166-L169)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L170-L200)
>
> </td>
> <td>
>
> X
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L201-L277)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L278)
>
> </td>
> </tr>
> <tr>
> <td>
>
> `ParrotExpress`
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L283)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L284)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L285-L290)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L291-L368)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L369-L376)
>
> </td>
> <td>
>
> [✓](https://github.com/mouahrara/TransportFramework/blob/3040605dfecd5f9bde7d05cc12fedc7f42f094fd/Transport%20Framework/srcs/Utilities/Stations.cs#L377-L424)
>
> </td>
> <td>
>
> X
>
> </td>
> </tr>
> </table>
> 
> For more information, see [Templates](#templates).

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"TemplateId": "Bus_left",
			// ...
		}
	]
}
```

In this example, the station will be based on the `Bus_left` template with default price, access tiles, network, sprites, events (for departure and arrival), and sound.

</td>
</tr>
<tr>
<td>

`Id` *(optional)*

</td>
<td>

`string`

</td>
<td>

`YourManifestUniqueID_Station_IndexOfTheStation`

</td>
<td>
<a id="station-properties-id"></a>

The `Id` property is the [unique identifier](https://stardewvalleywiki.com/Modding:Common_data_field_types#Unique_string_ID) of the station, used by the framework as a reference key to differentiate it from other stations. It must start with your manifest's `UniqueID`.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Id": "YourManifestUniqueID_NameOfFirstStation",
			// ...
		},
		{
			// ...
		}
	]
}
```

In this example, the identifier of the first station will be `YourManifestUniqueID_NameOfFirstStation` and the identifier of the second station, automatically generated in the format `YourManifestUniqueID_Station_IndexOfTheStation`, where `YourManifestUniqueID` is your manifest's `UniqueID` and `IndexOfTheStation` is the station index starting from `0`, will be `YourManifestUniqueID_Station_1`.

</td>
</tr>
<tr>
<td>

`DisplayName` *(optional)*

</td>
<td>

`string` *([tokenizable](tokens))*

</td>
<td>

Station Location `DisplayName`

</td>
<td>
<a id="station-properties-displayname"></a>

The `DisplayName` property corresponds to the station name displayed in-game. It is a [tokenizable string](tokens#overview) that allows you to have localized station names using the [LocalizedText](https://stardewvalleywiki.com/Modding:Tokenizable_strings#Tokens), [mouahrara.TransportFramework_LocalizedStardewValley](tokens#Tokens) and [mouahrara.TransportFramework_I18n](tokens#Tokens) tokens.

Here's an example using this property, with the [mouahrara.TransportFramework_LocalizedStardewValley](tokens#Tokens) token:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"DisplayName": "Stardew Valley", // not recommended
			// ...
		},
		{
			"DisplayName": "[mouahrara.TransportFramework_LocalizedStardewValley]",
			// ...
		}
	]
}
```

In this example, the first station's name will be "Stardew Valley" regardless of the game’s language, which is **not recommended**. The second station's name will be the localized name of Stardew Valley, i.e., "Stardew Valley" in English, "スターデューバレー" in Japanese, etc.

This is recommended when the station is the only one in its network located in Stardew Valley, such as the bus station at the bus stop or the boat station at Willy's back room in the base game.

Here's an example using this property, with the [LocalizedText](https://stardewvalleywiki.com/Modding:Tokenizable_strings#Tokens) token:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"DisplayName": "Pelican Beach", // not recommended
			// ...
		},
		{
			"DisplayName": "[LocalizedText Strings\\StringsFromCSFiles:MapPage.cs.11174]",
			// ...
		}
	]
}
```

In this example, the first station's name will be "Pelican Beach" regardless of the game’s language, which is **not recommended**. The second station's name will be the value of the `MapPage.cs.11174` key from the `Strings\StringsFromCSFiles` files in the game’s `Content` folder, which corresponds to the localized name of the beach, i.e., "Pelican Beach" in English, "ペリカンビーチ" in Japanese, etc.

This is recommended when the station is the only one in its network at a specific location, such as the Minecart or Parrot Express stations in the base game.

> [!TIP]
> You can find the translation keys for various base game locations [here](assets/LocalizedLocationKeys.json). The values are in English, as they are sourced from the game's English translation, but using a translation key with the [LocalizedText](https://stardewvalleywiki.com/Modding:Tokenizable_strings#Tokens) token as shown in the example above will ensure your station's name is properly localized.

Here's an example using this property, with the [mouahrara.TransportFramework_I18n](tokens#Tokens) token:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"DisplayName": "Your Station Name", // not recommended
			// ...
		},
		{
			"DisplayName": "[mouahrara.TransportFramework_I18n YourStationNameKey]",
			// ...
		}
	]
}
```

In this example, the first station's name will be "Your Station Name" regardless of the game’s language, which is **not recommended**. The second station's name will be the value of the `YourStationNameKey` key from the translation files in the content pack's `i18n` folder, pulling from `default.json` in English, `ja.json` in Japanese, etc. (See: [Modding translation](https://stardewvalleywiki.com/Modding:Translations)).

This is recommended when the station location name is not localized in the base game, when the station is in a custom location, or when you want to assign a specific localized name to the station.

> [!NOTE]
> The default value for this property is the display name of the station location. However, not all locations have a display name; in such cases, the default is the non-localized name.

</td>
</tr>
<tr>
<td>

`Location`

</td>
<td>

`string`

</td>
<td>

*None*

</td>
<td>
<a id="station-properties-location"></a>

The `Location` property defines the location of the station. It must correspond to the unique name of an [existing location in the game](https://stardewvalleywiki.com/Modding:Location_data#Location_names) or a custom location added by a mod.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Location": "Beach",
			// ...
		},
		{
			"Location": "YourCustomLocation",
			// ...
		}
	]
}
```

In this example, the first station is located at Pelican `Beach`, and the second at `YourCustomLocation`.

</td>
</tr>
<tr>
<td>

`Tile`

</td>
<td>

`Point`

</td>
<td>

*None*

</td>
<td>
<a id="station-properties-tile"></a>

The `Tile` property defines the `X` and `Y` [tile coordinates](https://stardewvalleywiki.com/Modding:Maps#Tile_coordinates) on the map where the player will be warped when traveling to the station.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Location": "Beach",
			"Tile": { "X": 40, "Y": 1 },
			// ...
		}
	]
}
```

In this example, when the player travels to the station, they will be warped to Pelican `Beach` at tile coordinates (`40`, `1`).

</td>
</tr>
<tr>
<td>

`Direction` *(optional)*

</td>
<td>

`string`

</td>
<td>

`down`

</td>
<td>
<a id="station-properties-direction"></a>

The `Direction` property defines the player's facing direction when traveling to the station. This supports case-insensitive direction names (`down`, `left`, `right`, or `up`) or [numeric values](https://stardewvalleywiki.com/Modding:Event_data#Directions).

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Location": "Beach",
			"Tile": { "X": 40, "Y": 1 },
			"Direction": "down"
			// ...
		}
	]
}
```

In this example, when the player travels to the station, they will be warped to Pelican `Beach` at tile coordinates (`40`, `1`), facing `down`.

</td>
</tr>
<tr>
<td>

`Price` *(optional)*

</td>
<td>

`int`

</td>
<td>

`0`

</td>
<td>
<a id="station-properties-price"></a>

The `Price` property defines the amount of gold a player must spend to travel to the station.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Price": 200,
			// ...
		}
	]
}
```

In this example, the player will need to pay `200`g to travel to the station.

</td>
</tr>
<tr>
<td>

`Network`

</td>
<td>

`string`

</td>
<td>

*None*

</td>
<td>
<a id="station-properties-network"></a>

The `Network` property is the [unique identifier](https://stardewvalleywiki.com/Modding:Common_data_field_types#Unique_string_ID) of the network to which the station belongs. It is used by the mod to group the station (and all others with the same identifier) into a separate network.

> [!NOTE]
> The identifiers for the base game networks are as follows:
> - `Bus`
> - `Minecart`
> - `Boat`
> - `ParrotExpress`

You can add any number of custom networks. The identifiers for the custom networks you add must begin with `YourManifestUniqueID`.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Network": "Minecart",
			// ...
		},
		{
			"Network": "UniqueNetworkIdentifier",
			// ...
		}
	]
}
```

In this example, the first station is registered to the `Minecart` network of the base game, and the second station is registered to the `UniqueNetworkIdentifier` custom network.

</td>
</tr>
<tr>
<td>

`AccessTiles` *(optional)*

</td>
<td>

`List<Point>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-accesstiles"></a>

The `AccessTiles` property defines the access tiles of the station. Each access tile corresponds to a [tile coordinate](https://stardewvalleywiki.com/Modding:Maps#Tile_coordinates) (`X`, `Y`) on the map, which can be used to open the station menu and travel to another station.

If the access tile corresponds to a tile on the `Buildings` layer (not passable by the player), the menu opens when the player interacts with the tile. If the access tile corresponds to a tile on the `Back` layer (passable by the player), the menu opens when the player walks over the tile.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Location": "Beach",
			"AccessTiles":
			[
				{ "X": 40, "Y": 0 }
			],
			// ...
		}
	]
}
```

In this example, the station menu can be opened by interacting with or walking over the Pelican `Beach` tile (`40`, `0`).

> [!WARNING]
> If no access tile is defined, it will be impossible to travel from this station to another. However, it will still be possible to travel from another station to this one.

</td>
</tr>
<tr>
<td>

`Sprites` *(optional)*

</td>
<td>

`List<Sprite>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-sprites"></a>

The `Sprites` property defines the visual elements associated with the station. Each sprite includes a type, texture data, collision boxes, and display conditions.

For more information, see the [sprites guide](sprites).

</td>
</tr>
<tr>
<td>

`Conditions` *(optional)*

</td>
<td>

`List<Condition>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-conditions"></a>

The `Conditions` property defines the conditions that must be satisfied for the station to be accessible and usable. Each condition includes a type, a [game state query](https://stardewvalleywiki.com/Modding:Game_state_queries), a message to be displayed if the condition is not met, and an update interval.

For more information, see the [conditions guide](conditions).

</td>
</tr>
<tr>
<td>

`Events` *(optional)*

</td>
<td>

`List<Event>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-events"></a>

The `Events` property defines the events associated with the station that trigger when the player travels from or to that station. Each event includes a type, an id, a script, a location, and an event filter.

For more information, see the [events guide](events).

</td>
</tr>
<tr>
<td>

`Sound` *(optional)*

</td>
<td>

`string`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-sound"></a>

The `Sound` property defines the [sound](https://stardewvalleywiki.com/Modding:Audio#Sound) to be played on arrival at the station.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Sound": "trashcanlid",
			// ...
		}
	]
}
```

In this example, the `trashcanlid` sound (the sound of the bus doors opening/closing) will be played on arrival at the station.

> [!TIP]
> It is recommended to define an arrival sound using this property rather than playing a sound at the end of the station events, as this sound is always played on arrival, even if the player has enabled the **Skip travel animations** option.

</td>
</tr>
<tr>
<td>

`Include` *(optional)*

</td>
<td>

`List<string>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-include"></a>

The `Include` property is a **specialized property** that defines a list of stations to include for **departure** and **arrival**, **even if they do not belong to the same network**. This property should only be used in very specific cases and **SHOULD NEVER** replace the `Conditions` property!

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Include": [ "UniqueStationIdentifier" ]
			// ...
		}
	]
}
```

In this example, it is possible to travel between this station and the `UniqueStationIdentifier` station, even if they do not belong to the same network.

> [!NOTE]
> The keyword `all` matches all stations.

</td>
</tr>
<tr>
<td>

`IncludeDeparture` *(optional)*

</td>
<td>

`List<string>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-includedeparture"></a>

The `IncludeDeparture` property is a **specialized property** that defines a list of stations to include for **departure**, **even if they do not belong to the same network**. This property should only be used in very specific cases and **SHOULD NEVER** replace the `Conditions` property!

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"IncludeDeparture": [ "UniqueStationIdentifier" ]
			// ...
		}
	]
}
```

In this example, assuming that the two stations do not belong to the same network, it is possible to travel from this station to the `UniqueStationIdentifier` station, but it is impossible to travel from the `UniqueStationIdentifier` station to this station.

> [!NOTE]
> The keyword `all` matches all stations.

</td>
</tr>
<tr>
<td>

`IncludeArrival` *(optional)*

</td>
<td>

`List<string>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-includearrival"></a>

The `IncludeArrival` property is a **specialized property** that defines a list of stations to include for **arrival**, **even if they do not belong to the same network**. This property should only be used in very specific cases and **SHOULD NEVER** replace the `Conditions` property!

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"IncludeArrival": [ "UniqueStationIdentifier" ]
			// ...
		}
	]
}
```

In this example, assuming that the two stations do not belong to the same network, it is impossible to travel from this station to the `UniqueStationIdentifier` station, but it is possible to travel from the `UniqueStationIdentifier` station to this station.

> [!NOTE]
> The keyword `all` matches all stations.

</td>
</tr>
<tr>
<td>

`Exclude` *(optional)*

</td>
<td>

`List<string>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-exclude"></a>

The `Exclude` property is a **specialized property** that defines a list of stations to exclude for **departure** and **arrival**, **even if they belong to the same network**. This property should only be used in very specific cases and **SHOULD NEVER** replace the `Conditions` property!

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Exclude": [ "UniqueStationIdentifier" ]
			// ...
		}
	]
}
```

In this example, it is impossible to travel between this station and the `UniqueStationIdentifier` station, even if they belong to the same network.

> [!NOTE]
> The keyword `all` matches all stations.

</td>
</tr>
<tr>
<td>

`ExcludeDeparture` *(optional)*

</td>
<td>

`List<string>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-excludedeparture"></a>

The `ExcludeDeparture` property is a **specialized property** that defines a list of stations to exclude for **departure**, **even if they belong to the same network**. This property should only be used in very specific cases and **SHOULD NEVER** replace the `Conditions` property!

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"ExcludeDeparture": [ "UniqueStationIdentifier" ]
			// ...
		}
	]
}
```

In this example, assuming that the two stations belong to the same network, it is impossible to travel from this station to the `UniqueStationIdentifier` station, but it is possible to travel from the `UniqueStationIdentifier` station to this station.

> [!NOTE]
> The keyword `all` matches all stations.

</td>
</tr>
<tr>
<td>

`ExcludeArrival` *(optional)*

</td>
<td>

`List<string>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-excludearrival"></a>

The `ExcludeArrival` property is a **specialized property** that defines a list of stations to exclude for **arrival**, **even if they belong to the same network**. This property should only be used in very specific cases and **SHOULD NEVER** replace the `Conditions` property!

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"ExcludeArrival": [ "UniqueStationIdentifier" ]
			// ...
		}
	]
}
```

In this example, assuming that the two stations belong to the same network, it is possible to travel from this station to the `UniqueStationIdentifier` station, but it is impossible to travel from the `UniqueStationIdentifier` station to this station.

> [!NOTE]
> The keyword `all` matches all stations.

</td>
</tr>
<tr>
<td>

`IgnoreConditions` *(optional)*

</td>
<td>

`List<string>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-ignoreconditions"></a>

The `IgnoreConditions` property is a **specialized property** that defines a list of stations for which **conditions should be ignored** for **departure** and **arrival**.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"IgnoreConditions": [ "UniqueStationIdentifier" ]
			// ...
		}
	]
}
```

In this example, it is possible to travel between this station and the `UniqueStationIdentifier` station, even if the conditions of the stations are not satisfied.

> [!NOTE]
> The keyword `all` matches all stations.

</td>
</tr>
<tr>
<td>

`IgnoreConditionsDeparture` *(optional)*

</td>
<td>

`List<string>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-ignoreconditionsdeparture"></a>

The `IgnoreConditionsDeparture` property is a **specialized property** that defines a list of stations for which **conditions should be ignored** for **departure**.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"IgnoreConditionsDeparture": [ "UniqueStationIdentifier" ]
			// ...
		}
	]
}
```

In this example, assuming that the conditions of the stations are not satisfied, it is possible to travel from this station to the `UniqueStationIdentifier` station, but it is impossible to travel from the `UniqueStationIdentifier` station to this station.

> [!NOTE]
> The keyword `all` matches all stations.

</td>
</tr>
<tr>
<td>

`IgnoreConditionsArrival` *(optional)*

</td>
<td>

`List<string>`

</td>
<td>

`null`

</td>
<td>
<a id="station-properties-ignoreconditionsarrival"></a>

The `IgnoreConditionsArrival` property is a **specialized property** that defines a list of stations for which **conditions should be ignored** for **arrival**.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"IgnoreConditionsArrival": [ "UniqueStationIdentifier" ]
			// ...
		}
	]
}
```

In this example, assuming that the conditions of the stations are not satisfied, it is impossible to travel from this station to the `UniqueStationIdentifier` station, but it is possible to travel from the `UniqueStationIdentifier` station to this station.

> [!NOTE]
> The keyword `all` matches all stations.

</td>
</tr>
</table>

### Templates
The `Templates` field defines the transport station templates you want to add to the game. Each entry in this list represents a template and describes its properties, such as its network, access tiles, sprites, conditions, etc. You can list any number of station templates within the same file and then use them in your stations.

The purpose of station templates is twofold: they simplify the setup of similar stations by consolidating their configurations into a single template and provide a shared resource across all content packs. This means you can design a transport network with one or more templates that mod authors can use to seamlessly integrate stations into your network, complete with pre-made sprites and travel animations.

> [!NOTE]
> Template properties map to station properties, with the exception of the `Id` property, which remains independent. This allows a station to use a template while overriding one or more of its properties as needed.

### Template properties
A template is defined by its properties. To effectively integrate templates into your mod, it is essential to understand the purpose of each property. The table below lists each one, specifying their type and default value. An overview of each property is also provided, describing its purpose, offering relevant information, and including usage examples to illustrate how it should be implemented.

<table>
<tr>
<th>Property</th>
<th>Type</th>
<th>Default value</th>
<th>Overview</th>
</tr>
<tr>
<td>

`Id` *(optional)*

</td>
<td>

`string`

</td>
<td>

`YourManifestUniqueID_Template_IndexOfTheTemplate`

</td>
<td>
<a id="template-properties-id"></a>

The `Id` property is the [unique identifier](https://stardewvalleywiki.com/Modding:Common_data_field_types#Unique_string_ID) of the template, used by the framework as a reference key to differentiate it from other templates. It must start with your manifest's `UniqueID`.

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Templates":
	[
		{
			"Id": "YourManifestUniqueID_NameOfFirstTemplate",
			// ...
		},
		{
			// ...
		}
	]
}
```

In this example, the identifier of the first template will be `YourManifestUniqueID_NameOfFirstTemplate` and the identifier of the second template, automatically generated in the format `YourManifestUniqueID_Template_IndexOfTheTemplate`, where `YourManifestUniqueID` is your manifest's `UniqueID` and `IndexOfTheTemplate` is the template index starting from `0`, will be `YourManifestUniqueID_Template_1`.

</td>
</tr>
<tr>
<td>

`Price` *(optional)*

</td>
<td>

`int`

</td>
<td>

`0`

</td>
<td>
<a id="template-properties-price"></a>

The `Price` property defines the amount of gold a player must spend to travel to a station based on this template.

> [!NOTE]
> For more information, see the [Station Price property](#station-properties-price).

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Templates":
	[
		{
			"Price": 200,
			// ...
		}
	]
}
```

In this example, the player will need to pay `200`g to travel to a station based on this template.

</td>
</tr>
<tr>
<td>

`Network` *(optional)*

</td>
<td>

`string`

</td>
<td>

*None*

</td>
<td>
<a id="template-properties-network"></a>

The `Network` property is the [unique identifier](https://stardewvalleywiki.com/Modding:Common_data_field_types#Unique_string_ID) of the network to which the stations based on this template belong.

> [!NOTE]
> For more information, see the [Station Network property](#station-properties-network).

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Templates":
	[
		{
			"Network": "Minecart",
			// ...
		},
		{
			"Network": "UniqueNetworkIdentifier",
			// ...
		}
	]
}
```

In this example, the stations based on the first template are registered to the `Minecart` network of the base game, and the stations based on the second template are registered to the `UniqueNetworkIdentifier` custom network.

</td>
</tr>
<tr>
<td>

`AccessTiles` *(optional)*

</td>
<td>

`List<Point>`

</td>
<td>

`null`

</td>
<td>
<a id="template-properties-accesstiles"></a>

The `AccessTiles` property defines the access tiles of the stations based on this template. Each access tile corresponds to a [tile coordinate](https://stardewvalleywiki.com/Modding:Maps#Tile_coordinates) (`X`, `Y`) **relative to the [Station Tile property](#station-properties-tile)**.

> [!NOTE]
> For more information, see the [Station AccessTiles property](#station-properties-accesstiles).

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Templates":
	[
		{
			"AccessTiles":
			[
				{ "X": 0, "Y": -1 }
			],
			// ...
		}
	]
}
```

In this example, the station menu can be opened by interacting with or walking over the tile (`0`, `-1`), relative to the tile on the map where the player will be warped when traveling to the station.

</td>
</tr>
<tr>
<td>

`Sprites` *(optional)*

</td>
<td>

`List<Sprite>`

</td>
<td>

`null`

</td>
<td>
<a id="template-properties-sprites"></a>

The `Sprites` property defines the visual elements associated with the stations based on this template.

> [!IMPORTANT]
> Similar to the `AccessTiles` property, the `Position` and `LayerDepth` values of the `Data` property of each sprite are **relative to the [Station Tile property](#station-properties-tile)**.

> [!NOTE]
> For more information, see the [Station Sprites property](#station-properties-sprites).

</td>
</tr>
<tr>
<td>

`Conditions` *(optional)*

</td>
<td>

`List<Condition>`

</td>
<td>

`null`

</td>
<td>
<a id="template-properties-conditions"></a>

The `Conditions` property defines the conditions that must be satisfied for the stations based on this template to be accessible and usable.

> [!NOTE]
> For more information, see the [Station Conditions property](#station-properties-conditions).

</td>
</tr>
<tr>
<td>

`Events` *(optional)*

</td>
<td>

`List<Event>`

</td>
<td>

`null`

</td>
<td>
<a id="template-properties-events"></a>

The `Events` property defines the events associated with the stations based on this template that trigger when the player travels from or to that station.

> [!TIP]
> To write flexible template events that adapt to the station's actual position and location, it is recommended to use the following [tokens](tokens#tokens):
> - [mouahrara.TransportFramework_StationTileX](tokens#tokens-eventscripting-stationtilex)
> - [mouahrara.TransportFramework_StationTileY](tokens#tokens-eventscripting-stationtiley)
> - [mouahrara.TransportFramework_StationLocationWidth](tokens#tokens-eventscripting-stationlocationwidth)
> - [mouahrara.TransportFramework_StationLocationHeight](tokens#tokens-eventscripting-stationlocationheight)
> - [mouahrara.TransportFramework_QueryExpression](tokens#tokens-eventscripting-queryexpression)

> [!NOTE]
> For more information, see the [Station Events property](#station-properties-events).

</td>
</tr>
<tr>
<td>

`Sound` *(optional)*

</td>
<td>

`string`

</td>
<td>

`null`

</td>
<td>
<a id="template-properties-sound"></a>

The `Sound` property defines the [sound](https://stardewvalleywiki.com/Modding:Audio#Sound) to be played on arrival at the stations based on this template.

> [!NOTE]
> For more information, see the [Station Sound property](#station-properties-sound).

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Templates":
	[
		{
			"Sound": "trashcanlid",
			// ...
		}
	]
}
```

In this example, the `trashcanlid` sound (the sound of the bus doors opening/closing) will be played on arrival at the stations based on this template.

</td>
</tr>
</table>

### Examples
This section illustrates the various use cases of the framework through examples. Each example is designed to showcase specific functionalities of the framework, providing a clear understanding of how to implement different types of stations.

#### Example 1: Bus station
This example presents a content pack that adds an extra `Bus` station. The station allows travel to `YourCustomLocation` at tile coordinates (`18`, `25`) by `Bus` for a price of `500`g, playing the sound `trashcanlid` on arrival. The station has an access tile at coordinates (`18`, `24`).

```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"DisplayName": "[mouahrara.TransportFramework_I18n YourStationNameKey]",
			"Location": "YourCustomLocation",
			"Tile": { "X": 18, "Y": 25 },
			"Direction": "down",
			"Price": 500,
			"Network": "Bus",
			"AccessTiles":
			[
				{ "X": 18, "Y": 24 }
			],
			"Sound": "trashcanlid"
		}
	]
}
```

> [!NOTE]
> This station does not have defined conditions, mirroring the behavior of the Calico Desert bus station. As a result, it is possible to travel between this station and the Calico Desert station, as well as to the Stardew Valley bus station from this station, even if the Stardew Valley bus has not yet been repaired.

#### Example 2: Template-based Bus station
This example presents a content pack that adds an extra `Bus` station **with the same properties as the previous example, along with sprites for the bus as well as a departure and arrival animation**.

```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"TemplateId": "Bus_left",
			"DisplayName": "[mouahrara.TransportFramework_I18n YourStationNameKey]",
			"Location": "YourCustomLocation",
			"Tile": { "X": 18, "Y": 25 }
		}
	]
}
```

#### Example 3: Minecart station
This example presents a content pack that adds an extra `Minecart` station. The station allows travel to `YourCustomLocation` at tile coordinates (`18`, `25`) by `Minecart`. The station has an access tile at coordinates (`18`, `24`) and displays the localized message `Strings\\Locations:MineCart_OutOfOrder` if the minecarts have not been unlocked.

```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"DisplayName": "[mouahrara.TransportFramework_I18n YourStationNameKey]",
			"Location": "YourCustomLocation",
			"Tile": { "X": 18, "Y": 25 },
			"Direction": "down",
			"Network": "Minecart",
			"AccessTiles":
			[
				{ "X": 18, "Y": 24 }
			],
			"Conditions":
			[
				{
					"Query": "PLAYER_HAS_MAIL Any ccBoilerRoom Received",
					"LockedMessage": "[LocalizedText Strings\\Locations:MineCart_OutOfOrder]"
				}
			]
		}
	]
}
```

#### Example 4: Template-based Minecart station
This example presents a content pack that adds an extra `Minecart` station **with exactly the same properties as the previous example**.

```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"TemplateId": "Minecart",
			"DisplayName": "[mouahrara.TransportFramework_I18n YourStationNameKey]",
			"Location": "YourCustomLocation",
			"Tile": { "X": 18, "Y": 25 }
		}
	]
}
```

#### Example 5: Boat station
This example presents a content pack that adds an extra `Boat` station. The station allows travel to `YourCustomLocation` at tile coordinates (`18`, `25`) by `Boat` for a price of `1000`g. The station has an access tile at coordinates (`18`, `24`).

```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"DisplayName": "[mouahrara.TransportFramework_I18n YourStationNameKey]",
			"Location": "YourCustomLocation",
			"Tile": { "X": 18, "Y": 25 },
			"Direction": "down",
			"Price": 1000,
			"Network": "Boat",
			"AccessTiles":
			[
				{ "X": 18, "Y": 24 }
			]
		}
	]
}
```

> [!NOTE]
> This station does not have any defined conditions, mirroring the behavior of the Ginger Island boat station. As a result, it is possible to travel between this station and the Ginger Island station, as well as to the Stardew Valley boat station from this station, even if the Stardew Valley boat has not yet been repaired.

#### Example 6: Parrot Express station
This example presents a content pack that adds an extra `ParrotExpress` station. The station allows travel to `YourCustomLocation` at tile coordinates (`18`, `25`) by `ParrotExpress`. The station has an access tile at coordinates (`18`, `24`) and checks `OnInteract` if the Parrot Express has been unlocked.

```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"DisplayName": "[mouahrara.TransportFramework_I18n YourStationNameKey]",
			"Location": "YourCustomLocation",
			"Tile": { "X": 18, "Y": 25 },
			"Direction": "down",
			"Network": "ParrotExpress",
			"AccessTiles":
			[
				{ "X": 17, "Y": 23 },
				{ "X": 18, "Y": 23 },
				{ "X": 19, "Y": 23 }
			],
			"Conditions":
			[
				{
					"Query": "PLAYER_HAS_MAIL Any Island_UpgradeParrotPlatform",
					"Update": "OnInteract"
				}
			]
		}
	]
}
```

#### Example 7: Template-based Parrot Express station
This example presents a content pack that adds an extra `ParrotExpress` station **with the same properties as the previous example, along with sprites for the parrot platform as well as a departure animation**.

```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"TemplateId": "ParrotExpress",
			"DisplayName": "[mouahrara.TransportFramework_I18n YourStationNameKey]",
			"Location": "YourCustomLocation",
			"Tile": { "X": 18, "Y": 25 }
		}
	]
}
```

#### Example 8: Curstom station
This example is from the [Train Station (Iterum)](https://www.nexusmods.com/stardewvalley/mods/29912) mod and presents a content pack that adds a `Train` station. The station allows travel to `Railroad` at tile coordinates (`30`, `41`) by `Train`, playing the sound `trainWhistle` on arrival. The station has an access tile at coordinates (`32`, `40`) and includes multiple sprites for the train, conditions for using the station, as well as arrival and departure events. This is a comprehensive example that demonstrates how to create a custom station with logic and features similar to those of a base game station.

```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			"Id": "mouahrara.TFTrainStation_Train_Railroad",
			"DisplayName": "[mouahrara.TransportFramework_LocalizedStardewValley]",
			"Location": "Railroad",
			"Tile": { "X": 30, "Y": 41 },
			"Direction": "down",
			"Network": "Train",
			"AccessTiles":
			[
				{ "X": 32, "Y": 40 }
			],
			"Sprites":
			[
				{
					"Type": "Unlocked",
					"Data":
					{
						"TextureName": "assets/LooseSprites/Train",
						"SourceRectangle": { "X": 0, "Y": 0, "Width": 112, "Height": 63 },
						"Position": { "X": 31, "Y": 40.5 }
					},
					"CollisionBoxes":
					[
						{ "X": 0, "Y": 1.9375, "Width": 7, "Height": 2 }
					]
				},
				{
					"Type": "Unlocked",
					"Data":
					{
						"TextureName": "assets/LooseSprites/Train",
						"SourceRectangle": { "X": 0, "Y": 0, "Width": 112, "Height": 63 },
						"Position": { "X": 38, "Y": 40.5 }
					},
					"CollisionBoxes":
					[
						{ "X": 0, "Y": 1.9375, "Width": 7, "Height": 2 }
					]
				},
				{
					"Type": "Unlocked",
					"Data":
					{
						"TextureName": "assets/LooseSprites/Train",
						"SourceRectangle": { "X": 0, "Y": 0, "Width": 112, "Height": 63 },
						"Position": { "X": 45, "Y": 40.5 }
					},
					"CollisionBoxes":
					[
						{ "X": 0, "Y": 1.9375, "Width": 7, "Height": 2 }
					]
				},
				{
					"Type": "Unlocked",
					"Data":
					{
						"TextureName": "assets/LooseSprites/Train",
						"SourceRectangle": { "X": 112, "Y": 0, "Width": 122, "Height": 63 },
						"Position": { "X": 52, "Y": 40.5 }
					},
					"CollisionBoxes":
					[
						{ "X": 0, "Y": 1.9375, "Width": 7.625, "Height": 2 }
					]
				},
				{
					"Type": "Unlocked",
					"Data":
					{
						"TextureName": "LooseSprites/Cursors",
						"SourceRectangle": { "X": 192, "Y": 576, "Width": 20, "Height": 20 },
						"Position": { "X": 52.4375, "Y": 43.125 },
						"LayerDepth": 44.6
					}
				},
				{
					"Type": "Unlocked",
					"Data":
					{
						"TextureName": "LooseSprites/Cursors",
						"SourceRectangle": { "X": 192, "Y": 576, "Width": 20, "Height": 20 },
						"Position": { "X": 54.875, "Y": 43.125 },
						"LayerDepth": 44.6
					}
				},
				{
					"Type": "Unlocked",
					"Data":
					{
						"TextureName": "LooseSprites/Cursors",
						"SourceRectangle": { "X": 192, "Y": 576, "Width": 20, "Height": 20 },
						"Position": { "X": 56.2525, "Y": 43.125 },
						"LayerDepth": 44.6
					}
				},
				{
					"Type": "Unlocked",
					"Data":
					{
						"TextureName": "TileSheets/animations",
						"SourceRectangle": { "X": 0, "Y": 1600, "Width": 64, "Height": 128 },
						"Position": { "X": 57.3, "Y": 39 },
						"Interval": 100,
						"AnimationLength": 8,
						"Scale": 0.25
					}
				}
			],
			"Conditions":
			[
				{
					"Query": "DAYS_PLAYED 31",
					"LockedMessage": "[LocalizedText Strings\\Locations:MineCart_OutOfOrder]",
					"Update": "OnDayStart"
				},
				{
					"Query": "!mouahrara.TrainStation_IsTrainDay",
					"LockedMessage": "[mouahrara.TransportFramework_i18n LockedMessage]",
					"Update": "OnDayStart"
				}
			],
			"Events":
			[
				{
					"Type": "Departure",
					"Script": "continue
								/follow
								/? 0 0 0
								/skippable
								/mouahrara.TransportFramework_query \"RANDOM 0.33\" 3 7
								/mouahrara.TransportFramework_moveTo farmer 35 41 2 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -8 -8 none 0 none 0 0 shake_intensity 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -8 -8 none 0 none 0 200 shake_intensity 0
								/mouahrara.TransportFramework_query \"RANDOM 0.5\" 3 3
								/mouahrara.TransportFramework_moveTo farmer 42 41 2 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -7 -7 none 0 none 0 0 shake_intensity 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -7 -7 none 0 none 0 200 shake_intensity 0
								/mouahrara.TransportFramework_moveTo farmer 49 41 2 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -6 -6 none 0 none 0 0 shake_intensity 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -6 -6 none 0 none 0 200 shake_intensity 0
								/playSound stoneStep
								/mouahrara.TransportFramework_hideActor farmer
								/playMusic none
								/playSound doorClose
								/pause 420
								/fade
								/mouahrara.TransportFramework_hideWorldCharacters
								/pause 200
								/beginSimultaneousCommand
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/endSimultaneousCommand
								/pause 800
								/beginSimultaneousCommand
								/mouahrara.TransportFramework_playSound trainLoop 80 0.25
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -8 -8 none 0 none 0 0 acceleration 0.05 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -7 -7 none 0 none 0 0 acceleration 0.05 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -6 -6 none 0 none 0 0 acceleration 0.05 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -5 -5 none 0 none 0 0 acceleration 0.05 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -4 -4 none 0 none 0 0 acceleration 0.05 0 rotation_change_change 0.001
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -3 -3 none 0 none 0 0 acceleration 0.05 0 rotation_change_change 0.001
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -2 -2 none 0 none 0 0 acceleration 0.05 0 rotation_change_change 0.001
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -1 -1 none 0 none 0 0 acceleration 0.05 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -8 -8 >= 56 none 0 0 shake_intensity 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -7 -7 >= 56 none 0 0 shake_intensity 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -6 -6 >= 56 none 0 0 shake_intensity 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -5 -5 >= 56 none 0 0 shake_intensity 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -4 -5 >= 56 none 0 0 shake_intensity 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -3 -5 >= 56 none 0 0 shake_intensity 1
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -2 -5 >= 56 none 0 0 shake_intensity 1
								/endSimultaneousCommand
								/pause 3600
								/mouahrara.TransportFramework_changeSound -1 none -0.25
								/globalFade 0.01
								/viewport -1000 -1000
								/end"
				},
				{
					"Type": "Arrival",
					"Script": "none
								/follow
								/farmer 0 43 1
								/mouahrara.TransportFramework_hideWorldCharacters
								/mouahrara.TransportFramework_hideActor farmer
								/beginSimultaneousCommand
								/mouahrara.TransportFramework_playSound trainLoop 80 1
								/mouahrara.TransportFramework_removeTemporarySprites assets\\LooseSprites\\Train
								/mouahrara.TransportFramework_removeTemporarySprites LooseSprites\\Cursors 192 576 20 20
								/mouahrara.TransportFramework_temporaryAnimatedSprite assets\\LooseSprites\\Train 0 0 112 63 999999 1 1 -11 40.5 false false 44.5 0 white 1 0 0 0 motion 8 0 shake_intensity 1
								/mouahrara.TransportFramework_temporaryAnimatedSprite assets\\LooseSprites\\Train 0 0 112 63 999999 1 1 -4 40.5 false false 44.5 0 white 1 0 0 0 motion 8 0 shake_intensity 1
								/mouahrara.TransportFramework_temporaryAnimatedSprite assets\\LooseSprites\\Train 0 0 112 63 999999 1 1 3 40.5 false false 44.5 0 white 1 0 0 0 motion 8 0 shake_intensity 1
								/mouahrara.TransportFramework_temporaryAnimatedSprite assets\\LooseSprites\\Train 112 0 122 63 999999 1 1 10 40.5 false false 44.5 0 white 1 0 0 0 motion 8 0 shake_intensity 1
								/mouahrara.TransportFramework_temporaryAnimatedSprite LooseSprites\\Cursors 192 576 20 20 999999 1 1 10.4375 43.125 false false 44.6 0 white 1 0 0 0 motion 8 0 shake_intensity 1 rotation 5.45 rotation_change 0.14
								/mouahrara.TransportFramework_temporaryAnimatedSprite LooseSprites\\Cursors 192 576 20 20 999999 1 1 12.875 43.125 false false 44.6 0 white 1 0 0 0 motion 8 0 shake_intensity 1 rotation 5.45 rotation_change 0.14
								/mouahrara.TransportFramework_temporaryAnimatedSprite LooseSprites\\Cursors 192 576 20 20 999999 1 1 14.2525 43.125 false false 44.6 0 white 1 0 0 0 motion 8 0 shake_intensity 1 rotation 5.45 rotation_change 0.14
								/mouahrara.TransportFramework_temporaryAnimatedSprite TileSheets\\animations 0 1600 64 128 100 8 999999 15.3 39 false false 44.5 0 white 0.25 0 0 0 motion 8 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -8 -8 > 21 none 0 0 shake_intensity 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -7 -7 > 21 none 0 0 shake_intensity 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -6 -6 > 21 none 0 0 shake_intensity 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -5 -5 > 21 none 0 0 shake_intensity 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -4 -5 > 21 none 0 0 shake_intensity 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -3 -5 > 21 none 0 0 shake_intensity 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -2 -5 > 21 none 0 0 shake_intensity 0
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -8 -5 > 21 none 0 0 acceleration_change -0.0001175 0 stop_accelerating_when_velocity_is_zero true
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -7 -5 > 21 none 0 0 acceleration_change -0.0001175 0 stop_accelerating_when_velocity_is_zero true
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -6 -5 > 21 none 0 0 acceleration_change -0.0001175 0 stop_accelerating_when_velocity_is_zero true
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -5 -5 > 21 none 0 0 acceleration_change -0.0001175 0 stop_accelerating_when_velocity_is_zero true
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -4 -5 > 21 none 0 0 acceleration_change -0.0001175 0 stop_accelerating_when_velocity_is_zero true rotation_change_change -0.000377 stop_rotating_when_velocity_is_zero true
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -3 -5 > 21 none 0 0 acceleration_change -0.0001175 0 stop_accelerating_when_velocity_is_zero true rotation_change_change -0.000377 stop_rotating_when_velocity_is_zero true
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -2 -5 > 21 none 0 0 acceleration_change -0.0001175 0 stop_accelerating_when_velocity_is_zero true rotation_change_change -0.000377 stop_rotating_when_velocity_is_zero true
								/mouahrara.TransportFramework_changeTemporaryAnimatedSprite -1 -5 > 21 none 0 0 acceleration_change -0.0001175 0 stop_accelerating_when_velocity_is_zero true
								/mouahrara.TransportFramework_destroyObjectsOnCollision -8 0 1.9375 28.625 2 true true
								/mouahrara.TransportFramework_beginSyncWithTemporarySprite farmer
								/endSimultaneousCommand
								/skippable
								/pause 5000
								/mouahrara.TransportFramework_changeSound -1 none -0.25
								/pause 2400
								/beginSimultaneousCommand
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/playSound steam
								/endSimultaneousCommand
								/pause 800
								/globalFade 0.02
								/viewport -1000 -1000
								/end"
				}
			],
			"Sound": "trainWhistle",
			"IgnoreConditionsArrival": [ "all" ]
		}
	]
}
```

## Troubleshoot
For more information, see the [troubleshooting guide](troubleshooting).

## FAQs
### How often are conditions checked?
The conditions of each station are checked either at the beginning of the day or when interacting with the station, depending on the value of the [Condition Update property](conditions#condition-properties-update).

### Are Transport Framework updates backwards-compatible?
Yes, Transport Framework updates are backward-compatible. For more information, see the [migration guide](migration).

## See also
* [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md) for other information

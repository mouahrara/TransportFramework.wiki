← [Back to Home](Home)

This document details the Station **Sprites** property.

**For other information, refer to the [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md).**

## Contents
* [Overview](#overview)
* [Sprite properties](#sprite-properties)
* [See also](#see-also)

## Overview
The `Sprites` property allows modders to define the visual elements associated with a station. In the context of this framework, a station sprite includes a type, texture data, collision boxes, and display conditions.

## Sprite properties
A sprite is defined by its properties, some of which are mandatory and others optional. To effectively integrate sprites into your station, it is essential to understand the purpose of each property. The table below lists each one, specifying their type and default value. An overview of each property is also provided, describing its purpose, offering relevant information, and including usage examples to illustrate how it should be implemented.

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

`All`

</td>
<td>
<a id="sprite-properties-type"></a>

The `Type` property defines the sprite's type. There are three possible values: `All` (always drawn), `Locked` (drawn only when the station is locked), and `Unlocked` (drawn only when the station is unlocked). 

Here's an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Sprites":
			[
				{
					"Type": "Locked",
					// ...
				},
				{
					"Type": "Unlocked",
					// ...
				}
			]
		}
	]
}
```

In this example, the first sprite is of type `Locked`, meaning that it is drawn only if the station conditions are not satisfied, and the second is of type `Unlocked`, meaning that it is drawn only if the station conditions are satisfied.

</td>
</tr>
<tr>
<td>

`Data`

</td>
<td>

`SpriteData`

</td>
<td>

*None*

</td>
<td>
<a id="sprite-properties-data"></a>

The `Data` property contains essential information for defining a sprite's appearance and behavior. It consists of the following sub-properties:
- `TextureName`: The asset name of the texture to be drawn.
- `SourceRectangle`: The pixel area within the texture to be drawn, in the form `{ "X": x, "Y": y, "Width": w, "Height": h }`.
- `Position`: The tile position at which to draw the sprite, in the form `{ "X": x, "Y": y }`.
- `Interval`: The duration in milliseconds for each frame in the animation.
- `AnimationLength`: The total number of frames in the animation.
- `Flicker`: Determines whether to draw the sprite only during odd-numbered frames of its animation (`true` or `false`).
- `Flip`: Determines whether to flip the sprite horizontally when it's drawn (`true` or `false`).
- `VerticalFlip`: Determines whether to flip the sprite vertically when it's drawn (`true` or `false`).
- `LayerDepth`: The tile Y position to use in the layer depth calculation, which determines which sprite is drawn on top when sprites overlap.
- `Color`: The [standard color](https://stardewvalleywiki.com/Modding:Common_data_field_types#Color) to apply to the sprite. To display the sprite in its original colors, set it to `White`.
- `Scale`: A multiplier applied to the sprite size (in addition to the normal 4x pixel zoom).
- `Rotation`: The rotation applied to the sprite, measured in radians.
- `ShakeIntensity`: The shake intensity applied to the sprite, measured in pixels, randomly adjusting the sprite position.
- `Light`: The light source added to the sprite, with the specified [standard color](https://stardewvalleywiki.com/Modding:Common_data_field_types#Color) and radius, in the form `{ "Color": c, "Radius": r }`. Note that the light is not centered but is attached to the top-left corner pixel (0, 0) of the sprite.
- `PingPong`: Determines whether to replay the animation in reverse from the last frame back to the first frame at the end of the animation (`true` or `false`).
- `DrawAboveAlwaysFront`: Determines whether to draw the sprite above the always-front layer (`true` or `false`).

> [!IMPORTANT]
> The sub-properties `TextureName` and `Position` are required for each sprite.

Here’s an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Sprites":
			[
				{
					// ...
					"Data":
					{
						"TextureName": "LooseSprites/Cursors",
						"SourceRectangle": { "X": 288, "Y": 1247, "Width": 128, "Height": 64 },
						"Position": { "X": 21, "Y": 6 },
						"LayerDepth": 8.9
					}
				}
			]
		}
	]
}
```

In this example, the sprite uses the pixel area within the texture defined by the rectangle (`288`, `1247`, `128`, `64`) from the `LooseSprites/Cursors` texture file. The sprite will be drawn at tile coordinates (`21`, `6`) on the map where the station is located, with a layer depth of `8.9`.

> [!NOTE]
> When an event with a defined script property is triggered from the station's `Events` property, the station's sprites are automatically added to the **TemporaryAnimatedSprites** list . For more information, see the [events guide](events).

</td>
</tr>
<tr>
<td>

`CollisionBoxes` *(optional)*

</td>
<td>

`List<CollisionBox>`

</td>
<td>

`null`

</td>
<td>
<a id="sprite-properties-collisionboxes"></a>

The `CollisionBoxes` property defines the collision boxes associated with a sprite. Each collision box represents a rectangular area in the sprite's texture, interacting with entities such as players, NPCs, projectiles, etc. A collision box consists of the following sub-properties:
- `X`: The X tile coordinate of the collision box's top-left corner, relative to the sprite's position.
- `Y`: The Y tile coordinate of the collision box's top-left corner, relative to the sprite's position.
- `Width`: The width of the collision box.
- `Height`: The height of the collision box.

> [!NOTE]
> Generally, the X tile coordinate is set to 0, while the Y tile coordinate is set based on the sprite's perceived height.

Here is an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Sprites":
			[
				{
					// ...
					"CollisionBoxes":
					[
						{ "X": 0, "Y": 1.9375, "Width": 7, "Height": 2 }
					]
				}
			]
		}
	]
}
```

In this example, a collision box is added to the sprite with a relative tile position of (`0`, `1.9375`), a width of `7`, and a height of `2`.

> [!NOTE]
> When an event with a defined script property is triggered from the station's `Events` property, the station's sprites are automatically added to the **TemporaryAnimatedSprites** list with a destruction property based on these collision boxes. For more information, see the [events guide](events).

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
<a id="sprite-properties-conditions"></a>

The `Conditions` property defines the conditions for drawing the sprite. Each condition consists of the following sub-properties:
- `Query`: A string in [query format](https://stardewvalleywiki.com/Modding:Game_state_queries#Query_format). This can include any [basic game state queries](https://stardewvalleywiki.com/Modding:Game_state_queries#Built-in_queries) as well as [game state queries provided by the framework](conditions#queries).
- `Update`: The interval at which the condition is checked. The possible values are `OnDayStart` (default) and `OnLocationChange`.

Here is an example using this property:
```json
{
	"Format": "1.0.1",
	"Stations":
	[
		{
			// ...
			"Sprites":
			[
				{
					// ...
					"Conditions":
					[
						{
							"Query": "SEASON Winter",
							"Update": "OnDayStart"
						}
					]
				}
			]
		}
	]
}
```

In this example, the sprite will only be drawn if the current season is winter.

</td>
</tr>
</table>

## See also
* [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md) for other information

← [Back to Home](Home)

This document focuses on [tokenizable strings]((https://stardewvalleywiki.com/Modding:Tokenizable_strings)) in the context of the framework and lists the tokens it provides.

**For other information, refer to the [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md).**

## Contents
* [Overview](#overview)
* [Tokens](#tokens)
  * [Localization](#tokens-localization)
  * [Event scripting](#tokens-eventscripting)
* [See also](#see-also)

## Overview
Tokenizable strings provide a built-in way to build display text which can contain any combination of literal text and tokens, where a token serves as a predefined placeholder enclosed within square brackets. Token names are case-insensitive, meaning \[LocalizedText\] and \[LOCALIZEDTEXT\] can be used interchangeably. Furthermore, tokens can include arguments, which may themselves contain further tokens.

For more information, refer to [official documentation](https://stardewvalleywiki.com/Modding:Tokenizable_strings), which contains the [complete list of tokens provided by the base game](https://stardewvalleywiki.com/Modding:Tokenizable_strings#Tokens#Tokens).

## Tokens
The framework introduces new tokens that are particularly useful for localizing texts and writing event scripts.

*If you have any suggestions for improvements or new tokens, please inform me so that I can incorporate them!*

<h3 id="tokens-localization">Localization</h3>
The following tokens are related to text localization.

<table>
<tr>
<th>Token</th>
<th>Overview</th>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_LocalizedStardewValley**

</td>
<td>
<a id="tokens-localization-localizedstardewvalley"></a>

This token outputs the localized game title.

For example, assuming the game language is Japanese, `[mouahrara.TransportFramework_LocalizedStardewValley]` will output `スターデューバレー`.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_I18n**

</td>
<td>
<a id="tokens-localization-i18n"></a>

This token outputs localized text from the content pack's i18n translation files based on the provided key.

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

key

</td>
<td>

The key for the translation

</td>
</tr>
</table>

For example, `[mouahrara.TransportFramework_I18n YourStationNameKey]` will output the value of the `YourStationNameKey` key in the content pack's i18n translation files based on the game's language.

</td>
</tr>
</table>

<h3 id="tokens-eventscripting">Event scripting</h3>
The following tokens are related to event scripting.

<table>
<tr>
<th>Token</th>
<th>Overview</th>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_StationTileX**

</td>
<td>
<a id="tokens-eventscripting-stationtilex"></a>

This token outputs the `X` [tile coordinate](https://stardewvalleywiki.com/Modding:Maps#Tile_coordinates) of the station.

For example, assuming the station's tile coordinates are (`22`, `10`), `[mouahrara.TransportFramework_StationTileX]` will output `22`.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_StationTileY**

</td>
<td>
<a id="tokens-eventscripting-stationtiley"></a>

This token outputs the `Y` [tile coordinate](https://stardewvalleywiki.com/Modding:Maps#Tile_coordinates) of the station.

For example, assuming the station's tile coordinates are (`22`, `10`), `[mouahrara.TransportFramework_StationTileY]` will output `10`.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_StationLocationWidth**

</td>
<td>
<a id="tokens-eventscripting-stationlocationwidth"></a>

This token outputs the tile width of the station's location.

For example, assuming the tile dimensions of the station's location are (`64`, `29`), `[mouahrara.TransportFramework_StationLocationWidth]` will output `64`.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_StationLocationHeight**

</td>
<td>
<a id="tokens-eventscripting-stationlocationheight"></a>

This token outputs the tile height of the station's location.

For example, assuming the tile dimensions of the station's location are (`64`, `29`), `[mouahrara.TransportFramework_StationLocationHeight]` will output `29`.

</td>
</tr>
<tr>
<td>

**mouahrara.TransportFramework_QueryExpression**

</td>
<td>
<a id="tokens-eventscripting-queryexpression"></a>

This token outputs the result of the computation.

The following operators are supported: `+`, `-`, `*`, `/`, `%`, `=`, `<>`, `>`, `<`, `>=`, `<=`, `AND`, `OR`, `NOT`, as well as the grouping operator `()`.

Here are the query arguments:

<table>
<tr>
<th>Index</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<td>

N/A

</td>
<td>

expression

</td>
<td>

The expression to compute

</td>
</tr>
</table>

For example, assuming the station's tile coordinates are (`22`, `10`):
- `[mouahrara.TransportFramework_QueryExpression 5 + 3]` will output `8`,
- `[mouahrara.TransportFramework_QueryExpression [mouahrara.TransportFramework_StationTileX] - 1]` will output `21`.
- `[mouahrara.TransportFramework_QueryExpression [mouahrara.TransportFramework_StationTileX] > 32]` will output `False`.

</td>
</tr>
</table>

## See also
* [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md) for other information

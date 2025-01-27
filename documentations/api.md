← [Back to Home](Home)

This document helps C# mod authors use the Transport Framework API to interact with transport stations.

**For other information, refer to the [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md).**

## Contents
* [Overview](#overview)
* [Access the API](#access-the-api)
* [Example](#example)
* [See also](#see-also)

## Overview
The Transport Framework API allows C# mod authors to interact with transport stations (including the base game stations) by providing the methods to modify their properties and to update station conditions dynamically.

## Access the API
Follow these steps to access the API in your mod:
1. Add Transport Framework as [a **required** dependency in your mod's `manifest.json`](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Manifest#Dependencies):
	```json
	"Dependencies": [
		{ "UniqueID": "mouahrara.TransportFramework", "IsRequired": true }
	]
	```
2. Add the [`ITransportFrameworkApi.cs`](https://github.com/mouahrara/TransportFramework/blob/master/Transport%20Framework/srcs/Api/ITransportFrameworkApi.cs) file to your mod.
3. Somewhere in your mod code (e.g. in the [`GameLaunched` event](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Events#GameLoop.GameLaunched)), get a reference to Transport Framework's API:
	```csharp
	ITransportFrameworkApi tfapi = this.Helper.ModRegistry.GetApi<ITransportFrameworkApi>("mouahrara.TransportFramework");
	```

## Example
This example is from the [Train Station (Iterum)](https://www.nexusmods.com/stardewvalley/mods/29912) mod and presents a simple code that sets the station's access tile according to the mod's configuration:
```csharp
const string id = "mouahrara.TFTrainStation_Train_Railroad";
IStation station = tfapi.GetStation(id);

station.AccessTiles[0] = new Point(ModEntry.Config.TicketMachineTilePoint.X, ModEntry.Config.TicketMachineTilePoint.Y);
tfapi.SetStation(id, station);
```

## See also
* [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md) for other information

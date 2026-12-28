# config.lua

`shared/config.lua` holds all of the dealer settings.

## Config.Locations

A list of dealer spots. One location is included by default.

| Option | Default | Description |
| --- | --- | --- |
| `label` | `'1 of 1 Dealer'` | Title of the dealer menu. |
| `coords` | `vector4(108.42, -745.24, 242.15, 268.32)` | Where players stand to open the menu. Change this to your own spot. |
| `spawn` | `vector4(116.9, -742.91, 241.63, 160.07)` | Where a bought vehicle spawns when `Config.StoreInGarage` is `false`. |
| `interactDistance` | `2.5` | Distance at which the prompt appears. Values above `3.0` are capped at `3.0`. |
| `drawText` | `'[E] Unique Vehicles'` | Prompt shown near the dealer. |

## General

| Option | Default | Description |
| --- | --- | --- |
| `Config.Account` | `'bank'` | Account used for buying and selling: `'cash'` or `'bank'`. |
| `Config.DefaultSellPercent` | `0.60` | Share of the buy price paid when a vehicle has no `sellPrice`. |
| `Config.StoreInGarage` | `true` | `true` stores bought vehicles in a garage. `false` spawns them at the location's `spawn`. |

## Garages

| Option | Default | Description |
| --- | --- | --- |
| `Config.Garage` | `'pillboxgarage'` | Garage for cars. |
| `Config.AirGarage` | `'hangar'` | Garage for aircraft. |
| `Config.SeaGarage` | `'lsymc'` | Garage for boats. |
| `Config.TransferToAirGarage` | `true` | `true` stores both cars and aircraft in `Config.AirGarage`. `false` uses the matching garage for each type. |

Garage IDs must exist in your garage script.

## Config.Vehicles

The catalog of unique vehicles. The default list contains 18 cars and one boat, most priced at `1000000` with a `sellPrice` of `600000`.

```lua
{
    type = 'car',
    model = 'dawnonyx',
    label = 'Enus Dawnonyx',
    price = 1000000,
    sellPrice = 600000,
},
```

| Option | Description |
| --- | --- |
| `type` | `'car'`, `'air'` or `'sea'`. |
| `model` | Spawn name of a vehicle model installed on your server. |
| `label` | Name shown in the menu. |
| `price` | Purchase price. Must be at least 1. |
| `sellPrice` | Optional resale price. Leave it out to use `Config.DefaultSellPercent`. |

You do not need to add these models to `qb-core/shared/vehicles.lua`.

# Requirements

## Required

| Resource | Purpose |
| --- | --- |
| [ox_lib](https://github.com/overextended/ox_lib) | Dealer menu, confirmation dialogs and callbacks |
| [oxmysql](https://github.com/overextended/oxmysql) | Database access |
| [PolyZone](https://github.com/mkafrin/PolyZone) | Required by MTL-Bridge |
| MTL-Bridge | Connects the dealer to your framework, garage and vehicle keys |

## Framework

QBCore, Qbox or ESX, configured in `MTL-Bridge/shared/config.lua`.

Ownership is read from your framework's vehicle table: `player_vehicles` on QBCore and Qbox, or `owned_vehicles` on ESX.

## Vehicles

The default entries in `Config.Vehicles` are addon models. Install those vehicle packs, or replace the models with vehicles your server already has.

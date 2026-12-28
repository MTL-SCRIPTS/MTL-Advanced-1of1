# Integrations

## MTL-Bridge

All framework and third-party connections go through MTL-Bridge. Set these in `MTL-Bridge/shared/config.lua`:

| Bridge option | Used by the dealer for |
| --- | --- |
| `Config.Framework` | Players, money and the vehicle ownership table |
| `Config.GarageScript` | Storing purchased vehicles |
| `Config.VehicleKeySystem` | Keys for purchased vehicles |
| `Config.Notifications`, `Config.DrawText` | Notifications and the dealer prompt |

## ox_lib

The dealer menu and the buy and sell confirmation dialogs use ox_lib directly.

## MTL-Advanced-Tablet

This resource does not use MTL-Advanced-Tablet.

## Exports

This resource does not provide any exports.

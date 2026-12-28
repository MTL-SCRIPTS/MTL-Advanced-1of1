# MTL-Advanced-1of1

## Overview

MTL-Advanced-1of1 is a dealer for unique vehicles on QBCore, Qbox and ESX. Each vehicle model in the catalog can only be owned by one player on the server at a time. Players walk up to a dealer location, buy an available vehicle, and can sell it back later so it becomes available again.

Everything talks through **MTL-Bridge** (framework, money, garages and vehicle keys).

**Version:** 1.0.0 (see `fxmanifest.lua`)
**Depends on:** `MTL-Bridge`, `ox_lib`

## Key Features

| Area | What it does |
| --- | --- |
| Unique ownership | Each model can only have one owner at a time. Taken vehicles are locked in the menu. |
| Buy and sell | Players buy vehicles and sell their own back to the dealer. |
| Vehicle types | Supports car, air and sea vehicles. |
| Garage delivery | Sends bought vehicles to a garage, or spawns them at the dealer. |
| Dealer locations | Add as many dealer spots as you need. Locations have no map blip. |
| Addon models | List any streamed vehicle model directly in the config. |
| Safe purchases | Money is refunded if the vehicle cannot be given. |

## Start order

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-1of1
```

## Documentation

- [Requirements](docs/requirements.md)
- [Installation](docs/installation.md)
- [shared](docs/shared/README.md)
- [commands](docs/commands.md)
- [Integrations](docs/integrations.md)

## Support

Need help? Join the [MTL Scripts Discord](https://discord.gg/BDFhe54dpg).

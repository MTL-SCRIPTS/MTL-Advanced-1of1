# Installation

## 1. Add the resource

Place the `MTL-Advanced-1of1` folder in your server's `resources` folder. Keep the folder name unchanged.

## 2. Database and items

No SQL file or inventory items are needed. The script uses your framework's existing vehicle table.

## 3. Start the resources

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-1of1
```

Start your addon vehicle packs before this resource.

## 4. Configure

Open `shared/config.lua` and:

1. Move the dealer in `Config.Locations` to where you want it. The default spot is high above the city and is meant to be changed.
2. Replace `Config.Vehicles` with the models you want to sell.
3. Set `Config.Garage`, `Config.AirGarage` and `Config.SeaGarage` to garage IDs that exist in your garage script.
4. Check `Config.TransferToAirGarage`. It is on by default, which sends purchased cars to the air garage. Set it to `false` to use `Config.Garage` for cars.
5. Choose whether purchases go to a garage with `Config.StoreInGarage`.

## 5. Test in-game

Walk to the dealer location and press **E** to open the catalog. There is no map blip, so use the coordinates from your config.

This is an example from our postop resource. Players can rent delivery vehicles in order to make deliveries. When they rent a vehicle, we apply this qtarget to that entity only, which allows them to "get packages" from the vehicle.

```lua
exports['qtarget']:AddTargetEntity(NetworkGetNetworkIdFromEntity(vehicle), {
    options = {
        {
            event = "postop:getPackage",
            icon = "fas fa-box-circle-check",
            label = "Get Package",
            owner = NetworkGetNetworkIdFromEntity(PlayerPedId()),
            job = "postop",
        },
    },
    distance = 3.0
})
```
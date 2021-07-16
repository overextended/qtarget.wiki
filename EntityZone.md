### EntityZone / Add a qtarget in an event
This is an example of how you can dynamically create an qtarget in an event, for example, planting a potato plant.

```lua
AddEventHandler('plantpotato',function()
	local playerPed = PlayerPedId()
	local coords = GetEntityCoords(playerPed)
	model = `prop_plant_fern_02a`
	RequestModel(model)
	while not HasModelLoaded(model) do
		Citizen.Wait(50)
	end
	local plant = CreateObject(model, coords.x, coords.y, coords.z, true, true)
	Citizen.Wait(50)
	PlaceObjectOnGroundProperly(plant)
	SetEntityInvincible(plant, true)

	-- Logic to handle growth, create a thread and loop, or do something else. Up to you.

	exports['bt-target']:AddEntityZone("potato-growing-"..plant, plant, {
		name = "potato-growing-"..plant,
		heading=GetEntityHeading(plant),
		debugPoly=false,
	}, {
		options = {
		{
			event = "farming:harvestPlant",
			icon = "fa-solid fa-scythe",
			label = "Harvest potato",
			plant = plant,
			job = "farmer",
			canInteract = function()
				if Entity(plant).state.growth >= 100 then 
					return true
				else 
					return false
				end 
			end,
		},
	},
		distance = 3.5
	})

end)
```
## AddTargetModel / required_item / canInteract()

This is another example from our police resource. It utilizes both the `required_item` parameter and `canInteract()` function. It also requires a RayCast function to be defined locally where the canInteract() is defined, which serves and example of just how in-depth you can go with the canInteract() function.

`Config.Peds` in this example is a big list of playable ped hashes that players can play.

```lua
exports['qtarget']:AddTargetModel(Config.Peds, {
	options = {
		{
			event = "qrp_police:requestCuffPed",
			icon = "fas fa-hands",
			label = "Cuff / Uncuff",
			required_item = 'handcuffs',
			job = "police"
		},
		{
			event = "qrp_interaction:RobPlayer",
			icon = "fas fa-sack-dollar",
			label = "Rob",
			canInteract = function()
				local hit, coords, entity = RaycastCamera(5.0)
				if IsPedAPlayer(entity) then 
					return Player(GetPlayerServerId(NetworkGetPlayerIndexFromPed(entity))).state.handsup
				end
			end, 
		},
	},
	distance = 2.5,
})

local RaycastCamera = function(flag)
    local cam = GetGameplayCamCoord()
    local direction = GetGameplayCamRot()
    direction = vector2(direction.x * math.pi / 180.0, direction.z * math.pi / 180.0)
	local num = math.abs(math.cos(direction.x))
	direction = vector3((-math.sin(direction.y) * num), (math.cos(direction.y) * num), math.sin(direction.x))
    local destination = vector3(cam.x + direction.x * 30, cam.y + direction.y * 30, cam.z + direction.z * 30)
    local rayHandle, result, hit, endCoords, surfaceNormal, entityHit = StartShapeTestLosProbe(cam, destination, flag, ESX.PlayerData.ped, 0)
	repeat
		result, hit, endCoords, surfaceNormal, entityHit = GetShapeTestResult(rayHandle)
		Citizen.Wait(5)
	until result ~= 1
	if hit == 0 then Citizen.Wait(50) end
	return hit, endCoords, entityHit
end
```
## AddTargetModel / required_item / canInteract()

This is another example from our police resource. It utilizes both the `required_item` parameter and `canInteract()` function.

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
				local hit, coords, entity = exports.qtarget:raycast()
				if IsPedAPlayer(entity) then 
					return Player(GetPlayerServerId(NetworkGetPlayerIndexFromPed(entity))).state.handsup
				end
			end, 
		},
	},
	distance = 2.5,
})
```
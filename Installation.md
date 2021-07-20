qtarget is almost drag and drop, but there are couple of REALLY SIMPLE things you need to do. 
1. Drop qtarget and PolyZone into your resources folder.
2. Add the following to your server.cfg:
```config
ensure PolyZone
ensure qtarget
```
3. Add the following snippet to, either (recommended) below the ESX export in `es_extended\imports.lua` or to the top of `qtarget\client\main.lua`:
```lua
------------------------------------------------------------------------
-- SHARED
------------------------------------------------------------------------
local Intervals = {}
local CreateInterval = function(name, interval, action, clear)
	local self = {interval = interval}
	CreateThread(function()
		local name, action, clear = name, action, clear
		repeat
			action()
			Citizen.Wait(self.interval)
		until self.interval == -1
		if clear then clear() end
		Intervals[name] = nil
	end)
	return self
end

SetInterval = function(name, interval, action, clear)
	if Intervals[name] and interval then Intervals[name].interval = interval
	else
		Intervals[name] = CreateInterval(name, interval, action, clear)
	end
end

ClearInterval = function(name)
	Intervals[name].interval = -1
end
```
###### This snippet is incredibly useful and will be used in a majority of our releases. If you use Linden's ESX, it is already included.


4. As long as the dependencies have been met, and you followed these instructions properly, you should now have qtarget running on your server.
### Now that you have the loadstring, we will now show you how it works

***
```lua
api:randomstring()
```
this returns a randomized string, this is useful for randomising gui names
```lua
api:connect(signal,event)
```
this gives a signal and the function, i cant explain it but heres some example
```lua
local RunService = game:GetService("RunService")
local printing = api:connect(RunService.RenderStepped,function()
print("printing from bh api")
end)
task.wait(1)
printing:Disconnect()
```

#

```lua
api:chatcheck()
```
this checks if the chatversion of the textchatservice is modern or not.
```lua
api:chat(msg)
```
this makes you chat, supported in both legacy and new.
```lua
api.service.servicename
```
This is gives the service name, heres an example to not get confused
```lua
local service = api.service
local lplr = service.Players.LocalPlayer
print(lplr.Name) -- prints your name.
```
Now of to the next one.
```lua
bh.new(instance,{properties})
```
this makes a new instance, with the properties in it. example:
```lua
local screengui = bh.new("ScreenGui",{
Name = api:randomstring(),
Parent = service.CoreGui
})
```
#
```lua
api:getasset(assetid)
```
changes id into an rbxassetid://id, example:
```lua
local id = api:getasset("2865227271")
print(id) --prints "rbxassetid://2865227271"
--you can also use it for getcustomasset
local uhh = api:getasset("uhh.wav")
print(id) --if you have uhh.wav in your workspace file, it will print "uhh.wav", else it will be "rbxassetid://uhh.wav"
```

***

```lua
api:GetPlayer(playername)
```
this will return the player that is similar to playername.
```lua
print(api:GetPlayer("GuYnamEd"))
```
prints the player that has "guynamed" in it, Capital letters dont matter 
```lua
api:GetDevice()
```
Returns what your current device is
```lua
api:IsUserMobile()
```
Checks if the user is using a mobile device
```lua
api:TweenTeleport(cframe,time)
```
Tween Teleports to the cframe, and the time being how fast is the tweenteleport going to be
```lua
api:Teleport(cframe)
```
teleports to the cframe
```lua
api:LTeleport(cframe,speed,duration)
```
speed will be the speed of the lteleport (ONLY GO FROM 0.01 TO 1), duration being how long before lteleport stops.
```lua
api:GetPlaceUID()
```
returns the game's UniversalID, example:
```lua
print("Game's PlaceID: "..game.PlaceId.."\nGame's UID: "..api:GetPlaceUID())
```
 



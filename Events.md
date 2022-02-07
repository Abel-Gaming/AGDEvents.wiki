# Error Message
### Client (LUA)
```lua
TriggerEvent("AGDEvents:ErrorMessage", "ENTER MESSAGE")
```

### Server (LUA)
```lua
TriggerEvent("AGDEvents:ErrorMessage", targetPlayerID, "ENTER MESSAGE")
```


***

# Info Message
### Client (LUA)
```lua
TriggerEvent("AGDEvents:InfoMessage", "ENTER MESSAGE")
```

### Server (LUA)
```lua
TriggerEvent("AGDEvents:InfoMessage", targetPlayerID, "ENTER MESSAGE")
```

***

# Success Message
### Client (LUA)
```lua
TriggerEvent("AGDEvents:SuccessMessage", "ENTER MESSAGE")
```

### Server (LUA)
```lua
TriggerEvent("AGDEvents:SuccessMessage", targetPlayerID, "ENTER MESSAGE")
```

***

# Spawn Vehicle
### Client (LUA)
```lua
TriggerEvent("AGDEvents:SpawnVehicle", vehicleModel --[[ STRING ]], WarpIntoCar --[[ BOOL ]])
```

### Server (LUA)
```lua
TriggerEvent("AGDEvents:SpawnVehicle", targetPlayerID, vehicleModel --[[ STRING ]], WarpIntoCar --[[ BOOL ]])
```

***

# 3D Text
### Client (LUA)
```lua
TriggerEvent("AGDEvents:3DText", x, y, z, scale --[[ INT ]], text --[[ STRING]])
```

### Server (LUA)
```lua
TriggerEvent("AGDEvents:3DText", targetPlayerID, x, y, z, scale --[[ INT ]], text --[[ STRING ]])
```
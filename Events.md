# Error Message
### Client
```lua
TriggerEvent("AGDEvents:ErrorMessage", "ENTER MESSAGE")
```

### Server
```lua
TriggerEvent("AGDEvents:ErrorMessage", targetPlayerID, "ENTER MESSAGE")
```


***

# Info Message
### Client
```lua
TriggerEvent("AGDEvents:InfoMessage", "ENTER MESSAGE")
```

### Server
```lua
TriggerEvent("AGDEvents:InfoMessage", targetPlayerID, "ENTER MESSAGE")
```

***

# Success Message
### Client
```lua
TriggerEvent("AGDEvents:SuccessMessage", "ENTER MESSAGE")
```

### Server
```lua
TriggerEvent("AGDEvents:SuccessMessage", targetPlayerID, "ENTER MESSAGE")
```

***

# Spawn Vehicle
### Client
```lua
TriggerEvent("AGDEvents:SpawnVehicle", vehicleModel --[[ STRING ]], WarpIntoCar --[[ BOOL ]])
```

### Server
```lua
TriggerEvent("AGDEvents:SpawnVehicle", targetPlayerID, vehicleModel --[[ STRING ]], WarpIntoCar --[[ BOOL ]])
```

***

# 3D Text
### Client
```lua
TriggerEvent("AGDEvents:3DText", x, y, z, scale --[[ INT ]], text --[[ STRING]])
```

### Server
```lua
TriggerEvent("AGDEvents:3DText", targetPlayerID, x, y, z, scale --[[ INT ]], text --[[ STRING ]])
```
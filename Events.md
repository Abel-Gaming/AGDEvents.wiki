# Error Message
### Client
`TriggerEvent("AGDEvents:ErrorMessage", "ENTER MESSAGE")`

### Server
`TriggerEvent("AGDEvents:ErrorMessage", targetPlayerID, "ENTER MESSAGE")`


***

# Info Message
### Client
`TriggerEvent("AGDEvents:InfoMessage", "ENTER MESSAGE")`

### Server
`TriggerEvent("AGDEvents:InfoMessage", targetPlayerID, "ENTER MESSAGE")`

***

# Success Message
### Client
`TriggerEvent("AGDEvents:SuccessMessage", "ENTER MESSAGE")`

### Server
`TriggerEvent("AGDEvents:SuccessMessage", targetPlayerID, "ENTER MESSAGE")`

***

# Spawn Vehicle
### Client
`TriggerEvent("AGDEvents:SpawnVehicle", vehicleModel, WarpIntoCar)`

### Server
`TriggerEvent("AGDEvents:SpawnVehicle", targetPlayerID, vehicleModel, WarpIntoCar)`

***

# 3D Text
### Client
`TriggerEvent("AGDEvents:3DText", x, y, z, scale, text)`

### Server
`TriggerEvent("AGDEvents:3DText", targetPlayerID, x, y, z, scale, text)`
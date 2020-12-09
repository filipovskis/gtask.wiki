## task.Simple
### Description
Create simple task
### Example
```lua
task.Simple(1, function()
    print("Hello")
end)
```
## task.Create
### Description
Create advanced task
### Example
```lua
task.Create("Salary", 15, 0, function()
    for _, ply in ipairs(player.GetAll() do
        ply:ChatPrint("Hey, buddy, your salary is arrived")
    end
end)
```
## task.Get
### Description
Get task's data by its name
### Example
```lua
local function IsTaskInfinite(name)
    local obj = task.Get(name)

    return obj.infinite
end
```
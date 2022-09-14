## Documentation  
**LAST UPDATE: 10/9/22 4:34 PM (CEST | GMT+2)**

### Create notify function usage:  

```lua
local uri = "https://raw.githubusercontent.com/Obstronomic/NotifyControl/main/notifyControl.lua"
local UICORE = loadstring(game:HttpGetAsync(uri))()

UICORE:CreateNotify("Title goes here.", "Description here.")

```

`UICORE` requests `URI`  
By typing `UICORE:CreateNotify()` requests a function stated in the URI or UICORE.  
`UICORE:CreateNotify("title")` the title is always first.  
`UICORE:CreateNotify("title", "description")` the description is always second.



***

### Create test notify: This function is not avaliable or discontinued

```lua
local uri = "https://raw.githubusercontent.com/Obstronomic/NotifyControl/main/notifyControl.lua"
local UICORE = loadstring(game:HttpGetAsync(uri))()

UICORE:testNotify(<void>)

```

`UICORE` requests `URI`  
By typing `UICORE:testNotify()` requests a function stated in the URI or UICORE.  
As this function is not avaliable. This function will not do anything and it won't print an error to thru the developer console


***

### Exit client : Useful for developers

```lua
local uri = "https://raw.githubusercontent.com/Obstronomic/NotifyControl/main/notifyControl.lua"
local UICORE = loadstring(game:HttpGetAsync(uri))()

UICORE:ExitClient(<void>)

```

`UICORE` requests `URI`  
By typing `UICORE:ExitClient()` requests a function stated in the URI or UICORE.  
This function stated will close ``RobloxClientBeta.exe`

***

## EXAMPLES

```lua
local UICORE = loadstring(game:HttpGetAsync("https://raw.githubusercontent.com/Obstronomic/NotifyControl/main/notifyControl.lua"))()

UICORE:CreateNotify("Untitled", "untitled game vers")
wait(10)
UICORE:CreateNotify("title", "closing game in 10 seconds")
wait(10)
UICORE:ExitClient()
```

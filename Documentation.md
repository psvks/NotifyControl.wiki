## Introduction

This documentation is unfinished. This means that this page can change at anytime/update


This is to create your own scripts with custom notifications without the boring roblox notifications.

please do not judge by the versions as this script was created by me but I deleted it.

NOTE: This script is still in beta. Please contact me if there are bugs or problems. Thanks. psvks#4788

Current verison: Notify Control v573m

## Initialize

To initialize the script. Use this loadstring: (two options. https://obstronomic.github.io/ will be faster than github. Approved test XD)


```lua
loadstring(game:HttpGetAsync("https://raw.githubusercontent.com/Obstronomic/NotifyControl/main/notifyControl.lua"))()

loadstring(game:HttpGetAsync("https://obstronomic.github.io/photo_server/RBXL/notifyControl.lua"))()
```

## Documentation.


### Create notify

CODE:
```css
notify(<any>:title, <any>:description)
```
Notify can have up to 160 letters. Recommended.

I think everybody knows. EX: notify("Hello", "Hello world. This is description.")

### Create test notify (for devs lmaooo)

CODE:
```css
testNotify(<void>)
```
deploys test title. This is usless. Its only used by NotifyControl Developers so fuck...


### Client shutdown
CODE:
```css
exit(<void>)
```
This function is used to close roblox. Is usless tho lmao


## Examples.

```css
local notifyControl = loadstring(game:HttpGetAsync("https://obstronomic.github.io/photo_server/RBXL/notifyControl.lua"))()
local seconds = 5

notifyControl:notify("TEST", "This is the description.")
wait(2)
notifyControl:notify("Roblox closing in "..seconds.." seconds.")
wait(seconds)
notifyControl:exit()

```

## Just usless shit.

* License: Check it out [here](https://github.com/Obstronomic/NotifyControl/blob/main/LICENSE)
* Changelog: Can be found on the readme.md
* Made by: OrEye and psvks. :bowtie: :bowtie:
* Author: CRNL, inc.:trollface:

This page walks through how the mod functions in relation to the code, this is not a guide to installing the mod
# Client
## Dependencies
- [SuperBLT](https://superblt.znix.xyz/)
- [Payday 2](https://store.steampowered.com/app/218620/PAYDAY_2/)
## mod.txt
Despite the file being called `mod.txt`, it actually uses a [JSON](https://www.w3schools.com/js/js_json.asp) format
### Mod Definition
```javascript
"name": "DamageHook", // This declares the name that will be visible in the in-game mod browser
"description": "Allows for pinging a server when the player takes damage from a cop", // This declares the description visible in game
"author": "Antipoison", // This declares the author's name
"contact" : "Antipoison#8409", // This declares the author's contact details
"version": "1.1", // This declares the mod version, for example (1.2)
"blt_version" : 2, // This declares the version of BLT that this mad was designed for
```
### Hooks
```javascript
"hooks": 
[
    {
        "hook_id" : "lib/units/beings/player/playerdamage",
        "script_path" : "lua/damage_ping.lua"
    }
]
```
The "hooks" array declares 2 things per object in the array:
- The Payday 2 script that you are adding to
- Your script that will be added to the end of the Payday 2 script

In this example, the [units/beings/player/playerdamage](https://github.com/steam-test1/Payday-2-LuaJIT-Complete/blob/master/lib/units/beings/player/playerdamage.lua) is used as the base, and my script (damage_ping.lua) overrides specific functions in order to trigger both the original function and the custom function.

This overriding allows for it to function similarly to a listener (in a kinda dodgy way) in the context of the game, running my script when you get shot or punched.
## lua/damage_ping.lua
### Debounce Variables
```lua
if not _G.DamagePingMod then
    _G.DamagePingMod = {}
    DamagePingMod.path = ModPath
    DamagePingMod.last_trigger_time = 0
    DamagePingMod.cooldown = 0.3 -- Cooldown to ensure not spamming the server, may drop damage if graced
end
```
### Function that contacts the external server
```lua

-- Function to ping the specified server using a get request
function DamagePingMod:RunHttpRequest(attack_data, ...)
    -- Check if the player took damage and it's a new damage event
    if attack_data and attack_data.damage and attack_data.damage > 0 then
        local current_time = os.clock()
        -- Only trigger once within the cooldown
        if current_time - DamagePingMod.last_trigger_time >= DamagePingMod.cooldown then

            -- Please note, special characters need to be encoded using percentage encoding https://www.w3schools.com/tags/ref_urlencode.ASP
            -- Example
                -- "https://localhost:1327?chains=In%20A%20%Pickle"
            -- For further reference on passing information using GET, read https://www.w3schools.com/tags/ref_httpmethods.asp
            dohttpreq("http://localhost:1327", function(data, id)
                log("Retrieved server data:\n" .. data)
            end)

            DamagePingMod.last_trigger_time = current_time
            DamagePingMod.last_damage = attack_data.damage
        end
    end
end
```
### Trigger on getting shot
```lua
-- Hook into PlayerDamage:damage_bullet to trigger a function when player is shot
local original_damage_bullet = PlayerDamage.damage_bullet
function PlayerDamage:damage_bullet(attack_data, ...)
    local result = original_damage_bullet(self, attack_data, ...)
    
    DamagePingMod:RunHttpRequest(attack_data)
    
    return result
end
```
### Trigger on getting punched
```lua
-- Hook into PlayerDamage:damage_melee to trigger a function when player is meleed
local original_damage_melee = PlayerDamage.damage_melee
function PlayerDamage:damage_melee(attack_data, ...)
    local result = original_damage_melee(self, attack_data, ...)
    
    DamagePingMod:RunHttpRequest(attack_data)
    
    return result
end
```
# Server
## Dependencies
- [Python 3.x.x](https://www.python.org/downloads/)
## server.py
### Imports
```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import datetime
from urllib.parse import urlparse
from urllib.parse import parse_qs
import json
```
This imports
### MyHandler(BaseHTTPRequestHandler)
```python
class MyHandler(BaseHTTPRequestHandler):
    def do_POST(self):
        content_length = int(self.headers['Content-Length'])
        post_data = self.rfile.read(content_length)
        
        try:
            # Attempt to parse as JSON if applicable
            data = json.loads(post_data.decode('utf-8'))
            print(f"Received POST request with JSON data: {data}", flush=True)
        except json.JSONDecodeError:
            # Otherwise, print raw data
            print(f"Received POST request with raw data: {post_data.decode('utf-8')}", flush=True)

        self.send_response(200)
        self.send_header('Content-type', 'text/html')
        self.end_headers()
        self.wfile.write(b"POST request received successfully!")
```
### Start Server
```python
def run_server():
    server_address = ('localhost', 1327)
    httpd = HTTPServer(server_address, MyHandler)
    print(f"Server running on http://{server_address[0]}:{server_address[1]}/")
    httpd.serve_forever()

if __name__ == '__main__':
    run_server()
```
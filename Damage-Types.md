# PlayerDamage.damage_tase
# PlayerDamage.damage_bullet
- Triggers on getting shot from a enemy
```lua
-- Hook into PlayerDamage:damage_bullet to trigger a function when player is shot
local original_damage_bullet = PlayerDamage.damage_bullet
function PlayerDamage:damage_bullet(attack_data, ...)
    local result = original_damage_bullet(self, attack_data, ...)
    
    DamagePingMod:RunHttpRequest(attack_data)
    
    return result
end
```
# PlayerDamage.damage_melee
- Triggers on getting meleed by an enemey
```lua
-- Hook into PlayerDamage:damage_melee to trigger a function when player is meleed
local original_damage_melee = PlayerDamage.damage_melee
function PlayerDamage:damage_melee(attack_data, ...)
    local result = original_damage_melee(self, attack_data, ...)
    
    DamagePingMod:RunHttpRequest(attack_data)
    
    return result
end
```
# PlayerDamage.damage_killzone
# PlayerDamage.damage_fall
# PlayerDamage.damage_explosiion
# PlayerDamage.damage_fire
# PlayerDamage.damage_fire_hit
# PlayerDamage.damage_simple
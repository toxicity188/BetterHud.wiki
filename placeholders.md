# how do use the PlaceholderAPI
there are PAPI that work sync and PAPI that work with async 1 tick locks.

this method can cause memory leaks depending on how the plugin providing the PAPI handles it.

typical example is javascript

# sync PAPI

need to define a placeholder.

create a yml file in the placeholder folder and enter it as shown in the picture.

works async when `async: true`

```
test:
  variable: online
  placeholder: "%server_online%"
  update: 20
  #async: true
```

![](https://i.imgur.com/e6cF0P0.png)

(update is the update interval in ticks.)

can then use it in the following format: "[string:online]"

# async PAPI
don't need to configure anything, just use "[papi:name]".

ex.`papi:cmi_user_name`

# built-in PAPI
if you can, this is the most recommended method.

## bukkit

### default Listeners
```
health
vehicle_health
food
armor
air
exp
absorption
```
### Placeholders (return String)
```
name
gamemode
```
### default Placeholders (return Number)
```
hotbar_slot
health
food
armor
air
max_air
max_health
absorption
max_health_with_absorption
health_percentage
level

potion_effect_duration:name (ex. potion_effect_duration:blindness)

empty_space
total_amount:item_type (ex. total_amount:stone)
storage:item_type (ex. storage:stone)

vehicle_health
vehicle_max_health
vehicle_max_health_with_absorption
vehicle_health_percentage
vehicle_air
vehicle_max_air
```
### default Placeholders (return Boolean)
```
dead
frozen
has_permission:name (ex. has_permission:hud.hud)
```
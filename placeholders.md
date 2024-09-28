# how do use the PlaceholderAPI
there are PAPI that work sync and PAPI that work with async 1 tick locks.

this method can cause memory leaks depending on how the plugin providing the PAPI handles it.

typical example is javascript

## sync PAPI
**It was originally sync, but now works async.**

need to define a placeholder.

create a yml file in the placeholder folder and enter it as shown in the picture.

```
test:
  variable: online
  placeholder: "%server_online%"
  update: 20
```

![](https://i.imgur.com/e6cF0P0.png)

(update is the update interval in ticks.)

can then use it in the following format: "[string:online]"

## async PAPI
don't need to configure anything, just use "[papi:name]".

ex.`papi:cmi_user_name`

## built-in PAPI
if you can, this is the most recommended method.

ex. [health] [mmocore-exp] ...

```
[default]
health
food
armor
air
exp
hotbar_slot
has_permission:name
potion_effect_duration:name
health_percentage

[MMOCore]
mmocore_mana
mmocore_max_mana
mmocore_mana_percentage
mmocore_stamina
mmocore_max_stamina
mmocore_stamina_percentage
mmocore_stellium
mmocore_max_stellium
mmocore_stellium_percentage
mmocore_party_member_count
mmocore_guild_member_count
mmocore_experience
mmocore_level
mmocore_stat:name
mmocore_claims
mmocore_current_cooldown_slot:number
mmocore_current_cooldown_skill:name
mmocore_skill_bound_index:name
mmocore_skill_level:name
mmocore_class
mmocore_guild_id
mmocore_guild_name
mmocore_skill_name:name
mmocore_is_casting_mode
mmocore_bounded_skill:name
mmocore_bounded_slot:number
mmocore_required_mana_skill:name
mmocore_required_stamina_skill:name
mmocore_casting_slot:name

[skript]
[skript_variable:%{test::%uuid of hud player%}%]

[mythicmobs]
mythicmobs_aura_stack:name
mythicmobs_has_aura:name

[vault]
vault_money

[worldguard]
worldguard_in_region:name

[parties]
parties_member_exclude_mine:number

```
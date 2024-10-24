# how do use the PlaceholderAPI
there are PAPI that work sync and PAPI that work with async 1 tick locks.

this method can cause memory leaks depending on how the plugin providing the PAPI handles it.

typical example is javascript

## sync PAPI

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

## async PAPI
don't need to configure anything, just use "[papi:name]".

ex.`papi:cmi_user_name`

## built-in PAPI
if you can, this is the most recommended method.

- [Bukkit](https://github.com/toxicity188/BetterHud/wiki/placeholders%E2%80%90bukkit)
- [Fabric](https://github.com/toxicity188/BetterHud/wiki/placeholders%E2%80%90fabric)
- [Velocity](https://github.com/toxicity188/BetterHud/wiki/placeholders%E2%80%90velocity)

```
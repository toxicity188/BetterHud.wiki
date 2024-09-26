1. First you have to download from the [spigot page](https://www.spigotmc.org/resources/%E2%AD%90betterhud%E2%AD%90a-beautiful-hud-plugin-you-havent-seen-before%E2%9C%85auto-resource-pack-build%E2%9C%85.115559/) and put the .jar file in the `plugins/` folder. How simple!
![캡처](https://github.com/toxicity188/BetterHud/assets/114675706/2b93fb2b-5719-40c5-931d-d8cad8eec42b)  

2. Second, start your server and the config files will be generated automatically.
![캡처](https://github.com/toxicity188/BetterHud/assets/114675706/9eb3f338-4c2b-4b0d-b9fe-54d622b01896)  

3. You should **merge the build folder to your resource pack**.
If you have ItemsAdder installed, you can simply merge it by writing this in ItemsAdder's config.
``` yaml
# ItemsAdder config.yml
merge_other_plugins_resourcepacks_folders:
  - "BetterHud/build"

effects:
  hide-scoreboard-numbers: false
  hide-scoreboard-numbers-old-clients: false
  text-effects:
    enabled: false

custom-font:
  enabled: false
```

Else if you have Oraxen installed, you can simply merge it by changing these settings in **BetterHud's** config.
``` yaml
# BetterHud config.yml
build-folder-location: Oraxen/pack #'BetterHud/build' by default
clear-build-folder: false #true by default
```

4. You should already have the plugin ready to work properly.
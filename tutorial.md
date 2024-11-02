Before get started, can't help apply resourcepack,

but can help set them up if using itemsadder or oraxen.

[How-to-install](https://github.com/toxicity188/BetterHud/wiki/How-to-install)

and will use economy plugin with vault as an example, so install it if you can.

![](https://i.imgur.com/vlzKSXg.png)

If you applied the resourcepack successfully, you should see something like this.

Will be applying images, layouts, heads, and some features to it.

## 1. Applying fonts
First of all, will get a TTF font and apply it. 

1. put files with extensions like ttf and otf in the fonts folder.

![](https://i.imgur.com/C2NbdUf.png)

2. create a yml file in the texts folder
(You can name all the files you create however you want.)

![](https://i.imgur.com/r9TLnQR.png)

3. in “texts/example.yml”, enter the following
```
example_font:
  file: example.ttf
  scale: 16
```

For more information, see the following [Link](https://github.com/toxicity188/BetterHud/wiki/fonts)

## 2-1. Putting text on the screen
1. create yml file in the layouts folder.

2. enter the following

```
example_layout:
  texts:
    1:
      name: example_font
      pattern: "text"
      x: 0
      y: 0
```
When set font above, we set the font ID to 'example_font'

name is the font to use and the pattern is the content to put in it.

Similarly, the layout has an ID of 'example_layout'

cannot be viewed directly on the screen, so need to set up a hud or popup to output it.

3. Create yml file in the huds folder and enter the following
```
example_hud:
  layouts:
    1:
      name: example_layout
      x: 50
      y: 50
```
In the hud file, name refers to the layout ID to be output.

The coordinates simply mean that it is centered, for more information, read the feature wiki.

4. Add a line to config.yml and do “/hud reload”
```
default-hud:
- test_hud
- example_hud
```
This is the hud that will be displayed by default.

5. Then reapply the resource pack. If you are using itemsadder, enter “/iazip”

6. It looks great! To learn more about text layout, check out the [wiki](https://github.com/toxicity188/BetterHud/wiki/layouts#texts-layout)
![](https://i.imgur.com/Lfvv9eu.png)

## 2-2. To output the PlaceholderAPI
1. Return to the layout again and modify the pattern content.
vault_money
```
pattern: "[vault_money]"
```
This is a PAPI built into BetterHud and can be found at the following [link](https://github.com/toxicity188/BetterHud/wiki/placeholders) for more information

![](https://i.imgur.com/rujndFc.png)

2. Good, patterns can mix papi and plain text. Set it up like this
```
pattern: "[vault_money]$"
```

If you do “/hud reload”, it will look like this.
![](https://i.imgur.com/ytPwe2P.png)

3. Let's use the operations feature.
```
pattern: "[vault_money@t + 50]$"
```
![](https://i.imgur.com/oklfLid.png)

won't use it to display money, but will find plenty of uses for it. [[wiki]](https://github.com/toxicity188/BetterHud/wiki/operations)

## 3. Putting image on the screen
Let's start with an image that exists in the hud by default.

Just like did with the font, layout, and hud, we need to give the image an ID.

have omitted the image, but you can put it in your assets folder.

1. Create a yml file in the images folder and fill it with the following
```
example_image:
  type: single
  file: air_bar.png
```

2. Back in the layout, enter the following
```
example_layout:
  texts:
    1:
      name: example_font
      pattern: "[vault_money@t + 50]$"
      x: 0
      y: 0
  images:
    1:
      name: example_image
      x: 0
      y: -10
```
Can just do “/hud reload” for the x-coordinate, but will need to reapply the resourcepack for the y-coordinate.

3. Reapply the resourcepack after “/hud reload”

![](https://i.imgur.com/upwCcEy.png)

## 4. Putting head on the screen
If you've made it this far, you should have a basic idea of the structure of the HUD.

Yeah, that's just the way it is.

1. Create a yml file in your heads folder and enter the following

The pixel option indicates the size of the head pixels.
```
example_head:
  pixel: 4
```

2. Back in layout, enter the following
```example_layout:
  texts:
    1:
      name: example_font
      pattern: "[vault_money@t + 50]$"
      x: 0
      y: 0
  images:
    1:
      name: example_image
      x: 0
      y: -10
  heads:
    0:
      name: example_head
      x: 0
      y: 20

```

3. Reapply the resourcepack after “/hud reload”
![](https://i.imgur.com/LChdp7m.png)

## 5. Fixed positioning regardless of GUI proportions
![](https://i.imgur.com/03R9w5B.png)

If the coordinates in the hud have numbers other than 0, 50, or 100, the ratio is skewed.

For more information on why, see the following [wiki](https://github.com/toxicity188/BetterHud/wiki/huds#position-of-the-hud-changes-with-gui-scale)

will see why later, but for now, let's anchor the head to the top left.

1. Detach the head's layout and adjust its y-coordinate to 0.
```
example_layout:
  texts:
    1:
      name: example_font
      pattern: "[vault_money@t + 50]$"
      x: 0
      y: 0
  images:
    1:
      name: example_image
      x: 0
      y: -10
      
head_layout:
  heads:
    0:
      name: example_head
      x: 0
      y: 0
```

2. Navigate to your HUD file and enter the following
```
example_hud:
  layouts:
    1:
      name: example_layout
      x: 50
      y: 50

head_hud:
  layouts:
    1:
      name: head_layout
      x: 0
      y: 0
```

You've seen how to register defaults before, so register them

2. When we reapply the resource pack...
![](https://i.imgur.com/0xFDiH6.png)

Yes. It's very likely gone.

![](https://i.imgur.com/QF0VCf9.png)

But it's not really gone, it's just doing something off-screen.

3. Adjust the coordinates of the layout.
```
head_layout:
  heads:
    0:
      name: example_head
      x: 8
      y: 60
```

4. Reapply the resourcepack after “/hud reload”

![](https://i.imgur.com/s87YR08.png)

![](https://i.imgur.com/s3sazWO.png)

When the GUI proportions change, the position is the same.


## end
You should have a good idea of the structure of BetterHud.

Read the feature wiki and then try out the other features for yourself.
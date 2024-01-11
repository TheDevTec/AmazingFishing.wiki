> Menus?

All menus are fully editable. You can enable them, edit size, edit items and more... All menu files are in the `plugin/AmazingFishing/Fish` folder.
After executing the `/fish` command  `main` menu is opened. The main menu serves as a signpost. From here you can open all menus. Or players can use the`/fish open <menu>` command. *Sell menu has own command `/fish sell`.

# Configuration

> Please do not change the names of already existing files. Some files have attached special things and for example `index_fish.yml` will not work after changing the file name. 😄 

## Basics

### Enable
You can disable the menu. The menu won't be loaded and cannot be opened even by admins. 

##### In the file:
```yml
enabled: true # Or false
```

### Permission
If you add this player then need specific permission to be able to open the menu.

##### In the file:
```yml
permission: "amazingfishing.menu"
```

### Size
Size of the menu. Sizes: 53, 44, 35, 26, 17, 8.
<details>
<summary>All sizes</summary>

![obrazek](https://github.com/TheDevTec/AmazingFishing/assets/57571924/225a2254-bea3-4228-a6ac-433719a741a9)

</details>

##### In the file:
```yml
size: 53
```

### Title
Here you can edit the menu's title. You can use colors here.

##### In the file:
```yml
title: "&3&lFish items"
```

### Per Player
If there are placeholders for each player looks different (different values) then you need to enable this setting. This is reloading items for each player again when opening the menu. If items don't contain any placeholders, you can turn this off. 

##### In the file:
```yml
perPlayer: false
```

***

## Items

Items here have slightly different configurations than Fishing items. You can use [ItemMaker](https://github.com/TheDevTec/TheAPI/wiki/ItemMaker) to set the appearance of the item. But you also need to specify the item's position in the menu and some special settings.

> The difference between `item` and `button` is that buttons already have an action assigned.

##### In the file:
> This example is from the main.yml menu
```yml
items:
  <item>:
    position: 11
    displayName: "&bIndex of fish"
    type: PAPER
    lore:
    - "&fOpens menu where you can find a list of all fishes"
    - ""
    - "&7Click to open"
    # Special:
    opens: "index"
    sound: "BLOCK_BARREL_OPEN" # this is default sound :D
    permission: "amazingfishing.menu.index"
```

### Special

#### `opens`
Here you specify what menu this item should open when clicked. The file name is also the name of the menu (without the *.yml* part)

#### `sound`
Here you specify what sound this item should play to the player when clicked. 

#### `permission`
If the player needs special permission to be able to see this item in the menu.

> Some menus don't need any items. For example `index_fish` and `index_junk` do not need any items to work properly. In these menus, you can see a list of all enabled `FISH` and `JUNK` items.





***

## Buttons

Buttons are special items. These items already have been attached to some action. There are four buttons: `back`, `close`, `next` and `previous` button.

**All the buttons will be the same as from the `main.yml` menu unless they are specified separately (in each menu's .yml file).**

<details>
<summary>All in one</summary>

```yml
buttons:
  # Back button
  back:
    position: 45
    type: BARRIER
    displayName: "&cBack"
  # Close button
  close:
    # Yes 'back' and 'close' buttons are in the same position. The plugin will do the rest :D
    # and yes you can change that if you want to
    position: 45
    type: BARRIER
    displayName: "&4&lClose"
    sound: "BLOCK_BARREL_CLOSE"
  # Next page button
  next:
    position: 51
    displayName: "&aNext"
    type: "PLAYER_HEAD"
    head:
      type: "VALUES"
      owner: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmZmNTVmMWIzMmMzNDM1YWMxYWIzZTVlNTM1YzUwYjUyNzI4NWRhNzE2ZTU0ZmU3MDFjOWI1OTM1MmFmYzFjIn19fQ=="
  # Previous page button
  previous:
    position: 47
    displayName: "&cPrevious"
    type: "PLAYER_HEAD"
    head:
      type: "VALUES"
      owner: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjc2OGVkYzI4ODUzYzQyNDRkYmM2ZWViNjNiZDQ5ZWQ1NjhjYTIyYTg1MmEwYTU3OGIyZjJmOWZhYmU3MCJ9fX0="
```

</details>


### Back
It's not hard to know what this button is doing. It opens a previous menu if there is one.

##### In the file:
```yml
# This example is from the main.yml file
buttons:
  back:
    position: 45
    type: BARRIER
    displayName: "&cBack"
```

### Close
This button closes the menu.

##### In the file:
```yml
# This example is from the main.yml file
buttons:
  close:
    position: 45
    type: BARRIER
    displayName: "&4&lClose"
    sound: "BLOCK_BARREL_CLOSE"
```

### Next
This button opens the next page.

##### In the file:

```yml
# This example is from the main.yml file
buttons:
  next:
   position: 51
    displayName: "&aNext"
    type: "PLAYER_HEAD"
    head:
      type: "VALUES"
      owner: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmZmNTVmMWIzMmMzNDM1YWMxYWIzZTVlNTM1YzUwYjUyNzI4NWRhNzE2ZTU0ZmU3MDFjOWI1OTM1MmFmYzFjIn19fQ=="
```
### Previous

##### In the file:
```yml
# This example is from the main.yml file
buttons:
  previous:
    position: 47
    displayName: "&cPrevious"
    type: "PLAYER_HEAD"
    head:
      type: "VALUES"
      owner: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjc2OGVkYzI4ODUzYzQyNDRkYmM2ZWViNjNiZDQ5ZWQ1NjhjYTIyYTg1MmEwYTU3OGIyZjJmOWZhYmU3MCJ9fX0="
```


# Specialities

## Index menu

If you looked in the `index_fish.yml` file you may have noticed a special setting: `perFishType`. If you enable this, the plugin will create new 4 additional menus. All these menus will use `index_fish.yml` as a template. Menus will be created for each type of fish (`COD`, `PUFFERFISH`, `SALMON`, `TROPICAL_FISH`). So when a player opens this special menu dedicated to `COD` fish, then there will be only cod fish items.

#### New menus:
* index_cod
* index_salmon
* index_pufferfish
* index_tropical




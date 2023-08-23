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
Here you can edit the menu's title. You can use colours here.

##### In the file:
```yml
title: "&3&lFish items"
```

### Per Player
If there are placeholders that for each player looks different (different values) then you need to enable this setting. This is reloading items for each player again when opening the menu. If items don't contain any placeholders, you can turn this off. 

##### In the file:
```yml
perPlayer: false
```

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
Here you specify what menu this item should open when clicked. 

#### `sound`
Here you specify what sound this item should play to the player when clicked. 

#### `permission`
If the player needs special permission to be able to see this item in the menu.

> Some menus don't need any items. For example `index_fish` and `index_junk` do not need any items to work properly. In these menus, you can see a list of all enabled `FISH` and `JUNK` items.







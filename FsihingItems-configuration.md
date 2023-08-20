# FishingItem

> What is FIshingItem?

FishingItem is a catchable item. It can be a fish or some other item, it's up to you how you set up this plugin. **All FishingItems are located in `plugin/AmazingFishing/Fish` folder.** Each item has its own _.yml_ file.

# Configuration

There are two [types](https://github.com/TheDevTec/AmazingFishing/wiki/FsihingItems-configuration#type) of items. `FISH` and `JUNK` item. There are some differences between them. We will first explain the common settings here.
You can follow these steps:
* `FISH`
  * [Type](https://github.com/TheDevTec/AmazingFishing/wiki/FsihingItems-configuration#type)
* `JUNK`
  * [Type](https://github.com/TheDevTec/AmazingFishing/wiki/FsihingItems-configuration#type)

## Type

There are two item types. Fist one is `FISH` and the other one is `JUNK`. You can think of it as a `FISH` is regular fish item with weight and length. And `JUNK` is some random item from the water (like normal mc).

##### In the file:
```yml
type: "TYPE" # FISH or JUNK type
```

## Chance

This is a number, usually from 0 up to 100, that determines the chance of catching a fish. **The sum of all chances does NOT have to be up to 100!** The sum usually cahnges depending on the situation. You can enable some fish in some biomes and disable them in other one. The plugin itself recalculates the odds ratio so that the sum is 100 (you can then display the new chances).

##### In the file:
```yml
chance: 49.2
```

## Name

The displayed name of that item. You can use colors here.

##### In the file:
```yml
name: "&eSomeSickName"
```

## Item

This is the item the player receives when catching. All item configuration options can be found [here](https://github.com/TheDevTec/TheAPI/wiki/ItemMaker) but basically you need jsut this:
```yml
item:
  displayName: "&cItems name"
  type: "MATERIAL" # Type of an item
  lore:
  - "&7First lore line"
  - "&c&lSsecond line?!"
```
<details>
  <summary>Available placeholders</summary>

| %placeholder% | Description |
| --- | --- |
| fish_name | Name that is  |

</details>






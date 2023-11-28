
> What is FishingItem?

FishingItem is a catchable item. It can be a fish or some other item, it's up to you how you set up this plugin. **All FishingItems are located in the `plugin/AmazingFishing/Fish` folder.** Each item has its own _.yml_ file.

# Configuration

There are two [types](https://github.com/TheDevTec/AmazingFishing/wiki/FishingItem-configuration#type) of items. `FISH` and `JUNK` items. There are some differences between them. We will first explain the common settings here.
You can follow these steps:
* `FISH`
  * [Type](./FishingItem-configuration#type)
  * Specify a catch [chance](./FishingItem-configuration#chance)
  * Specify a unique item [name](./FishingItem-configuration#name)
  * Create a special catch [item](./FishingItem-configuration#item) that player's will obtain
  * You can set a [preview item](./FishingItem-configuration#preview-item) that will be only visible in Index menu. *(not necessary)*
  * You can specify in which [biomes](./FishingItem-configuration#biomes) this fish can be caught. *(not necessary)*
  * You can also set a [conditions](./FishingItem-configuration#conditions) for this fish. *(not necessary)*
  * [Messages and commands](./FishingItem-configuration#messages-and-commands). *(not necessary)*
  * Set for how much this item can be sold in [shop](./FishingItem-configuration#shop) section. *(not necessary)*
  * Edit how the plugin is calculating weight, money, points and other things in [calculator](./FishingItem-configuration#calculator) section. *(not necessary)*
  * Set limits for [weight and length](./FishingItem-configuration#weight--length). *(not necessary)*
  * Set special bonuses for [Tide's treasure](./FishingItem-configuration#tides-treasure). *(not necessary)*
  * [Eat](./FishingItem-configuration#eat) (*not implemented yet*). *(not necessary)*
* `JUNK`
  * [Type](https://github.com/TheDevTec/AmazingFishing/wiki/FishingItem-configuration#type)
  * Specify a catch [chance](./FishingItem-configuration#chance)
  * Specify a unique item [name](./FishingItem-configuration#name)
  * Create a special catch [item](./FishingItem-configuration#item) that player's will obtain
  * You can set a [preview item](./FishingItem-configuration#preview-item) that will be only visible in Index menu. *(not necessary)*
  * You can specify in which [biomes](./FishingItem-configuration#biomes) this junk can be caught. *(not necessary)*
  * You can also set a [conditions](./FishingItem-configuration#conditions) for this junk. *(not necessary)*
  * [Messages and commands](./FishingItem-configuration#messages-and-commands). *(not necessary)*
  * Set for how much this item can be sold in [shop](./FishingItem-configuration#shop) section. *(not necessary)*
  * Edit how the plugin is calculating money, points and other things in [calculator](./FishingItem-configuration#calculator) section. *(not necessary)*

## Type

There are two item types. The first one is `FISH` and the other one is `JUNK`. You can think of it as a `FISH` is a regular fish item with weight and length. And `JUNK` is some random item from the water (like normal mc).

##### In the file:
```yml
type: "TYPE" # FISH or JUNK type
```

## Chance

This is a number, usually from 0 up to 100, that determines the chance of catching a fish. **The sum of all chances does NOT have to be up to 100!** The sum usually changes depending on the situation. You can enable some fish in some biomes and disable them in other ones. The plugin itself recalculates the odds ratio so that the sum is 100 (you can then display the new chances).

##### In the file:
```yml
chance: 49.2
```

## Name

The displayed name of that item. You can use colours here.

##### In the file:
```yml
name: "&eSomeSickName"
```

## Item

This is the item the player receives when catching. All item configuration options can be found [here](https://github.com/TheDevTec/TheAPI/wiki/ItemMaker).But the main things are:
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

| `%placeholder%` | Description |
| --- | --- |
| `fish_name` | Name specified [here](https://github.com/TheDevTec/AmazingFishing/wiki/FsihingItems-configuration#name) |
| `fihs_type` | `FISH` or `JUNK` |
| `fish_permission` | Permission that the player needs to be able to catch this fish. Not always needed... |
| `fish_time` | TODO |
| `fish_weather` | TODO |
| `fish_cansell` | If this item can be sold. `true` or `false` |
| `fish_money` | How much base money will the player get for this fish. More later..... TODO |
| `fish_points` | TODO |
| `fish_xp` | TODO |
| `fish_isedible` | TODO |
| `fish_hunger` | TODO |
| `fish_chance` | Chance specified [here](https://github.com/TheDevTec/AmazingFishing/wiki/FsihingItems-configuration#chance) |
| `fish_chance_final` | Final chance. Recalculated by the plugin. |
| `fish_weight` | Final item's weight (just for `FISH` type) |
| `fish_weight_min` | Minimal item's weight (just for `FISH` type) |
| `fish_weight_max` | Maximal item's weight (just for `FISH` type) |
| `fish_length` | Final item's length (just for `FISH` type) |
| `fish_length_min` | Minimal item's length (just for `FISH` type) |
| `fish_length_max` | Maximal item's length (just for `FISH` type) |
| `player_name` | Fisher's name |
| `loc_biome` | Biome where this item was caught |
| `loc_x` | X coordinate where this item was caught |
| `loc_y` | Y coordinate where this item was caught |
| `loc_z` | Z coordinate where this item was caught |
| `loc_world` | World where this item was caught |

</details>

## Preview item

This is just a preview item. Players can see these in the _Atlas_ menu. Its mission is to inform the player about this item. What is the chance, of when it is caught and where can it be caught. All preview item configuration options can be found [here](https://github.com/TheDevTec/TheAPI/wiki/ItemMaker) but you need just this:

```yml
preview:
  displayName: "%fish_name%"
  type: "MATERIAL" # You can use a different type or you can delete this and the plugin will use the 'item' part type
  lore:
  - "&7First line"
```

**TODO PLACEHOLDERS** (but almost the same as `item` placeholders)

## Biomes

You can set an item to be only available in specific biomes. Or you can ban items from some biomes.

##### In the file:
```yml
# List of BIOMES where fish is located.
biomes:
- "MINECRAFT_BIOME"
# List of BIOMES where fish cannot be located.
blockedBiomes:
- "OTHER_MC_BIOME"
```

## Conditions

Conditions are time and weather conditions. For example, fish can be only caught when it's raining and is midnight. Or is just night...

### Time

> Minecraft day is 24000 ticks long. That's 20 real minutes. Source [mc wiki](https://minecraft.fandom.com/wiki/Daylight_cycle)

| `TIME` | Ticks |
| --- | --- |
| `ANY` | Any part of the Minecraft day |
| `DAY` | <0; 12000> |
| `NOON` | <5723; 6277> - Sun is at its peak in 6000 ticks (boundaries 6000 +- 277) |
| `SUNSET` | <12000; 13000> |
| `NIGHT` | <13000; 23000> |
| `SUNRISE` | <23000; 24000> |
| `MIDNIGHT` | <17843; 18157> - Moon is at its peak in 18000 ticks (boundaries 18000 +- 157) |

### Weather

| `WEATHER` | Description |
| --- | --- |
| `ANY` | Any weather |
| `SUN` |  |
| `RAIN` | When it's raining or there is a storm |
| `THUNDERSTORM` |  |
| `SNOW` | When there is rain there is also a part of the world where is snowing... unnecessary |

##### In the file:
```yml
conditions:
  # Time types: ANY | DAY | SUNSET | NIGHT | SUNRISE | NOON | MIDNIGHT
  time: ANY
  # Types:  ANY | SUN | SNOW | RAIN | THUNDERSTORM
  weather: ANY
```

## Messages and commands

These messages or commands will be used in a certain action. When a player catches an item, eats it or sells it.

##### In the file:
```yml
# List of messages that will be sent to the player when you: catch, eat or sell this fish
messages:
  catch: []
  eat: []
  sell: []
    
# List of commands that will be executed when you: catch, eat or sell this fish
commands:
  catch: [] # do not use /
  eat: []
  sell: []
```
> Instead of `[]` you need to write the message or command

Example:
```yml
messages:
  catch:
  - "You caught this item"
  - "CONGRATS!!"
commands:
  catch: "say Single command"
  eat:
  - "say First command"
  - "say OMG even more commands!"
```

## Shop

Here you can enable selling certain items. All `JUNK` items need to be enabled in the `.yml` file. `FISH` items are enabled by default.
_Points_ are special plugin currency. Players can use them to buy plugin-related stuff. You can disable this in `Config.yml`.

** This is not for how much a specific item can be sold! This is used in the calculator and the final value can be different**

##### In the file:
```yml
# Shop options
shop:
  sell: true # If this fish can be sold in a plugin shop. JUNK items are disabled by default.
  money: 5.5 # Base money that will be used when calculating money from selling this item
  points: 5.5
  xp: 10.5
```

## Calculator

The only purpose of this is to calculate weight, money, experience and points. You can edit equations for each item.

### Weight

Weight is calculated for each caught `FISH` item. Fishes length is generated randomly and from that plugin will calculate the weight. The default equation is using [Linear interpolation](https://en.wikipedia.org/wiki/Linear_interpolation) to ensure the final weight is between min and max bounds. **The plugin is not checking if the calculated weight is between bounds.**

##### In the file:
```yml
calculator:
  # For weight calculation I would suggest using 'Linear interpolation'
  # (yes you can edit this but we are not checking if the final weight is inside min and max bounds)
  # %fish_length% is generated length
  weight: "((%fish_weight_max% - %fish_weight_min%) / (%fish_length_max% - %fish_length_min%)) * %fish_length% + %fish_weight_min%"
  money: "(%weight% * %money%) * %bonus%"
  exps: "(%weight% * %experiences%) * %bonus%"
  points: "(%weight% * %points%) * %bonus%"
```
> `JUNK` items do not need a `weight` calculator 😼 

## Weight & length

These settings are for `FISH` items and `FISH` items only. **YOU NEED THEM.** This is what distinguishes `FISH` and `JUNK`. It's simple. `min` and `max` bounds. Length is generated randomly and weight is calculated.

##### In the file:
```yml
# Fish weight
weight:
  max: 45.5
  min: 5.5

# Fish length
length:
  max: 80.7
  min: 8.7
```

## Tides Treasure

Here you can specially set the bonus for the `FISH` when the fish is today's bonus fish. You do not need to set these. Global values are in the `Config.yml` file.
> You can find more about Tides Treasure [here](../wiki/Tides-Treasure)

##### In the file:
```yml
tidesTreasure:
  money: 1.2
  points: 1.2
  exps: 1.2
  exps_catch: 1.2
```

## Eat

Here you can set if the item is edible and how much hunger should the player get for eating this item.

```yml
#eat:
  edible: true
  # addhunger "value" adds hunger when you eat this item (just right-click:D)
  addhunger: 2
```
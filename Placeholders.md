> Our plugin is using [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) for global placeholders


# Player statistics

## Stats

```
%amazingfishing_stats_<action>%
%amazingfishing_<TYPE>_<action>%
%amazingfishing_stats_<TYPE>_<item's file>_<action>%
```

#### action
Represents what the player had to do with the item for the new action to count
* caught - Gets count of items that the player caught
* sold - Gets the count of items that the player sold
* ate - Gets the count of items that the player ate

#### Type
Only two types. `FISH` or `JUNK`. More about this on the [FishingItem configuration](https://github.com/TheDevTec/AmazingFishing/wiki/FishingItem-configuration#type) wiki page.

#### Item's file
The name of the items folder where its configuration is located. (without `.yml`)

### Example:
* `%amazingfishing_stats_caught%` - Gets the total number of caught items by the player.
* `%amazingfishing_stats_JUNK_caught%` - Gets the total number of JUNK items caught by the player.
* `%amazingfishing_stats_FISH_codExample_sold%` - Gets the total number of specific sold items by the player.

***

## Gained
How much money/exps/points player gained
`%amazingfishing_gained_<exps / money / points>%`
> If you want the number to be formatted you can use `_format` (or `_f`) at the end (`%amazingfishing_gained_points_f%`

***

## Records
Records are values representing the biggest caught fish.
`%amazingfishing_records_<fish file>_<WEIGHT | LENGTH>%`
> If you want the number to be formatted you can use `_format` (or `_f`) at the end (`%amazingfishing_records_codExample_length_f%`

#### Item's file
The name of the items folder where its configuration is located. (without `.yml`)

***
***




<details>
<summary>Version 3.5 and newer</summary>

Our plugin is adding some placeholders using PlaceholderAPI. _(AmazingFishing version 3.5 and newer)_

### Global placeholders:

    %amazingfishing_tournament_wins_top<position>%
    %amazingfishing_tournament_played_top<position>%
    %amazingfishing_caught_top<position>%

### Player stats:

    %amazingfishing_player_caught%
    %amazingfishing_player_tournaments_top<position: 1-4>%
    %amazingfishing_player_tournaments_played%

### Info about placeholders:

`%amazingfishing_tournament_wins_top<position>%` -> You can modify the format of the text in the config

`%amazingfishing_tournament_played_top1<position>%` -> You can modify the format of the text in the config

`%amazingfishing_caught_top1<position>%` -> You can modify the format of the text in the config

`%amazingfishing_player_caught%` -> Number of caught fish

`%amazingfishing_player_tournaments_top<position: 1-4>%` -> Number of placements in a tournament (at a specific position) 

`%amazingfishing_player_tournaments_played%` -> Number of played tournaments

</details>
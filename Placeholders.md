> Our plugin is using [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) for global placeholders


## Player statistics

### Stats

```
%amazingfishing_stats_<action>%
%amazingfishing_<FISH TYPE>_<action>%
%amazingfishing_stats_<FISH TYPE>_<fish file>_<action>%
```

#### action
Represents what the player had to do with the item for the new action to count
* caught - Gets count of items that player caught
* sold - Gets count of items that the player sold
* ate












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

`%amazingfishing_tournament_wins_top<position>%` -> You can modify format of the text in the config

`%amazingfishing_tournament_played_top1<position>%` -> You can modify format of the text in the config

`%amazingfishing_caught_top1<position>%` -> You can modify format of the text in the config

`%amazingfishing_player_caught%` -> Number of caught fish

`%amazingfishing_player_tournaments_top<position: 1-4>%` -> Number of placements in a tournament (at a certain position) 

`%amazingfishing_player_tournaments_played%` -> Number of played tournaments

</details>
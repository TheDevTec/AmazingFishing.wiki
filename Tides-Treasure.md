> Tides Treasure Configuration Guide

The "Tides Treasure" feature offers an exciting way to reward players during their fishing endeavours. With this feature, every day brings the chance of a unique catch that grants players a special bonus upon selling. As administrators, you have the power to tailor this experience to suit your server's gameplay. Here's how to configure the "Tides Treasure" feature:

## Enabling Tides Treasure

To activate the "Tides Treasure" feature, set the configuration option to `true`. Once enabled, players will have the opportunity to reel in bonus fish that come with valuable rewards.

## Choosing Repetition

Decide whether the same fish can appear as a bonus fish more than once in succession. Configure the `repetition` option to `true` if you wish to allow recurring bonus fish, or `false` to ensure that each day presents a new surprise.

## Handling Old Fish

Choose whether fish caught in previous days can still be counted as bonus fish. If configured to allow old fish, players may discover treasures from their past fishing escapades. Toggle this option based on your server's dynamics and economy.


### In the file:
```yml
# This example is from default Config.yml

# Tide's Treasure
# Tide's Treasure: Daily-changing catch mechanic with unique rewards, acknowledging player skill and uncovering ocean secrets.
# Basically player will get bonus points/money/xp for certain fish. And bonus fish is changing every day (real day)
tidesTreasure:
  enabled: true
  # If the bonus fish can be the same two days in a row (or more)
  repetition: true
  apply:
    # Bonus will be applied when the player is selling bonus fish
    whenSelling: true
    # Bonus will be applied when the player catches bonus fish
    whenCatching: false
    # If this setting is true, the player will get a bonus when selling fish that was not caught on the same day (real day)
    oldFish: true
  # These are globally applied values. You can edit the bonus for each fish.
  bonus:
    money: 1.2
    points: 1.2
    exps: 1.2
    exps_catch: 1.2
  # Do not change these, please. Just if you really want to change the current bonus fish... :D
  data:
    fish: ""
    date: "2023-08-01"
```









---
description: >-
  Meteo mining job - drill shared rocks with a drill minigame, 4 ore types,
  overheating drill, 5 levels, mining perks and a smelter that turns ore into
  bars, designed exclusively for the Meteo V2 package.
---

# Meteo Mining Job

This is a guide about testing the Meteo V2 mining job script designed exclusively for the Meteo V2 package. Grab a drill, walk up to a rock and drill out the ore spots. Every bore cracks the rock a bit more until it breaks apart. 4 ore types, a drill that overheats and wears down, 5 levels with sell and drill speed bonuses, a Mining perk line, achievements tracked in the phone Labor app and a smelter that turns your ore into bars.

{% hint style="info" %}
Get access to our exclusive video testing guide on Discord to see all of this in action.
{% endhint %}

{% hint style="success" %}
Try it yourself for free on our showcase server. [See here to get access](../../how-to/how-to-access-showcase-server.md).
{% endhint %}

***

## Before You Start

* Access to the meteo showcase server
* Know how to [spawn items](../../how-to/how-to-spawn-items.md)
* Familiar with [getting started](../../getting-started.md) basics
* Have your [phone](../meteo-phone/) ready to see your mining level, awards and history in the Labor app

***

## Testing Mining Job

{% stepper %}
{% step %}
**No clock in needed**

mining is not a dispatch job - there is no clocking in. open the Labor app on your phone and you will see mining listed with your level and progress. just get a drill and go mine anytime
{% endstep %}

{% step %}
**Go to a mine**

there are 2 mines on the map, look for the pickaxe icon:

* **Davis Quartz** - `/tp 2960.9, 2754.1, 43.7`
* **R 68** - `/tp -59.99, 3098.49, 26.72`
{% endstep %}

{% step %}
**Get a drill**

talk to the mine foreman and pick "buy supplies". buy a `drill` for $1500. its the same drill used for heists, so its not cheap
{% endstep %}

{% step %}
**Drill a rock**

walk up to a rock, target it and pick "drill rock". you drill the side you walked up to. every rock has ore spots on the front and the back, shown as small dots in the ore colour. aim at a spot and hold LMB to drill it, RMB to stop. only one player can drill a rock at a time
{% endstep %}

{% step %}
**Watch the heat**

the drill gauge on the right shows how deep you are and how hot the drill is. drill for too long and it overheats - let go and wait for it to cool down before you keep going
{% endstep %}

{% step %}
**Break the rock**

every spot you drill gives you 1 ore. the first 3 bores crack the rock and the 4th breaks it apart, which also drops 1-2 stone. if a side runs out of ore you get "No ore left on this side, try the other side". a mined out rock comes back after 10 minutes
{% endstep %}

{% step %}
**Sell your ore**

go back to the foreman and pick "sell all ore". you get cash for every ore and stone in your inventory with a sale breakdown. your level bonus and perk bonus are added on top
{% endstep %}
{% endstepper %}

***

## Ore Types

every rock spawns with one ore type. rarer ore is worth more.

| Ore      | Item                 | Spawn chance | Sells for | XP per spot |
| -------- | -------------------- | ------------ | --------- | ----------- |
| Iron     | `meteo_ore_iron`     | 50%          | $6-9      | 4-8         |
| Copper   | `meteo_ore_copper`   | 30%          | $10-14    | 6-10        |
| Gold     | `meteo_ore_gold`     | 15%          | $25-35    | 12-18       |
| Amethyst | `meteo_ore_amethyst` | 5%           | $60-80    | 25-40       |
| Stone    | `meteo_stone`        | every rock   | $2-4      | -           |

***

## Drill Condition

your drill loses 0.2% condition every spot you drill and breaks at 0 (about 125 rocks). you will get "Your drill broke!" and need to buy a new one from the foreman

***

## Smelter

next to the Davis Quartz foreman there is a smelter (`/tp 2957.12, 2753.15, 43.71`). it uses [crafting tables](../meteo-craftingtables/), so put your ore in **Materials** and craft:

* **Iron** - 1 iron ore (crafting level 1)
* **Copper** - 1 copper ore (crafting level 1)
* **Steel** - 2 iron ore + 1 stone (crafting level 2)
* **Gold Bar** - 40 gold ore (crafting level 5)

iron, copper and steel are crafting materials for the other benches, so mining is a good way to get them

***

## Levels And Perks

* level 1 (rookie miner): base earnings
* level 2 (rock breaker): +5% sell price, +5% drill speed (200 xp)
* level 3 (skilled miner): +10% sell price, +10% drill speed (600 xp)
* level 4 (expert prospector): +15% sell price, +15% drill speed (1500 xp)
* level 5 (master miner): +20% sell price, +20% drill speed (3500 xp)
* level up by drilling ore. every rock also gives xp on the **Mining** line in [meteo-perks](../meteo-perks/), and every sale gives Labor reputation

**Mining perk line:**

* **Steady Hands** (level 1) - your drill heats up slower
* **Prospector** (level 4) - chance of an extra ore from each spot
* **Tough Bits** (level 7) - your drill wears down slower
* **Motherlode** (level 10) - ore sells for more

***

## Achievements

check your progress and collect rewards in the Awards tab of the Labor app on your phone.

* first rock - mine out your first rock ($50)
* rock breaker - mine out 50 rocks ($200)
* quarry regular - mine out 250 rocks ($750)
* mountain mover - mine out 500 rocks ($2000)
* legendary miner - mine out 1000 rocks ($5000)
* struck gold - mine your first gold ore ($300)
* hidden gem - mine your first amethyst ($1000)
* big earner - earn $10,000 from mining ($1500)
* master miner - reach the highest mining level ($3000)

***

## Testing The Creator

Admins can build mines in-game. Open the admin menu with **F9** and go to **Script Settings** > **Creator** > **Mining Job**.

{% stepper %}
{% step %}
**The mine** - give it a name, place the rocks and set how many minutes a mined out rock takes to come back
{% endstep %}

{% step %}
**The foreman** - pick the ped, place where they stand, their idle animation and how close players have to be to buy or sell
{% endstep %}

{% step %}
**Map marker** - the marker name, icon, colour and size
{% endstep %}

{% step %}
Save. It applies straight away, no restart needed
{% endstep %}
{% endstepper %}

***

## Good to Know

{% hint style="success" %}
mining is a non-dispatch, solo job - no clocking in and no groups. the foreman sells the drill and buys your ore, and you have to be close to him to buy or sell. levels, awards and your sale history show up in the Labor app on your phone.

Drill price and wear, ore items, spawn chances, prices and xp, stone per rock, perk xp, reputation and achievement rewards are all editable in-game from **Script Settings** in the admin menu ([meteo-manage](../meteo-manage/)) - no code editing needed, and your changes survive script updates. Add or edit mines in-game with the Mining Job creator.
{% endhint %}

**Connected scripts:**

{% content-ref url="../meteo-phone/" %}
[meteo-phone](../meteo-phone/)
{% endcontent-ref %}

{% content-ref url="../meteo-craftingtables/" %}
[meteo-craftingtables](../meteo-craftingtables/)
{% endcontent-ref %}

{% content-ref url="../meteo-perks/" %}
[meteo-perks](../meteo-perks/)
{% endcontent-ref %}

{% content-ref url="../meteo-manage/" %}
[meteo-manage](../meteo-manage/)
{% endcontent-ref %}

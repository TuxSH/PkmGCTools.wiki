# A guide on how to make legal Colosseum/XD Pokémon

## Introduction
The following guide aims to explain how to make "legal" Pokémon (i.e Pokémon that could have actually been caught while playing), or how to check the legality of a Pokémon, **which is exactly the same**.

As the title reads, this guide only applies to Pokémon that can either be obtained in Colosseum (Bonus Disc included) or in XD.

You will need:
* PkmGCSaveEditor
* [xdseed](http://www.geocities.jp/ginzaru_xd/tool/xdcheck_v201.zip). This japanese piece of software, supports both Colosseum and XD

## "Basic" verifications
Check the following fields:
* "Fateful encounter": it must be set for **all Pokémon caught in XD**, and **all events** (including Ho-oh)
* The encounter location. It's a bit tricky, since there is different indices for each room of a map. It is thus better to copy this field from an existing Pokémon; you can read [this Project-Pokémon post](http://projectpokemon.org/forums/showthread.php?47514-Colosseum-XD-Pok%E9mon-Legality-Guide&p=209210#post209210) as well
* The encounter level
* The Pokéball used for this Pokémon
* The version info
* The OT
* Everything else, except the PID, the Ability and the IVs 

## The heart of the matter: generating PID/Ability/IVs

Starting from here, we will be using xdseed.

### Selecting the desired traits

![IVs](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/ivs.PNG)

From here you can select your desired IVs (in the conventional HP/Att/Def/SpA/SpD/Spe order). The more restrictive you are, the faster the search will be. 
I recommend you set *at least* two IVs exactly (by reducing the concerned search intervals to one element each). 

The radio button enables you to input stats instead of IVs, for a given Pokémon species and level. Not so useful for us ...

![Characteristics](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/characteristics.PNG)

By defaut, this fields are set to 指定なし ("Doesn't matter").

In order:
* The Pokémon's Nature (you can select multiple Natures to search for using the button at the right). Depends on the PID
* The Ability, if it exists, the Pokémon will get if it evolves in Gen. IV or V. Depends on the PID
* Its actual Ability. In both Colosseum and XD, you have 50% chance to get either Ability (if the Pokémon has 2):
	* One example: if I have a Colosseum/XD Togepi or Togetic that has Serenity (2nd) as its Ability but whose Gen. IV/V Ability is considered as being Hustle (1st), or the other way round, then it will change Abilities upon evolving on Gen. IV/V.
* Its gender. Depends on the PID
* Its Hidden Power. Depends on the IVs

What is about the Pokémon's TID/SID (which are used to determine its shininess) will be discussed below. 

### Selecting the search method
#### For all event Pokémon, XD Shadow Pokémon, and Duking's Plusle
For these Pokémon, select the radio button entitled "ダークポケモン（XD）".
(N.B.: I have a doubt concerning the validity of the results for event Vaporeon and event Jolteon)

![XD Shadow Pokémon](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/xd_shadow.PNG)

Check the button if your Pokémon is Hordel's Togepi, and ignore the rest.

![TID/SID (XD)](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/tid_sid_xd.PNG)

Since these Pokémon **can't** be shiny, you need to check the button then input your *own* TID/SID in order to have correct results.

#### For Umbreon/Espeon 
Select the radio button entitled "ダークポケモン（コロシアム）" **and *check
 the radio button**. You can ignore the rest. These Pokémon **CANNOT** be shiny.

![Colosseum Shadow Pokémon](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/colo_shadow.PNG)

The player's ID and these Pokémon depend from one another. **Once you know your IDs or the PID of either Pokémon, download and run [this script](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/colosseum_starters_legit_checker.py)**.

## For Colosseum Shadow Pokémon
Select the radio button entitled "ダークポケモン（コロシアム）" as well, **and uncheck the radio button**. You can ignore the rest.

![Colosseum Shadow Pokémon](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/colo_shadow.PNG)

Check the button if your Pokémon is either Umbreon or Espeon, and ignore the rest.

![TID/SID (Colosseum)](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/tid_sid_colo.PNG)

These Pokémon **can** be shiny. Shadow Pokémon have a singularity in Colosseum: they change IDs, thus shininess, upon caputre.

If you want to search for shiny-for-good Pokémon, check the button and input your *own* TID/SID.

#### For PokéSpots Pokémon
Select the radio button entitled "ポケスポット"
These Pokémon **can** be shiny. However, their PIDs are generated when you receive the notification, and thus are totally independant from their IVs and Abilities.

#### For Eevee/Duking's traded Pokémon (in XD)/Johto starters
Select the radio button entitled "その他"
These Pokémon **can** be shiny. You can search for shiny Pokémon just like Colosseum Shadow Pokémon.

### Lauching the search and reading its results
![Search bar](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/search_bar.PNG)

From left to right:
* Lauch the search
* Stop the search
* Reset all fields

Once the search has finished, the results look like:

![Results](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/results.png)

It is then necessary and sufficient that you copy (or check) the following fields:
* The PID (in red), except for PokéSpot Pokémon (see above)
* The Ability (in green)
* The IVs (in blue)

Additionnaly, if your Pokémon is either Umbreon or Espeon, take note of its OT's IDs (using [this script](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/colosseum_starters_legit_checker.py)).

## An example
Check that there is at most one Modest 31/x/31/31/31/31 Hordel's Togepi with Serenity as its Ability. Its PID is A2DDE512.

You can then notice, that if you make this Pokémon evolve on Gen. IV or V, it will change Abilities.

## Useful links
* [List of Shadow Pokémon in Colosseum and XD](http://bulbapedia.bulbagarden.net/wiki/List_of_Shadow_Pok%C3%A9mon)
* [List of locations in Colosseum and XD](http://bulbapedia.bulbagarden.net/wiki/List_of_locations_by_index_number_(GCN))
* [Nature translation table](http://bulbapedia.bulbagarden.net/wiki/Nature#Specific_Natures)
* [RNG abuse guide for XD](http://tellu.wpblog.jp/pokemon-xd-god-rng-guide/)
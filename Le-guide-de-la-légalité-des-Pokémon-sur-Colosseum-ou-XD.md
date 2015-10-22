# Le guide de la légalité des Pokémon sur Colosseum/XD

## Introduction
Ce guide vise à montrer comment créer des Pokémon « légaux » (c'est-à-dire qui auraient très bien pu être obtenus en jouant), ou, **ce qui revient exactement au même**, à vérifier la légalité d'un Pokémon.

Comme le titre l'indique, ce guide ne s'applique qu'au Pokémon pouvant être obtenus sur Colosseum (Disque Bonus inclus) ou XD.

Vous aurez besoin de :
* PkmGCSaveEditor, mon éditeur de sauvegarde.
* [xdseed](http://www.geocities.jp/ginzaru_xd/tool/xdcheck_v201.zip). Ce logiciel japonais prend d'ailleurs en charge aussi bien Colosseum que XD.

## Les vérifications « de base »
Vérifiez les choses suivantes :
* La case « rencontre fatidique». 
	* Cette case doit être cochée pour **tous les Pokémon obtenus sur XD**. 
	* Elle doit également l'être pour les évenènements (dont le Ho-oh du Mont Bataille).
* Le lieu de rencontre. C'est assez délicat, puis qu’à chaque pièce d'une map est associé un index de lieu différent. Le plus simple est de se baser sur un Pokémon déjà existant. Vous pouvez sinon lire [ce post de Project-Pokémon](http://projectpokemon.org/forums/showthread.php?47514-Colosseum-XD-Pok%E9mon-Legality-Guide&p=209210#post209210). 
* Le niveau de rencontre.
* La ball utilisée.
* Les informations de version.
* Le DO.
* Les EVs, le moveset, l'espèce (après tout, peu de Pokémon sont obtensibles sur Colosseum/XD), les rubans, etc...

## Le vif du sujet : la génération du PID, du Talent, et des IVs
Donc aussi de la Nature, du sexe du Pokémon, de son potentiel caractère shiny (dépendants du PID), et de sa Puissance Cachée (dépendant des IVs).

Nous allons utilser le logiciel xdseed.

### Sélection des caractéristiques recherchées

![IVs](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/ivs.PNG)

Cette section correspond au critère de recherche des IVs, dans l'ordre conventionnel (PV, Attaque, Défense, Attaque Spéciale, Défense Spéciale, Vitesse). Plus vous serez restrictif, plus la recherche sera rapide, c'est pourquoi je vous recommande de fixer *au moins* deux IVs.
Pour cela, il suffit de réduire les intervalle de recherche des IVs concernés à un élement chacun.

Le bouton radio permet d'entrer des stats à la place, connaissant l'espèce et le niveau. Le bouton à cocher permet d'afficher le nom des Talents. Vu que nous ne comprenons pas le Japonais, ce n'est pas très utile.

![Caractéristiques](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/characteristics.PNG)

La valeur par défaut de chacun de ces champs est 指定なし (« peu importe »)

Dans l'ordre :
* La ou les Nature(s) (le bouton permet d'en sélectionner plusieurs). Dépend du PID
* Le Talent, s'il existe, qu'obtiendrait le Pokémon en cas d'évolution sur 4G ou 5G. Dépend du PID.
* Le Talent. Sur Pokémon Colosseum et XD, il y a une chance sur deux d'obtenir le second Talent, s'il y en a un.
	* **Si le Talent en cas d'évolution la 4G/5G et le Talent n'ont pas les mêmes « positions », le Pokémon changera de Talent en évoluant sur 4G ou sur 5G (mais pas sur 6G)** : 
		* Par exemple si j'ai un Togepi or Togetic sur Colosseum ou XD ayant Sérénité (2e), mais dont le Talent 4G/5G est considéré comme étant Agitation (1e), après évolution sur 4G ou 5G, le Togekiss aura Agitation. L'inverse est vrai également.
* Le sexe du Pokémon. Dépend du PID.
* Sa Puissance Cachée Dépend des IVs.

Ce qui concerne les TID/SID (jouant un rôle dans le potentiel caractère shiny du Pokémon) sera détaillé ci-après. 

### Sélection de la méthode de recherche
#### Pour tous les Pokémon évenementiels ainsi que les Pokémon obscurs de XD, et le Posipi de Duking
Pour ces Pokémon-là, sélectionnez le bouton radio « ダークポケモン（XD） ».
(Note : j'ai un doute sur la validité des résultats pour les Aquali et Voltali évènementiels)

![Pokémon obscurs sur XD](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/xd_shadow.PNG)

Cochez la case si le Pokémon concerné est le Togepi obscur donné dans Pokémon XD.
Vous pouvez ignorer le reste de cette colonne.

![TID/SID (XD)](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/tid_sid_xd.PNG)

Ces Pokémon **ne peuvent pas** être shiny et pour avoir des résultats pertinents il **faut** cocher la case en fin de deuxième colonne, puis, juste au dessus, entrer *votre* TID et *votre* SID. Cela aura pour effet de supprimer les frames menant à un Pokémon shiny, comme cela doit être le cas.

#### Pour Noctali/Mentali
Sélectionnez le bouton radio « ダークポケモン（コロシアム） » **et cochez la case**.
Vous pouvez ignorer le reste de la colonne. Ces Pokémon **NE PEUVENT PAS** être shiny.

![Pokémon obscurs sur Colosseum](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/colo_shadow.PNG)

L'ID du joueur, ainsi que les caractéristiques respectives de Noctali et de Mentali sont liées. **Une fois que vous connaîtrez le PID d'au moins un des deux Pokémon, téléchargez et exécutez [ce script](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/colosseum_starters_legit_checker.py)**.    

#### Pour les Pokémon obscurs de Colosseum

![Pokémon obscurs sur Colosseum](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/colo_shadow.PNG)

Sélectionnez également le bouton radio « ダークポケモン（コロシアム） » **et ne cochez pas la case**.
Vous pouvez ignorer le reste de la colonne.

![TID/SID (Colosseum)](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/tid_sid_colo.PNG)

Ces Pokémon **peuvent** être shiny.
Pour les Pokémon obscurs sous Colosseum, il y a toutefois une particularité : après avoir été capturés, ces Pokémon changent de DO et leur caractère shiny peut alors changer.

Si vous voulez n'obtenir que des résultats correspondant à des Pokémon définitivement shiny, vous pouvez cocher la case en fin de deuxième colonne, puis, juste au dessus, entrer *votre* TID et *votre* SID.

#### Pour les Pokémon des Poké-Places
Sélectionnez le bouton radio « ポケスポット ».
Ces Pokémon **peuvent** être shiny, et ont une particularité : leur PID est généré dès que vous êtes notifié de la venue du Pokémon. Le PID est ainsi indépendant du reste.

#### Pour Evoli/les Pokémon échangés de Duking (XD)/les starters de Johto
Sélectionnez le bouton radio « その他 ».
Ces Pokémon **peuvent** être shiny. Pour avoir des résultats correspandant uniquement à des Pokémon shiny, faites comme avec Mentali/Noctali et les Pokémon obscurs de Colosseum. 

### Lancement de la recherche et lecture des résultats
![Barre de recherche](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/search_bar.PNG)

De gauche à droite : 
* Lancer la recherche
* Arrêter la recherche
* Remettre à zéro les champs.

Une fois la recherche terminée, s'il y a des résultats, ils se présentent de la forme suivante : 

![Résultats](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/results.png)

Il faut et il suffit alors de recopier (ou vérifier) les données suivantes : 
* Le PID (encadré en rouge), excepté pour les Pokémon des Poké-Places où tout PID convient (cf. supra)
* Le Talent (encadré en vert)
* Les IVs (encadrés en bleu)

De plus, si votre Pokémon est soit Noctali, soit Mentali, notez son TID et son SID (en utilisant [ce script](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/colosseum_starters_legit_checker.py)).

## Exemple
Vérifiez qu'il y a au plus un résultat donnant, sur XD, un Togepi Modeste avec Sérénité et des IVs de la forme : 31/[0 à 31]/31/31/31/31, le PID de ce résultat valant A2DDE512.

Vous pourrez remarquer, en lisant la 4e colonne, que si ce Togepi évolue sur 4G ou 5G, son Talent deviendra Agitation.

## Liens utiles
* [Liste des Pokémon obscurs Colosseum et XD](http://bulbapedia.bulbagarden.net/wiki/List_of_Shadow_Pok%C3%A9mon)
* [Liste des lieux de Colosseum et de XD](http://bulbapedia.bulbagarden.net/wiki/List_of_locations_by_index_number_(GCN))
* [Tableau de traduction des natures](http://bulbapedia.bulbagarden.net/wiki/Nature#Specific_Natures)
* [Guide de manipulation de RNG sur XD](http://tellu.wpblog.jp/pokemon-xd-god-rng-guide/)
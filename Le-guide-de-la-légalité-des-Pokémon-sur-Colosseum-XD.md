# Le guide de la légalité des Pokémon sur Colosseum/XD

**Ce document n'est pas terminé.**

## Introduction
Ce guide vise à montrer comment créer des Pokémon « légaux » (c'est-à-dire qui auraient très bien pu être obtenus en jouant), ou, **ce qui revient exactement au même**, à vérifier la légalité d'un Pokémon.

Comme le titre l'indique, ce guide ne s'applique qu'au Pokémon pouvant être obtenus sur Colosseum ou XD.

Vous aurez besoin de :
* PkmGCSaveEditor, mon éditeur de sauvegarde.
* xdseed. Ce logiciel japonais, téléchargeable [ici](http://www.geocities.jp/ginzaru_xd/tool/xdcheck_v201.zip), prend d'ailleurs en charge aussi bien Colosseum que XD.

## Les vérifications « de base »
Vérifiez les choses suivantes :
* La case « rencontre fatidique». 
	* Cette case doit être cochée pour **tous les Pokémon obtenus sur XD**. 
	* Elle doit également l'être pour les évenènements (Ho-oh, Celebi (JAP), Pikachu (JAP), Jirachi (US)).
* Le lieu de rencontre. Voir ce tableau, mais cela dit, mieux vaut partir d'un Pokémon existant.
* Le niveau de rencontre (cf. ce tableau pour les Pokémon obscurs).
* La ball utilisée.
* Les informations de version. Notez que les Pokémon évenementiels transférés sur la GBA du disque bonus n'ont pas lieu de se trouver dans une sauvegarde de Colosseum/XD.
* Le sexe du DO. Vous savez quoi mettre ... :wink:
* Les EVs, le moveset, l'espèce (après tout, peu de Pokémon sont obtensibles sur Colosseum/XD), les rubans, etc...

## Le vif du sujet, la génération du PID, du talent, et des IVs
Donc aussi de la nature, du sexe du Pokémon, de son potentiel caractère shiny (dépendants du PID), et de sa Puissance Cachée (dépendant des IVs).

Nous allons utilser le logiciel xdseed.

### Sélection des caractéristiques recherchées

![IVs](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/ivs.PNG)

Cette section correspond au critère de recherche des IVs, dans l'ordre conventionnel (PV, Attaque, Défense, Attaque Spéciale, Défense Spéciale, Vitesse). Plus vous serez restrictif, plus la recherche sera rapide, c'est pourquoi je vous recommande de fixer *au moins* deux IVs.

![Caractéristiques](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/characteristics.PNG)

La valeur par défaut de chacun de ces champs est 指定なし (« peu importe »)

Le bouton radio permet d'entrer des stats à la place, connaissant l'espèce et le niveau. Le bouton à cocher permet d'afficher le nom des talents. Vu que nous ne comprenons pas le Japonais, ce n'est pas très utile.


**Dans l'ordre** :
* La ou les nature(s) (le bouton permet d'en sélectionner plusieurs). Dépend du PID
* Le talent, s'il existe, qu'obtiendrait le Pokémon en cas d'évolution sur 4G ou 5G. Dépend du PID.
* Le talent. Sur Pokémon Colosseum et XD, il y a une chance sur deux d'obtenir le second talent, s'il y en a un.
	* **Si le talent pour la 4e génération et le talent pour la 3e génération n'ont pas les mêmes « positions », le Pokémon changera de talent en évoluant sur 4G ou sur 5G (mais pas sur 6G)** : 
		* Par exemple si j'ai un Togetic sur 3G ayant Sérénité (2e), mais dont le talent 4G/5G est considéré comme étant Agitation (1e), après évolution sur 4G ou 5G, le Togekiss aura Agitation. L'inverse est vrai également.
* Le sexe du Pokémon. Dépend du PID.
* La Puissance Cachée Dépend des IVs

Ce qui concerne les TID/SID (le potentiel caractère shiny du Pokémon) sera détaillé ci-après. 

### Sélection de la méthode de recherche
#### Pour tous les Pokémon offerts ou évenementiels ainsi que les Pokémon obscurs de XD
Pour ces Pokémon là, sélectionnez le bouton radio « ダークポケモン（XD） ».

(Note : j'ai un doute sur la validité des résultats pour le Pikachu du Disque Bonus)

![Pokémon obscurs sur XD](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/xd_shadow.PNG)

Cochez la case si le Pokémon concerné est le Togepi obscur donné dans Pokémon XD.
Vous pouvez ignorer le reste de cette colonne.

![TID/SID (XD)](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/tid_sid_xd.PNG)

Ces Pokémon **ne peuvent pas** être shiny et pour avoir des résultats pertinents il **faut** cocher la case en fin de deuxième colonne, puis, juste au dessus, entrer *votre* TID et *votre* SID. Cela aura pour effet de supprimer les frames menant à un Pokémon shiny, comme cela doit être le cas.

#### Pour Mentali, Noctali, et les Pokémon obscurs de Colosseum
Sélectionnez le bouton radio « ダークポケモン（コロシアム） » pour ces Pokémon-là.

![Pokémon obscurs sur Colosseum](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/colo_shadow.PNG)

Si le Pokémon concerné est Mentali ou Noctali, cochez la case.
Vous pouvez ignorer le reste de la colonne.

Ces Pokémon **peuvent** être shiny.
Pour les Pokémon obscurs sous Colosseum, il y a toutefois une particularité : après avoir été capturés, ces Pokémon changent de DO et leur caractère shiny peut alors changer.

![TID/SID (Colosseum)](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/tid_sid_colo.PNG)

Si vous voulez n'obtenir que des résultats correspondant à des Pokémon définitivement shiny, vous pouvez cocher la case en fin de deuxième colonne, puis, juste au dessus, entrer *votre* TID et *votre* SID.

#### Pour les Pokémon des Poké-Places
Sélectionnez le bouton radio « ポケスポット ».
Ces Pokémon **peuvent** être shiny, et ont une particularité : leur PID est généré dès que vous êtes notifié de la venue du Pokémon. Le PID est ainsi indépendant du reste.

#### Pour Evoli
Sélectionnez le bouton radio « その他 ».
Evoli **peut** être shiny. Pour avoir des résultats correspandant uniquement à des Evoli shiny, faites comme avec Mentali/Noctali et les Pokémon obscurs de Colosseum. 

### Lancement de la recherche et lecture des résultats

![Barre de recherche](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/search_bar.PNG)

De gauche à droite : 
* Lancer la recherche
* Arrêter la recherche
* Remettre à zéro les champs.

Une fois la recherche terminée, s'il y a des résultats, ils se présentent de la forme suivante : 

![Résultats](https://raw.githubusercontent.com/wiki/TuxSH/PkmGCTools/results.png)

Il faut et il suffit alors de recopier les données suivantes : 
* Le PID (encadré en rouge), excepté pour les Pokémon des Poké-Places où tout PID convient (cf. supra)
* Le talent (encadré en vert)
* Les IVs (encadrés en bleu)
# Origine
**Afternights : Prelude** est le nom d'une map mini-jeu Minecraft Vanilla actuellement en développement.

Créé par [SonntagL](https://github.com/SonntagL) en 2023, le projet est le succésseur du maintenant abandonné **Afternights** (2019) qui était une map mini-jeux Moddée inspirée du jeu [Dead By Daylight](https://deadbydaylight.com/) et de la série [Five Nights at Freddy's](https://fr.wikipedia.org/wiki/Five_Nights_at_Freddy%27s) et qui offrait aux joueurs un système de jeu asymétrique dans lequel un Gardien se devait de survivre 10 minutes enfermé dans le même bâtiment que des animatroniques tueurs d'un nombre maximal de 3.

La map offrais au Gardien de Nuit un système de surveillance et des outils de protection limités sous forme de portes de sécurité, lampe-torche, et autre systèmes lui servants à empêcher les Animatroniques de l'approcher, ou bien, alternativement, il pouvais courir.<br>
Les Animatroniques quand à elles avaient accès à de nombreuses capacités uniques à elles pour atteindre le Gardien.

Bien évidemment, ce système était plein de problèmes :<br>
* balancement des personnages inexistant qui rendait le Garde extrêmement puissant en 1 contre 1, et totalement sans défense si un deuxième ennemi était présent
* une map bien trop grande, et un système de ventilation bien trop complexe
* la nécéssité d'installer une dizaine de mods afin de pouvoir y jouer
* le manque de clarté dans le fonctionnement du jeu et des capacités des personnages

# Afternights : Prelude
C'est pourquoi le projet original a été abandonné, à la faveur d'un remake qui adresserais de nombreux problèmes.<br>
**Afternights : Prelude** tient à maintenir le même style de jeu, mais avec des changements notables : 
* La composition des équipes à changé pour accommoder jusqu'à 2 Humains et 4 Animatroniques
* Une nouvelle map à été créée, avec très peu de systèmes de sécurité, avec à la place des capacités uniques pour les humains
* durée d'une partie réduite à 8min
* Les Animatroniques ne travaillent plus en équipe, mais sont également les unes contre les autres, et seul celui à asséner le coup final à un Humain gagnera des points

Mais ce qui restera sûrement le plus grand changement, est que les Humains ont maintenant 2 vies chacun, ce qui sera d'ailleurs le sujet de cette discussion : Le Purgatoire.

Par la nature du jeu se déroulant dans Minecraft, sans mods, j'ai opté pour que le fonctionnement se fasse au travers du système de [commandes](https://minecraft.wiki/w/Commands) Minecraft. Via [Blocs de Commandes](https://minecraft.wiki/w/Command_Block), et [Datapacks](https://minecraft.wiki/w/Data_pack).

Prenant pour exemple `datapacks/FNAF No-mod/data/map_fonctionality/function/map/purgatory.mcfunction`, qui est mon système de détection et d'exécution des évènements se déroulant au Purgatoire.

```
#PurgatoryState
    #0 = personne
    #1 = initialisation
    #2 = en cours
    #3 = fin


 1  #détecter mort humain
 2      execute if score dummy PurgatoryState matches 0 as @a[team=humain] if score @s deaths matches 1 as @a[team=animatronic] if score @s has_killed matches 1.. run scoreboard players set dummy PurgatoryState 1
 3      
 4  #purgatoire start
 5      #donner les tags purgatoire
 6          execute if score dummy PurgatoryState matches 1 as @a[team=animatronic] if score @s has_killed matches 1 run tag @s add Executionner
 7  
 8      #armor stands positions
 9          execute if score dummy PurgatoryState matches 1 as @a[tag=Damned] at @s run summon armor_stand ~ ~ ~ {Marker:true,Invisible:true,NoGravity:true,Small:true,Tags:["DamnedSpot"]}
10          execute if score dummy PurgatoryState matches 1 as @a[tag=Executionner] at @s run summon armor_stand ~ ~ ~ {Marker:true,Invisible:true,NoGravity:true,Small:true,Tags:["ExecutionnerSpot"]}
11  
12      execute if score dummy PurgatoryState matches 1 run tp @a[tag=Executionner] @e[tag=PurgatoryStage,limit=1]
13  
14      execute if score dummy PurgatoryState matches 1 run tellraw @a[tag=Executionner] "FINIT EN."
15  
16      execute if score dummy PurgatoryState matches 1 run effect give @a[team=animatronic,tag=!Executionner] darkness 30 255 true
17      execute if score dummy PurgatoryState matches 1 run scoreboard players reset @a has_killed
18      execute if score dummy PurgatoryState matches 1 run scoreboard players set dummy PurgatoryTimer 600
19  
20      execute if score dummy PurgatoryState matches 1 run function voicelines:purgatory
21      
22      execute if score dummy PurgatoryState matches 1 run scoreboard players set dummy PurgatoryState 2
23  
24  
25  #Purgatoire loop
26      execute if score dummy PurgatoryState matches 2 run scoreboard players remove dummy PurgatoryTimer 1
27      execute if score dummy PurgatoryState matches 2 run execute store result bossbar 1 value run scoreboard players add dummy PurgatoryTimer 0
28  
29      execute if score dummy PurgatoryState matches 2 if score dummy PurgatoryTimer matches ..0 run scoreboard players set dummy PurgatoryState 3
30  
31  
32  #Purgatoire fin
33      #message
34          execute if score dummy PurgatoryState matches 3 run tellraw @a[tag=Damned] "DERNIÈRE CHANCE."
35          execute if score dummy PurgatoryState matches 3 run tellraw @a[tag=Executionner] "IL T'A ÉCHAPPÉ."
36      
37      #scoreboards kill & deaths
38          execute if score dummy PurgatoryState matches 3 run scoreboard players reset @a has_killed
39          execute if score dummy PurgatoryState matches 3 run scoreboard players set @a[tag=Damned] deaths 5
40      
41      #TP dans la map
42          execute if score dummy PurgatoryState matches 3 as @a[tag=Damned] at @s run tp @s @e[tag=DamnedSpot,limit=1]
43          execute if score dummy PurgatoryState matches 3 as @a[tag=Executionner] at @s run tp @s @e[tag=ExecutionnerSpot,limit=1]
44          execute if score dummy PurgatoryState matches 3 run kill @e[tag=DamnedSpot]
45          execute if score dummy PurgatoryState matches 3 run kill @e[tag=ExecutionnerSpot]
46  
47      #fix roles humains
48          execute if score dummy PurgatoryState matches 3 as @a[tag=Damned] run function role:remove_role
49          execute if score dummy PurgatoryState matches 3 as @a[tag=Damned, tag=nightguard] run function role:nightguard
50          execute if score dummy PurgatoryState matches 3 as @a[tag=Damned, tag=technician] run function role:technician
51      execute if score dummy PurgatoryState matches 3 run tag @a remove Damned
52      execute if score dummy PurgatoryState matches 3 run tag @a remove Executionner
53  
54      execute if score dummy PurgatoryState matches 3 run scoreboard players set dummy PurgatoryState 0
```
> [!NOTE]
> * le language est unique aux Commandes Minecraft, donc basé sur le Java
> * chaque commandes DOIVENT s'exécuter en une seule ligne
> * aucune commande ne peut en influencer directement une autre à moins de les combiner en une seule commande où d'utiliser des variables
> * les commentaires se font avec une dièse(#) avant la ligne
> * quand `[...]/purgatory.mcfunction` est exécuté par le jeu, le fichier entier sera lu et toute les commande seront exécutées ligne par ligne

Pour répondre à certaines limitations j'ai séparé le code en 3 parties, effectué par la vérification répétée d'une variable au début qui permet l'exécution de ce qui viens après : `execute if score dummy PurgatoryState matches ...`
> * `dummy` est un utilisateur fictif, à qui il est possible d'attacher des scoreboards(des variables), ici "PurgatoryState", sans risquer de les perdre où de ne pas pouvoir le joindre parce que le joueur s'est déconnecté

Dans les Datapacks Mincraft, il n'existe pas de vrai variable, mais les `scoreboard` en sont les remplacements parfait : on leurs donne un nom à leurs création, et une valeur que nous pouvons lire et changer.
> ici, "PurgatoryState" me permet d'évaluer à quel étape en est l'exécution de cette fonction <br>
> l'initialisation d'un scoreboard est global au monde sur lequel on joue, alors la création de tout les scoreboard est au moment de l'exécution de cette fonction déjà effectuée par le `setup.mcfunction`

### Phase 0 : détection
Notre première partie, seulement composée d'une commande, va s'exécuter quand le Purgatoire n'est pas en cours et vérifier si un humain est mort, suite à quoi il va avancer la variable "PurgatoryState" à 1 afin de lancer la phase d'initialisation du Purgatoire

**(L.1)** `as @a[team=humain] if score @s deaths matches 1 as @a[team=animatronic] if score @s has_killed matches 1.. run scoreboard players set dummy PurgatoryState 1`

`as @a[team=humain] if score @s deaths matches 1` pour détecter si un humain est mort.
> `as @a[team=humain]` @ est un désignateur d'entités <br>
> @a cible seulement les joueurs <br>
> [team=humain] est un filtre, ici, il permet de cibler tout les joueurs faisant partie de l'équipe "humains" <br>
> Le Scoreboard "deaths" est un scoreboard automatique de Minecraft qui augment de 1 si le joueur en question est mort.

`as @a[team=animatronic] if score @s has_killed matches 1..` 
> de même, "has_killed" est un scoreboard automatique qui s'incrémente de 1 si le joueur en question a tué un autre joueur. <br>
> `1..` signifie "1 ou plus"

`run scoreboard players set dummy PurgatoryState 1`
> `run` est un argument qui vient après la commande `execute` qui permet d'exécuter une commande avec des conditions(if), en tant qu'une entité spécifique(as) où à un emplacement spécifique(at). Et comme nous l'avons vu avant, toute les commandes sont des `execute` afin de vérifier quel Phase du Purgatoire exécuter. <br>
> `set dummy PurgatoryState 1`, sert à lancer la première Phase

### Phase 1 : initialisation
Comme vous pouvez le voir (L.5-10), il y a deux petites sous-parties à cette phase : donner des tags, et sauvegarder les positions des joueurs

**(L.6)** `as @a[team=animatronic] if score @s has_killed matches 1 run tag @s add Executionner` on va retourner chercher l'animatronique tueuse pour lui donner le TAG "Executionneur"
> `if score @s has_killed matches 1` cette variable ne peut pas avoir changé depuis la denière fois, l'exécution en chaine est trop rapide<br>
> un "tag" minecraft peut être donné à toute entité où objet, et est généralement utilisé pour catégoriser ces derniers, ici, je m'en sert de filtre pour pouvoir remettre à 0 les variables utilisées précédemment sans perdre la trace de CE joueur

> [!WARNING]
> cette commande n'a pas d'équivalent pour l'Humain tué... car il est mort, et il n'est pas possible de modifier les attributs d'un joueur pendant les quelques millisecondes qu'il leurs prends de réapparaître. Cette partie est donc automatiquement réalisée par une autre fonction lorsqu'ils réapparaissent, et leurs donnent le tag **Damned** (comme dans "damné" aux enfers après la mort)

**(L.9)** `as @a[tag=Damned] at @s run summon armor_stand ~ ~ ~ {Marker:true,Invisible:true,NoGravity:true,Small:true,Tags:["DamnedSpot"]}`<br>
**(L.10)** `as @a[tag=Executionner] at @s run summon armor_stand ~ ~ ~ {Marker:true,Invisible:true,NoGravity:true,Small:true,Tags:["ExecutionnerSpot"]}`<br>
deux commandes identiques pour les deux joueurs concernés afin de sauvegarder leurs positions actuelles sur la map et les y renvoyer s'ils sortent du Purgatoire
> `run summon armor_stand ~ ~ ~` fait apparaitre(summon) l'entité [porte armure](https://minecraft.wiki/w/Armor_Stand) à la position actuelle(~) du joueur(X Y Z) <br>
> j'ai choisis un porte armur car c'est une entité très customisable grâce à {} qui me permet de modifier ses attributs : <br>
> {Marker:true} pour désactiver ses collisions <br>
> {Invisible:true, NoGravity:true, Small:true} pour qu'il ne tombe pas s'il est au-dessus d'un trou, ne soit pas visible et n'encombre pas le passage d'autre joueurs ou détecteurs avec sa petite taille <br>
> {Tags:["toto"]} afin de lui donner un tag, qui me permet de l'identifier plus tard

**(L.12)** `run tp @a[tag=Executionner] @e[tag=PurgatoryStage,limit=1]` pour téléporter l'**Executionner** sur sa place désignée dans le Purgatoire
> `@e` désigne toute les entités du monde <br>
> `@e[tag=PurgatoryStage,limit=1]` un première exemple de l'utilsation des TAG, ici, pour retrouver une seule entité, avec le tag "PurgatoryStage", dans ce cas, la commande trouvera un porte armure Marqueur et Invisible localisé dans le Purgatoire

**(L.16)** `run effect give @a[team=animatronic,tag=!Executionner] darkness 30 255 true` afflige toute les autres animatroniques non concernés avec un effet de statut d'aveuglement intermittant, servant à les affaiblir temporairement afin de réduire leurs chance de tuer l'autre humain(car dans ce cas, il n'aura pas le droit au Purgatoire puisqu'il est déjà utilisé)<br>
> `@a[team=animatronic,tag=!Executionner]` détecte tous les joueurs de l'équipe Animatroniques, sauf celui qui a le tag **Executionner** <br>
> `darkness` nom de l'effet <br>
> `30` durée en secondes <br>
> `255` puissance, 255 est le maximum <br>
> `true` cacher les particules ?

**(L.17)** `run scoreboard players reset @a has_killed` remettre à 0 la variable "has_killed", on va la réutiliser très rapidement

**(L.18)** `run scoreboard players set dummy PurgatoryTimer 600` initialiser le compteur du Purgatoire
> Minecraft fonctionne en "[Ticks](https://minecraft.wiki/w/Tick)" tout comme de nombreux jeux, il y a 20 ticks chaque seconde, et chaque tick le scoreboard descend de 1, c'est pourquoi le timer est initialisé à 600t pour 30s

**(L.22)** `run scoreboard players set dummy PurgatoryState 2`
> sert à lancer la seconde Phase

### Phase 2 : Purgatoire en cours
**(L.26)** `run scoreboard players remove dummy PurgatoryTimer 1`
> décrémente de timer de 1 chaque exécution

**(L.28)** `run execute store result bossbar 1 value run scoreboard players add dummy PurgatoryTimer 0` mise à jour de l'élément visuel du timer

**(L.29)** `if score dummy PurgatoryTimer matches ..0 run scoreboard players set dummy PurgatoryState 3` passer à la phase suivante quand le timer atteint 0
> `PurgatoryTimer matches ..0` empêche l'exécution du reste de la commande si le timer n'est pas exactement à 0 ou en dessous

### Phase 3 : Fin du Purgatoire
de nouveau, on retrouve plusieurs sour-parties : des messages pour indiquer le résultat, la remise à 0 des variables de détection de la Phase 0, et renvoyer les joueurs sur la map. Nous n'allons pas parler des effets cosmétiques, mais seulement des commandes principales de la fonction.

**(L.38)** `run scoreboard players reset @a has_killed` <br>
**(L.39)** `run scoreboard players set @a[tag=Damned] deaths 5`
remet à 0 les variables de détection de la Phase 0
> `set @a[tag=Damned] deaths 5` 0 signifir que l'humain n'est jamais mort. 1 signifie que l'humain est mort pour la première fois (envoyé au purgatoire). 3 signifie qu'il est mort au purgatoire. On le met donc à 5, et sa prochaine mort incrémentera à 6, on garde 4 libre pour donner une marge d'erreur dans l'exécution des commandes.

**(L.42)** `as @a[tag=Damned] at @s run tp @s @e[tag=DamnedSpot,limit=1]`<br>
**(L.43)** `as @a[tag=Executionner] at @s run tp @s @e[tag=ExecutionnerSpot,limit=1]`<br>
**(L.44)** `run kill @e[tag=DamnedSpot]`<br>
**(L.45)** `run kill @e[tag=ExecutionnerSpot]`<br>
renvoyer les joueurs à leurs positions dans la map
> `tp @s @e[tag=totoSpot,limit=1]` téléporte le joueur concerné à sa position associée
> `run kill @e[tag=totoSpot]` retire le porte armure servant de point d'ancrage

**(L.48)** `as @a[tag=Damned] run function role:remove_role`<br>
**(L.49)** `as @a[tag=Damned, tag=nightguard] run function role:nightguard`<br>
**(L.50)** `as @a[tag=Damned, tag=technician] run function role:technician`<br>
rends aux joueur humains son role initial
> comme expliqué précédemment durant la Phase 1, les commandes amenant l'humain au Purgatoire sont présentent sur une autre fonction qui lui retire toute ses capacités uniques, alors il faut le leurs rendre <br>
> `run function role:remove_role` d'abord on leurs retire leurs role actuel... <br>
> `@a[tag=Damned,tag=toto] run function role:toto` s'ils étaint "toto" avant de mourir, rendons leurs le role de Toto

**(L.51)** `run tag @a remove Damned`<br>
**(L.52)** `run tag @a remove Executionner`<br>
on leurs retire les rôles damné et exécutionneur

**(L.54)** `run scoreboard players set dummy PurgatoryState 0` pour finir, on remet le Purgatoire à la Phase 0 pour le préparer à être réutilisé par l'autre joueur, ou bien lors de la prochaine partie

***

**Afternights : Prelude** contient de nmobreuses mécaniques intéréssantes, mais j'ai choisi de parler de celle du Purgatoire car c'est de loin celle dont je suis le plus fière, celle que j'aime le plus, et qui m'a donné le plus de fil à retordre pour sa réalisation.

Actuellement, le projet **Afternights : Prelude** contient un total de 4 datapacks, avec le datapack principal contenant 50+ fonctions différentes/un total de 1000+ lignes de codes.<br>
Cependant, la raison pour laquelle ce projet est si lent en développement est surtout car c'est un side-project négligé et que retourner troubleshoot ses bugs demande de relire des lignes de codes écrites il y a quelques années de celà...

J'espère que le projet à su piquer votre intérêt, et que vous avez apprécié votre lecture !
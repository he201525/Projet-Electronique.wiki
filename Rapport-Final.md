
# Rapport de projet
## Électronique digitale
### Groupe 3

Almasy Zita | Bohyn Gauthier | Hermant Thibaut | Ponjée Aymeric

***

# Objectifs du projet 


Le projet qui nous a été donné dans le cadre du cours d’électronique digitale et d'analyse des signaux consiste à répondre à une demande d’un client factice. On nous a plongé dans une situation spécifique en nous présentant le projet sous ses aspects techniques. Il nous a été demandé de proposer des solutions tout en tenant compte des contraintes du client. 
L’objectif principal étant de répondre aux attentes du client. Cela est impossible à faire si les étudiants du projet ne s’organisent pas en conséquence. 
Il nous a donc été demander de créer une application qui sera une sonde de température qui envoie au PIC une mesure analogique de la température ambiante d’une pièce.
Pour cela nous avons dû réaliser une carte qui devra non seulement afficher l’information de température sous forme digitale mais aussi signaler une alerte lorsque la température dépasse un seuil critique défini par l’utilisateur.
Nous avons également dû mettre en pratique nos connaissances du cours de Développement informatique avancé : application, pour que le PIC puisse communiquer avec une application JAVA.	

***
# Descriptif de la carte 

Voici un descriptif détaillé de notre carte.
Pour réaliser notre carte, il nous a tout d’abord été demandé de nous lancer sur le programme proteus. 
Ensuite, nous avons re-créer notre schéma sur EAGLE. 
Nous avons dû trouver et utiliser les puces avec les mêmes caractéristiques que celles fournient par l’Ephec.. Au risque que notre plaque ne fonctionne pas le “j”. 
Il nous a été utile de mettre des labels et de changer les noms des composantes pour nous y retrouver plus facilement.
Nous avons également vérifié que tout les fils soient bien connectés avec l’option “SHOW” dans Eagle. 
Il nous a fallu ajouter X1-1 et X2-2 (le VCC et le GND) qui n’étaient pas  nécessairement présents sur une puce. 

Une fois le schéma fini et corrigé, nous nous sommes planché sur le board. Plusieurs paramètres étaient à changer comme la taille de nos pistes, la taille des câbles (fils de cuivres), les tailles des vias éventuelles, etc...
Sans oublier d'ajouter un texte gravé sur la plaque avec le numéro de notre groupe, « Groupe 3».
***

# Caractéristiques techniques des éléments:

* Sonde LM35
Il s’agit d’un LM35. La sonde fonctionne dans la gamme de températures allant de 0° à 100°.


* Puce PIC16F877P
Il s’agit d’un 16F877P. Vu qu’il n’intègre pas de contrôleur USB, sa programmation doit se faire via l’interface RS232 (éventuellement via un module FTDI). 


* Puce MAX232
Convertisseur 


* Alimentation
Pour pouvoir alimenter notre plaquette avec du 5V


* Port série F09D (DB9) femelle (9600 baud, 8 bits)
Pour pouvoir la connecter et la charger depuis notre ordinateur


* 2  Afficheurs 
Ce seront deux afficheurs 7 segments à cathodes communes. Ces afficheurs se trouvent sur la carte aux côtés de la sonde. Ils serviront à afficher la température.



* 2 leds
Lorsqu’aucune alerte n’est en cours, une LED verte doit rester en permanence allumée. Sinon la led rouge s’allumera.


* Quartz (Crystal)
C’est un composant qui possède comme propriété utile d'osciller à une fréquence stable lorsqu'il est stimulé électriquement.


* 1 bouton
Pour exécuter la synchronisation de la carte lors de la connexion avec l’ordinateur.


* Condensateur 
Leur propriété principale est de pouvoir stocker des charges électriques opposées sur ses armatures.


* 2 résistances
Pour diminuer le courant devant les leds.


* Interface Java
Elle doit affiche si une alerte est en cours ou pas. De plus, elle permet d’envoyer au PIC la valeur de la température au-delà de laquelle l’alerte est déclenchée.


* Module « Alerte »
L’alerte se déclenche à une certaine température. La température est définie sur l’interface Java sur l’ordinateur.


* Pin Headers
Nous avons utilisé des pins sur la plupart de nos composants pour pouvoir les réutiliser par la suite.


* Code C
Le code C sera chargé sur la puce PIC16F877P et permettra de contrôler les leds et les afficheurs 7 segments en fonction des températures et du seuil demandé (en interface java).







# Schéma 
***

# Schéma électronique finalisé
***

# Schéma définitif de la carte	 
***

# Répartition du travail au sein du groupe	
En ce qui concerne la répartition du travail au sein du groupe, cela n’a pas été évident au début de trouver notre rythme de croisière. D’une part car tous les membres du groupe ne sont pas dans la même classe mais également car les disponibilités de chacun ne sont pas les mêmes.
Nous avons donc décidé de nous “diviser” en deux groupes. 
Groupe 1 : Gauthier Bohyn et Thibaut Hermant
Groupe 2 : Zita Almasy et Aymeric Ponjée	
Le groupe 1 s’est chargé de créer le Trello et de le tenir à jour mais également de faire la version du schéma électronique sur Proteus + test.
Le groupe 2 s’est chargé de créer le Github et le drive contenant le cahier des charges et le rapport en faisant attention de les tenir à jour. Il s’est également chargé de faire la version du schéma électronique sur EAGLE + test.

Nous nous sommes ensuite réunis pour réaliser le board sur Eagle. 
Selon les horaires de nos deux groupes (les lundis avec Mr Bouterfa et les mardis avec Mr Dewulf) nous avons essayé de venir un maximum aux deux séances pour rattraper le retard pris durant notre semaine internationale OUT. 
Zita et Gauthier se sont chargés de souder la carte pendant que Thibaut et Aymeric faisaient le code en C.
Pour ce qui est du code java nous nous sommes souvent contacté via Discord en effectuant un partage d'écran pour voir ce que chacun avait fait et tout mettre en commun.

***
# Planning
Notre planning a été établis sur TRELLO. Nous nous y sommes fixés des deadlines et nous y avons également ajouté les échéances des délivrables. 
Il n’a pas été facile d'estimer le travail à fournir car Proteus et Eagle sont des logiciels que nous avions jamais utilisés auparavant. 
Voici un résumé des dates clés qui ont permis la réalisation de notre projet.



* 9 mars
On voulait finir un jour à l’avance notre rapport intermédiaire et les fichier .sch et .brd pour pouvoir tout vérifier avant de les remettre. 
* 10 mars
Rendre le rapport intermédiaire et le fichier .brd pour l’impression de notre plaque. 
* 1 avril
Souder la plaque 
* 2 avril 
Souder la plaque 
* 22 & 23 avril
Placer les composantes 
* 6, 7, 13 & 14 mai
Création du code en C & du code en Java + TEST
* 20 mai
Présentation Orale, plus démo
***

# Tests & Résultats 	


Les premiers tests ont été fait sur Protéus au début du projet. Pour pouvoir vérifier si le projet fonctionnait correctement pour ensuite le réaliser sur Eagle.

Après avoir réalisé notre plaque, il nous fallait la tester pour voir si le courant passait correctement. 
Nous avons donc commencé par mettre du 5V dans la puce et puis nous avons vérifié si le VCC arrivait bien à tous les input des puces qui en avaient directement.
Nous avons remarqué que le VCC passait aux bons endroits, ce qui démontre que nos soudures ont été correctement faites. 

Pour pouvoir tester notre carte correctement, nous avons écrit un petit code de base en essayant d’allumer la LED verte ou bien la rouge.
Après avoir fait les liens sur Protéus et remarquer que notre code fonctionnait en simulation, nous avons voulu essayer le code sur la puce.
Mais malheureusement, sans savoir la réelle raison, nous n’avons jamais su correctement allumer les leds qu’on souhaitait sur notre carte… 

Pour finir, nos derniers tests concernaient le bon fonctionnement de l’app java. La réalisation du code java pour le GUI mais également pour la liaison entre le code java et le code C. Et bien évidemment la connexion part les ports serial. 

***

# Problèmes rencontrés & solutions	


La première complication qu’on a rencontrée était la manipulation d’Eagle concernant le board. Mais après plusieurs recherches sur internet concernant le fonctionnement et l’explication qu’on nous a procurés en classe, nous avons pu se lancer réellement .


Après l’impression de la puce, nous nous sommes rendu compte que les trous pour les “Vias“ étaient trop petits… Mais rien de très grave, nous avons percé des plus grands trous avec du matériel de l’école. Pour pouvoir passer correctement les fils à rajouter et les souder.


Nous avons donc dû rajouter nous-même deux fils comme vous pouvez l’apercevoir sur la photo ci-dessus dans le rapport pour pouvoir faire fonctionner correctement notre plaque.


Quand notre plaque était correctement soudée, nous avons voulu tester notre puce avec un code C assez simple. Mais malheureusement, après le flash et la mise du courant, notre puce ne voulait pas allumer nos leds comme demandé dans notre programme.


Le MVC concernant a été codé mais suite à quelques problèmes, seulement le GUI fonctionne correctement et le premier affichage de notre console (pas de suite dans les commandes…). Si vous désirez donc lancer notre programme, il faudra forcément le modifier un minimum pour qu’il fonctionne correctement. Nous n’avons donc pas trouvé de solution pour régler ce problème.


Le lien entre le code java et le code C pour la simulation fonctionne mais nous n’arrivons pas à transmettre les données. sur C

***


# Limites & améliorations  
Concernant une amélioration envisageable, nous pensions à rajouter du courant alternatif en modifier le code pour pouvoir descendre dans les températures négatives. Pour ce qui est de la rajoute du courant alternatif, nous avons déjà mis en place une petite plaquette de cuivre pour ajouter un fil.
Nous pensions qu’une amélioration au code java pour rendre l’interface GUI de l’app plus le visuel, plus dynamique et agréable pourrait être envisageable. Réaliser un programme qui créerait des graphiques en affichant un historique des températures. Ou encore un code qui envoie des notifications ou bien des alertes à l’aide de d’une application … 


***


# Liens
https://github.com/he201525/Projet-Electronique 
https://github.com/he201525/Projet-Electronique/wiki 
https://trello.com/b/cpE0EBc2/electronique 

***

# Bibliographie	
https://www.carnetdumaker.net/articles/mesurer-une-temperature-avec-un-capteur-lm35-et-une-carte-arduino-genuino/
http://www.roboticus.org/articles/4-description-de-lrs232-et-mise-en-place-dun-max232-
https://fr.wikipedia.org/wiki/Microcontrôleur_PIC
https://fr.wikipedia.org/wiki/Quartz_(électronique)
http://www.elektronique.fr/logiciels/eagle.php
http://users.frii.com/jarvi/rxtx/
http://rxtx.qbang.org/wiki/index.php/Main_Page
https://simple-circuit.com/pic16f887-uart-example-ccs-c/ 
http://www.kuligowski.pl/java/rs232-in-java-for-windows,1 
***

# Annexes 

cf: github Java et C. 

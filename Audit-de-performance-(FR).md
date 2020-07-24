# Audit de performance 


Cet audit va analyser les performances du site http://todolistme.net/ et les comparer aux performances de notre projet.

![img](http://testp8.chrcou.fr/GitHubImages/scoreCard.png)


Si d’un point de vue utilisation le site concurrent ne souffre pas d’un manque de performance particulier (créer une tâche prend 40ms, la terminer 21 et la supprimer 16), il est en revanche bien moins à son aise au chargement (comme le montre la capture de l’audit LightHouse ci-dessus).
 

![img](http://testp8.chrcou.fr/GitHubImages/domload.png)

Sur le graphique ci-dessus, on remarque que le DOM mets 5S à se charger complètement et que l’appel window.onload est disponible après 8s. <br>
Certes, le site concurrent propose plus de fonctions(planification, listes multiples, synchronisation, etc.), mais cela ne suffit pas à expliquer entièrement ce déficit de performance. Il peut en revanche s’expliquer par :

→ Le design du site : ce dernier repose sur un enchevêtrement d’images, sans utiliser de sprite. Ces images pourraient par ailleurs être remplacées par un ensemble HTML+CSS qui répondrait largement à l’objectif. 

→ L’absence de mise en cache, ce qui oblige un rechargement complet de la page à chaque fois. 

→ Toutes les librairies ne sont pas chargées en version « minified » (exemple : jQuery-UI). Ceci se voit directement au niveau de la taille des scripts. : 800ko (alors que la somme des tailles d’images donne 300ko). 

![img](http://testp8.chrcou.fr/GitHubImages/vs.png)

On peut également ajouter que, de manière générale, jQuery alourdit les pages , par rapport à un site en « JS pur ».

→ Certaines dépendances externes, type google apis, ou jquery bloquent la page en attendant pendant le chargement.

→ D’un point de vue structure de l’application, le nombre de requêtes est de 95(mesure par dareboost), ce qui est trop important et rejoint donc les points précédents.

→ Le site concurrent n'est pas responsive

Voici une comparaison des temps de chargements des 2 sites web : (Cliquez sur l'image pour voir la vidéo Youtube) 
[![](http://testp8.chrcou.fr/GitHubImages/videoImg.png)](http://www.youtube.com/watch?v=w_iVh1GaxZg "Dareboost : todolistme.net vs OCR Project 8 (DA front end)")

 
Par conséquent, les points suivants sont à surveiller en cas d’amélioration du notre site web :<br>
→ Veiller à garder le design sur une base simple HTML + CSS

→ Activer la mise en cache


→ Utiliser au maximum le JS sans librairie extérieure (à part Todo MVC sur laquelle le site repose). A ce sujet, l’utilisation d’un compilateur type webpack serait un plus. En effet, ce dernier permettrait de réunir, moyennant quelques adaptations, les fichiers JS en un seul. Cela limiterait les requêtes et les temps d’attente au chargement de la page. Par ailleurs, cette réduction des « imports » peut s’accompagner d’une « minification » des fichiers Js. Enfin, en cas de nécessité d’une compatibilité plus importante (exemple : Internet Explorer 11), webpack peut permettre d’utiliser des polyfills. Un compilateur peut également apporter ces améliorations aux fichiers CSS pour gagner encore en performance.  

→ Le projet étant destinée à une petite équipe, l’utilisation d’API type google analytics et les liens vers les réseaux sociaux semblent inutiles.

→ Rendre notre application responsive.

 
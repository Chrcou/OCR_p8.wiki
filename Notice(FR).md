## Commandes

Voici un résumé des commandes de l'application.

![Commands](http://testp8.chrcou.fr/GitHubImages/0.png)

1 - Le champ pour créer une tâche

2- La flèche pour changer d'état toutes les tâches. Elle n'apparaît que si au moins une tâche existe.

3 - Une tâche.

4 - Une case à cocher liée à une tâche. Cocher cette case déclare une tâche comme terminée. La décocher remet la tâche au statut "en cours". Cette case n'est pas cochée par défaut.

5 - Le bouton pour montrer toutes les tâches.

6 - Le bouton pour montrer toutes les tâches non-terminées.

7 - Le bouton pour montrer toutes les tâches terminées.

## Créer une nouvelle tâche

Pour créer une nouvelle tâche, cliquez sur le champ n°1 et écrivez la tâche. Pour poster la tâche, appuyer sur la touche "entrée".

## Editer une tâche

Pour éditer une tâche, effectuez un double-clique sur la tâche à éditer (champ n°3). Vous pouvez ensuite écrire les modification. Pour valider, appuyez sur entrée. Pour annuler, appuyer sur "échap".
<br>
Voici une capture du mode édition :<br>

![Edition of a todo](http://testp8.chrcou.fr/GitHubImages/1.png)

## Déclarer une tâche comme terminée (ou en cours)

Pour changer l'état d'une tâche (n°3), cliquez sur la case à cocher n°4.

## Changer l'état de toutes les tâches

Cette fonction va changer l'état de toutes les tâches.
<br>
-> Si toutes les tâches sont terminées, toutes les tâches passeront à l'état "en cours",<br>
-> Si toutes les tâches sont en cours, toutes les tâches passeront à l'état "terminée",<br>
-> Si une seule tâche est terminée, toutes les autres passeront à l'état "terminée".<br>


Pour utiliser cette fonction, cliquer sur la flèche orientée vers le bas (n°2).

## Supprimer une tâche

Pour supprimer une tâche, cliquez sur la croix qui apparaît à droite d'une tâche lorsque celle-ci est survolée.

![La croix de suppression d'une tâche](http://testp8.chrcou.fr/GitHubImages/2.png)

## Afficher les tâches au status "en cours", "terminée ou toutes les tâches

Cliquez sur le bouton 5,6 ou 7 pour afficher les tâches au statut désiré.

## Supprimer toutes les tâches terminées.

Pour supprimer toutes les tâches terminées, vous devez avoir affiché toutes les tâches ou toutes les tâches terminées.
Si au moins une tâche est terminée, le bouton "clear completed todos" apparaît.
Cliquer sur ce dernier supprimera toutes les tâches terminées.

![Supprimer toutes les tâches terminées](http://testp8.chrcou.fr/GitHubImages/3.png)

## A propos du stockage des données

Toutes les tâches sont stockées dans le "local storage" du navigateur, ce qui implique :

- Les tâches ne sont donc pas disponibles dans un autre navigateur (installé sur une même machine)
- Si le "local storage" d'un navigateur est effacé, les tâches le sont aussi.

Mellini Luca / Lecocq Egan


***<h1 align="center">-- PÉTER UNE CASE ! --</h1>***

Nous comptons créer un jeu d’habilité dont les règles sont les suivantes : <br>
L’utilisateur devra, à l’aide de 4 touches directionnelles, diriger un carré rouge.<br>
Le but sera d’amener ce carré rouge d’une zone de sécurité « A », qui sera la zone de départ où apparaîtra le carré, à une zone de sécurité « B », qui sera la zone à atteindre pour terminer un niveau.<br>
Cependant, entre les 2 zones de sécurité circuleront plusieurs petites boules dont la trajectoire sera définie et cyclique.<br>
Si, au cours de la traversée, le carré rouge heurte, ne serait-ce que l’une de ces petites boules, il sera automatiquement renvoyé à la zone de départ « A », où il devra retenter sa chance.<br>
De plus, l'application affichera le nombre de "mort" qui sera incrémenté à chaque échec de l'utilisateur.<br><br>

Si nous disposons de suffisamment de temps:<br>
* Nous implémenterons, pour le moment, 1 seul niveau, mais nous en feront d’autres en fonction du temps qu’il nous reste 
  avant la dernière échéance. Dans le cas où il y a plusieurs niveaux, dès que l'utilisateur arrive à atteindre la zone de 
  sécurité "B", il sera automatiquement "propulsé" au niveau suivant.<br>
* Nous disposerons des clés à différents endroits du niveau. Clés qui devront impérativement être récupérées pour pouvoir 
  considérer le niveau comme réussi. Tout ceci, uniquement dans le but d'ajouter un peu de difficulté.<br>
* Nous implémenterons un système de chrono, qui affichera le temps que l'utilisateur aura mis pour achever un niveau. À 
  chaque fin de niveau, l'utilisateur aura donc le choix entre soit recommencer le niveau pour essayer de battre son score 
  de temps, soit de poursuivre avec le prochain niveau.<br>
* Dans le cas où nous arrivons à créer suffisamment de niveaux, nous mettrons à disposition de l'utilisateur un boutton 
  "give up" qui lui permettra d'abandonner et donc de quitter l'application si il n'arrive vraiment pas à terminer un 
  niveau ou si il en a tout simplement marre.


***<h1 align="center">-- Mode d'Emploi --</h1>***

Une fois l'application lancée, le joueur apparaîtra automatiquement au premier niveau, qui sera le niveau par défaut.<br>
Chaque fois que le joueur réussira un niveau, il sera automatiquement propulsé au niveau suivant.<br>
Ceci se répétera jusqu'à ce que le joueur ait réussi l'entièreté des niveaux.<br>

Seules 4 touches directionnelles seront utiles au maniement du joueur.<br>

* le touche "Z" : permettra au joueur de se déplacer vers le haut ;<br>
* le touche "Q" : permettra au joueur de se déplacer vers la gauche ;<br>
* le touche "S" : permettra au joueur de se déplacer vers la droite ;<br>
* le touche "D" : permettra au joueur de se déplacer vers le bas ;<br>

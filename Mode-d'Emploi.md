***<h1 align="center">-- Mode d'Emploi --</h1>***

Tout d'abord, pour pouvoir avoir accès aux ressources, suivez les instructions suivantes:<br><br>

Project -> Properties -> Java Build Path -> Librairies -> Add Class Folder -> cochez le folder "res"<br><br>

Si vous n’avez pas la même version d’eclipse que nous, supprimez la librairie JUnit 4 présente et réinstallez-là, cela devrait fonctionner après ceci.

Allez ensuite dans la classe "Launcher" du Package "main" et lancez l'application.<br>
Une fois l'application lancée, le joueur apparaîtra automatiquement au premier niveau, qui sera le niveau par défaut.<br>
Chaque fois que le joueur réussira un niveau, il sera automatiquement propulsé au niveau suivant.<br>
Ceci se répétera jusqu'à ce que le joueur ait réussi l'entièreté des niveaux.<br>

Seules 4 touches directionnelles seront utiles au maniement du joueur.<br>

* le touche "Z" : permettra au joueur de se déplacer vers le haut ;<br>
* le touche "Q" : permettra au joueur de se déplacer vers la gauche ;<br>
* le touche "S" : permettra au joueur de se déplacer vers le bas ;<br>
* le touche "D" : permettra au joueur de se déplacer vers la droite ;<br>
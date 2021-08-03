
### 1. La faute de frappe
Dans controller.js, ligne 95, on fait référence à "Controller.prototype.adddItem" plutôt qu'à "Controller.prototype.addItem".
Cette erreur a pu être trouvée lorsqu'on test l'application, nous avons une erreur dans la console : "Uncaught TypeError: self.addItem is not a function at controller.js:17 at HTMLInputElement. (view.js:177)"
### 2. Le conflit éventuel possible entre deux IDs identiques
Pour trouver cette erreur, nous avions comme indice qu'il pouvait y avoir un problème au niveau des ID's, il a fallu chercher un peu partout, comprendre le code pour comprendre l'erreur. Fichier store.js, ligne 83, un id est généré. Ligne 88, nous allons ajouter un chiffre à notre id, 6 fois de suite. Le chiffre ajouté est un chiffre aléatoire entre 0 et 9. Il serait donc possible d'avoir un doublon entre 2 id's, pas tout de suite, mais avec le temps ou bien avec un peu de malchance, cela arrivera. Il faut donc mettre en place une nouelle façon de générer les id's. La nouvelle méthode est la suivante :
•	var newId = Date.now(); Date.now va renvoyer le nombre de millisecondes écoulées depuis le 1er janvier 1970

### 3. Soucis d’affichage dans le CSS
Correction des URL ligne 191 et 195
.todo-list li .toggle:after {
    content: url('data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A//www.w3.org/2000/svg%22%20width%3D%2240%22%20height%3D%2240%22%20viewBox%3D%22-10%20-18%20100%20135%22%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2250%22%20r%3D%2250%22%20fill%3D%22none%22%20stroke%3D%22%23ededed%22%20stroke-width%3D%223%22/%3E%3C/svg%3E');
}



.todo-list li .toggle:checked:after {
    content: url('data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A//www.w3.org/2000/svg%22%20width%3D%2240%22%20height%3D%2240%22%20viewBox%3D%22-10%20-18%20100%20135%22%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2250%22%20r%3D%2250%22%20fill%3D%22none%22%20stroke%3D%22%23bddad5%22%20stroke-width%3D%223%22/%3E%3Cpath%20fill%3D%22%235dc2af%22%20d%3D%22M72%2025L42%2071%2027%2056l-4%204%2020%2020%2034-52z%22/%3E%3C/svg%3E');
}


 
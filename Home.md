# 1. Documentation technique
## Présentation du projet
To-do List App est une application simple de création et de gestion de Todolist sur ordinateur, par le biais d'un navigateur internet. Elle prend en charge la création, la modification et la suppression des tâches à effectuer dans la journée, sans nécessité d'enregistrement de l'utilisateur ni téléchargement supplémentaire.
Documentation technique
L'application utilise l'architecture MVC qui est composée de trois types de modules avec des responsabilités différentes:
Le Modèle (Model): contient les données de l'application, celles entrées par l'utilisateur et peux les manipuler. Il communique seulement avec le contrôleur. Il gère la création, lecture, mise à jour et la suppression des données.
La Vue (View): représente la partie visible de l'interface graphique. La vue se sert du modèle, elle contient des éléments visuels et la logique nécéssaire pour afficher les données provenant du modèle. Ici la vue représente le modèle sous plusieurs formes: "All", "Active", "Completed".
Le Contrôleur (Controller): Il interprète la demande de l'utilisateur en se servant des services qu'offre le modèle. Le contrôleur fournira ensuite les données à la Vue qui les présentera à l'utilisateur.

## 2. Les bugs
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


 
## 3. Test unitaires
Test Unitaires avec Jasmine
Jasmine est utilisé pour effectuer les tests unitaires de l'application.
C'est un framework de test open-source pour JavaScript qui vise à fonctionner sur n'importe quelle plate-forme compatible JavaScript. Sa syntaxe est facile à lire.
Il y a deux fichiers que nous devons utiliser pour les tests: ControllerSpec.js: ou on créer les tests. SpecRunner.html: qui sert à lancer les tests
Les tests à réaliser:
•	l.61: Test si une entrée est présente au démarrage
•	l.91: Test si une entrée "Active" est visible
•	l.102: Test si une entrée "Completed" est visible
•	l.155: Doit mettre en avant le filtre "All" par défaut
•	l.165: Doit mettre en avant le filtre "Active" lors du changement vers une vue active
•	l.176: Les tâches todos doivent toutes basculer sur "Completed"
•	l.192: Doit mettre à jour la vue "toggleAll"
•	l.209: Doit ajouter une nouvelle tâche todo au Model
•	l.255: Doit supprimer une entrée du Model
 
## 4. Audit de performances et comparatif avec une application concurrente
Audit de performances
Afin de mesurer les performances de notre application (temps de chargement des scripts, temps d'attente avant de pouvoir interagir avec la page...), nous utilisons le service Lighthouse de Google. Celui-ci renvoie un rapport incluant les temps de chargement des scripts, des images, le niveau d'accessibilité, la qualité du référencement, les bonnes pratiques respectées ou non, ainsi qu'une note générale concernant la possibilité de maintenir facilement l'application à jour sur la durée.
Des pistes d'améliorations sont présentées dans le chapitre Analyse des métriques.
L'intégralité du rapport d'audit est joint au présent repo (dossier Audit).
Résultats généraux
 
On constate d'emblée que notre application est très bien notée au niveau de la performance, moins pour l'accessibilité. Ceci est dû à un soucis de contrast pour les personnes avec des problèmes de vue.
Concernant la performance générale, les faibles temps de chargement des scripts ainsi que l'absence d'appels à des services tiers permettent de conserver une vitesse de rendu très élevée.
Pour la partie bonnes pratiques, le principal problème est lié à l'utilisation de requêtes HTTP non sécurisées. Cela rend notre application vulnérable au piratage durant l'utilisation.
Le référencement pourrait être amélioré avec l'ajout de balises pour définir une taille d'affichage de départ, et ainsi mieux ressortir dans les résultats de recherches sur mobiles. Malgré ce point négatif, l'affichage sur petits écrans et l'adaptabilité du rendu sont tout à fait convenables, de même que l'utilisation.
La mesure Progressive Web App correspond à une synthèse des précédentes, et propose quelques recommandations pour l'amélioration continue de l'application.
Analyse des métriques
Les métriques présentent une mesure, en millisecondes, des temps de chargement de l'application. Un rapport est ensuite généré, qui permet d'analyser précisément les éléments dont le chargement pèse le plus lourd sur l'utilisation générale.  
On le voit, le chargement global est très rapide. Idle correspond au temps nécessaire avant que la page ne soit totalement utilisable par le visiteur, c'est ici la partie la plus longue en raison des quelques éléments d'affichage pris en compte lors du rendu de la page par le script View.js. Pour le reste, comme évoqué précédemment, l'absence d'appel à des services tiers permet d'éviter de trop nombreux chargements ainsi qu'une attente de réponse desdits services potentiellement source d'erreur.
Voici le rendu détaillé des principaux métriques (une version agrandie est jointe au présent repo) :
Global:   Network:  
Pistes d'amélioration techniques
Après analyse de l'audit Lighthouse, certains éléments techniques permettraient de gagner encore quelques millisecondes de chargement, afin d'améliorer l'expérience utilisateur :
•	les images actuelles sont livrées au format .SVG. Utiliser un format plus adapté au web (WebP, JPEG XR ou JPEG 2000) serait plus judicieux. On peut par ailleurs envisager, si d'autres images sont ajoutées, l'utilisation de spritesheets.
•	les scripts sont chargés dans leur version de travail. La minification permettrait de les alléger, ce qui constituerait un autre gain de temps.
•	concernant le code lui-même, si l'architecture MVC et la POO sont parfaitement adaptées au projet, l'utilisation d'ES5 rend la lisibilité parfois compliquée, avec la multiplication des Object.prototype.method().Basculer sur ES6 serait certes long mais permettrait une maintenance simplifiée et une clarté accrue du code.
•	les couleurs seraient à retravailler pour améliorer l'UX (expérience utilisateur) des personnes atteintes de troubles de la vue.
Pistes d'amélioration suite à l'audit d'une application concurrente : TodoList Me
Notre application n'est pas la seule sur le marché. Afin de proposer un produit le plus abouti possible, nous avons donc étudié de près, avec les mêmes méthodes que nous appliquons à notre rendu, un service concurrent. L'audit de ce dernier est en pièce jointe de ce rapport, nous étudierons simplement ici les éléments retenus qui pourraient venir implémenter notre application.
•	utilisation du drag-&-drop pour classer les todos
•	possibilité pour l'utilisateur d'exporter sa todolist dans un format imprimable
•	services tiers d'analyse et de suivi (attention, à utiliser avec modération, fort risque d'accroissement important des temps de chargement)
•	possibilité de connexion : actuellement, si le navigateur est fermé ou le cache vidé, l'utilisateur perd sa liste. Un système de connexion serait un plus, mais cela nécessite un travail en backend avec la création d'une BDD hébergée.
•	création de plusieurs listes, navigation entre celles-ci
•	explications un peu plus nombreuses concernant l'utilisation, interface globalement moins austère
 
## 5. Conclusion
L'application TodoList est légère et simple à utiliser. Trop peut-être, puisque dès la vidange du cache, les listes disparaissent. Il serait intéressant de trouver un compromis entre légèreté et assistance à l'utilisateur.
Le code quant à lui est rédigé dans une architecture moderne et claire, mais dans une syntaxe vieillissante et redondante. ES6 est bien plus clair, le suivi et le maintien n'en seront que plus aisés. Par ailleurs, le passage par un service de minification du code serait largement bénéfique.
La partie visuelle est un modèle de sobriété, mais le choix des couleurs ne permet pas de cibler le plus grand nombre. Un choix de thème personnalisé pourrait permettre à l'utilisateur d'adapter le rendu sans pour autant alourdir le code.
Si notre application n'est pas encore la meilleure, le chemin n'est plus très long pour s'approcher de la perfection. La comparaison avec les performances de notre concurrent démontre bien que le choix de ne pas faire appel à des services tiers de suivi et d'analyse est porteur, bien que cela nous ferme les portes d'une analyse plus en profondeur. La personnalisation évoquée précédemment peut être poussée avec la gestion de comptes utilisateurs, bien que le travail backend nécessaire soit conséquent, il semble que l'adaptation à l'utilisateur soit de plus en plus demandée.
Nous avons pu voir que l'application todolistme.net est bien moins performante que la notre et mériterait une mise à jour. Cependant il est important de constater qu'elle est bien plus complète en terme de fonctionnalités. En effet on peut:
•	Créer et catégoriser des listes de tâches
•	Trier les tâches
•	Mettre de côté les tâches pour le lendemain
•	Planifier des tâches
•	Impression des tâches
•	Partager sur les réseaux sociaux
•	Créer un compte et pourvoir enregistrer les données sur un serveur
Nous pouvons donc nous inspirer de ces fonctionnalités supplémentaires et les implémenter sur notre application.


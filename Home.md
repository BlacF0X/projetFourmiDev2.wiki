
# Simulation : évolution de colonies de fourmis

## Présentation du client 

Dr Entomologia est une entomologiste passionnée par les insectes et plus particulièrement les fourmis. Son travail consiste en l’étude des comportements dynamiques au sein d’un groupe d'insectes.

## Présentation du projet

### Contexte du projet:
Le Dr entomologia souhaiterait développer une simulation informatique qui permet de visualiser les comportements sociaux et l’organisation d’une colonie de fourmis dans un environnement virtuel pour affiner ses recherches.

### Besoin exprimé : 
* la recherche de nourriture : 
il va falloir créer une simulation ou les fourmis devront rechercher de la nourriture de façon autonome.

* les différents rôles dans la colonie : 
on va modéliser les différents rôles , catégories des fourmis comme par exemple les ouvrières , les soldats , la reine et les larves, chaque catégorie aura un comportement propre à lui et les fourmis pourront changer de rôle en fonction des besoins de la colonie.

* Gestion des menaces : 
les fourmis soldats doivent réagir quand une menace extérieurs pour protéger la colonie.




* Gestion des ressources: 
une simulation de collectes de ressources ( nourriture ) avec son stockage dans le nid avec une possibilité d'agrandir en fonction de la quantité de ressource disponible.


* Phéromones temporaire : les fourmis vont laisser derrière elle des traces de phéromones (temporaire) pour indiquer aux autres fourmis la position de la  nourriture ou des dangers

## Objectifs du client

* Le principal but du projet est de mettre en place une colonie de fourmis fonctionnelle, mais aussi interactive et modifiable. 

* Le client doit pouvoir choisir la taille de la colonie, la vitesse de développement de celle-ci, la quantité de nourriture se trouvant dans l’environnement de développement de la colonie et le taux de menace. 

* Il pourrait servir à tout d’abord se faire une idée du fonctionnement d’une colonie de fourmis en règle générale, mais aussi de pouvoir peut-être répondre à certaines questions du quotidiens que l'on pourrait se poser concernant ce domaine.

## Intervenants 
* La cliente est Dr. Entomologia
* Le prestataire, EPHEC-TI, est représenté par l’équipe 2TL2-5 composé de Breitenstein Lucas, Stocq Martin et Mertens corentin.

## Cibles / Utilisateurs
Le produit est destiné à l'usage exclusif du Dr. Entomologia et elle sera la seule utilisatrice


## demande fonctionnelles
* Les Fourmis doivent avoir différents rôles et il faut pouvoir gérer les interaction les unes avec les autres(ex : si 2 fourmis de colonies différentes se rencontres y a-t-il un combat ou pas?)
* Les fourmis devront communiqués des infos comme la trace a suivre pour atteindre la nourriture ou si un stock de nourriture est épuisé par phéromones
* Les fourmis devront rechercher et collecter de la nourriture 
* Les fourmis devront réagir aux menaces telles que d'autres fourmis ou une araignée
* La simulation devra geré les nids et leur evolution
* La simulation devra être une visualisation simple mais claire


## contraintes
La cliente souhaiterait un projet écrit en python, simple à comprendre et surtout bien documenté dans le cas où elle voudrait ajouter de nouvelles fonctionnalités plus tard.

## ergonomie
Le programme doit être simple à comprendre et ne pas prendre trop de ressources. Il doit utiliser un maximum de bibliothèques libres d'accès et gratuites. Elle souhaiterait aussi qu’un rapport sous forme de texte ou éventuellement de graphique soit fourni à la fin.

## Budget
Etant donné que les budgets alloués aux recherches sont parfois bas, elle aimerait utilisé le plus de bibliothèque open-source possible afin de minimiser les coûts d’un tel projet

## Délais
Le projet devra être fournis sous un délai de 8 semaines 

## MVP
Le premier jet viable consistera en un prototype d’une fourmis pouvant suivre et laisser une trace de phéromone et trouver sa nourriture
Le MVP sera affiché via une interface graphique

PS: conversation avec le client : https://chatgpt.com/share/670fa7c7-0c4c-8012-9a4a-c84a6716357e

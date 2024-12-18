## coverage des classes

![image](https://github.com/user-attachments/assets/88895535-36a6-40e5-b452-8412eb1771ac)

## program test

[test_coco.py](https://github.com/BlacF0X/projetFourmiDev2/blob/main/test_coco.py)

## bilan

Le fichier de test couvre la classe Colonie et permet de démontrer que la classe Colonie fonctionne de manière correcte.

La raison pour laquelle le code coverage n'est pas complet est du à la présence de nombreuse fonctions qui nécéssites de faire tourner la simulation entièrement pour pouvoir les tester, ce qui enlève le concept de test unitaire.

## tableau

| **Méthode**              | **Paramètres/État Initial**                                                                                                                                  | **Action**                                      | **Résultat Attendu**                                                                                      | **Cas Limite**                            |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------|
| `__init__`              | - `nbr_ants=0`<br>- `position=(0, 0)`<br>- `numero=1`                                                                                                      | Initialisation                                  | - `nbr_fourmis == 0`<br>- `position == (0, 0)`<br>- `angry == False`                                     | - `nbr_ants=0`<br>- Position à la frontière. |
| `calculate_radius`      | - `nbr_ants=0`<br>- `nbr_ants=10`<br>- `nbr_ants=1000`                                                                                                     | Appeler avec `10`                              | - Rayon = `10`                                                                                            | Aucun ou grand nombre de fourmis.         |
| `new_col`               | - `nbr_fourmis=3`<br>- `__stock_nourriture=10`                                                                                                             | Appeler                                        | Nouvelle colonie pas créée, car pas assez de ressources.                                                | Juste assez de fourmis et nourriture.     |
| `remove_one`            | - `nbr_fourmis=1`                                                                                                                                           | Supprimer une fourmi                           | - `nbr_fourmis == 0`<br>- `len(fourmis) == 0`                                                             | Nombre minimum de fourmis = 1.            |
| `action`                | - `__stock_nourriture=0`<br>- `larves=5`                                                                                                                   | Appeler                                        | - Pas de nouvelle larve, nourriture insuffisante.                                                         | Faible nourriture, larves > 0.            |
| `compute_princess_proba`| - `__stock_nourriture=10`, `nbr_fourmis=10`<br>- `__stock_nourriture=100`, `nbr_fourmis=1000`                                                               | Appeler                                        | - Probabilité > 1 pour faible fourmis et grande nourriture.<br>- Probabilité < 1 pour nombreux fourmis    | nouvelle reine/nulle. |
| `f_porte_action`        | - `fourmi.force=0`<br>- `besoin_nourriture=5`<br>- `life=10`<br>- `__stock_nourriture=5`                                                                   | Appeler                                        | - Nourriture ajoutée.<br>- Vie de la fourmi augmentée.                                                    | Force = 0, faible vie.                    |
| `f_not_porte_action`    | - `fourmi.besoin_nourriture=5`<br>- `life=5`<br>- `__stock_nourriture=5`                                                                                   | Appeler                                        | - Vie diminue car elle ne trouve pas de nourriture.                                                       | Vie de fourmi juste suffisante (1).       |
| `enemy_col_action`      | - `enemy_colonie.position=(700,400)`<br>- `enemy_colonie.radius=5`<br>- `enemy_colonie.reine.force=10`<br>- `nbr_fourmis=2`                                 | Interaction avec ennemi                       | - La colonie perd si force < ennemi.<br>- Position de l’ennemi ajoutée dans `pos_enemy`.                  | Rayon des colonies se chevauche.          |
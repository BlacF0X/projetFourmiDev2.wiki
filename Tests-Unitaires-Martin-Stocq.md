### Tests Unitaires de la Classe Reine

```python
import unittest
import random
from scripts.classes.reine import Reine

class TestReine(unittest.TestCase):
    def setUp(self):
        self.reine = Reine(speed=2.0, vie=100.0, rep_rate=0.7, ratio_besoin=0.1, force=22.0)
        random.seed(42)

    def test_initialisation(self):
        """Test que la reine est correctement initialisée avec les bonnes valeurs."""
        self.assertEqual(self.reine.speed, 2.0)
        self.assertEqual(self.reine.life, 100.0)
        self.assertEqual(self.reine.reproduction_rate, 0.7)
        self.assertEqual(self.reine.ratio, 0.1)
        self.assertEqual(self.reine.force, 22.0)

    def test_besoin_nourriture(self):
        """Test que le besoin de nourriture est correctement calculé."""
        self.assertEqual(self.reine.besoin_nourriture, 2.0 * 0.1)

    def test_create_princess(self):
        """Test que create_princess retourne une nouvelle reine avec des variations dans les gènes."""
        princess = self.reine.create_princess()

        # Test des variations dans les limites
        self.assertAlmostEqual(princess.speed, 2.0, delta=self.reine.gene_change_chance)
        self.assertAlmostEqual(princess.life, 100.0, delta=self.reine.gene_change_chance)
        self.assertAlmostEqual(princess.reproduction_rate, 0.7, delta=self.reine.gene_change_chance / 5)
        self.assertAlmostEqual(princess.ratio, 0.1, delta=self.reine.gene_change_chance)
        self.assertAlmostEqual(princess.force, 22.0, delta=self.reine.gene_change_chance * 5)

    def test_str_method(self):
        """Test que la méthode __str__ renvoie la bonne chaîne."""
        result = str(self.reine)
        expected = "vie : 100.0 || speed : 2.0 || reproduction_rate : 0.7 || ratio : 0.1"
        self.assertEqual(result, expected)

if __name__ == '__main__':
    unittest.main()

```

liens vers la classe Reine : https://github.com/BlacF0X/projetFourmiDev2/blob/coco/scripts/classes/reine.py 


### Coverage report 

![Capture d'écran 2024-12-17 114752](https://github.com/user-attachments/assets/63feee43-e2f5-4b50-b001-ee2887db51f6)


![Capture d'écran 2024-12-17 113201](https://github.com/user-attachments/assets/86056716-2af0-4c7d-a0c7-697aee390467)

### Bilan

Les tests ont permis de valider que la classe Reine fonctionne correctement, en couvrant des aspects essentiels tels que l'initialisation et la création de nouvelles reines. Quelques problèmes d'exécution liés aux chemins ont été rencontrés au début, mais une fois résolus, les tests ont réussi. Cela a renforcé la confiance dans la solidité du code, avec une couverture adéquate des méthodes principales.

### Tableau 

# Tableau des tests pour la classe `Reine`

| **Nom du test**             | **Attribut ou Méthode**         | **Valeur(s) testée(s)**                           | **Comportement attendu**                                                                 |
|------------------------------|----------------------------------|--------------------------------------------------|-----------------------------------------------------------------------------------------|
| `test_initialisation`        | `speed`, `life`, etc.           | Valeurs nominales (`speed=2.0`, `life=100`)      | Les attributs sont correctement initialisés.                                            |
| `test_initialisation_limites`| `speed`, `life`, `force`, etc.  | - Négatives (`speed=-1.0`, `life=-100.0`)        | Lever une exception ou gérer proprement les valeurs négatives.                         |
|                              |                                  | - Zéro (`speed=0.0`, `ratio_besoin=0.0`)         | Calcul ajusté, e.g., `besoin_nourriture=0.0`.                                           |
|                              |                                  | - Valeurs élevées (`speed=1e6`, `force=1e6`)     | Pas de crash ni comportement anormal.                                                  |
| `test_besoin_nourriture`     | `besoin_nourriture`             | `speed * ratio` (e.g., `2.0 * 0.1 = 0.2`)        | Vérifie le calcul nominal.                                                             |
|                              |                                  | Cas limite : `speed=0.0`, `ratio=0.0`            | Besoin attendu : `0.0`.                                                                |
|                              |                                  | Cas limite : `speed` ou `ratio` très élevé       | Pas de dépassement ni de bug (e.g., `inf`).                                            |
| `test_create_princess`       | `speed`, `life`, etc. (princess)| - Génération unique avec variations (±`gene_change_chance`) | Variations respectent les marges autorisées.                                           |
|                              |                                  | - Générations successives (x5)                   | Pas de dérive ni d'explosion des valeurs après plusieurs générations.                  |
|                              |                                  | - Attributs initiaux négatifs                    | Vérifie que les valeurs héritées restent cohérentes ou sont corrigées.                 |
| `test_str_method`            | `__str__` (format de sortie)    | Valeurs nominales                                | La chaîne générée correspond au format attendu.                                        |
|                              |                                  | Valeurs aberrantes (`life=-100`, `speed=None`)   | La méthode renvoie une chaîne lisible ou lève une exception si nécessaire.             |
| `test_robustesse_init`       | Initialisation (`__init__`)     | Entrées incorrectes (e.g., `speed="rapide"`)     | Une exception est levée pour les mauvais types ou valeurs incohérentes.               |
| `test_limites_create_princess`| Génération de princesses        | Attributs proches des bornes (e.g., `speed=0.01`) | Vérifie que la variation reste dans les marges autorisées sans dépasser les limites.    |



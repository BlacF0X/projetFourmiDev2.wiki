##  Spec 1 (class : Colonie ) 
    
      def __init__(self, reine: Reine, nbr_ants=0, position=(750, 400), numero=0):
        """
        Initialise une instance de la classe.

        Préconditions:
            
             nbr_ants (int) doit être >= 0.
             position est un tuple de deux entiers ou flottants représentant les coordonnées.
             numero (int) doit être >= 0.

        Postconditions:
             self.number est initialisé avec la valeur de `numero`.
             self.nbr_fourmis est initialisé avec la valeur de `nbr_ants`.
             self.__stock_nourriture est initialisé à 0.
             self.position est initialisé avec la valeur de `position`.
             self.__larves` est initialisé à 0.
             self.reine est associé à l'instance passée en argument.
             self.radius est initialisé à 10.
             self.angry est initialisé à `False`.
             self.larves est une liste vide.
             self.pos_nourriture est une liste vide.
             self.pos_enemy est une liste vide.
             self.larve_max est initialisé à 50.
        """
        self.number = numero
        self.nbr_fourmis = nbr_ants
        self.__stock_nourriture = 0
        self.position = position
        self.__larves = 0
        self.reine = reine
        self.radius = 10
        self.fourmis = []
        self.angry = False
        for i in range(self.nbr_fourmis):
            self.fourmis.append(
                Ouvriere(i, self.reine.speed, self.reine.life, self.position, ratio_besoin=self.reine.ratio,
                         force=self.reine.force))
        self.larves = []
        self.pos_nourriture = []
        self.pos_enemy = []
        self.larve_max = 50

liens vers la classe Colonie : https://github.com/BlacF0X/projetFourmiDev2/tree/coco/scripts/classes

##  Spec 2 (class : Larve ) 

        def __init__(self, speed, life, ratio, force, tm_to_spawn=100, reine=False):
        """
        Initialise une instance de la classe.

        Préconditions:
            speed (int ou float) doit être > 0.
            life (int ou float) doit être >= 0.
            ratio (float) doit être >= 0.
            force (int ou float) doit être >= 0.
            tm_to_spawn` (int) doit être >= 0.
           

        Postconditions:
            self.time_to_spawn est initialisé avec la valeur de `tm_to_spawn`.
            self.role est 'reine' si `reine` est True, sinon 'ouvriere'.
            self.speed est initialisé avec la valeur de `speed`.
            self.life est initialisé avec la valeur de `life`.
            self.ratio est initialisé avec la valeur de `ratio`.
            self.force est initialisé avec la valeur de `force`.
        """
        self.time_to_spawn = tm_to_spawn
        if reine:
            self.role = 'reine'
        else:
            self.role = 'ouvriere'
        self.speed = speed
        self.life = life
        self.ratio = ratio
        self.force = force

liens vers la classe Larves : https://github.com/BlacF0X/projetFourmiDev2/blob/coco/scripts/classes/larve.py

##  Spec 3 (class : nourriture ) 

      def __init__(self, quantite=3000):
      """
       Initialise une instance de la classe Nourriture.

    Préconditions:
        - `quantite` (int ou float) doit être >= 0.

    Postconditions:
        - `self.quantite_nourriture` est initialisé avec la valeur de `quantite`.
        - `self.position` est un tuple contenant deux entiers générés aléatoirement:
            - Le premier entier est dans l'intervalle [0, 1500].
            - Le deuxième entier est dans l'intervalle [0, 700].
    """
    self.quantite_nourriture = quantite
    self.position = (random.randint(0, 1500), random.randint(0, 700))

liens vers la classe nourriture : https://github.com/BlacF0X/projetFourmiDev2/blob/coco/scripts/classes/nourriture.py

##  Spec 4 (class : Reine ) 

     def __init__(self, speed=2.0, vie=100.0, rep_rate=0.7, ratio_besoin=0.1, force=22.0):
    """
    Initialise une instance de la classe.

    Préconditions:
        - `speed` (float) doit être > 0.
        - `vie` (float) doit être >= 0.
        - `rep_rate` (float) doit être dans l'intervalle [0, 1], il montre un taux de reproduction valide.
        - `ratio_besoin` (float) doit être >= 0.
        - `force` (float) doit être >= 0.

    Postconditions:
        - `self.life` est initialisé avec la valeur de `vie`.
        - `self.reproduction_rate` est initialisé avec la valeur de `rep_rate`.
        - `self.speed` est initialisé avec la valeur de `speed`.
        - `self.gene_change_chance` est initialisé à 0.1 (constante).
        - `self.ratio` est initialisé avec la valeur de `ratio_besoin`.
        - `self.besoin_nourriture` est calculé comme `speed * ratio_besoin`.
        - `self.force` est initialisé avec la valeur de `force`.
    """
    self.life = vie
    self.reproduction_rate = rep_rate
    self.speed = speed
    self.gene_change_chance = 0.1
    self.ratio = ratio_besoin
    self.besoin_nourriture = speed * ratio_besoin
    self.force = force

liens vers la classe Reine : https://github.com/BlacF0X/projetFourmiDev2/blob/coco/scripts/classes/reine.py

##  Spec 5 (class : nourriture ) 

      def remove_nourriture(self, quant):
    """
    Retire une quantité de nourriture.

    Préconditions:
        - `quant` (int ou float) doit être > 0.
        - `quant` doit être <= `self.quantite_nourriture`.

    Postconditions:
        - `self.quantite_nourriture` est diminué de la valeur de `quant`.
       
    """
        self.quantite_nourriture -= quant

liens vers la classe nourriture : https://github.com/BlacF0X/projetFourmiDev2/blob/coco/scripts/classes/nourriture.py


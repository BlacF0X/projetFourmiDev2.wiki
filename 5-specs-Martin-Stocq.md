1 )
    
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
             self.fourmis contient `nbr_ants` instances de la classe `Ouvriere`, initialisées avec les attributs de `reine`.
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

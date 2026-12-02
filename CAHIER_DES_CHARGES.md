# Cahier des charges 1 - Rine, planification d'itinéraires de bikepacking et d'ultra-distance

## Le contexte

Rine est une plateforme qui aide des cyclistes de bikepacking et d'ultra-distance à préparer leurs courses et leurs voyages, avec des checkpoints et des sections obligatoires. Elle compte 18 000 cyclistes inscrits. Chaque mois, ils préparent environ 2 500 itinéraires, la plupart dans deux pays voisins, sur des distances qui vont jusqu'à 2 000 km. Aujourd'hui, l'outil ne tient compte ni du terrain, ni du type de route, ni du dénivelé que le coureur accepte. L'été dernier, sur une course de 2 000 km, une quarantaine de coureurs ont été envoyés sur une piste impraticable à vélo chargé, et un coureur a abandonné, déshydraté, après être arrivé devant un point d'eau fermé. Vous êtes l'équipe RINE.

## La question du client

La directrice produit : "Jusqu'à quelle taille de carte, du département à l'Europe entière, la plateforme peut-elle encore calculer un itinéraire à checkpoints et son plan de ravitaillement dans les délais exigés plus bas ?"

## Les mots d'abord

- **Bikepacking** : voyage à vélo en autonomie, avec les bagages fixés sur le vélo, souvent sur des routes secondaires et des pistes.
- **Ultra-distance** : course à vélo de plusieurs centaines ou milliers de kilomètres, d'une seule traite, sans assistance.
- **Lieu** : un point nommé du catalogue (col, village, refuge, point d'eau, commerce), que le cycliste peut choisir comme checkpoint.
- **Checkpoint** : un lieu par lequel l'itinéraire doit passer, dans l'ordre imposé par la course ou choisi par le cycliste.
- **Section obligatoire** : une portion de route ou de piste imposée par l'organisateur, que l'itinéraire doit suivre en entier.
- **Point du réseau** : un carrefour ou une extrémité de route ou de piste.
- **Lien** : un tronçon de route ou de piste entre deux points du réseau. Il est à sens unique ou à double sens.
- **Coût d'un lien** : un nombre toujours positif, calculé pour un coureur donné à partir du temps de parcours estimé, du dénivelé positif et de sa préférence pour le type de surface et le type de voie.
- **Itinéraire** : la suite de liens qui relie le départ à l'arrivée en passant par tous les checkpoints et toutes les sections obligatoires.
- **Préférence de terrain** : le poids que le coureur donne à chaque type de surface (asphalte, gravier, piste, sentier) et à chaque type de voie.
- **Ravitaillement** : un lieu où le coureur peut refaire le plein d'eau ou de nourriture (point d'eau, commerce, refuge).
- **Couloir** : la bande de terrain de part et d'autre de l'itinéraire, devant le coureur, dans laquelle on cherche les ravitaillements.
- **Détour** : le temps, en minutes, nécessaire pour quitter l'itinéraire, atteindre un ravitaillement et revenir sur l'itinéraire.
- **Score d'un ravitaillement** : une note qui combine le détour, le type de point et son ouverture à l'heure de passage estimée. Un point fermé à l'heure de passage estimée n'est jamais proposé.
- **Autonomie** : la distance maximale, en kilomètres, que le coureur accepte de parcourir entre deux ravitaillements en eau.
- **Temps perdu** : la somme, en minutes, des détours et des durées d'arrêt d'un plan de ravitaillement.
- **Plan de ravitaillement** : la liste des arrêts choisis le long de l'itinéraire, du départ à l'arrivée.
- **Faute de frappe** : une lettre en trop, une lettre manquante ou une lettre remplacée dans le nom saisi.
- **Dénivelé positif (m D+)** : le total, en mètres, des montées d'un lien ou d'un itinéraire.
- **km** : kilomètre. **m** : mètre. **min** : minute. **ms** : milliseconde. **s** : seconde.
- **p95** : le temps sous lequel se trouvent 95 % des réponses mesurées.

## Les quatre briques

| Brique | Ce que la plateforme doit faire | Famille | Au moins deux approches parmi |
|---|---|---|---|
| Retrouver un lieu pour en faire un checkpoint | Le cycliste tape le nom d'un lieu, éventuellement avec des fautes de frappe. Critère : pour une saisie qui compte jusqu'à deux fautes de frappe, le lieu voulu figure dans les 5 premières suggestions, et la réponse arrive en moins de 100 ms au p95 à l'échelle moyenne. | Retrouver | tableau, Set, Map, dichotomie ; index inversé, index de trigrammes, distance de Levenshtein, index PostgreSQL pg_trgm |
| Proposer les meilleurs ravitaillements devant le coureur | En course, afficher les 10 ravitaillements de meilleur score parmi les candidats du couloir devant le coureur. La liste est recalculée à chaque kilomètre parcouru, car l'heure de passage estimée et donc les ouvertures changent. Critère : chaque recalcul prend moins de 50 ms au p95 à l'échelle moyenne. | Ordonner et prioriser | tri complet, tas binaire, file à seaux ; tas de taille K, quickselect |
| Tracer l'itinéraire entre deux checkpoints | Trouver, entre deux checkpoints consécutifs, le chemin de moindre coût pour le coureur, en suivant les sections obligatoires. Critère : le chemin rendu a le coût le plus faible possible, et il est calculé en moins de 2 s au p95 à l'échelle moyenne. | Parcourir un réseau | matrice, listes d'adjacence ou tableaux compacts ; Dijkstra simple, Dijkstra avec tas, A* |
| Planifier les arrêts de ravitaillement | Choisir les arrêts le long de l'itinéraire de sorte que la distance entre deux ravitaillements en eau ne dépasse jamais l'autonomie du coureur, en minimisant le temps perdu. Critère : l'autonomie n'est jamais dépassée ; le temps perdu dépasse de 5 % au plus celui du meilleur plan possible, vérifié à la petite échelle ; le plan est calculé en moins de 5 s à l'échelle moyenne. | Optimiser sous contrainte | plus proche voisin, insertion au meilleur endroit, 2-opt, recuit simulé ; glouton par ratio, programmation dynamique, backtracking |

## Les volumes et les trois échelles

| Échelle | Territoire | Lieux au catalogue | Points du réseau | Liens du réseau | Longueur de l'itinéraire | Ravitaillements candidats dans le couloir | Arrêts possibles le long de l'itinéraire |
|---|---|---|---|---|---|---|---|
| Petite | Un département | 2 000 | 5 000 | 12 000 | 200 km | 1 000 | 30 |
| Moyenne (le volume réel aujourd'hui) | Deux pays voisins | 50 000 | 500 000 | 1 200 000 | 2 000 km | 10 000 | 300 |
| Grande | L'Europe | 500 000 | 5 000 000 | 12 000 000 | 6 000 km | 100 000 | 3 000 |

## Les données

Le générateur, à graine fixe, produit les objets suivants. Il peut partir de données ouvertes de relief et de réseau routier.

- **Lieu** : identifiant, nom, type (col, village, refuge, point d'eau, commerce), latitude, longitude, altitude en m, pays.
- **Point du réseau** : identifiant, latitude, longitude, altitude en m.
- **Lien** : identifiant, point de départ, point d'arrivée, longueur en m, dénivelé positif en m, type de surface (asphalte, gravier, piste, sentier), type de voie (route principale, route secondaire, piste cyclable, chemin), à sens unique ou non.
- **Profil de coureur** : identifiant, vitesse moyenne sur le plat par type de surface en km/h, poids de chaque type de surface et de chaque type de voie, poids du dénivelé, autonomie en eau en km.
- **Course** : identifiant, date et heure de départ, liste ordonnée des checkpoints (des lieux), liste des sections obligatoires (des suites de liens).
- **Ravitaillement** : le lieu concerné, type, ce qu'il fournit (eau, nourriture, les deux), horaires d'ouverture par jour de la semaine, durée d'arrêt moyenne en min.
- **Saisie** : le texte tapé par le cycliste et le lieu qu'il voulait, pour vérifier les suggestions.
- **Position du coureur** : course, kilomètre parcouru, heure.

Les petites instances de référence, à résoudre à la main :

- Retrouver un lieu : 20 lieux et 5 saisies, dont 3 avec une ou deux fautes de frappe.
- Proposer les meilleurs ravitaillements : 15 candidats dans le couloir, dont 2 fermés à l'heure de passage estimée, et 3 ravitaillements à afficher.
- Tracer l'itinéraire : 10 points du réseau, 16 liens dont 2 à sens unique, 3 checkpoints et 1 section obligatoire, pour un profil de coureur donné.
- Planifier les arrêts : un itinéraire de 150 km, 8 arrêts possibles, une autonomie de 50 km.

## Ce qui reste libre

Le langage, la base, l'architecture.

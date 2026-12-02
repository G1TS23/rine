# Prédictions des briques RINE

Export de la session Claude Code (app de bureau), converti en Markdown.

---

### > Utilisateur

@"/Users/olivierfalahi/Documents/EFREI/M2/algorithmie comparative/rine/CAHIER_DES_CHARGES.md"
tu peux m'aider à remplir les prédictions des briques :

<pasted_content id="5528">
```
# Fiche de cadrage - rine

Algorithmie comparative - M2 Dev Manager Full Stack - EFREI Bordeaux - 2026-2027 - Alexandre STOPPINI

Copiez ce fichier à la racine du dépôt de votre équipe sous le nom `FICHE_DE_CADRAGE.md` puis remplissez-le ensemble. Il se pousse au plus tard le vendredi 27 novembre 2026 au soir. Un exemple rempli est dans `FICHE_DE_CADRAGE_exemple.md`.

Les choix de cette fiche sont ceux de l'équipe : les approches, les prédictions, les seuils. L'IA peut vous aider à la mettre en forme, pas à choisir à votre place. Remplacez chaque `...` ; une ligne incertaine vaut mieux qu'une case vide. Vous pourrez la corriger plus tard : dites-le dans un commit.

## 1. L'équipe

- Nom de l'équipe : rine
- Adresse du dépôt : https://github.com/G1TS23/rine

| Prénom et nom | Brique dont il ou elle est responsable |
| --- | --- |
| Olivier Falahi | Brique1/Brique4|
| Tanguy Pisano | Brique2|
| Théo Gillet | Brique3|

En trio, chacun est responsable d'au moins une brique ; en duo, chacun en a deux. Le responsable porte les commits, l'ADR et les questions de sa brique : au pitch du 5 mars, c'est lui qui répond.

## 2. Le sujet

- Le sujet choisi (1 pour le sujet libre ; 2, 3, 4 ou 5) : 1, le sujet libre.
- Le client, en une ligne (l'entreprise, son activité) : Rine, plateforme de planification d'itinéraires de bikepacking et d'ultra-distance, 18 000 cyclistes inscrits, environ 2 500 itinéraires préparés par mois.
- Sa question, telle que le cahier des charges la pose : "Jusqu'à quelle taille de carte, du département à l'Europe entière, la plateforme peut-elle encore calculer un itinéraire à checkpoints et son plan de ravitaillement dans les délais exigés plus bas ?"
- Ce que votre application vise à lui faire gagner, chiffré (la mesure le confirmera ou non) : tenir les quatre seuils à l'échelle moyenne (deux pays, 500 000 points et 1 200 000 liens du réseau, itinéraire de 2 000 km), et donner par la mesure, brique par brique, le volume où le premier seuil casse entre 500 000 et 5 000 000 points du réseau.

Sujet libre : votre cahier des charges est dans `CAHIER_DES_CHARGES.md`, à la racine du dépôt.

## 3. Les données

- D'où elles viennent : votre générateur, dans `bench/`, écrit avec le prompt de votre sujet (`PROMPT_GENERATEUR.md`) ; sa graine : 3469f91a472ca9b70b309df89d648d7c1abfcd8425ca319bd76e39cac893a786
- Si vous partez de données ouvertes : la source et la licence : ...

| Échelle | Ce qu'elle représente | Les volumes (ceux du cahier des charges) |
| --- | --- | --- |
| Petite | un département | 2 000 lieux, 5 000 points et 12 000 liens du réseau, itinéraire de 200 km, 1 000 ravitaillements dans le couloir, 30 arrêts possibles |
| Moyenne | deux pays voisins, le volume réel aujourd'hui | 50 000 lieux, 500 000 points et 1 200 000 liens, itinéraire de 2 000 km, 10 000 ravitaillements dans le couloir, 300 arrêts possibles |
| Grande | l'Europe | 500 000 lieux, 5 000 000 points et 12 000 000 liens, itinéraire de 6 000 km, 100 000 ravitaillements dans le couloir, 3 000 arrêts possibles |

## 4. Les quatre briques

Une section par brique. Les deux approches se choisissent dans la liste du cours de la famille, recopiée dans votre cahier des charges ; une troisième peut venir d'ailleurs (un moteur de recherche dédié, une bibliothèque, une base de graphes), mesurée comme les autres. La prédiction s'écrit maintenant, avant toute mesure : une prédiction fausse ne coûte rien, elle se compare à la mesure dans l'ADR.

### Brique 1 - Retrouver : retrouver un lieu pour en faire un checkpoint

| | |
| --- | --- |
| Le besoin du client, en une phrase | Le cycliste tape le nom d'un lieu (col, village, refuge, point d'eau, commerce), éventuellement avec des fautes de frappe, pour en faire un checkpoint. |
| Le critère d'acceptation (le seuil chiffré) | Jusqu'à deux fautes de frappe, le lieu voulu est dans les 5 premières suggestions ; réponse en moins de 100 ms au p95 à l'échelle moyenne. |
| La taille du problème aux trois échelles | petite : 2 000 lieux ; moyenne : 50 000 ; grande : 500 000 |
| Approche A | Map |
| Approche B | index de trigrammes |
| Une troisième approche, si vous en mesurez une | distance de Levenshtein|
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | trigrammes gagne à l'échelle Y, parce que sa complexité est Z, contre W pour l'autre. À l'échelle V, je pense que … casse.|
| L'instance de référence : sa taille, ce qu'elle doit piéger | 20 lieux et 5 saisies, dont 3 avec une ou deux fautes de frappe ; les suggestions attendues écrites à la main. Ce qu'elle piège en plus : [à trancher par l'équipe]. |
| Le ou la responsable | Olivier|

### Brique 2 - Ordonner et prioriser : proposer les meilleurs ravitaillements devant le coureur

| | |
| --- | --- |
| Le besoin du client, en une phrase | En course, afficher les 10 ravitaillements de meilleur score parmi les candidats du couloir devant le coureur, recalculés à chaque kilomètre. |
| Le critère d'acceptation (le seuil chiffré) | Chaque recalcul en moins de 50 ms au p95 à l'échelle moyenne ; un point fermé à l'heure de passage estimée n'est jamais proposé. |
| La taille du problème aux trois échelles | petite : 1 000 candidats dans le couloir ; moyenne : 10 000 ; grande : 100 000 (K = 10) |
| Approche A | quickselect|
| Approche B | tas de taille K|
| Une troisième approche, si vous en mesurez une | tas binaire|
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | quickselect gagne à l'échelle Y, parce que sa complexité est Z, contre W pour l'autre. À l'échelle V, je pense que … casse.|
| L'instance de référence : sa taille, ce qu'elle doit piéger | 15 candidats dans le couloir, dont 2 fermés à l'heure de passage estimée, et 3 ravitaillements à afficher. Ce qu'elle piège en plus : [à trancher par l'équipe]. |
| Le ou la responsable | Tanguy |

### Brique 3 - Parcourir un réseau : tracer l'itinéraire entre deux checkpoints

| | |
| --- | --- |
| Le besoin du client, en une phrase | Trouver, entre deux checkpoints consécutifs, le chemin de moindre coût pour le coureur, en suivant les sections obligatoires. |
| Le critère d'acceptation (le seuil chiffré) | Le chemin rendu a le coût le plus faible possible ; calculé en moins de 2 s au p95 à l'échelle moyenne. |
| La taille du problème aux trois échelles | petite : 5 000 points et 12 000 liens ; moyenne : 500 000 et 1 200 000 ; grande : 5 000 000 et 12 000 000 |
| Approche A | Dijkstra avec tas|
| Approche B | A* |
| Une troisième approche, si vous en mesurez une | Dijkstra simple|
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | A* gagne à l'échelle Y, parce que sa complexité est Z, contre W pour l'autre. À l'échelle V, je pense que … casse.|
| L'instance de référence : sa taille, ce qu'elle doit piéger | 10 points du réseau, 16 liens dont 2 à sens unique, 3 checkpoints et 1 section obligatoire, pour un profil de coureur donné. Ce qu'elle piège en plus : [à trancher par l'équipe]. |
| Le ou la responsable | Théo|

### Brique 4 - Optimiser sous contrainte : planifier les arrêts de ravitaillement

| | |
| --- | --- |
| Le besoin du client, en une phrase | Choisir les arrêts le long de l'itinéraire sans que la distance entre deux ravitaillements en eau dépasse l'autonomie du coureur, en minimisant le temps perdu. |
| Le critère d'acceptation (le seuil chiffré) | L'autonomie n'est jamais dépassée ; le temps perdu dépasse de 5 % au plus celui du meilleur plan, vérifié à la petite échelle ; plan calculé en moins de 5 s à l'échelle moyenne. |
| La taille du problème aux trois échelles | petite : 30 arrêts possibles sur 200 km ; moyenne : 300 sur 2 000 km ; grande : 3 000 sur 6 000 km |
| Approche A | programmation dynamique |
| Approche B | plus proche voisin|
| Une troisième approche, si vous en mesurez une | backtracking|
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | plus proche voisin gagne à l'échelle Y, parce que sa complexité est Z, contre W pour l'autre. À l'échelle V, je pense que … casse.|
| L'instance de référence : sa taille, ce qu'elle doit piéger | Un itinéraire de 150 km, 8 arrêts possibles, une autonomie de 50 km ; le meilleur plan calculé à la main. Ce qu'elle piège en plus : [à trancher par l'équipe]. |
| Le ou la responsable | Olivier|

Si votre brique 4 est un problème de chargement (le sac à dos), la valeur des éléments n'est pas partout égale à leur poids : sinon, tous les rapports valeur sur poids valent 1 et le glouton par ratio ne départage rien.

## 5. Le premier sprint, jusqu'au 2 décembre

Un ticket est une tâche qu'une personne finit en une séance au plus. Il est fini quand son test passe, que son responsable l'explique sans l'IA et que le journal IA est à jour.

| Ticket | Brique | Qui | Fini quand |
| --- | --- | --- | --- |
| R001 | Brique1 | Olivier | le test de l'instance de référence échoue tant que la brique n'existe pas |
| R002 | Brique2 | Tanguy | le test de l'instance de référence échoue tant que la brique n'existe pas |
| R003 | Brique3 | Théo | le test de l'instance de référence échoue tant que la brique n'existe pas |
| R004 | Brique4 | Olivier | le test de l'instance de référence échoue tant que la brique n'existe pas |

Les sprints suivants se planifient dans `BACKLOG.md`, au début de chaque séance.

## 6. L'IA dans l'équipe

- Le ou les outils que l'équipe utilise : Claude Code pour Olivier ; Cursor pour Théo ; Claude Code pour Tanguy.
- Le fichier de contexte que vous donnez à l'IA (`CLAUDE.md`, `AGENTS.md` ou un texte à coller en tête de chaque conversation) et son chemin dans le dépôt : `AGENTS.md`, à la racine, lu par Claude Code via `CLAUDE.md` et collé en tête de chaque conversation avec un chat.
- Où vous commitez l'export complet de vos conversations, à chaque séance : `conversations-ia/`, un fichier par conversation (voir `conversations-ia/README.md`).
- Une règle que l'équipe s'impose avec l'IA, en plus de celles du cours : chaque PR doit avoir au moins une review avant d'être merge.

## 7. Vos questions pour le 2 décembre

- Peut-on suivre les tickets dans les issues et le GitHub Project du dépôt (une milestone par sprint, un label par brique), avec un `BACKLOG.md` qui renvoie aux issues ?
- [à compléter par l'équipe]

```
</pasted_content id="5528">


---

### > Claude

La fiche le précise : les prédictions doivent venir de l'équipe. Je vous donne donc les complexités et les ordres de grandeur, avec pour chaque brique une phrase brouillon à valider ou à contredire. Hypothèse de calcul : environ 10⁸ opérations simples par seconde en JS/Java, à peu près 10 fois moins en Python.

---

### Brique 1 : Map / trigrammes / Levenshtein

- **Map** : recherche en O(1), mais uniquement sur le nom exact (ou normalisé). Avec une seule faute de frappe, elle ne trouve rien. Elle sera donc rapide mais échouera sur le critère des 5 premières suggestions, et ce dès la petite échelle.
- **Levenshtein en balayage** : O(n · L²), avec L ≈ 15 caractères. Cela donne 50 000 × 225 ≈ 10⁷ opérations à l'échelle moyenne, soit 10 à 100 ms selon le langage. À l'échelle grande, on passe à 10⁸, soit plusieurs centaines de ms, ce qui casse le seuil de 100 ms. Avec une bande limitée à k = 2 fautes, on descend à O(n · L · k).
- **Trigrammes** : on récupère les candidats qui partagent des trigrammes avec la saisie, puis on les classe, éventuellement avec Levenshtein sur ce petit lot. Le coût dépend de la longueur des listes associées à chaque trigramme, pas de n directement. Point faible : une faute détruit jusqu'à 3 trigrammes, donc un nom court avec 2 fautes peut ne plus partager aucun trigramme.

> Brouillon : *« L'index de trigrammes, combiné à un classement par Levenshtein, gagne aux trois échelles, parce qu'il ne compare que les candidats qui partagent des trigrammes (quelques centaines) au lieu des n lieux, soit O(n · L²) pour le balayage. La Map est la plus rapide mais ne retrouve aucun nom mal tapé. À l'échelle grande, je pense que le balayage Levenshtein casse (environ 10⁸ opérations). »*

**Piège possible pour l'instance** : un nom court (« Col du Lys ») tapé avec 2 fautes, et deux lieux presque homonymes (« Saint-Jean » / « St Jean »).

### Brique 2 : quickselect / tas de taille K / tas binaire

Avec n = 10 000 et K = 10 :
- **tas de taille K** : O(n log K) ≈ 10 000 × 3,3 ≈ 3·10⁴ comparaisons, en une seule passe ;
- **quickselect** : O(n) en moyenne, plus le tri des K éléments retenus. Il demande une copie du tableau, et tombe à O(n²) dans le pire cas, par exemple quand beaucoup de scores sont égaux ;
- **tas binaire complet** : construction en O(n), puis K extractions en O(log n).

À 100 000 candidats, les trois restent autour de la milliseconde. Ce qui coûtera le plus, c'est le calcul du score pour chaque candidat (heure de passage, horaires d'ouverture), en O(n), et non la sélection elle-même. Vu votre modèle, attendez-vous à ce que quickselect ne gagne pas nettement.

> Brouillon : *« Les trois approches tiennent les 50 ms aux trois échelles. Le tas de taille K devrait légèrement gagner (O(n log K), une passe, pas de copie) contre quickselect (O(n) en moyenne, mais une copie et un pire cas en O(n²) quand les scores sont égaux). L'écart sera faible devant le coût du calcul des scores. Je pense qu'aucune ne casse, même à l'échelle grande. »*

**Piège possible** : des scores à égalité au rang K, et un point ouvert à l'heure actuelle mais fermé à l'heure de passage estimée.

### Brique 3 : Dijkstra simple / avec tas / A*

- **Dijkstra simple** : O(V²). Cela fait 25·10⁶ à la petite échelle, ce qui passe. À l'échelle moyenne, 2,5·10¹¹, soit des minutes voire des heures : il casse dès cette échelle.
- **Dijkstra avec tas** : O((V+E) log V) ≈ 1,7·10⁶ × 19 ≈ 3·10⁷ opérations à l'échelle moyenne, soit moins d'une seconde. À l'échelle grande, ≈ 4·10⁸, donc plusieurs secondes : il casse probablement.
- **A*** : même pire cas, mais il explore moins de nœuds. L'heuristique doit être admissible pour garantir le coût minimal. Le coût n'est pas une distance (il dépend des poids de terrain et du dénivelé), il faut donc prendre la distance à vol d'oiseau multipliée par le plus petit coût possible par mètre. Plus les poids du coureur sont dispersés, plus l'heuristique est lâche et plus le gain fond. Comptez 2 à 5 fois moins de nœuds explorés, pas 100.
- À l'échelle grande, la mémoire compte aussi : 12 M liens stockés sous forme d'objets coûtent cher, des tableaux compacts deviennent probablement nécessaires.

> Brouillon : *« A* gagne aux échelles moyenne et grande, parce qu'il explore une fraction des nœuds explorés par Dijkstra avec tas, à complexité O((V+E) log V) identique, contre O(V²) pour Dijkstra simple. Je pense que Dijkstra simple casse dès l'échelle moyenne et que Dijkstra avec tas casse à l'échelle grande. »*

**Piège possible** : le chemin le plus court en km n'est pas le moins coûteux (un raccourci en sentier que le profil pénalise), un sens unique qui rend le retour plus long, et une section obligatoire à suivre dans un sens imposé.

### Brique 4 : programmation dynamique / plus proche voisin / backtracking

Attention, votre modèle dit « plus proche voisin gagne », et c'est probablement faux :
- **programmation dynamique** : les arrêts sont ordonnés le long de l'itinéraire, chaque état ne regarde que les arrêts situés à moins d'une autonomie. On est en O(n · w), au pire O(n²). À l'échelle grande, 3 000² ≈ 9·10⁶ opérations : c'est instantané, et le plan est **optimal**.
- **plus proche voisin** (en pratique, « prendre l'arrêt suivant atteignable ») : O(n), rapide, mais rien ne garantit l'écart de 5 % ;
- **backtracking** : O(2ⁿ). 2⁸ = 256 sur l'instance de référence, 2³⁰ ≈ 10⁹ à la petite échelle (tenable seulement avec un bon élagage). À l'échelle moyenne, c'est impossible.
- **Point délicat à anticiper** : chaque arrêt retarde l'heure de passage, donc change les ouvertures des arrêts suivants. Si l'état de la programmation dynamique ne contient que le dernier arrêt, elle n'est plus exacte. Il faut décider si vous l'ignorez (on suppose les horaires fixés) ou si vous ajoutez le temps à l'état.

> Brouillon : *« La programmation dynamique gagne aux trois échelles : elle est exacte et en O(n · w), au pire O(n²), ce qui fait environ 10⁷ opérations à l'échelle grande. Le plus proche voisin est plus rapide (O(n)) mais je pense qu'il dépasse les 5 % de temps perdu. Je pense que le backtracking (O(2ⁿ)) casse dès l'échelle moyenne. »*

**Piège possible** : un arrêt avec un petit détour placé juste avant la limite d'autonomie, alors que le meilleur plan en prend un plus tôt. Le glouton se fait alors piéger. Ajoutez un arrêt qui ne fournit que de la nourriture, qui ne compte donc pas pour l'eau.

---

Les chiffres absolus dépendent de votre langage : ce sont eux que la mesure viendra confirmer ou contredire dans l'ADR.

---

### > Utilisateur

tu peux faire une recherche sur des données ouvertes que nous pourrions utiliser (j'avais vu https://www.cyclosm.org/)

---

### > Claude

CyclOSM n'est pas une source de données : c'est un **style de carte**, un rendu des données OpenStreetMap sous forme de tuiles d'image ([wiki OSM](https://wiki.openstreetmap.org/wiki/CyclOSM), [cyclosm.org](https://cyclosm.org/)). Un algorithme ne peut rien calculer sur ces tuiles. En revanche, tout ce que CyclOSM affiche (surface, type de voie, points d'eau) vient d'OSM, et c'est OSM qu'il vous faut.

### Ce que je recommande

| Besoin | Source | Licence | Ce qu'elle donne |
|---|---|---|---|
| Réseau, lieux, ravitaillements | **OpenStreetMap**, extraits `.osm.pbf` de [Geofabrik](https://download.geofabrik.de/europe.html), disponibles par pays et par département | ODbL (citer « © les contributeurs d'OpenStreetMap ») | Pour les liens : `highway` (type de voie), `surface`, `oneway`, `tracktype`. Pour les lieux : `mountain_pass`, `place=village`, `amenity=drinking_water`, `shop`, `tourism=alpine_hut`, et les horaires dans `opening_hours` |
| Relief (altitude, D+) | **Copernicus DEM GLO-30**, maillage de 30 m, sur [AWS sans compte](https://registry.opendata.aws/copernicus-dem/) ou sur le [Copernicus Data Space](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) | Licence Copernicus gratuite, citation de la source obligatoire ([texte](https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/Data/DEM/resources/license/License-COPDEM-30.pdf)) | Couvre toute l'Europe, donc les trois échelles avec une seule source |
| Option France, plus précise | **IGN RGE ALTI** (1 m) et **BD TOPO** | Licence Etalab 2.0 ([geoservices.ign.fr](https://geoservices.ign.fr/rgealti)) | Utile seulement si vous voulez un département très réaliste. Inutile pour l'Europe |

### Deux pièges à connaître avant de vous lancer

1. **Les volumes réels ne collent pas au cahier des charges.** L'extrait France fait à lui seul environ 4,8 Go, soit des dizaines de millions de nœuds OSM. Même en ne gardant que les carrefours, un département dépasse largement les 5 000 points de la petite échelle. Ma recommandation : servez-vous d'OSM pour **calibrer** le générateur (proportions de surfaces, D+ par km, densité de points d'eau, longueur des liens), puis générez des graphes synthétiques aux tailles exactes du cahier, à graine fixe. Un département réel, simplifié, peut servir de contrôle de vraisemblance.
2. **`opening_hours` est peu renseigné dans OSM**, en particulier pour les points d'eau. Le générateur devra inventer des horaires plausibles. C'est d'ailleurs ce qui permet de construire le scénario du « point d'eau fermé » décrit dans le cahier des charges.

**Outils utiles (en Python)** : `osmium` ou `pyrosm` pour lire les `.pbf`, et `rasterio` pour lire l'altitude. Ce sont des dépendances, donc à valider en équipe.

Pour la ligne « données ouvertes » de la fiche, une formulation possible : *« OpenStreetMap via Geofabrik (ODbL) pour calibrer le réseau, les lieux et les ravitaillements ; Copernicus DEM GLO-30 (licence Copernicus, gratuite avec citation) pour le relief. »* À vous de décider si vous retenez cette option.

Je n'ai rien téléchargé. Je n'ai pas vérifié non plus le taux de remplissage réel de `opening_hours` ni la taille des extraits par département.

Sources :
- [CyclOSM, wiki OSM](https://wiki.openstreetmap.org/wiki/CyclOSM)
- [cyclosm.org](https://cyclosm.org/)
- [Geofabrik Europe](https://download.geofabrik.de/europe.html)
- [Copernicus DEM, Data Space](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM)
- [Licence COPDEM 30](https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/Data/DEM/resources/license/License-COPDEM-30.pdf)
- [Copernicus DEM sur AWS](https://registry.opendata.aws/copernicus-dem/)
- [IGN RGE ALTI](https://geoservices.ign.fr/rgealti)
- [RGE sur data.gouv.fr](https://www.data.gouv.fr/fr/datasets/referentiel-a-grande-echelle-rge/)

---

### > Utilisateur

tu peux m'aider à remplir 'ce qu'elle doit piéger' pour chaque brique

---

### > Claude

Voici des pièges que vous pouvez reprendre tels quels ou adapter. Chacun vise une approche précise ou une règle du cahier des charges. Le choix final reste celui de l'équipe.

### Brique 1 : retrouver un lieu
> Ce qu'elle piège en plus : une saisie exacte mais sans accents ni majuscules (« col de la croix de fer »), qui fait échouer une Map sans normalisation ; un nom court avec 2 fautes (« Lys » tapé « Lus »), qui perd presque tous ses trigrammes ; deux lieux presque homonymes (« Saint-Jean » et « Saint-Jeannet »), pour vérifier le classement dans les 5 premiers ; une inversion de deux lettres, qui compte pour 2 fautes selon la définition du cahier.

### Brique 2 : meilleurs ravitaillements
> Ce qu'elle piège en plus : un des 2 points fermés a le meilleur score brut, ce qui fait échouer une approche qui filtre après la sélection ; un point ouvert maintenant mais fermé à l'heure de passage, et un autre fermé maintenant mais ouvert à l'heure de passage ; une égalité de score au 3e rang, départagée par une règle fixée (plus petit détour, puis identifiant), car quickselect ne garantit pas l'ordre ; un candidat déjà derrière le coureur ; une heure de passage après minuit, qui change le jour de la semaine.

### Brique 3 : itinéraire entre checkpoints
> Ce qu'elle piège en plus : le chemin le plus court en km n'est pas le moins coûteux (sentier pénalisé ou fort D+) ; un sens unique qui interdit le chemin le plus direct ; la section obligatoire, absente du chemin optimal sans contrainte, à suivre dans le sens imposé ; un lien à double sens dont le D+ diffère selon le sens ; une piste cyclable de poids inférieur à 1, qui rend fausse une heuristique A* naïve (distance divisée par la vitesse) et donne un chemin non optimal.

### Brique 4 : planifier les arrêts
> Ce qu'elle piège en plus : un placement des arrêts où le glouton (prendre l'arrêt le plus proche, ou aller le plus loin possible) rend un plan plus de 5 % au-dessus de l'optimal calculé à la main ; un arrêt qui ne fournit que de la nourriture et ne compte pas pour l'eau ; un arrêt fermé à l'heure de passage ; deux arrêts séparés d'exactement 50 km, pour trancher entre ≤ et < ; une variante à part avec un trou de plus de 50 km sans point d'eau, où l'algorithme doit répondre « aucun plan possible » au lieu de dépasser l'autonomie.

Deux règles sont à fixer en équipe avant d'écrire les valeurs attendues à la main :
- **Brique 2** : la règle qui départage les égalités de score.
- **Brique 4** : si le départ et l'arrivée comptent comme des points d'eau.

---

### > Utilisateur

tu peux m'aider sur les deux regles, mon équipe n'est pas dispo pour l'instant

---

### > Claude

Voici ce que je recommande. Notez-le dans la fiche comme **hypothèse provisoire, à valider par l'équipe**, et dites-le dans le commit, comme la fiche le demande.

### Brique 2 : départager les égalités de score

**Règle proposée** : classer par score décroissant, puis par détour croissant, puis par identifiant croissant.

- **Le détour en second critère** : à score égal, c'est le critère que le coureur ressent le plus, puisque c'est du temps perdu.
- **L'identifiant en dernier** : il rend l'ordre totalement déterministe. Quickselect, le tas de taille K et le tas complet rendront donc exactement la même liste, et le test pourra comparer la sortie au résultat attendu sans ambiguïté.
- **Conséquence pour le code** : les trois approches utilisent le même comparateur, écrit une seule fois. Si les scores sont des nombres à virgule, arrondissez-les (par exemple à 3 décimales) ou passez-les en entiers avant de les comparer, sinon deux scores « égaux » peuvent différer d'un epsilon.

### Brique 4 : le départ et l'arrivée

**Règle proposée** :
- **Départ** : il compte comme un point d'eau au km 0, avec un temps perdu nul, car le coureur part bidons pleins. Sans cette règle, l'autonomie n'a pas de point de départ.
- **Arrivée** : elle sert de borne finale, et la distance entre le dernier arrêt en eau et l'arrivée doit rester inférieure ou égale à l'autonomie. Elle n'est pas un arrêt et n'ajoute aucun temps perdu.
- **Bornes** : une distance exactement égale à l'autonomie est autorisée (≤), ce qui règle aussi le piège des 50 km.

**Vérification rapide sur l'instance de référence** (150 km, autonomie de 50 km) : avec cette règle, il faut **au moins 2 arrêts en eau**, un vers le km 50 et un vers le km 100. Placez les 8 arrêts possibles de façon à laisser plusieurs combinaisons valides, sinon l'optimisation n'a rien à départager.

Formulation possible pour la fiche :
> Égalités (brique 2) : score décroissant, puis détour croissant, puis identifiant croissant. Bornes (brique 4) : le départ vaut un point d'eau au km 0, l'arrivée impose un dernier écart ≤ autonomie, sans temps perdu ni pour l'un ni pour l'autre. Hypothèses provisoires, à valider par l'équipe.

---

### > Utilisateur

je dois m'être où ces regles ?

---

### > Claude

Mettez chaque règle dans la ligne **« L'instance de référence »** du tableau de sa brique, juste après « Ce qu'elle piège en plus ». C'est là qu'elles servent : les résultats attendus que vous écrirez à la main en dépendent.

**Brique 2**, ligne « L'instance de référence », à ajouter à la fin :
> Règle d'égalité : score décroissant, puis détour croissant, puis identifiant croissant (hypothèse provisoire, à valider par l'équipe).

**Brique 4**, même ligne, à ajouter à la fin :
> Bornes : le départ vaut un point d'eau au km 0, l'arrivée impose un dernier écart ≤ autonomie, sans temps perdu ni pour l'un ni pour l'autre (hypothèse provisoire, à valider par l'équipe).

Plus tard, quand l'équipe les aura validées, elles iront aussi dans l'ADR de chaque brique, car ce sont des décisions de conception. Ajoutez aussi un rappel en commentaire dans le test de l'instance de référence (tickets R002 et R004), pour expliquer pourquoi le résultat attendu est celui-là.

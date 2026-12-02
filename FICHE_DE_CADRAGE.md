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
- Si vous partez de données ouvertes : la source et la licence : OpenStreetMap via Geofabrik (ODbL) pour calibrer le réseau, les lieux et les ravitaillements ; Copernicus DEM GLO-30 (licence Copernicus, gratuite avec citation) pour le relief.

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
| Approche B | trigrammes + classement Levenshtein|
| Une troisième approche, si vous en mesurez une | distance de Levenshtein|
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | L'index de trigrammes, combiné à un classement par Levenshtein, gagne aux trois échelles, parce qu'il ne compare que les candidats qui partagent des trigrammes (quelques centaines) au lieu des n lieux, soit O(c · L²) et O(n · L²) pour le balayage. La Map est la plus rapide mais ne retrouve aucun nom mal tapé. À l'échelle grande, je pense que le balayage Levenshtein casse (environ 10⁸ opérations).|
| L'instance de référence : sa taille, ce qu'elle doit piéger | 20 lieux et 5 saisies, dont 3 avec une ou deux fautes de frappe ; les suggestions attendues écrites à la main. Ce qu'elle piège en plus : une saisie exacte mais sans accents ni majuscules (« col de l'echelle »), qui fait échouer une Map sans normalisation ; un nom court avec 2 fautes (« Lys » tapé « Lu »), qui perd presque tous ses trigrammes ; deux lieux presque homonymes (« Saint-Jean » et « Saint-Jeannet »), pour vérifier le classement dans les 5 premiers ; une inversion de deux lettres, qui compte pour 2 fautes selon la définition du cahier. Règle : une majuscule ou un accent manquant ne compte pas comme une faute |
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
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | Les trois approches tiennent les 50 ms aux trois échelles. Le tas de taille K devrait légèrement gagner (O(n log K), une passe, pas de copie) contre quickselect (O(n) en moyenne, mais une copie et un pire cas en O(n²) quand les scores sont égaux). L'écart sera faible devant le coût du calcul des scores. Une partition en trois parts (plus petit, égal, plus grand) évite le pire cas de quickselect avec des scores égaux. Je pense qu'aucune ne casse, même à l'échelle grande.|
| L'instance de référence : sa taille, ce qu'elle doit piéger | 15 candidats dans le couloir, dont 2 fermés à l'heure de passage estimée, et 3 ravitaillements à afficher. Ce qu'elle piège en plus : un des 2 points fermés a le meilleur score brut, ce qui fait échouer une approche qui filtre après la sélection ; un point ouvert maintenant mais fermé à l'heure de passage, et un autre fermé maintenant mais ouvert à l'heure de passage ; une égalité de score au 3e rang, départagée par une règle fixée (plus petit détour, puis identifiant), car quickselect ne garantit pas l'ordre ; un candidat déjà derrière le coureur ; une heure de passage après minuit, qui change le jour de la semaine. Règle d'égalité : score décroissant, puis détour croissant, puis identifiant croissant (hypothèse provisoire, à valider par l'équipe). |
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
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | A* gagne avec une heuristique de distance à vol d'oiseau × coût minimal par km aux échelles moyenne et grande, parce qu'il explore une fraction des nœuds explorés par Dijkstra avec tas, à complexité O((V+E) log V) identique, contre O(V²) pour Dijkstra simple. Je pense que Dijkstra simple casse dès l'échelle moyenne et que Dijkstra avec tas casse à l'échelle grande (volume de rupture : 2 000 000 points).|
| L'instance de référence : sa taille, ce qu'elle doit piéger | 10 points du réseau, 16 liens dont 2 à sens unique, 3 checkpoints et 1 section obligatoire, pour un profil de coureur donné. Ce qu'elle piège en plus : le chemin le plus court en km n'est pas le moins coûteux (sentier pénalisé ou fort D+) ; un sens unique qui interdit le chemin le plus direct ; la section obligatoire, absente du chemin optimal sans contrainte, à suivre dans le sens imposé ; une piste cyclable de poids inférieur à 1, qui rend fausse une heuristique A* naïve (distance divisée par la vitesse) et donne un chemin non optimal. |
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
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | La programmation dynamique gagne aux trois échelles : elle est exacte et en O(n · w), au pire O(n²), ce qui fait environ 10⁷ opérations à l'échelle grande. Le plus proche voisin est plus rapide (O(n)) mais je pense qu'il dépasse les 5 % de temps perdu. Je pense que le backtracking (O(2ⁿ)) casse dès l'échelle moyenne.|
| L'instance de référence : sa taille, ce qu'elle doit piéger | Un itinéraire de 150 km, 8 arrêts possibles, une autonomie de 50 km ; le meilleur plan calculé à la main. Ce qu'elle piège en plus : un placement des arrêts où le glouton (prendre l'arrêt le plus proche, ou aller le plus loin possible) rend un plan plus de 5 % au-dessus de l'optimal calculé à la main ; un arrêt qui ne fournit que de la nourriture et ne compte pas pour l'eau ; un arrêt fermé à l'heure de passage ; deux arrêts séparés d'exactement 50 km, pour vérifier que 50 km pile est accepté ; une variante à part avec un trou de plus de 50 km sans point d'eau, où l'algorithme doit répondre « aucun plan possible » au lieu de dépasser l'autonomie. Bornes : le départ vaut un point d'eau au km 0, l'arrivée impose un dernier écart ≤ autonomie, sans temps perdu ni pour l'un ni pour l'autre (hypothèse provisoire, à valider par l'équipe). |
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

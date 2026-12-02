# Fiche de cadrage - rine

Algorithmie comparative - M2 Dev Manager Full Stack - EFREI Bordeaux - 2026-2027 - Alexandre STOPPINI

Copiez ce fichier à la racine du dépôt de votre équipe sous le nom `FICHE_DE_CADRAGE.md` puis remplissez-le ensemble. Il se pousse au plus tard le vendredi 27 novembre 2026 au soir. Un exemple rempli est dans `FICHE_DE_CADRAGE_exemple.md`.

Les choix de cette fiche sont ceux de l'équipe : les approches, les prédictions, les seuils. L'IA peut vous aider à la mettre en forme, pas à choisir à votre place. Remplacez chaque `...` ; une ligne incertaine vaut mieux qu'une case vide. Vous pourrez la corriger plus tard : dites-le dans un commit.

## 1. L'équipe

- Nom de l'équipe : rine
- Adresse du dépôt : https://github.com/G1TS23/rine

| Prénom et nom | Brique dont il ou elle est responsable |
| --- | --- |
| Olivier Falahi | ... |
| Tanguy Pisano | ... |
| Théo Gillet | ... |

En trio, chacun est responsable d'au moins une brique ; en duo, chacun en a deux. Le responsable porte les commits, l'ADR et les questions de sa brique : au pitch du 5 mars, c'est lui qui répond.

## 2. Le sujet

- Le sujet choisi (1 pour le sujet libre ; 2, 3, 4 ou 5) : 1, le sujet libre.
- Le client, en une ligne (l'entreprise, son activité) : Rine, plateforme de planification d'itinéraires de bikepacking et d'ultra-distance, 18 000 cyclistes inscrits, environ 2 500 itinéraires préparés par mois.
- Sa question, telle que le cahier des charges la pose : "Jusqu'à quelle taille de carte, du département à l'Europe entière, la plateforme peut-elle encore calculer un itinéraire à checkpoints et son plan de ravitaillement dans les délais exigés plus bas ?"
- Ce que votre application vise à lui faire gagner, chiffré (la mesure le confirmera ou non) : tenir les quatre seuils à l'échelle moyenne (deux pays, 500 000 points et 1 200 000 liens du réseau, itinéraire de 2 000 km), et donner par la mesure, brique par brique, le volume où le premier seuil casse entre 500 000 et 5 000 000 points du réseau.

Sujet libre : votre cahier des charges est dans `CAHIER_DES_CHARGES.md`, à la racine du dépôt.

## 3. Les données

- D'où elles viennent : votre générateur, dans `bench/`, écrit avec le prompt de votre sujet (`PROMPT_GENERATEUR.md`) ; sa graine : ...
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
| Approche A | [à trancher par l'équipe], parmi : tableau, Set, Map, dichotomie, index inversé, index de trigrammes, distance de Levenshtein, pg_trgm |
| Approche B | [à trancher par l'équipe], parmi : tableau, Set, Map, dichotomie, index inversé, index de trigrammes, distance de Levenshtein, pg_trgm |
| Une troisième approche, si vous en mesurez une | [à trancher par l'équipe] |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | [à trancher par l'équipe], à écrire avant toute mesure |
| L'instance de référence : sa taille, ce qu'elle doit piéger | 20 lieux et 5 saisies, dont 3 avec une ou deux fautes de frappe ; les suggestions attendues écrites à la main. Ce qu'elle piège en plus : [à trancher par l'équipe]. |
| Le ou la responsable | [à trancher par l'équipe] |

### Brique 2 - Ordonner et prioriser : proposer les meilleurs ravitaillements devant le coureur

| | |
| --- | --- |
| Le besoin du client, en une phrase | En course, afficher les 10 ravitaillements de meilleur score parmi les candidats du couloir devant le coureur, recalculés à chaque kilomètre. |
| Le critère d'acceptation (le seuil chiffré) | Chaque recalcul en moins de 50 ms au p95 à l'échelle moyenne ; un point fermé à l'heure de passage estimée n'est jamais proposé. |
| La taille du problème aux trois échelles | petite : 1 000 candidats dans le couloir ; moyenne : 10 000 ; grande : 100 000 (K = 10) |
| Approche A | [à trancher par l'équipe], parmi : tri complet, tas binaire, file à seaux, tas de taille K, quickselect |
| Approche B | [à trancher par l'équipe], parmi : tri complet, tas binaire, file à seaux, tas de taille K, quickselect |
| Une troisième approche, si vous en mesurez une | [à trancher par l'équipe] |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | [à trancher par l'équipe], à écrire avant toute mesure |
| L'instance de référence : sa taille, ce qu'elle doit piéger | 15 candidats dans le couloir, dont 2 fermés à l'heure de passage estimée, et 3 ravitaillements à afficher. Ce qu'elle piège en plus : [à trancher par l'équipe]. |
| Le ou la responsable | [à trancher par l'équipe] |

### Brique 3 - Parcourir un réseau : tracer l'itinéraire entre deux checkpoints

| | |
| --- | --- |
| Le besoin du client, en une phrase | Trouver, entre deux checkpoints consécutifs, le chemin de moindre coût pour le coureur, en suivant les sections obligatoires. |
| Le critère d'acceptation (le seuil chiffré) | Le chemin rendu a le coût le plus faible possible ; calculé en moins de 2 s au p95 à l'échelle moyenne. |
| La taille du problème aux trois échelles | petite : 5 000 points et 12 000 liens ; moyenne : 500 000 et 1 200 000 ; grande : 5 000 000 et 12 000 000 |
| Approche A | [à trancher par l'équipe], parmi : matrice, listes d'adjacence ou tableaux compacts ; Dijkstra simple, Dijkstra avec tas, A* |
| Approche B | [à trancher par l'équipe], parmi : matrice, listes d'adjacence ou tableaux compacts ; Dijkstra simple, Dijkstra avec tas, A* |
| Une troisième approche, si vous en mesurez une | [à trancher par l'équipe] |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | [à trancher par l'équipe], à écrire avant toute mesure |
| L'instance de référence : sa taille, ce qu'elle doit piéger | 10 points du réseau, 16 liens dont 2 à sens unique, 3 checkpoints et 1 section obligatoire, pour un profil de coureur donné. Ce qu'elle piège en plus : [à trancher par l'équipe]. |
| Le ou la responsable | [à trancher par l'équipe] |

### Brique 4 - Optimiser sous contrainte : planifier les arrêts de ravitaillement

| | |
| --- | --- |
| Le besoin du client, en une phrase | Choisir les arrêts le long de l'itinéraire sans que la distance entre deux ravitaillements en eau dépasse l'autonomie du coureur, en minimisant le temps perdu. |
| Le critère d'acceptation (le seuil chiffré) | L'autonomie n'est jamais dépassée ; le temps perdu dépasse de 5 % au plus celui du meilleur plan, vérifié à la petite échelle ; plan calculé en moins de 5 s à l'échelle moyenne. |
| La taille du problème aux trois échelles | petite : 30 arrêts possibles sur 200 km ; moyenne : 300 sur 2 000 km ; grande : 3 000 sur 6 000 km |
| Approche A | [à trancher par l'équipe], parmi : plus proche voisin, insertion au meilleur endroit, 2-opt, recuit simulé, glouton par ratio, programmation dynamique, backtracking |
| Approche B | [à trancher par l'équipe], parmi : plus proche voisin, insertion au meilleur endroit, 2-opt, recuit simulé, glouton par ratio, programmation dynamique, backtracking |
| Une troisième approche, si vous en mesurez une | [à trancher par l'équipe] |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | [à trancher par l'équipe], à écrire avant toute mesure |
| L'instance de référence : sa taille, ce qu'elle doit piéger | Un itinéraire de 150 km, 8 arrêts possibles, une autonomie de 50 km ; le meilleur plan calculé à la main. Ce qu'elle piège en plus : [à trancher par l'équipe]. |
| Le ou la responsable | [à trancher par l'équipe] |

Si votre brique 4 est un problème de chargement (le sac à dos), la valeur des éléments n'est pas partout égale à leur poids : sinon, tous les rapports valeur sur poids valent 1 et le glouton par ratio ne départage rien.

## 5. Le premier sprint, jusqu'au 2 décembre

Un ticket est une tâche qu'une personne finit en une séance au plus. Il est fini quand son test passe, que son responsable l'explique sans l'IA et que le journal IA est à jour.

| Ticket | Brique | Qui | Fini quand |
| --- | --- | --- | --- |
| ... | ... | ... | ... |
| ... | ... | ... | ... |
| ... | ... | ... | ... |

Les sprints suivants se planifient dans `BACKLOG.md`, au début de chaque séance.

## 6. L'IA dans l'équipe

- Le ou les outils que l'équipe utilise : Claude Code pour Olivier ; [à compléter pour Tanguy et Théo].
- Le fichier de contexte que vous donnez à l'IA (`CLAUDE.md`, `AGENTS.md` ou un texte à coller en tête de chaque conversation) et son chemin dans le dépôt : `AGENTS.md`, à la racine, lu par Claude Code via `CLAUDE.md` et collé en tête de chaque conversation avec un chat.
- Où vous commitez l'export complet de vos conversations, à chaque séance : `conversations-ia/`, un fichier par conversation (voir `conversations-ia/README.md`).
- Une règle que l'équipe s'impose avec l'IA, en plus de celles du cours : [à trancher par l'équipe].

## 7. Vos questions pour le 2 décembre

- Peut-on suivre les tickets dans les issues et le GitHub Project du dépôt (une milestone par sprint, un label par brique), avec un `BACKLOG.md` qui renvoie aux issues ?
- [à compléter par l'équipe]

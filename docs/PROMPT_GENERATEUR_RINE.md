# Prompt du générateur de données de rine (étape 1.4)

Version complétée de `docs/sujet/PROMPT_GENERATEUR.md` (le gabarit reste intact). À coller tel quel, de « DÉBUT DU PROMPT » à « FIN DU PROMPT », dans une **conversation neuve** (pas celle-ci). Ensuite : relire le code, se le faire expliquer, vérifier la graine et les volumes, puis exporter la conversation dans `conversations-ia/` et ajouter une ligne dans `JOURNAL_IA.md`.

Décisions de l'équipe prises pour ce prompt (à rappeler dans le journal) :

- Langage : Python (bibliothèque standard seulement).
- Part des saisies avec fautes de frappe : 30 %.
- Formule du score d'un ravitaillement : hors générateur, décidée dans la brique 2.
- Répartitions de réalisme : valeurs proposées par l'IA de cadrage, acceptées par l'équipe.

---

DÉBUT DU PROMPT

Écris le générateur de données de notre projet d'algorithmie comparative, en Python (bibliothèque standard uniquement, aucune dépendance à installer).

Ce qu'il doit faire :
- Une seule commande qui prend une graine et une échelle (petite, moyenne ou grande), par exemple : python bench/generer.py 3469f91a472ca9b70b309df89d648d7c1abfcd8425ca319bd76e39cac893a786 moyenne.
- Avec la même graine, il écrit exactement les mêmes fichiers à chaque lancement. Il n'utilise aucune source d'aléa sans graine : ni l'heure ni un générateur global non initialisé. Utilise une instance `random.Random(graine)` locale, passée aux fonctions, et ne dépends ni de l'ordre d'itération d'un `set` ni de `hash()`.
- Il écrit un fichier JSON par sorte d'objet dans data/<échelle>/.
- Il n'écrit que des données : aucun algorithme des briques, aucun index, aucune structure de recherche.
- Les fichiers JSON de la grande échelle sont volumineux (5 000 000 de points, 12 000 000 de liens) : écris-les en flux, objet par objet, sans tout garder en mémoire.

Ce que tu me rends :
- le code, dans un seul fichier bench/generer.py ;
- la commande pour le lancer sous Windows, macOS et Linux ;
- une explication courte : comment la graine est utilisée et comment chaque cas limite est produit.

Ne décide rien à notre place : si une information manque dans le bloc ci-dessous, pose-nous la question au lieu de l'inventer.

Notre sujet : Rine, plateforme de planification d'itinéraires de bikepacking et d'ultra-distance (18 000 cyclistes inscrits, environ 2 500 itinéraires préparés par mois), avec checkpoints, sections obligatoires et plan de ravitaillement. La question du client : jusqu'à quelle taille de carte, du département à l'Europe entière, la plateforme peut-elle encore calculer un itinéraire à checkpoints et son plan de ravitaillement dans les délais exigés.

Les données sont entièrement synthétiques : aucune donnée réelle d'une personne ou d'une entreprise. Les noms de lieux, les coordonnées, les altitudes et les réseaux sont générés ; aucun fichier OpenStreetMap ni Copernicus n'est lu par le générateur.

Les trois échelles et leurs volumes :

| Échelle | Territoire | Lieux au catalogue | Points du réseau | Liens du réseau | Longueur de l'itinéraire | Ravitaillements candidats dans le couloir | Arrêts possibles le long de l'itinéraire |
|---|---|---|---|---|---|---|---|
| Petite | Un département | 2 000 | 5 000 | 12 000 | 200 km | 1 000 | 30 |
| Moyenne | Deux pays voisins | 50 000 | 500 000 | 1 200 000 | 2 000 km | 10 000 | 300 |
| Grande | L'Europe | 500 000 | 5 000 000 | 12 000 000 | 6 000 km | 100 000 | 3 000 |

Les objets et leurs champs :
- Lieu : identifiant, nom, type (col, village, refuge, point d'eau, commerce), latitude, longitude, altitude en m, pays.
- Point du réseau : identifiant, latitude, longitude, altitude en m.
- Lien : identifiant, point de départ, point d'arrivée, longueur en m, dénivelé positif en m, type de surface (asphalte, gravier, piste, sentier), type de voie (route principale, route secondaire, piste cyclable, chemin), à sens unique ou non.
- Profil de coureur : identifiant, vitesse moyenne sur le plat par type de surface en km/h, poids de chaque type de surface et de chaque type de voie, poids du dénivelé, autonomie en eau en km.
- Course : identifiant, date et heure de départ, liste ordonnée des checkpoints (des lieux), liste des sections obligatoires (des suites de liens).
- Ravitaillement : le lieu concerné, type, ce qu'il fournit (eau, nourriture, les deux), horaires d'ouverture par jour de la semaine, durée d'arrêt moyenne en min.
- Saisie : le texte tapé par le cycliste et le lieu qu'il voulait, pour vérifier les suggestions.
- Position du coureur : course, kilomètre parcouru, heure.

Unités : longueur et dénivelé des liens en m ; autonomie et kilomètre parcouru en km ; vitesses en km/h ; détours et durées d'arrêt en min. Écris-les dans ces unités, sans conversion cachée.

Ce qui rend les données réalistes :
- Fautes de frappe : 30 % des saisies contiennent des fautes. Parmi elles, la moitié a 1 faute et l'autre moitié 2 fautes. Une faute est une insertion, une suppression ou une substitution d'une lettre ; une inversion de deux lettres compte donc pour 2 fautes. Les 70 % restants sont exacts, dont une partie sans accents ni majuscules (ce n'est pas une faute). Chaque saisie garde le lieu voulu et le nombre réel de fautes.
- Types de lieux : majorité de villages ; commerces fréquents ; points d'eau, refuges et cols plus rares. Des noms plausibles dont plusieurs partagent leur début ou leur suffixe, avec des accents et des majuscules.
- Surfaces des liens : environ 60 % asphalte, 20 % gravier, 12 % piste, 8 % sentier. Types de voie cohérents avec la surface (pas de piste cyclable sur un sentier).
- Environ 10 % des liens sont à sens unique.
- Le réseau est connexe (un chemin existe entre deux points quelconques) et la longueur d'un lien est de l'ordre de la distance entre ses extrémités, mais la longueur et le dénivelé sont tirés à part : l'un ne se calcule pas à partir de l'autre.
- Dans le profil de coureur, la vitesse par surface et le poids de préférence sont tirés à part. Au moins une piste cyclable a un poids de préférence inférieur à 1.
- Ravitaillements : environ 40 % fournissent seulement de l'eau, 30 % seulement de la nourriture, 30 % les deux. Horaires variés par jour de la semaine, dont certains qui se terminent après minuit ou ferment le dimanche. Une course dure plusieurs jours : l'heure de passage estimée peut changer de jour de la semaine.
- Le coût d'un lien doit pouvoir rester strictement positif : aucun lien de longueur nulle.

Les cas limites à produire, dès la petite échelle (et à toutes les échelles), chacun repérable dans les fichiers, par exemple par un identifiant connu que tu m'indiques :
- Brique 1 : une saisie exacte mais sans accents ni majuscules ; un nom court avec 2 fautes (« Lys » tapé « Lu ») ; deux lieux presque homonymes (« Saint-Jean » et « Saint-Jeannet ») ; une saisie avec deux lettres inversées.
- Brique 2 : un ravitaillement fermé à l'heure de passage estimée mais dont les autres caractéristiques lui donneraient le meilleur score ; un ravitaillement ouvert à l'heure actuelle mais fermé à l'heure de passage, et l'inverse ; deux ravitaillements à égalité de détour ; une position dont l'heure de passage estimée tombe après minuit.
- Brique 3 : un cas où le chemin le plus court en km n'est pas le moins coûteux (sentier ou fort dénivelé) ; un lien à sens unique qui interdit le chemin le plus direct ; une section obligatoire qui n'est pas sur le chemin optimal sans contrainte ; une piste cyclable de poids inférieur à 1.
- Brique 4 : un arrêt qui ne fournit que de la nourriture ; deux arrêts séparés d'exactement l'autonomie ; un arrêt fermé à l'heure de passage ; une variante à part où un trou de plus de l'autonomie sépare deux points d'eau.

L'instance de référence de chaque brique ne sort pas du générateur : nous l'écrivons à la main dans tests/.

FIN DU PROMPT

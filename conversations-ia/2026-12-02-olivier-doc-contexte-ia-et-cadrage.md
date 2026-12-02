# Étape 1.2 du projet

Export de la session Claude Code (app de bureau), converti en Markdown.

---

### > Utilisateur

Tu peux continuer le projet, faire l'étape 1.2 dans un premier temps

---

### > Claude

Je remplis les cases de `AGENTS.md` à partir du cahier des charges, sans trancher ce qui revient à l'équipe (langage, approches).

---

### > Claude

J'ai rempli le fichier de contexte pour l'IA (`AGENTS.md`), la seule case de l'étape 1.2 qui n'était pas faite. Il est dans la PR [G1TS23/rine#3](https://github.com/G1TS23/rine/pull/3), à merger par un membre de l'équipe.

Ce que j'ai changé :
- **Le client et sa question** : recopiés depuis `CAHIER_DES_CHARGES.md`.
- **Les règles métier faciles à rater** :
  - les unités sont mélangées : m, km, km/h, min, ms ;
  - les briques 1 à 3 se mesurent au p95, la brique 4 en temps simple ;
  - une inversion de deux lettres compte pour deux fautes de frappe ;
  - un ravitaillement fermé n'est jamais proposé ;
  - les horaires s'étendent sur plusieurs jours ;
  - les liens à sens unique et les sections obligatoires ont leurs contraintes ;
  - seule l'eau compte pour l'autonomie.
- **La règle du sac à dos est retirée** : la brique 4 est un plan d'arrêts, pas un problème de chargement.
- **La case est cochée** dans `docs/ETAPES_PROJET.md`.

J'ai laissé à l'équipe le langage, l'architecture et les commandes, ainsi que tout choix d'approche.

Deux points à vérifier :
- Le cas « aucun plan ne respecte l'autonomie → le signaler » n'est pas dans le cahier des charges : je l'ai ajouté comme cas limite. Retirez-le si vous n'en voulez pas.
- Ce projet n'a ni tests ni lint, donc il n'y avait rien à lancer.

Il vous reste à exporter cette conversation (`/export conversations-ia/2026-12-02-brique0-contexte-ia.md`) et à ajouter une ligne dans `JOURNAL_IA.md`. Je ne peux pas lancer l'export moi-même.

---

### > Utilisateur

Oui, crée-les

---

### > Claude

Un project « rine » existe déjà (n°5), je ne le recrée pas. Je crée les milestones et les labels.

---

### > Claude

J'ai créé les milestones et les labels sur GitHub, et je les ai vérifiés dans le dépôt.

- **Milestones**, une par sprint, avec les dates de `BACKLOG.md` :
  - Sprint 1 : 2 décembre ;
  - Sprint 2 : 8 février ;
  - Sprint 3 : 8 février ;
  - Sprint 4 : 9 février ;
  - Sprint 5 : 1er mars à 23h59 (heure de Paris).
- **Labels** : `brique1-retrouver`, `brique2-ordonner`, `brique3-reseau` et `brique4-optimiser`, les noms déjà utilisés dans `.github/ISSUE_TEMPLATE/ticket.md`. J'ai ajouté `toutes` pour le travail transverse (générateur, bench, documentation).
- **Project** : le tableau [rine](https://github.com/users/G1TS23/projects/5) existait déjà et était déjà lié au dépôt, donc je ne l'ai pas recréé. Il est vide.
- **Modèle d'issue** : il existait déjà, avec sa définition de « fini ».

Je n'ai créé aucune issue : les tickets du sprint 1 sont à décider par l'équipe dans `FICHE_DE_CADRAGE.md` (étape 1.3). Le rendu exige quand même `BACKLOG.md`. Il faudra lui ajouter des liens vers les issues, et poser au prof la question du backlog dans les issues (section 7 de la fiche).

---

### > Utilisateur

Passe à l'étape 1.3

---

### > Claude

Ce qui reste en `...` (le responsable de chaque brique, les tickets du sprint) et la graine sont des décisions d'équipe : je les laisse. Je commite et j'ouvre la PR.

---

### > Claude

J'ai rempli l'étape 1.3 pour la partie qui vient du cahier des charges. Le reste, ce sont des décisions d'équipe, et je les ai laissées. C'est dans la PR [G1TS23/rine#4](https://github.com/G1TS23/rine/pull/4), qui n'est pas mergée.

**Rempli dans `FICHE_DE_CADRAGE.md` :**
- l'adresse du dépôt, le client et sa question ;
- les trois échelles avec leurs volumes ;
- pour chaque brique : un titre, le besoin, le seuil chiffré, la taille aux trois échelles, l'instance de référence décrite par le cahier des charges et la liste des approches possibles ;
- section 6 : `AGENTS.md` comme fichier de contexte, et Claude Code comme ton outil ;
- section 7 : la question au prof sur le suivi des tickets dans les issues et le Project.

**À trancher en équipe et sans IA**, repéré par `[à trancher par l'équipe]` ou `...` :
- le responsable de chaque brique ;
- les approches A et B et la prédiction, à écrire avant toute mesure ;
- ce que chaque instance doit piéger en plus du cahier des charges ;
- le gain visé chiffré et la graine du générateur ;
- les tickets du sprint 1 et la règle IA en plus.

Je n'ai coché aucune case de l'étape 1.3 dans `docs/ETAPES_PROJET.md`, car aucune section n'est complète.

La branche de cette PR part de `main`, donc elle ne contient pas la PR [G1TS23/rine#3](https://github.com/G1TS23/rine/pull/3). Les deux touchent des fichiers différents et peuvent se merger dans n'importe quel ordre.

Il reste aussi à exporter cette conversation dans `conversations-ia/` et à ajouter sa ligne dans `JOURNAL_IA.md`.

---

### > Utilisateur

tu peux m'aider sur cette ligne : 

```
- Ce que votre application vise à lui faire gagner, chiffré (la mesure le confirmera ou non) : [à trancher par l'équipe : l'échelle visée, par exemple tenir les quatre seuils jusqu'à ... points du réseau].
```

---

### > Claude

Je ne peux pas choisir la cible à votre place. Ce gain visé, c'est presque une prédiction, et `AGENTS.md` réserve ça à l'équipe. Voici trois formulations chiffrées, prêtes à coller.

La question du client attend un volume, donc le gain doit être une **taille de carte**. Vous pouvez y ajouter les deux incidents du cahier des charges : la piste impraticable et le point d'eau fermé. Ils donnent un gain métier facile à vérifier.

**Option 1 : prudente, le volume réel d'aujourd'hui**
> Tenir les quatre seuils à l'échelle moyenne (deux pays, 500 000 points et 1 200 000 liens, itinéraire de 2 000 km), pour les 2 500 itinéraires mensuels, avec zéro ravitaillement fermé proposé et zéro tronçon de surface exclue par le profil du coureur.

**Option 2 : ambitieuse, l'Europe entière**
> Tenir les quatre seuils jusqu'à l'échelle grande (l'Europe, 5 000 000 points et 12 000 000 liens, itinéraire de 6 000 km), soit dix fois le volume actuel, avec zéro ravitaillement fermé proposé.

**Option 3 : le point de rupture comme livrable**
> Tenir les quatre seuils à l'échelle moyenne, et donner par la mesure, brique par brique, le volume où le premier seuil casse entre 500 000 et 5 000 000 points du réseau.

Pour trancher entre les trois :
- **L'option 1** se tient presque sûrement. En revanche, elle répond mal à « jusqu'à quelle taille », car elle s'arrête au volume actuel.
- **L'option 2** est risquée. Si une brique casse avant l'Europe, ce n'est pas un échec : l'ADR le dira, chiffres à l'appui. Mais la promesse du pitch sera plus faible.
- **L'option 3** colle le mieux à la question du client. Le rendu exige de toute façon de donner le volume où la solution casse si rien ne casse à la grande échelle.

Les briques 1 (500 000 noms, deux fautes, 100 ms) et 3 (12 millions de liens, 2 s) seront probablement les plus serrées. C'est à vous de le vérifier en écrivant les prédictions.

Dites-moi laquelle vous retenez, éventuellement modifiée, et je la mets dans la PR [G1TS23/rine#4](https://github.com/G1TS23/rine/pull/4).

---

### > Utilisateur

On prend l'option 3, mets-la dans la PR

---

### > Claude

Le fichier a des modifications non commitées qui ne viennent pas de moi. Je regarde avant de toucher quoi que ce soit.

---

### > Claude

Ces modifications sont vos décisions d'équipe (responsables, approches, prédictions, sprint, règle). Je n'y touche pas et je ne les commite pas : je ne commite que la ligne du gain visé.

---

### > Claude

L'option 3 est dans la PR [G1TS23/rine#4](https://github.com/G1TS23/rine/pull/4), commit `793d9a9` :

> tenir les quatre seuils à l'échelle moyenne (deux pays, 500 000 points et 1 200 000 liens du réseau, itinéraire de 2 000 km), et donner par la mesure, brique par brique, le volume où le premier seuil casse entre 500 000 et 5 000 000 points du réseau.

Tes modifications de la fiche (responsables, approches, prédictions, sprint, graine, règle IA) ne sont pas commitées, je les ai laissées telles quelles. En les lisant, j'ai relevé quelques points à regarder avant de les commiter. Les choix restent les vôtres :

- **Brique 4** : recuit simulé, 2-opt et plus proche voisin servent à ordonner une tournée. Ici, l'ordre des arrêts est déjà fixé par l'itinéraire : il s'agit de choisir lesquels garder. Ces trois approches s'appliquent mal à ce problème. De plus, le critère des 5 % se vérifie contre le meilleur plan à la petite échelle. Il faut donc une méthode exacte pour calculer ce meilleur plan (programmation dynamique ou backtracking), et aucune ne figure dans vos choix.
- **Brique 3** : en troisième approche, une matrice d'adjacence ferait 500 000 × 500 000 cases à l'échelle moyenne. Elle ne tiendra pas en mémoire au-delà de la petite échelle. Ça peut être voulu, mais il faut l'écrire.
- **Prédictions** : la fiche demande « à quelle échelle et pourquoi (la complexité) ». Pour l'instant, chacune n'est qu'un nom d'approche.
- **Sprint 1** : R002 (brique 2) est attribué à Théo et R003 (brique 3) à Tanguy, alors que les responsables sont l'inverse. Et la colonne « Fini quand » contient une date, alors qu'elle attend une condition, par exemple « le test de l'instance de référence échoue tant que la brique n'existe pas ».
- **Détail** : « tanguy » sans majuscule dans la section 6.

---

### > Utilisateur

j'ai fait des corrections

---

### > Claude

J'ai relu tes corrections. Le tableau du sprint 1, l'ordre Tanguy / Théo, la colonne « Fini quand » et la majuscule de Tanguy sont bons. Je n'ai encore rien commité.

Il reste deux incohérences et un manque, à toi de trancher :

1. **Brique 4** : la prédiction dit « recuit simulé », mais le recuit simulé n'est plus dans tes approches (programmation dynamique, backtracking, plus proche voisin). La prédiction doit désigner une des approches mesurées. Le plus proche voisin reste une méthode de tournée, qui s'applique mal à un itinéraire dont l'ordre est fixé.
2. **Brique 3** : « listes d'adjacence » en troisième approche est une façon de stocker le graphe, pas un algorithme. Dijkstra avec tas et A* s'appuient déjà dessus, donc rien ne la distingue des deux autres. Si vous voulez comparer des structures, ce serait matrice contre listes d'adjacence avec le même algorithme. Sinon, une troisième méthode de recherche, comme Dijkstra simple.
3. **Les quatre prédictions** se limitent encore à un nom. La fiche demande « à quelle échelle et pourquoi (la complexité) ». L'exemple du prof (`docs/sujet/FICHE_DE_CADRAGE_exemple.md`) en donne une par brique, en deux ou trois phrases.

Si tu veux, je peux donner la complexité en temps et en mémoire de chacune de vos approches. Ça vous aidera à écrire ces prédictions vous-mêmes.

---

### > Utilisateur

j'ai corrigé tu peux m'aider pour écrire les prédictions

---

### > Claude

Je ne peux pas écrire les prédictions à votre place : `AGENTS.md` les réserve à l'équipe. Voici les éléments pour que vous les écriviez : la complexité de chacune de vos approches, chiffrée aux trois échelles, puis les questions auxquelles chaque prédiction doit répondre.

Le langage n'est pas encore choisi, et il change les constantes. À opérations égales, Python est environ 30 à 100 fois plus lent que JS, Java ou Rust. Retenez qu'en JS, Java ou Rust, on fait en gros 10⁸ opérations simples par seconde.

## Brique 1 : retrouver un lieu
On note n le nombre de lieux, m la longueur de la saisie et L la longueur moyenne d'un nom (environ 15 lettres).

| Approche | Temps par saisie | Mémoire | Petite / moyenne / grande |
| --- | --- | --- | --- |
| Map (nom → lieu) | O(m) | O(n·L) | instantané partout, mais rien trouvé dès 1 faute |
| Trigrammes | O(somme des listes des trigrammes de la saisie) + le tri des candidats | O(n·L) | de 10³ à 10⁵ opérations, selon la fréquence des trigrammes |
| Levenshtein sur tout le catalogue | O(n·m·L) | O(m·L) | 3·10⁵ / 7·10⁶ / 7·10⁷ opérations |

Ce que les chiffres disent :
- **La Map** répond tout de suite, mais elle échoue sur 3 des 5 saisies de l'instance de référence, celles qui ont une faute.
- **Les trigrammes** ont un piège : deux fautes dans un nom court peuvent détruire tous ses trigrammes. « Ruoms », par exemple, n'en a que 3.
- **Levenshtein** trouve tout à coup sûr. En revanche, son temps croît avec n : la grande échelle correspond à environ 0,7 s en JS, à comparer au seuil de 100 ms.

Questions pour votre prédiction : laquelle tient le seuil de 100 ms au p95 à l'échelle moyenne ? Laquelle met le lieu voulu dans les 5 premiers avec deux fautes ? Est-ce la même ?

## Brique 2 : les 10 meilleurs ravitaillements
On note n le nombre de candidats dans le couloir, avec K = 10.

| Approche | Temps par recalcul | Mémoire | n = 10³ / 10⁴ / 10⁵ |
| --- | --- | --- | --- |
| Tas binaire (tas de tout, puis 10 extractions) | O(n + K log n) avec un heapify, O(n log n) avec des insertions une à une | O(n) | 10⁴ / 10⁵ / 2·10⁶ |
| Tas de taille K | O(n log K), et log K ≈ 3,3 | O(K) | 3·10³ / 3·10⁴ / 3·10⁵ |
| Quickselect | O(n) en moyenne, O(n²) au pire | O(n) | 10³ / 10⁴ / 10⁵ |

Ce que les chiffres disent : les trois tiennent largement les 50 ms. Le calcul du score lui-même (détour, ouverture à l'heure de passage) coûte la même chose dans les trois approches, et pèsera sans doute plus que la sélection. Le choix d'un tas écrit à la main ou de celui de la bibliothèque standard compte aussi.

Questions pour votre prédiction : à quelle échelle l'écart entre les trois devient-il visible ? Le pire cas du quickselect peut-il arriver avec vos scores, par exemple beaucoup de scores égaux ?

## Brique 3 : tracer l'itinéraire
On note V le nombre de points et E le nombre de liens.

| Approche | Temps | Mémoire | Petite / moyenne / grande |
| --- | --- | --- | --- |
| Dijkstra simple (recherche linéaire du minimum) | O(V²) | O(V) | 2,5·10⁷ / 2,5·10¹¹ / 2,5·10¹³ |
| Dijkstra avec tas | O((V+E) log V) | O(V+E) | 2·10⁵ / 3·10⁷ / 4·10⁸ |
| A* | même pire cas que Dijkstra avec tas, souvent beaucoup moins de points visités | O(V+E) | dépend de l'heuristique |

Ce que les chiffres disent :
- **Dijkstra simple** passe à la petite échelle. À l'échelle moyenne, il demande des heures.
- **A*** doit avoir une heuristique qui ne surestime jamais le coût restant. Ici, le coût mélange le temps, le dénivelé et les préférences, et pas seulement la distance. Une borne sûre est la distance à vol d'oiseau multipliée par le plus petit coût possible par kilomètre. Si cette borne est faible, A* se comporte comme Dijkstra. Si elle surestime, le chemin rendu n'est plus de coût minimal, et le critère tombe.
- Chaque recherche va d'un checkpoint au suivant, pas sur tout l'itinéraire. La zone réellement visitée est donc bien plus petite que V.

Questions pour votre prédiction : A* bat-il Dijkstra avec votre fonction de coût ? Si oui, à partir de quelle échelle ? Laquelle casse les 2 s en premier, et entre 500 000 et 5 000 000 points ?

## Brique 4 : planifier les arrêts
On note n le nombre d'arrêts possibles, et w le nombre d'arrêts à portée de l'autonomie (w ≤ n).

| Approche | Temps | Mémoire | 8 / 30 / 300 / 3 000 arrêts |
| --- | --- | --- | --- |
| Programmation dynamique (meilleur coût jusqu'à l'arrêt i) | O(n·w), au plus O(n²) | O(n) | 64 / 900 / 9·10⁴ / 9·10⁶ |
| Backtracking (garder ou non chaque arrêt) | O(2ⁿ) au pire, moins avec l'élagage par l'autonomie | O(n) | 256 / 10⁹ / 10⁹⁰ / impossible |
| Plus proche voisin | O(n) | O(1) | instantané, sans garantie d'optimalité |

Ce que les chiffres disent :
- **Le backtracking** est exact, mais il explose au-delà de quelques dizaines d'arrêts. À l'échelle moyenne (300 arrêts), il ne finira pas en 5 s, sauf si l'élagage est très fort. Il reste très utile comme référence exacte à la petite échelle, pour vérifier les 5 %.
- **La programmation dynamique** a un piège : chaque arrêt décale l'heure de passage, donc les ouvertures des arrêts suivants. Si l'heure entre dans l'état, la table grossit. Si on l'ignore, le résultat peut ne plus être optimal.
- **Le plus proche voisin** est instantané, mais il faudra mesurer son écart au meilleur plan.

Questions pour votre prédiction : laquelle tient les 5 s à l'échelle moyenne ? Laquelle reste à moins de 5 % du meilleur plan ? À combien d'arrêts le backtracking cesse-t-il de répondre ?

---

Pour le format, l'exemple du prof (`docs/sujet/FICHE_DE_CADRAGE_exemple.md`) tient chaque prédiction en deux ou trois phrases : laquelle gagne, à quelle échelle, et pourquoi, avec la complexité. Elle peut être fausse : l'ADR la confrontera à la mesure.

Quand vous les aurez écrites, je peux vérifier qu'elles répondent bien aux trois questions, sans les réécrire.

---

### > Utilisateur

j'ai écrit les prédictions, tu peux vérifier

---

### > Claude

J'ai vérifié les quatre prédictions : aucune ne répond encore aux trois questions (laquelle gagne, à quelle échelle, pourquoi par la complexité).

**Problème principal** : les prédictions des briques 2, 3 et 4 reprennent mot pour mot mes phrases de tout à l'heure. Le prof lira les conversations exportées dans `conversations-ia/`, et une prédiction écrite par l'IA fait partie de ce qu'il refuse. Ces phrases étaient des constats et des questions, pas des prédictions : il faut les remplacer par les vôtres.

| Brique | Laquelle gagne | À quelle échelle | Pourquoi (complexité) | Remarque |
| --- | --- | --- | --- | --- |
| 1 | ✅ trigrammes | ✅ moyenne | ❌ manque | Rien sur les fautes de frappe : les trigrammes mettent-ils le lieu voulu dans les 5 premiers avec deux fautes ? Que deviennent la Map et Levenshtein ? |
| 2 | ⚠️ quickselect, mais la phrase est ma question recopiée | ❌ | ❌ | La phrase se contredit : elle annonce que quickselect gagne, puis que son pire cas peut arriver. Il faut trancher : gagne-t-il quand même ? |
| 3 | ❌ « A* optimal mais coûteux » ne dit pas s'il gagne | ❌ pour A* et Dijkstra avec tas | ❌ | La deuxième phrase est la mienne et parle de la troisième approche, pas du duel A contre B. |
| 4 | ⚠️ plus proche voisin, mais « gagne » sur quoi ? | ❌ | ❌ | Le critère a deux volets : le temps (5 s) et la qualité (5 % du meilleur plan). Votre prédiction ne couvre que le temps, et la phrase est la mienne. |

Pour chaque brique, deux ou trois phrases à vous suffisent, sur le modèle :
> « X gagne à l'échelle Y, parce que sa complexité est Z, contre W pour l'autre. À l'échelle V, je pense que … casse. »

Elles peuvent être fausses : l'ADR les confrontera à la mesure. Renvoie-les-moi quand elles seront réécrites, et je vérifierai de nouveau qu'elles répondent aux trois questions.

---

### > Utilisateur

j'ai réécrit les prédictions, tu peux vérifier

---

### > Claude

Les quatre prédictions répondent maintenant aux trois questions : laquelle gagne, à quelle échelle, et pourquoi par la complexité. Elles sont dans vos mots. Il reste une erreur à corriger et quelques précisions facultatives.

**À corriger, brique 1** : « soit O(n · L²) pour le balayage » se lit comme si c'était le coût des trigrammes. Or c'est le coût du balayage Levenshtein sur tout le catalogue. Pour les trigrammes, le coût est en O(c · L²), où c est le nombre de candidats retenus (vos « quelques centaines »). Il faut écrire les deux, sinon la comparaison ne se voit pas.

**Précisions facultatives :**
- **Brique 1** : votre approche B devient « trigrammes + classement Levenshtein ». C'est cohérent, mais l'ADR devra mesurer Levenshtein aussi seul, sur tout le catalogue, comme troisième approche.
- **Brique 2** : le pire cas de quickselect avec des scores égaux dépend du partitionnement. Une partition en trois parts (plus petit, égal, plus grand) l'évite. À noter si vous l'implémentez ainsi.
- **Brique 3** : « A* gagne » n'est vrai que si l'heuristique est bonne, sans jamais surestimer le coût restant. Ajouter « avec une heuristique de distance à vol d'oiseau × coût minimal par km » rendrait la prédiction vérifiable. Votre gain visé (option 3) demande aussi un volume de rupture entre 500 000 et 5 000 000 points : vous pourriez donner une estimation pour Dijkstra avec tas.
- **Brique 4** : rien à redire.

**Encore vide dans la fiche :**
- « Ce qu'elle piège en plus », pour les quatre instances de référence ;
- la ligne des données ouvertes (section 3). Écrivez « aucune » si vous n'en utilisez pas.

---

### > Utilisateur

j'ai corrigé

---

### > Claude

Les prédictions sont bonnes. Je commite la fiche dans la PR : c'est ta branche de travail, et les cases encore vides pourront partir dans un commit suivant.

---

### > Claude

Les quatre prédictions sont bonnes : chacune dit laquelle gagne, à quelle échelle et pourquoi. J'ai commité et poussé la fiche dans la PR [G1TS23/rine#4](https://github.com/G1TS23/rine/pull/4), commit `97dd9a2`.

Une retouche facultative pour la brique 1 : « soit O(c · L²) **contre** O(n · L²) pour le balayage » se lirait mieux que « et ». Ça montre directement la comparaison entre les deux approches.

Il reste deux choses à remplir avant de merger la PR :
- **« Ce qu'elle piège en plus »** pour les quatre instances de référence. Par exemple : un nom court avec deux fautes, deux scores égaux, un lien à sens unique qui raccourcit le chemin dans le mauvais sens, un arrêt qui ne fournit que de la nourriture. C'est à vous de choisir.
- **Les données ouvertes** (section 3) : la source et la licence, ou « aucune ».

Une fois la PR mergée, il faudra cocher les cases de l'étape 1.3 dans `docs/ETAPES_PROJET.md`. Pensez aussi à exporter cette conversation dans `conversations-ia/` et à ajouter sa ligne dans `JOURNAL_IA.md`.

---

### > Utilisateur

j'ai rempli les pièges, tu peux vérifier

---

### > Claude

J'ai vérifié les pièges et la ligne des données ouvertes. La plupart des pièges tiennent : le score maximal mais fermé, le passage de minuit, le plus court en km qui n'est pas le moins coûteux, le poids inférieur à 1 qui casse une heuristique A* naïve, l'arrêt qui ne fournit que de la nourriture, le cas sans plan possible. Mais trois points contredisent le cahier des charges ou votre modèle de données.

**À corriger :**
1. **Brique 1, « Lys » tapé « Lus »** : c'est 1 faute (y remplacé par u), pas 2. Pour un nom court avec deux fautes, il faut par exemple « Lys » tapé « Lu » : une substitution plus une suppression.
2. **Brique 1, « col de la croix de fer »** : ce nom ne porte aucun accent, donc le piège ne teste que les majuscules. Prenez un nom accentué, comme « Col de l'Échelle » tapé « col de l'echelle ». Écrivez aussi votre règle : une majuscule ou un accent manquant compte-t-il comme une faute ? Le cahier des charges ne le dit pas.
3. **Brique 3, « un lien à double sens dont le D+ diffère selon le sens »** : votre modèle de données n'a qu'un seul champ de dénivelé positif par lien. Ce piège est impossible tel quel. Il faut soit deux champs (D+ aller, D+ retour), soit deux liens à sens unique, et le générateur devra suivre.

**À préciser :**
- **Brique 1** : l'instance n'a que 5 saisies, dont 3 avec fautes. Vérifiez que vos quatre pièges y tiennent. Pour l'instant, seules « Lus » et l'inversion de lettres portent des fautes : il en manque une.
- **Brique 2** : le candidat « déjà derrière le coureur » n'est pas dans le couloir, qui est par définition devant lui. Fait-il partie des 15 candidats, ou est-ce un 16e ?
- **Brique 4** : la question « ≤ ou < » est tranchée par le cahier. « Ne dépasse jamais l'autonomie » signifie que 50 km pile est autorisé. Le piège vérifie donc que le code accepte ce cas, il ne choisit pas la règle.
- **Données ouvertes** : OSM sous ODbL impose la mention « © les contributeurs d'OpenStreetMap » dans le README. Les commerces d'OSM sont de vraies entreprises, et `AGENTS.md` interdit toute donnée d'entreprise réelle. Gardez OSM pour calibrer (densités, types de surface), sans recopier de noms.

**Une question** : les mentions « hypothèse provisoire, à valider par l'équipe » (briques 2 et 4) ressemblent à un texte rédigé par une IA. Si c'est le cas, exportez cette conversation dans `conversations-ia/` et ajoutez sa ligne dans `JOURNAL_IA.md`. Une fois la règle décidée, écrivez-la comme une décision de l'équipe.

Le titre de la section 5 contenait une coquille, `décembreO(c · L²)`, déjà commitée dans `97dd9a2`. Ta version actuelle la corrige : elle partira avec le prochain commit.

---

### > Utilisateur

j'ai corrigé

---

### > Claude

La brique 1 est corrigée : « Lys » tapé « Lu » fait bien 2 fautes (une substitution et une suppression), « col de l'echelle » teste bien l'accent, et la règle sur les accents et les majuscules est écrite.

Un point bloque encore :
- **Brique 3** : « un lien à double sens dont le D+ diffère selon le sens » n'a pas changé. Votre modèle de données (le cahier des charges et le futur générateur) n'a qu'un champ de dénivelé positif par lien. Il faut soit ajouter un D+ par sens, soit représenter ce lien par deux liens à sens unique, soit retirer ce piège.

Ces points ne bloquent pas, mais ils sont inchangés :
- **Brique 2** : le candidat « derrière le coureur » fait-il partie des 15 du couloir ?
- **Brique 4** : « pour trancher entre ≤ et < » est déjà tranché par le cahier (50 km pile est autorisé). « Pour vérifier que 50 km pile est accepté » serait plus juste.
- **Briques 2 et 4** : les « hypothèse provisoire, à valider par l'équipe » sont toujours là. Si la règle est décidée, écrivez-la comme une décision. Si elle vient d'une autre IA, exportez cette conversation.
- **Données ouvertes** : la mention « © les contributeurs d'OpenStreetMap » ira dans le README, et vous ne recopiez aucun nom de commerce réel.

---

### > Utilisateur

j'ai corrgié

---

### > Claude

Le point bloquant est réglé : le piège du D+ par sens est retiré, et la brique 4 dit maintenant « vérifier que 50 km pile est accepté ». Je commite.

---

### > Claude

La fiche de cadrage est complète, sans case vide, et poussée dans la PR [G1TS23/rine#4](https://github.com/G1TS23/rine/pull/4) (commit `e1b088d`). Le piège du D+ par sens est retiré, et la brique 4 vérifie maintenant que 50 km pile est accepté.

Trois remarques que je t'avais faites sont restées telles quelles. Elles ne bloquent pas, à vous de voir :
- **Brique 2** : le candidat « déjà derrière le coureur » n'est pas rattaché aux 15 du couloir.
- **Briques 2 et 4** : « hypothèse provisoire, à valider par l'équipe » est toujours écrit.
- **README** : il faudra la mention « © les contributeurs d'OpenStreetMap » quand vous l'écrirez.

Pour clore l'étape 1.3 :
1. Un membre de l'équipe relit et merge les PR [G1TS23/rine#3](https://github.com/G1TS23/rine/pull/3) et [G1TS23/rine#4](https://github.com/G1TS23/rine/pull/4). Votre règle demande une review par PR.
2. Cocher les cases de l'étape 1.3 dans `docs/ETAPES_PROJET.md`.
3. Exporter cette conversation (`/export conversations-ia/2026-12-02-olivier-cadrage.md`) et ajouter sa ligne dans `JOURNAL_IA.md`. L'erreur de l'IA à noter : j'avais d'abord présenté « Lys » tapé « Lus » comme un exemple valable de nom court avec deux fautes, alors que ça n'en fait qu'une. En réalité, c'est toi qui l'avais écrit et moi qui l'ai repéré. Choisis donc plutôt une erreur de ma part, par exemple la règle du sac à dos laissée dans le gabarit.

L'étape suivante est la 1.4 : le générateur de données, avec `PROMPT_GENERATEUR.md`.

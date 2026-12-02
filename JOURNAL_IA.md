# Journal IA - rine

Pour chaque brique : ce qui a été demandé à l'IA, ce qui a été gardé ou rejeté, et au moins une erreur de l'IA que l'équipe a trouvée. Une ligne par conversation, avec le lien vers son export dans `conversations-ia/`.

## Hors briques (cahier des charges, générateur, documentation)

| Date | Qui | Outil | Demandé | Gardé | Rejeté | Erreur de l'IA trouvée | Conversation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-02 | Olivier | Claude Code | Rédiger le cahier des charges avec `PROMPT_SUJET_LIBRE.md` tel quel, puis réagir aux approches choisies pour chaque brique | Le cahier des charges entier, copié sans modification dans `CAHIER_DES_CHARGES.md` (contrôle du cadre R1 à R9 OK) | Les deux questions de l'idée de départ, fusionnées par l'IA en une seule question qui attend un volume | L'IA a supposé qu'un outil existant répondait déjà à certains besoins | `conversations-ia/2026-12-02-olivier-cdc-cahier-des-charges.md` |
| 2026-12-02 | Olivier | Claude Code | Étape 1.2 (remplir `AGENTS.md`, créer les milestones et les labels du GitHub Project), puis étape 1.3 (remplir la fiche de cadrage, proposer des formulations du gain visé, donner la complexité des approches, relire prédictions et pièges) | Les règles métier de `AGENTS.md`, les milestones et les labels, l'option 3 du gain visé, les tableaux de complexité comme base de travail | Les options 1 et 2 du gain visé ; les phrases de l'IA d'abord recopiées dans les prédictions, réécrites par l'équipe | À compléter par l'équipe | `conversations-ia/2026-12-02-olivier-doc-contexte-ia-et-cadrage.md` |
| 2026-12-02 | Olivier | Claude Code | Aider à remplir les prédictions de la fiche de cadrage, chercher des données ouvertes (point de départ : CyclOSM), proposer les pièges des instances de référence, proposer la règle d'égalité (brique 2) et les bornes départ et arrivée (brique 4) | Les complexités et ordres de grandeur ; OpenStreetMap pour calibrer le générateur ; la plupart des pièges ; les deux règles, notées comme hypothèses provisoires | Les prédictions brouillons de l'IA, réécrites par l'équipe ; CyclOSM, qui n'est qu'un style de carte ; les pièges « Lys » tapé « Lus » et D+ différent selon le sens | L'IA a présenté « Lys » tapé « Lus » comme un nom court à 2 fautes, alors qu'il n'y en a qu'une ; elle a proposé un piège (D+ différent selon le sens) impossible avec le modèle de données, qui n'a qu'un D+ par lien | `conversations-ia/2026-12-02-olivier-doc-predictions-briques.md` |
| 2026-12-02 | Oswin | Claude Code | Vérifier que tout est prêt pour l'étape 1.4, demander les informations manquantes, puis compléter le prompt du générateur | `docs/PROMPT_GENERATEUR_RINE.md`, copie complétée du gabarit ; Python ; 30 % de saisies avec fautes ; la formule du score hors du générateur ; les répartitions proposées par l'IA pour le réalisme des données | Rien | À compléter par l'équipe | `conversations-ia/2026-12-02-oswin-bench-generateur-prompt.md` |

## Brique 1 - Retrouver

| Date | Qui | Outil | Demandé | Gardé | Rejeté | Erreur de l'IA trouvée | Conversation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | `conversations-ia/...` |

## Brique 2 - Ordonner et prioriser

| Date | Qui | Outil | Demandé | Gardé | Rejeté | Erreur de l'IA trouvée | Conversation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | `conversations-ia/...` |

## Brique 3 - Parcourir un réseau

| Date | Qui | Outil | Demandé | Gardé | Rejeté | Erreur de l'IA trouvée | Conversation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | `conversations-ia/...` |

## Brique 4 - Optimiser sous contrainte

| Date | Qui | Outil | Demandé | Gardé | Rejeté | Erreur de l'IA trouvée | Conversation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | `conversations-ia/...` |

# Spécification du MCD — Sujet 1 : plateforme CTF

Source de vérité partagée pour le diagramme (Mocodo) et le rapport (README.md).

## Entités

| Entité | Identifiant | Attributs | Remarques |
|---|---|---|---|
| PARTICIPANT | id_participant | pseudo (unique), email (unique), empreinte_mdp (CHAR(64), SHA-256/bcrypt de taille fixe), date_inscription | sur-type |
| JOUEUR | (hérité) id_participant | — | sous-type de PARTICIPANT |
| ORGANISATEUR | (hérité) id_participant | — | sous-type de PARTICIPANT |
| PAYS | code_pays (ISO 3166-1 alpha-2) | nom_pays | **bonus** : évite les saisies libres incohérentes |
| EQUIPE | id_equipe | nom_equipe (unique), date_creation | |
| EVENEMENT | id_evenement | nom_evenement, description_evenement, date_heure_debut, date_heure_fin | |
| INSCRIPTION | identifiant relatif (EQUIPE + EVENEMENT) | date_inscription_evt | entité faible (réification de l'inscription) |
| EPREUVE | id_epreuve | titre, enonce, difficulte (facile/moyen/difficile), nb_points, empreinte_flag | |
| DOMAINE | nom_domaine | — | identifié par son nom unique |
| INDICE | id_indice | texte_indice, cout_points | |
| SOUMISSION | id_soumission | date_heure_soumission, flag_propose, est_valide | |

## Héritage

PARTICIPANT ⟶ JOUEUR, ORGANISATEUR : partition **XT** (exclusif + total) — un participant a exactement un rôle.

## Associations (cardinalités côté entité)

| Association | Pattes | Attributs | Règle |
|---|---|---|---|
| RESIDER | PARTICIPANT 0,1 — PAYS 0,N | | pays facultatif |
| APPARTENIR | JOUEUR 0,1 — EQUIPE 1,N (max 5 → contrainte) | date_adhesion | un joueur dans 0 ou 1 équipe ; 1 à 5 membres |
| CREER_EQUIPE | JOUEUR 0,N — EQUIPE 1,1 | | créateur = capitaine |
| CREER_EVENEMENT | ORGANISATEUR 0,N — EVENEMENT 1,1 | | |
| S_INSCRIRE (identifiante) | INSCRIPTION (1,1) identifiant — EQUIPE 0,N | | |
| CONCERNER (identifiante) | INSCRIPTION (1,1) identifiant — EVENEMENT 0,N | | |
| DISQUALIFIER | ORGANISATEUR 0,N — INSCRIPTION 0,1 | date_disqualification, motif_disqualification | une disqualification max par inscription |
| PROPOSER | EVENEMENT 1,N — EPREUVE 1,1 | | au moins une épreuve par événement |
| CONCEVOIR | ORGANISATEUR 0,N — EPREUVE 1,1 | | |
| RELEVER | EPREUVE 1,1 — DOMAINE 0,N | | |
| AIDER | EPREUVE 0,N — INDICE 1,1 | | 0..N indices par épreuve |
| DEBLOQUER | EQUIPE 0,N — INDICE 0,N | date_deblocage | un déblocage par (équipe, indice) |
| EFFECTUER | JOUEUR 0,N — SOUMISSION 1,1 | | |
| CIBLER | EPREUVE 0,N — SOUMISSION 1,1 | | |
| POUR_LE_COMPTE_DE | EQUIPE 0,N — SOUMISSION 1,1 | | **bonus** : historise l'équipe au moment de la soumission |

## Contraintes non exprimables graphiquement (à documenter)

1. Une équipe compte au plus 5 membres (cardinalité max 5 sur APPARTENIR).
2. Le capitaine (CREER_EQUIPE) est membre de son équipe.
3. date_heure_fin > date_heure_debut.
4. Une soumission n'est possible que si l'équipe (POUR_LE_COMPTE_DE) est inscrite à l'événement de l'épreuve ciblée, non disqualifiée, et pendant [debut, fin].
5. L'équipe de la soumission = équipe du joueur au moment de la soumission.
6. Une équipe ne débloque que des indices d'épreuves d'événements auxquels elle est inscrite.
7. difficulte ∈ {facile, moyen, difficile} ; nb_points > 0 ; cout_points ≥ 0.

## Données calculées (non stockées → 3FN)

- Score (équipe, événement) = Σ nb_points des épreuves distinctes ayant ≥ 1 soumission valide de l'équipe − Σ cout_points des indices débloqués.
- Classement : score décroissant ; égalité → plus petite date du dernier événement ayant fait évoluer le score (MAX(date première soumission valide par épreuve, date_deblocage)). Équipes disqualifiées exclues.

## MLD attendu (aperçu)

- PAYS(code_pays, nom_pays)
- PARTICIPANT(id_participant, pseudo, email, empreinte_mdp, date_inscription, #code_pays NULL)
- JOUEUR(#id_participant, #id_equipe NULL, date_adhesion NULL)
- ORGANISATEUR(#id_participant)
- EQUIPE(id_equipe, nom_equipe, date_creation, #id_capitaine)
- EVENEMENT(id_evenement, nom_evenement, description_evenement, date_heure_debut, date_heure_fin, #id_organisateur)
- INSCRIPTION(#id_equipe, #id_evenement, date_inscription_evt, date_disqualification NULL, motif_disqualification NULL, #id_organisateur_disq NULL)
- DOMAINE(nom_domaine)
- EPREUVE(id_epreuve, titre, enonce, difficulte, nb_points, empreinte_flag, #id_evenement, #id_organisateur, #nom_domaine)
- INDICE(id_indice, texte_indice, cout_points, #id_epreuve)
- DEBLOQUER(#id_equipe, #id_indice, date_deblocage)
- SOUMISSION(id_soumission, date_heure_soumission, flag_propose, est_valide, #id_joueur, #id_epreuve, #id_equipe)

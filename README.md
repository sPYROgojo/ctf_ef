# Projet BDD - Plateforme CTF

XTI107 - Bases de données 1

Groupe :
- NOM Prénom
- NOM Prénom

## Sujet

On a choisi le sujet 1 : la base de données d'une plateforme de CTF pour une association étudiante.

## Outil

Le MCD a été fait avec Mocodo (version en ligne : https://www.mocodo.net).
Le fichier source est `mcd/mcd_ctf.mcd`, on peut le recharger dans Mocodo pour regénérer le schéma.

## MCD

![MCD](mcd/mcd_ctf.png)

Le MLD généré à partir du MCD est dans `mcd/mld_ctf.md`.

## Choix de modélisation

**Joueur / Organisateur** : on a utilisé un héritage (XT) de PARTICIPANT plutôt qu'un attribut "role". Comme ça les associations qui ne concernent que les joueurs (équipe, soumissions) ou que les organisateurs (événements, épreuves, disqualification) sont reliées directement à la bonne entité. XT veut dire qu'un participant est forcément l'un des deux, mais pas les deux.

**Équipe** : un joueur appartient à 0 ou 1 équipe, donc APPARTENIR est en 0,1 côté JOUEUR et la date d'adhésion est mise sur l'association. Une équipe a entre 1 et 5 membres (1,5). Le capitaine est représenté par une association à part (CREER_EQUIPE) plutôt qu'un booléen "est_capitaine", pour être sûr qu'il y a un seul capitaine par équipe (1,1). Côté JOUEUR c'est 0,1 : comme le capitaine est membre de son équipe et qu'un joueur n'a qu'une équipe, il ne peut être capitaine que d'une seule équipe.

**Inscription** : on a fait une entité INSCRIPTION (identifiée par l'équipe et l'événement) plutôt qu'une simple association entre EQUIPE et EVENEMENT. Ça permet de relier la disqualification à une inscription : on ne peut disqualifier qu'une équipe inscrite, et au maximum une fois (0,1). La date et le motif sont sur l'association DISQUALIFIER, avec l'organisateur qui l'a faite.

**Soumission** : SOUMISSION est une entité et pas une association entre JOUEUR et EPREUVE, car un joueur peut tenter plusieurs fois la même épreuve. Avec une association il n'y aurait qu'une seule tentative possible par couple (joueur, épreuve).

**Indices** : DEBLOQUER est une association entre EQUIPE et INDICE avec la date de déblocage. Une équipe ne peut débloquer un indice qu'une seule fois.

**Domaine** : DOMAINE est une entité plutôt qu'un attribut texte dans EPREUVE, pour éviter d'écrire le même domaine de plusieurs façons ("Web", "web"...).

**Difficulté** : c'est juste un attribut de EPREUVE, car il n'y a que 3 valeurs possibles (facile, moyen, difficile) qui ne changent pas.

**Mots de passe et flags** : on stocke seulement leur empreinte (hash) dans un champ de taille fixe, jamais en clair.

**Score et classement** : ils ne sont pas stockés car on peut les calculer :
- score = somme des points des épreuves validées par l'équipe (chaque épreuve comptée une fois) - coût des indices débloqués ;
- classement par score décroissant, et en cas d'égalité l'équipe qui a atteint son score en premier passe devant (grâce aux dates des soumissions et des déblocages).

Les stocker ferait une donnée en double qui pourrait devenir fausse.

## Contraintes qu'on ne peut pas mettre dans le MCD

Elles seront ajoutées dans la partie 2 (CHECK ou triggers) :
- une équipe a au maximum 5 membres ;
- un joueur ne peut soumettre que pour une épreuve d'un événement où son équipe est inscrite (et pas disqualifiée), pareil pour débloquer un indice ;
- le capitaine doit être membre de son équipe ;
- la date de fin d'un événement est après la date de début ;
- difficulté ∈ {facile, moyen, difficile}, points > 0.

## Améliorations

- Une entité PAYS au lieu d'un champ texte libre, pour avoir des noms de pays cohérents.
- POUR_LE_COMPTE_DE : on garde l'équipe pour laquelle la soumission a été faite. Si le joueur change d'équipe plus tard, le score de son ancienne équipe ne change pas.
- La date de création de l'équipe.

## 3FN

- **1FN** : tous les attributs sont atomiques, pas de liste (par exemple les membres d'une équipe ne sont pas une liste dans EQUIPE, c'est l'association APPARTENIR).
- **2FN** : les tables avec une clé composée (INSCRIPTION, DEBLOQUER) ont des attributs qui dépendent de toute la clé (la date d'inscription dépend de l'équipe ET de l'événement).
- **3FN** : pas de dépendance entre attributs non clés. Par exemple le nom du pays dépend du code pays, donc il est dans PAYS et pas dans PARTICIPANT. Pareil pour le domaine qui est dans DOMAINE.

# Projet BDD - Plateforme CTF

XTI107 - Bases de données 1

Groupe :
- NOM Prénom
- NOM Prénom

## Sujet

On a choisi le sujet 1 : la base de données d'une plateforme de CTF pour une association étudiante.

## Outil

Le MCD a été fait avec Mocodo (https://www.mocodo.net).
Le fichier source est `mcd/mcd_ctf.mcd`, on peut le recharger dans Mocodo pour regénérer le schéma.

## MCD

![MCD](mcd/mcd_ctf.png)

## Choix de modélisation

**Joueur / Organisateur** : on a utilisé un héritage (XT) de PARTICIPANT plutôt qu'un attribut "role". Comme ça les associations qui ne concernent que les joueurs (équipe, soumissions) ou que les organisateurs (événements, épreuves) sont reliées directement à la bonne entité. XT veut dire qu'un participant est forcément l'un des deux, mais pas les deux.

**Pseudo et email** : ce ne sont pas des identifiants mais ils doivent être uniques (on mettra UNIQUE dans la partie 2). On a préféré un id_participant comme identifiant pour que le pseudo puisse changer.

**Équipe** : un joueur appartient à 0 ou 1 équipe, donc APPARTENIR est en 0,1 côté JOUEUR et la date d'adhésion est mise sur l'association. Une équipe a entre 1 et 5 membres (1,5). Le capitaine est représenté par une association à part (CREER_EQUIPE) plutôt qu'un booléen "est_capitaine", pour être sûr qu'il y a un seul capitaine par équipe (1,1).

**Inscription et disqualification** : S_INSCRIRE est une association entre EQUIPE et EVENEMENT avec la date d'inscription. La disqualification est une autre association entre les mêmes entités, avec la date et le motif. On a fait deux associations plutôt que de mettre les attributs de disqualification dans S_INSCRIRE, car la plupart des équipes ne sont jamais disqualifiées (ça éviterait des attributs vides).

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
- le capitaine doit être membre de son équipe ;
- une équipe ne peut être disqualifiée que d'un événement où elle est inscrite ;
- un joueur ne peut soumettre que pour une épreuve d'un événement où son équipe est inscrite (et pas disqualifiée), pareil pour débloquer un indice ;
- la date de fin d'un événement est après la date de début ;
- difficulté ∈ {facile, moyen, difficile}, points > 0.

## 3FN

- **1FN** : tous les attributs sont atomiques, pas de liste (par exemple les membres d'une équipe ne sont pas une liste dans EQUIPE, c'est l'association APPARTENIR).
- **2FN** : pour les associations avec plusieurs entités (S_INSCRIRE, DISQUALIFIER, DEBLOQUER), les attributs dépendent des deux à la fois (la date d'inscription dépend de l'équipe ET de l'événement).
- **3FN** : pas de dépendance entre attributs non clés. Par exemple le domaine d'une épreuve est dans une entité DOMAINE à part, et le score n'est pas stocké.

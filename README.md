<div align="center">

# 🚩 Plateforme CTF — Base de données

**XTI107 · Bases de données 1 · Projet Partie 1 (MCD)**

![Méthode](https://img.shields.io/badge/méthode-MERISE-blue)
![Outil](https://img.shields.io/badge/outil-Mocodo-orange)
![Normalisation](https://img.shields.io/badge/normalisation-3FN-green)
![Partie](https://img.shields.io/badge/partie-1%2F2-lightgrey)

*Groupe : NOM Prénom · NOM Prénom*

</div>

---

## 📑 Sommaire

1. [Le sujet](#-le-sujet)
2. [Comment ça marche](#-comment-ça-marche)
3. [Le MCD](#-le-mcd)
4. [Choix de modélisation](#-choix-de-modélisation)
5. [Score et classement](#-score-et-classement)
6. [Contraintes](#-contraintes-hors-mcd)
7. [3FN](#-justification-3fn)

---

## 🎯 Le sujet

On a choisi le **sujet 1 : CTF** (Capture The Flag). Une association étudiante veut sa propre plateforme pour organiser des compétitions de cybersécurité : des équipes résolvent des épreuves et soumettent des *flags* pour marquer des points.

## 🔄 Comment ça marche

Le parcours d'un joueur sur la plateforme, et les entités du MCD utilisées à chaque étape :

```mermaid
flowchart LR
    A[👤 Inscription<br/>PARTICIPANT] --> B[👥 Rejoint / crée<br/>une EQUIPE]
    B --> C[📅 L'équipe s'inscrit<br/>à un EVENEMENT]
    C --> D[🧩 Résout une<br/>EPREUVE]
    D -->|bloqué ?| E[💡 Débloque<br/>un INDICE]
    E --> D
    D --> F[🚩 Envoie une<br/>SOUMISSION]
    F -->|flag valide| G[🏆 Points au<br/>classement]
    F -->|flag invalide| D
```

De leur côté, les **organisateurs** créent les événements et les épreuves, et peuvent **disqualifier** une équipe.

## 🗺️ Le MCD

Fait avec [Mocodo](https://www.mocodo.net) — source : [`mcd/mcd_ctf.mcd`](mcd/mcd_ctf.mcd)

![MCD](mcd/mcd_ctf.png)

<details>
<summary><b>📋 Liste des entités (cliquer pour ouvrir)</b></summary>

| Entité | Identifiant | Attributs |
|---|---|---|
| PARTICIPANT | id_participant | pseudo, email, empreinte_mdp, date_inscription, pays |
| JOUEUR | *(hérité)* | — |
| ORGANISATEUR | *(hérité)* | — |
| EQUIPE | id_equipe | nom_equipe |
| EVENEMENT | id_evenement | nom_evenement, description, date_heure_debut, date_heure_fin |
| EPREUVE | id_epreuve | titre, enonce, difficulte, nb_points, empreinte_flag |
| DOMAINE | nom_domaine | — |
| INDICE | id_indice | texte, cout_points |
| SOUMISSION | id_soumission | date_heure, flag_propose, est_valide |

</details>

## 🧠 Choix de modélisation

<details open>
<summary><b>Joueur / Organisateur → héritage XT</b></summary>

On a utilisé un héritage de PARTICIPANT plutôt qu'un attribut "role". Comme ça les associations qui ne concernent que les joueurs (équipe, soumissions) ou que les organisateurs (événements, épreuves) sont reliées directement à la bonne entité. **XT** = un participant est forcément l'un des deux, mais pas les deux.
</details>

<details>
<summary><b>Pseudo et email</b></summary>

Ils doivent être uniques mais ce ne sont pas des identifiants (on mettra `UNIQUE` dans la partie 2). On a préféré un `id_participant` pour que le pseudo puisse changer.
</details>

<details>
<summary><b>Équipe et capitaine</b></summary>

Un joueur appartient à 0 ou 1 équipe → APPARTENIR en **0,1** côté JOUEUR, avec la date d'adhésion sur l'association. Une équipe a entre 1 et 5 membres → **1,5**.

Le capitaine est une association à part (CREER_EQUIPE) plutôt qu'un booléen `est_capitaine`, pour être sûr qu'il y a **un seul capitaine par équipe** (1,1).
</details>

<details>
<summary><b>Inscription et disqualification</b></summary>

S_INSCRIRE relie EQUIPE et EVENEMENT avec la date d'inscription. La disqualification est une autre association entre les mêmes entités (date + motif). On a fait deux associations plutôt que de tout mettre dans S_INSCRIRE, car la plupart des équipes ne sont jamais disqualifiées : ça évite des attributs vides.
</details>

<details>
<summary><b>Soumission → entité, pas association</b></summary>

Un joueur peut tenter **plusieurs fois** la même épreuve. Avec une association JOUEUR–EPREUVE il n'y aurait qu'une seule tentative possible par couple (joueur, épreuve), donc SOUMISSION est une entité.
</details>

<details>
<summary><b>Indices, domaine, difficulté</b></summary>

- **DEBLOQUER** : association EQUIPE–INDICE avec la date → une équipe débloque un indice une seule fois.
- **DOMAINE** : entité plutôt qu'un texte dans EPREUVE, pour éviter "Web", "web", "WEB"...
- **Difficulté** : simple attribut, il n'y a que 3 valeurs fixes (facile, moyen, difficile).
</details>

<details>
<summary><b>Sécurité</b></summary>

Mots de passe et flags : on stocke seulement leur **empreinte (hash)** dans un champ de taille fixe, jamais en clair.
</details>

## 🏆 Score et classement

> [!NOTE]
> Le score et le classement **ne sont pas stockés** : on peut les calculer à partir des soumissions et des déblocages. Les stocker ferait une donnée en double qui pourrait devenir fausse.

$$\text{score} = \sum \text{points des épreuves validées} - \sum \text{coût des indices débloqués}$$

- chaque épreuve n'est comptée **qu'une fois**, même si plusieurs membres la valident ;
- classement par score décroissant ;
- en cas d'égalité, l'équipe qui a atteint son score **en premier** passe devant (grâce aux dates).

## ⚠️ Contraintes hors MCD

> [!IMPORTANT]
> Ces règles ne se voient pas sur le MCD, elles seront ajoutées dans la partie 2 (`CHECK` ou triggers).

- [ ] une équipe a au maximum 5 membres
- [ ] le capitaine doit être membre de son équipe
- [ ] une équipe ne peut être disqualifiée que d'un événement où elle est inscrite
- [ ] un joueur ne soumet que pour un événement où son équipe est inscrite (et pas disqualifiée) — pareil pour les indices
- [ ] `date_heure_fin` > `date_heure_debut`
- [ ] difficulté ∈ {facile, moyen, difficile}, points > 0

## ✅ Justification 3FN

| Forme | Vérification |
|---|---|
| **1FN** | Tous les attributs sont atomiques, pas de liste (les membres d'une équipe passent par APPARTENIR, pas par une liste dans EQUIPE). |
| **2FN** | Dans S_INSCRIRE, DISQUALIFIER et DEBLOQUER, les attributs dépendent des deux entités à la fois (la date d'inscription dépend de l'équipe **et** de l'événement). |
| **3FN** | Pas de dépendance entre attributs non clés : le domaine est dans une entité à part, et le score n'est pas stocké. |

---

<div align="center">

*Partie 2 à venir : MLD, MPD en SQL, remplissage et requêtes.*

</div>

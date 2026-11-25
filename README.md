# Projet Bases de données 1 — Plateforme CTF

**Module :** XTI107 — Bases de données 1 : Concepts de base (EFREI)
**Partie 1 :** Modèle conceptuel de données (MCD) normalisé, méthode MERISE

**Membres du groupe :**

- NOM Prénom
- NOM Prénom
- NOM Prénom

## 1. Sujet choisi

Le sujet retenu est le **Sujet n°1 : plateforme de CTF** (*Capture The Flag*). Une association étudiante de cybersécurité souhaite organiser des compétitions tout au long de l'année : des équipes de joueurs s'inscrivent à des événements, résolvent des épreuves en soumettant des flags, peuvent débloquer des indices payants en points, et sont classées par score.

Ce sujet a été choisi parce qu'il couvre un éventail complet de situations de modélisation : héritage (joueur / organisateur), association porteuse de données (déblocage d'indice), entité faible (inscription disqualifiable), historisation (soumissions multiples) et données calculées (score, classement) qu'il faut savoir **ne pas** stocker. Il rejoint aussi un domaine qui intéresse directement les membres du groupe.

## 2. Contenu du dépôt

```
.
├── README.md               rapport (ce fichier)
├── docs/
│   └── spec_mcd.md         spécification de travail du modèle (entités, cardinalités, contraintes)
├── mcd/
│   ├── mcd_ctf.mcd         source textuelle du MCD (Mocodo)
│   ├── mcd_ctf.png         capture du MCD
│   ├── mcd_ctf.svg         MCD en vectoriel
│   ├── mld_ctf.md          MLD dérivé du MCD
│   └── ddl_ctf.sql         ébauche du MPD (SQL) générée par Mocodo, base de la Partie 2
└── sujet/
    ├── Projet1.pdf         énoncé du projet
    └── Introduction_Git.pdf
```

## 3. Outil de modélisation

Le MCD est produit avec **[Mocodo](https://www.mocodo.net/)**, un outil de modélisation MERISE qui génère le diagramme à partir d'une description textuelle.

Utiliser un outil « texte → diagramme » plutôt qu'un éditeur graphique permet :

- de **versionner** le modèle sous Git comme du code : chaque modification d'entité ou de cardinalité apparaît dans un diff lisible, ce qui facilite le travail à plusieurs et la relecture ;
- de **regénérer** le diagramme et le MLD de façon reproductible, sans dérive entre le schéma et sa source ;
- de dériver automatiquement le MLD, ce qui limite les erreurs de traduction pour la Partie 2.

Pour regénérer le diagramme à partir de la source :

```bash
pip install mocodo
python -m mocodo -i mcd/mcd_ctf.mcd -t markdown sql
```

La première commande installe Mocodo (version utilisée : 4.3.3). La seconde produit le diagramme (SVG), le MLD (Markdown) et l'ébauche SQL. La version en ligne ([mocodo.net](https://www.mocodo.net/)) accepte le même fichier source.

Remarque de lecture : dans la notation de Mocodo, les flèches de l'héritage partent du triangle **XT** vers les sous-types JOUEUR et ORGANISATEUR. Ce sens (`->`) indique le mode de passage au relationnel retenu : chaque sous-type devient une table dont la clé est aussi clé étrangère vers PARTICIPANT.

## 4. Modèle conceptuel de données

![MCD](mcd/mcd_ctf.png)

*Source : [`mcd/mcd_ctf.mcd`](mcd/mcd_ctf.mcd) — MLD : [`mcd/mld_ctf.md`](mcd/mld_ctf.md)*

Le modèle comporte 11 entités (dont 2 sous-types et 1 entité faible) et 15 associations :

| Entités | Associations |
|---|---|
| PARTICIPANT (sur-type), JOUEUR, ORGANISATEUR | RESIDER, APPARTENIR, CREER_EQUIPE |
| PAYS, EQUIPE, EVENEMENT, INSCRIPTION | CREER_EVENEMENT, S_INSCRIRE, CONCERNER, DISQUALIFIER |
| EPREUVE, DOMAINE, INDICE, SOUMISSION | PROPOSER, CONCEVOIR, RELEVER, AIDER, DEBLOQUER |
| | EFFECTUER, CIBLER, POUR_LE_COMPTE_DE |

## 5. Dictionnaire des données

Les types sont indicatifs ; ils seront fixés lors du passage au MPD (Partie 2).

| Attribut | Entité / association | Signification | Type | Contraintes |
|---|---|---|---|---|
| id_participant | PARTICIPANT | Identifiant du participant (hérité par JOUEUR et ORGANISATEUR) | Entier | Identifiant |
| pseudo | PARTICIPANT | Pseudonyme affiché | VARCHAR(30) | Obligatoire, unique |
| email | PARTICIPANT | Adresse e-mail | VARCHAR(255) | Obligatoire, unique |
| empreinte_mdp | PARTICIPANT | Empreinte hachée du mot de passe | CHAR(64) | Obligatoire, taille fixe |
| date_inscription | PARTICIPANT | Date d'inscription sur la plateforme | DATE | Obligatoire |
| code_pays | PAYS | Code ISO 3166-1 alpha-2 | CHAR(2) | Identifiant |
| nom_pays | PAYS | Nom du pays | VARCHAR(100) | Obligatoire |
| id_equipe | EQUIPE | Identifiant de l'équipe | Entier | Identifiant |
| nom_equipe | EQUIPE | Nom de l'équipe | VARCHAR(50) | Obligatoire, unique |
| date_creation | EQUIPE | Date de création de l'équipe | DATE | Obligatoire |
| date_adhesion | APPARTENIR | Date à laquelle le joueur a rejoint son équipe | DATE | Obligatoire si le joueur a une équipe |
| id_evenement | EVENEMENT | Identifiant de l'événement | Entier | Identifiant |
| nom_evenement | EVENEMENT | Nom de l'événement | VARCHAR(100) | Obligatoire |
| description_evenement | EVENEMENT | Description de l'événement | TEXT | — |
| date_heure_debut | EVENEMENT | Début de l'événement | DATETIME | Obligatoire |
| date_heure_fin | EVENEMENT | Fin de l'événement | DATETIME | Obligatoire, > date_heure_debut |
| date_inscription_evt | INSCRIPTION | Date d'inscription de l'équipe à l'événement | DATETIME | Obligatoire |
| date_disqualification | DISQUALIFIER | Date de la disqualification | DATETIME | Obligatoire si disqualification |
| motif_disqualification | DISQUALIFIER | Motif (triche, etc.) | VARCHAR(255) | Obligatoire si disqualification |
| id_epreuve | EPREUVE | Identifiant de l'épreuve | Entier | Identifiant |
| titre | EPREUVE | Titre de l'épreuve | VARCHAR(100) | Obligatoire |
| enonce | EPREUVE | Énoncé de l'épreuve | TEXT | Obligatoire |
| difficulte | EPREUVE | Niveau de difficulté | VARCHAR(10) | ∈ {facile, moyen, difficile} |
| nb_points | EPREUVE | Points rapportés par l'épreuve | Entier | > 0 |
| empreinte_flag | EPREUVE | Empreinte hachée du flag attendu | CHAR(64) | Obligatoire, taille fixe |
| nom_domaine | DOMAINE | Domaine de cybersécurité (Web, OSINT…) | VARCHAR(50) | Identifiant |
| id_indice | INDICE | Identifiant de l'indice | Entier | Identifiant |
| texte_indice | INDICE | Contenu de l'indice | TEXT | Obligatoire |
| cout_points | INDICE | Points retirés au déblocage | Entier | ≥ 0 |
| date_deblocage | DEBLOQUER | Date du déblocage par l'équipe | DATETIME | Obligatoire |
| id_soumission | SOUMISSION | Identifiant de la tentative | Entier | Identifiant |
| date_heure_soumission | SOUMISSION | Horodatage de la tentative | DATETIME | Obligatoire |
| flag_propose | SOUMISSION | Flag saisi par le joueur | VARCHAR(255) | Obligatoire |
| est_valide | SOUMISSION | Résultat de la tentative | BOOLÉEN | Obligatoire |

## 6. Règles de gestion et leur traduction dans le MCD

| Règle de l'énoncé | Traduction dans le MCD |
|---|---|
| Pseudo et e-mail uniques | Attributs `pseudo` et `email` de PARTICIPANT, contrainte d'unicité |
| Mot de passe jamais stocké en clair, empreinte de taille fixe | `empreinte_mdp` de type CHAR (taille fixe) |
| Date d'inscription, pays facultatif | `date_inscription` ; association RESIDER (PARTICIPANT **0,1** — PAYS 0,N) |
| Un participant est soit joueur, soit organisateur | Héritage PARTICIPANT → JOUEUR, ORGANISATEUR avec contrainte **XT** |
| Une équipe a un nom unique | `nom_equipe` unique dans EQUIPE |
| Équipe créée par un seul joueur, qui devient capitaine | CREER_EQUIPE (JOUEUR 0,N — EQUIPE **1,1**) |
| Une équipe compte entre 1 et 5 membres | APPARTENIR côté EQUIPE **1,N** ; maximum 5 : contrainte documentée (§9) |
| Un joueur appartient à 0 ou 1 équipe, date d'adhésion conservée | APPARTENIR côté JOUEUR **0,1**, attribut `date_adhesion` |
| Un événement a nom, description, début, fin | Attributs de EVENEMENT ; fin > début : contrainte (§9) |
| Un événement est créé par un seul organisateur | CREER_EVENEMENT (ORGANISATEUR 0,N — EVENEMENT **1,1**) |
| Inscription N–N équipe/événement avec date | Entité faible INSCRIPTION identifiée par S_INSCRIRE et CONCERNER, attribut `date_inscription_evt` |
| Une équipe doit être inscrite pour participer | Contrainte sur SOUMISSION et DEBLOQUER (§9), rendue vérifiable par INSCRIPTION |
| Un organisateur peut disqualifier une équipe d'un événement, date et motif conservés | DISQUALIFIER (ORGANISATEUR 0,N — INSCRIPTION **0,1**), attributs `date_disqualification`, `motif_disqualification` |
| Une équipe disqualifiée disparaît du classement | Classement calculé en excluant les inscriptions disqualifiées (§7.10) |
| Un événement propose au moins une épreuve ; une épreuve appartient à un seul événement | PROPOSER (EVENEMENT **1,N** — EPREUVE **1,1**) |
| Une épreuve est créée par un organisateur | CONCEVOIR (ORGANISATEUR 0,N — EPREUVE **1,1**) |
| Titre, énoncé, difficulté, points, flag haché | Attributs de EPREUVE ; `difficulte` à domaine contrôlé ; `empreinte_flag` CHAR |
| Une épreuve relève d'un domaine identifié par un nom unique | Entité DOMAINE (identifiant `nom_domaine`), RELEVER (EPREUVE **1,1** — DOMAINE 0,N) |
| Plusieurs tentatives par joueur et par épreuve, avec date, flag proposé et résultat | Entité SOUMISSION reliée par EFFECTUER (JOUEUR 0,N) et CIBLER (EPREUVE 0,N) |
| Soumission uniquement pour un événement auquel l'équipe est inscrite | Contrainte (§9), vérifiable via POUR_LE_COMPTE_DE et INSCRIPTION |
| Une épreuve ne compte qu'une fois dans le score d'une équipe | Règle de calcul du score (§7.10) : épreuves **distinctes** validées |
| Une épreuve a de 0 à N indices, chacun avec texte et coût | INDICE, AIDER (EPREUVE **0,N** — INDICE **1,1**) |
| Une équipe débloque un indice, date conservée, coût retiré du score | DEBLOQUER (EQUIPE 0,N — INDICE 0,N), attribut `date_deblocage` ; coût déduit au calcul |
| Score et classement par événement | Données calculées, non stockées (§7.10) |

## 7. Choix de modélisation justifiés

### 7.1 Héritage PARTICIPANT → JOUEUR / ORGANISATEUR (XT)

Trois solutions étaient possibles : une seule entité PARTICIPANT munie d'un attribut `role`, deux entités JOUEUR et ORGANISATEUR indépendantes, ou une spécialisation.

- **Spécialiser plutôt qu'utiliser un attribut `role`** permet de rattacher chaque association au bon type de participant : APPARTENIR, CREER_EQUIPE et EFFECTUER ne concernent que JOUEUR ; CREER_EVENEMENT, CONCEVOIR et DISQUALIFIER ne concernent qu'ORGANISATEUR. Avec un attribut `role`, le schéma laisserait un organisateur rejoindre une équipe ou soumettre un flag, et chaque association devrait être protégée par une contrainte supplémentaire.
- **Spécialiser plutôt que créer deux entités indépendantes** permet de factoriser les attributs communs (pseudo, e-mail, empreinte, date d'inscription, pays) et surtout de garantir l'unicité du pseudo et de l'e-mail **sur l'ensemble de la plateforme** avec une seule contrainte d'unicité. Avec deux entités séparées, un même pseudo pourrait exister une fois comme joueur et une fois comme organisateur.
- La contrainte **XT** (exclusion + totalité) traduit exactement « un participant est soit un joueur, soit un organisateur » : **X** interdit d'avoir les deux rôles, **T** impose d'en avoir un.

### 7.2 INSCRIPTION : entité faible plutôt qu'association porteuse

L'inscription d'une équipe à un événement est naturellement une association N–N porteuse de `date_inscription_evt`. Or la disqualification porte sur **cette inscription** (une équipe est disqualifiée *d'un événement*), et MERISE ne permet pas de relier une association à une autre.

Réifier l'inscription en entité faible, identifiée relativement à EQUIPE et EVENEMENT (associations identifiantes S_INSCRIRE et CONCERNER), plutôt que la laisser en association porteuse permet :

- de **conserver l'unicité** du couple (équipe, événement), puisque l'identifiant d'INSCRIPTION est ce couple ; une entité avec un identifiant propre artificiel ne l'aurait pas garanti ;
- de rattacher DISQUALIFIER à l'inscription elle-même, ce qui **garantit qu'on ne peut disqualifier qu'une équipe inscrite**. Une association ternaire ORGANISATEUR–EQUIPE–EVENEMENT aurait permis de disqualifier une équipe jamais inscrite ;
- avec la cardinalité **0,1** côté INSCRIPTION, de limiter à **une seule disqualification** par inscription, ce qui correspond à la règle (une équipe disqualifiée l'est définitivement pour cet événement).

### 7.3 SOUMISSION : entité plutôt qu'association JOUEUR–EPREUVE

Une tentative relie un joueur à une épreuve. La modéliser par une association porteuse JOUEUR–EPREUVE donnerait à chaque occurrence l'identifiant (joueur, épreuve) : **une seule tentative** serait alors possible par joueur et par épreuve, ce qui contredit l'énoncé (« un joueur peut tenter plusieurs fois la même épreuve »). Pour l'autoriser, il faudrait faire entrer la date dans l'identifiant, via une entité DATE artificielle, et deux tentatives à la même seconde entreraient en conflit.

Utiliser une entité SOUMISSION à identifiant propre plutôt qu'une association permet d'enregistrer un nombre quelconque de tentatives, chacune avec son horodatage, son flag proposé et son résultat, et de la relier en plus à l'équipe pour laquelle elle est faite (POUR_LE_COMPTE_DE, voir §8).

### 7.4 DEBLOQUER : association porteuse plutôt qu'entité

À l'inverse des soumissions, un indice ne se débloque **qu'une fois** par équipe : le payer deux fois n'a pas de sens et fausserait le score. Utiliser une association porteuse EQUIPE–INDICE plutôt qu'une entité DEBLOCAGE à identifiant propre permet que l'identifiant (équipe, indice) **interdise structurellement** un double déblocage, sans contrainte supplémentaire. La seule information propre au déblocage, `date_deblocage`, dépend bien de ce couple.

### 7.5 DOMAINE : entité plutôt qu'attribut texte

Un attribut texte `domaine` dans EPREUVE laisserait coexister « Crypto », « Cryptographie » et « cryptographie », rendant les regroupements par domaine faux. Utiliser une entité DOMAINE plutôt qu'un attribut libre permet :

- de **garantir une liste de référence** : une épreuve ne peut relever que d'un domaine existant ;
- de gérer une liste **ouverte** (l'énoncé donne des exemples, « Web, Cryptographie, … ») sans modifier le schéma : ajouter un domaine revient à insérer une ligne ;
- de lister les domaines même sans épreuve associée (cardinalité 0,N).

Le nom étant unique par définition (« les domaines sont identifiés par un nom unique »), il sert directement d'identifiant.

### 7.6 Difficulté : attribut à domaine contrôlé plutôt qu'entité

Le raisonnement inverse s'applique à la difficulté. Les valeurs sont **fermées et fixées par l'énoncé** (facile, moyen, difficile) et ne portent aucune information propre. Utiliser un attribut à domaine de valeurs contrôlé (CHECK ou type énuméré en Partie 2) plutôt qu'une entité DIFFICULTE permet d'éviter une jointure supplémentaire à chaque lecture, tout en interdisant les valeurs hors liste. Une entité ne se justifierait que si la liste devait évoluer ou porter des attributs (coefficient, couleur d'affichage…).

### 7.7 Capitaine : association CREER_EQUIPE plutôt que booléen sur APPARTENIR

Un booléen `est_capitaine` sur APPARTENIR ne garantit pas qu'une équipe a **exactement un** capitaine : aucune contrainte de cardinalité n'empêche zéro ou plusieurs membres marqués « capitaine ». Utiliser une association CREER_EQUIPE de cardinalité **1,1** côté EQUIPE plutôt qu'un booléen permet que chaque équipe ait exactement un créateur-capitaine, ce qui se traduira en Partie 2 par une clé étrangère obligatoire `id_capitaine` dans EQUIPE. La cohérence restante (le capitaine est membre de son équipe) est une contrainte documentée (§9).

### 7.8 Empreintes hachées de taille fixe

L'énoncé impose que le mot de passe et le flag soient stockés sous forme hachée, « sous la forme d'une chaîne de caractères de taille fixe ». Utiliser un type `CHAR(64)` plutôt qu'un `VARCHAR` traduit cette propriété : une fonction de hachage produit toujours une sortie de même longueur (64 caractères hexadécimaux pour SHA-256), quelle que soit la longueur du secret. Pour le mot de passe, un algorithme salé et lent (bcrypt, Argon2) est préférable ; il produit lui aussi une chaîne de taille fixe et seule la longueur du type serait ajustée.

La vérification d'un flag se fait en hachant la proposition du joueur puis en comparant le résultat à `empreinte_flag` : le flag attendu n'est jamais présent en clair dans la base.

### 7.9 Flag proposé conservé tel que saisi

L'énoncé demande de conserver, pour chaque tentative, « le flag proposé ». Stocker la saisie brute plutôt qu'une empreinte permet aux organisateurs d'**auditer** les tentatives : repérer une même mauvaise réponse soumise par plusieurs équipes (partage de flags), une tentative de force brute ou une faute de frappe récurrente qui signalerait un énoncé ambigu. Une proposition invalide n'est pas un secret.

Le compromis est qu'une proposition **valide** contient le flag en clair. En Partie 2, l'accès à `flag_propose` sera réservé aux organisateurs (droits ou vue dédiée) ; une alternative possible serait de n'en conserver que l'empreinte pour les tentatives valides.

### 7.10 Score et classement : données calculées non stockées

Stocker un attribut `score` dans EQUIPE ou INSCRIPTION introduirait une donnée **dérivée** des soumissions, des épreuves et des déblocages. Chaque nouvelle soumission valide, chaque déblocage, chaque correction du barème d'une épreuve obligerait à mettre ce score à jour, avec un risque d'incohérence (anomalie de mise à jour) ; c'est aussi une dépendance transitive incompatible avec la 3FN. Calculer le score à la demande plutôt que le stocker garantit qu'il reflète toujours les données de base.

**Score** d'une équipe *E* pour un événement *V* :

> score(E, V) = Σ `nb_points` des épreuves **distinctes** de *V* ayant au moins une soumission valide pour le compte de *E*
> − Σ `cout_points` des indices d'épreuves de *V* débloqués par *E*

Le mot « distinctes » applique la règle « une épreuve n'est comptabilisée qu'une seule fois, même si plusieurs membres la valident ».

**Classement** d'un événement :

1. les équipes inscrites et **non disqualifiées** sont seules classées ;
2. tri par score décroissant ;
3. en cas d'égalité, l'équipe qui a atteint son score **en premier** est mieux classée. Le moment où le score est atteint est la date du dernier événement l'ayant fait évoluer : MAX(date de la première soumission valide de chaque épreuve validée, `date_deblocage` de chaque indice débloqué). La plus petite de ces dates l'emporte.

## 8. Améliorations apportées (bonus)

| Amélioration | Apport |
|---|---|
| **Entité PAYS** (code ISO 3166-1 alpha-2, nom) reliée par RESIDER (0,1) | Utiliser une table de référence plutôt qu'un attribut texte libre évite les saisies incohérentes (« France », « FR », « france ») et permet des statistiques fiables par pays. Le pays reste facultatif, comme l'exige l'énoncé. |
| **Association POUR_LE_COMPTE_DE** (SOUMISSION 1,1 — EQUIPE 0,N) | Un joueur peut changer d'équipe. Déduire l'équipe d'une soumission à partir de l'équipe **actuelle** du joueur réécrirait l'historique : les points d'un ancien membre passeraient à sa nouvelle équipe. Historiser l'équipe au moment de la soumission fige le score des événements passés et simplifie le calcul du score. |
| **Attribut `date_creation`** dans EQUIPE | Permet de dater la création de l'équipe indépendamment des adhésions, et de contrôler qu'une adhésion n'est pas antérieure à la création. |
| **DISQUALIFIER rattaché à l'organisateur** | Conserver l'organisateur à l'origine de la disqualification, en plus de la date et du motif, assure la traçabilité de la décision. |

Pistes non retenues pour ce rendu : historiser toutes les appartenances successives d'un joueur (l'énoncé ne demande que l'équipe actuelle et sa date d'adhésion), ou rattacher une épreuve à plusieurs domaines.

## 9. Contraintes d'intégrité non représentables dans le MCD

Certaines règles ne peuvent pas être exprimées par des cardinalités. Elles sont documentées ici et seront mises en œuvre en Partie 2 par des contraintes `CHECK`, `UNIQUE` ou des déclencheurs (*triggers*).

| N° | Contrainte | Mise en œuvre prévue |
|---|---|---|
| C1 | Une équipe compte **au plus 5 membres** (le MCD n'exprime que 1,N sur APPARTENIR). | Trigger avant ajout d'un joueur à une équipe |
| C2 | Le capitaine (CREER_EQUIPE) est **membre** de son équipe (APPARTENIR). | Trigger / vérification transactionnelle |
| C3 | `date_heure_fin` > `date_heure_debut` pour un événement. | `CHECK` |
| C4 | Une soumission n'est acceptée que si l'équipe (POUR_LE_COMPTE_DE) est **inscrite** à l'événement de l'épreuve ciblée, **non disqualifiée**, et si `date_heure_soumission` ∈ [début, fin] de l'événement. | Trigger avant insertion dans SOUMISSION |
| C5 | L'équipe d'une soumission est l'**équipe du joueur** au moment de la soumission. | Trigger avant insertion dans SOUMISSION |
| C6 | Une équipe ne débloque que des indices d'épreuves d'événements **auxquels elle est inscrite**. | Trigger avant insertion dans DEBLOQUER |
| C7 | `difficulte` ∈ {facile, moyen, difficile} ; `nb_points` > 0 ; `cout_points` ≥ 0. | `CHECK` |

La cardinalité 1,N de PROPOSER (au moins une épreuve par événement) implique en outre de créer un événement et sa première épreuve dans une même transaction.

## 10. Justification de la troisième forme normale

### 10.1 Schéma relationnel (MLD)

Le passage au MLD applique les règles habituelles : une association 1,1 / 0,1 devient une clé étrangère dans l'entité correspondante, une association N–N devient une relation. La version générée par Mocodo se trouve dans [`mcd/mld_ctf.md`](mcd/mld_ctf.md). Ci-dessous, la clé primaire figure en tête de chaque relation (pour INSCRIPTION et DEBLOQUER, les deux premiers attributs) et `#` marque une clé étrangère.

```
PAYS(code_pays, nom_pays)
PARTICIPANT(id_participant, pseudo, email, empreinte_mdp, date_inscription, #code_pays NULL)
JOUEUR(#id_participant, #id_equipe NULL, date_adhesion NULL)
ORGANISATEUR(#id_participant)
EQUIPE(id_equipe, nom_equipe, date_creation, #id_capitaine)
EVENEMENT(id_evenement, nom_evenement, description_evenement, date_heure_debut, date_heure_fin, #id_organisateur)
INSCRIPTION(#id_equipe, #id_evenement, date_inscription_evt, date_disqualification NULL,
            motif_disqualification NULL, #id_organisateur_disq NULL)
DOMAINE(nom_domaine)
EPREUVE(id_epreuve, titre, enonce, difficulte, nb_points, empreinte_flag,
        #id_evenement, #id_organisateur, #nom_domaine)
INDICE(id_indice, texte_indice, cout_points, #id_epreuve)
DEBLOQUER(#id_equipe, #id_indice, date_deblocage)
SOUMISSION(id_soumission, date_heure_soumission, flag_propose, est_valide,
           #id_joueur, #id_epreuve, #id_equipe)
```

APPARTENIR (0,1 côté JOUEUR) est absorbée dans JOUEUR et DISQUALIFIER (0,1 côté INSCRIPTION) dans INSCRIPTION, d'où les colonnes facultatives.

### 10.2 Première forme normale

Tous les attributs sont **atomiques** et il n'existe **aucun groupe répétitif** :

- les membres d'une équipe ne sont pas une liste stockée dans EQUIPE : chaque joueur référence son équipe (APPARTENIR) ;
- les indices d'une épreuve, les tentatives d'un joueur et les inscriptions d'une équipe sont des occurrences distinctes d'INDICE, SOUMISSION et INSCRIPTION, et non des colonnes `indice1`, `indice2`… ;
- les dates et heures sont des valeurs uniques (`date_heure_debut`, `date_heure_fin`), pas une « période » composite ;
- chaque relation possède une clé primaire.

### 10.3 Deuxième forme normale

La 2FN n'est en jeu que pour les relations à **clé composée** ; toutes les autres ont une clé simple et sont donc en 2FN dès lors qu'elles sont en 1FN.

- **INSCRIPTION(id_equipe, id_evenement)** : `date_inscription_evt` dépend du couple (une équipe a une date d'inscription différente pour chaque événement). Les attributs de disqualification dépendent aussi du couple : une équipe est disqualifiée *d'un événement donné*, pas de tous. Aucun attribut ne dépend de `id_equipe` seul ou de `id_evenement` seul.
- **DEBLOQUER(id_equipe, id_indice)** : `date_deblocage` dépend du couple, ni de l'équipe seule ni de l'indice seul.

### 10.4 Troisième forme normale

Aucun attribut non clé ne dépend d'un autre attribut non clé (pas de dépendance transitive). Les points sensibles :

- **Score et classement non stockés** : ils dépendent des soumissions, des épreuves et des déblocages ; les stocker créerait une dépendance transitive et des anomalies de mise à jour (§7.10).
- **Pays** : `nom_pays` est dans PAYS et non dans PARTICIPANT. Sinon on aurait `id_participant → code_pays → nom_pays`.
- **Domaine** : le domaine est référencé par sa clé dans EPREUVE ; aucune information sur le domaine n'est recopiée dans l'épreuve.
- **Organisateur d'une épreuve** : `#id_organisateur` dans EPREUVE n'est pas déductible de l'événement. Le concepteur d'une épreuve peut être un organisateur différent du créateur de l'événement : il n'existe pas de dépendance `id_evenement → id_organisateur` à l'intérieur d'EPREUVE.
- **Événement d'un indice ou d'une soumission** : INDICE et SOUMISSION ne stockent pas `id_evenement`, qui se déduit de l'épreuve. Le stocker créerait la dépendance transitive `id_indice → id_epreuve → id_evenement`.
- **Équipe d'une soumission** : `#id_equipe` dans SOUMISSION ne dépend pas transitivement de `#id_joueur`, car un joueur peut changer d'équipe. L'équipe de la soumission est un fait historique, déterminé par la soumission elle-même, alors que `JOUEUR.id_equipe` est l'équipe actuelle.
- **Résultat d'une tentative** : `est_valide` est le verdict rendu au moment de la soumission, que l'énoncé demande de conserver. Il ne dépend pas de façon stable de (`flag_propose`, `id_epreuve`), car le flag d'une épreuve peut être corrigé après coup : recalculer le verdict à partir du flag courant fausserait l'historique.
- **Clés candidates** : `pseudo`, `email` (PARTICIPANT) et `nom_equipe` (EQUIPE) déterminent toute la ligne, mais ce sont des clés candidates (uniques) ; ces dépendances ne violent donc pas la 3FN.

Le modèle est donc en **troisième forme normale**.

## 11. Aperçu de la Partie 2

La seconde partie partira de ce MCD pour produire le MLD puis le MPD en SQL : création des tables avec clés primaires et étrangères, contraintes `UNIQUE`, `NOT NULL` et `CHECK` (C3, C7), et déclencheurs pour les contraintes C1, C2 et C4 à C6. La base sera ensuite peuplée avec un jeu de données réaliste généré à l'aide d'une IA générative. Enfin, des requêtes SQL DML exploiteront ces données, en particulier le calcul du score et du classement d'un événement selon les règles du §7.10.

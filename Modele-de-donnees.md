Le projet utilise trois collections : deux collections de base et une collection d'authentification. Cette page donne les champs, les types et les relations. Les valeurs des règles d'accès sont dans [Règles d'accès](Regles-dacces).

## Vue d'ensemble

```mermaid
erDiagram
    accTitle: Modèle de données du prêt d'équipement
    accDescr: Un membre peut avoir plusieurs prêts. Un équipement peut être l'objet de plusieurs prêts dans le temps. La collection membres est une collection d'authentification.

    MEMBRES ||--o{ PRETS : "emprunte"
    EQUIPEMENTS ||--o{ PRETS : "est prêté"

    MEMBRES {
        string id PK
        string email
        string nom
        string role
    }

    EQUIPEMENTS {
        string id PK
        string nom
        string categorie
        string numero_serie
        string etat
        string photo
    }

    PRETS {
        string id PK
        string equipement FK
        string membre FK
        date date_debut
        date date_retour_prevue
        bool retourne
    }
```

Les deux champs de relation sont marqués requis : un prêt sans équipement ni membre n'a pas de sens.

## Collection equipements

| Champ | Type | Requis | Remarque |
|---|---|---|---|
| `nom` | texte | oui | 120 caractères au maximum |
| `categorie` | sélection | oui | `ordinateur`, `projecteur`, `camera`, `autre` |
| `numero_serie` | texte | oui | 60 caractères au maximum |
| `etat` | sélection | oui | `disponible`, `pret`, `maintenance` |
| `photo` | fichier | non | Une image PNG ou JPEG, 5 Mo au maximum |

## Collection membres

Collection de type **authentification**. Elle contient les champs système de PocketBase — `id`, `email`, `password`, `verified`, `tokenKey` — et deux champs propres.

| Champ | Type | Requis | Remarque |
|---|---|---|---|
| `nom` | texte | oui | 80 caractères au maximum |
| `role` | sélection | oui | `etudiant` ou `technicien` |

Le champ `role` est le seul élément qui distingue les droits dans les expressions. Il est lisible dans les règles par `@request.auth.role`.

## Collection prets

| Champ | Type | Requis | Remarque |
|---|---|---|---|
| `equipement` | relation | oui | Vers `equipements`, une seule valeur |
| `membre` | relation | oui | Vers `membres`, une seule valeur |
| `date_debut` | date | oui | Début du prêt |
| `date_retour_prevue` | date | oui | Retour attendu |
| `retourne` | booléen | non | Vrai quand le matériel est revenu |

## Relations et suppression

Les relations sont configurées sans suppression en cascade. Il faut donc gérer l'ordre des suppressions : retirer d'abord les prêts liés à un équipement, ou préférer le passage à l'état `maintenance` pour un équipement qui quitte l'inventaire.

## Champs système

Chaque enregistrement possède un `id` de 15 caractères, généré automatiquement, et des champs `created` et `updated` gérés par PocketBase. Ces champs ne se modifient pas à la main et n'ont pas besoin d'être déclarés.

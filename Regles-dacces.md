Cette page donne la valeur exacte de chaque règle d'accès, telle qu'elle est versionnée dans `pocketbase/pb_migrations/`. Pour comprendre le comportement d'une règle, voir [Application d'une règle](Application-dune-regle).

## Les trois états possibles

| Valeur | Signification |
|---|---|
| `null` | Aucun accès, sauf pour les superusers |
| `""` | Accès public, même sans jeton |
| Une expression | Accès accordé quand l'expression est vraie pour la requête |

## Collection equipements

- `listRule` : `""` — l'inventaire est public.
- `viewRule` : `""` — le détail d'un équipement est public.
- `createRule` : `@request.auth.role = "technicien"`
- `updateRule` : `@request.auth.role = "technicien"`
- `deleteRule` : `@request.auth.role = "technicien"`

La lecture est volontairement ouverte : un étudiant doit pouvoir consulter le matériel disponible avant de réserver. L'écriture est réservée aux techniciens.

## Collection membres

- `listRule` : `null`
- `viewRule` : `null`
- `createRule` : `null` — les inscriptions sont fermées.
- `updateRule` : `@request.auth.id = id`
- `deleteRule` : `null`

La collection contient des courriels et des rôles : elle est verrouillée en lecture. Chaque compte peut modifier son propre enregistrement, ce qui permet de changer son nom ou son mot de passe. La création est réservée au superuser, qui passe par la console ou par l'API avec son jeton.

## Collection prets

- `listRule` : `@request.auth.id != "" && (membre = @request.auth.id || @request.auth.role = "technicien")`
- `viewRule` : `@request.auth.id != "" && (membre = @request.auth.id || @request.auth.role = "technicien")`
- `createRule` : `@request.auth.id != ""`
- `updateRule` : `@request.auth.role = "technicien"`
- `deleteRule` : `@request.auth.role = "technicien"`

La lecture exige un compte authentifié, puis applique une condition : le prêt appartient au membre connecté, ou le compte est technicien. La création est ouverte à tout compte authentifié, ce qui permet à un étudiant de réserver. La mise à jour et la suppression sont réservées aux techniciens, qui valident les retours.

## Comment lire une expression

Une expression utilise le contexte de la requête.

| Élément | Signification |
|---|---|
| `@request.auth.id` | Identifiant du compte authentifié, vide si aucun jeton |
| `@request.auth.role` | Champ `role` de la collection `membres` |
| `membre` | Champ de l'enregistrement en cours d'évaluation |
| `id` | Identifiant de l'enregistrement en cours d'évaluation |

Les opérateurs sont `&&` pour le et logique et `||` pour le ou logique. Les parenthèses regroupent les conditions, comme dans l'expression de `prets`.

Deux points pratiques. D'abord, `@request.auth.id != ""` est la manière d'exiger une authentification ; sans cette condition, une expression qui compare des champs peut être vraie pour un visiteur anonyme si les champs sont vides. Ensuite, une expression s'écrit sans `@request.auth.` pour les champs de l'enregistrement lui-même.

## Ce que les règles ne font pas

Les règles s'appliquent par opération et par collection. Il n'existe pas de règle au niveau d'un champ : si un utilisateur peut modifier un enregistrement, il peut modifier tous les champs que la requête contient. Pour restreindre un champ, il faut passer par une validation ou par une API personnalisée.

Les règles ne filtrent pas les réponses champ par champ. Une lecture autorisée renvoie l'enregistrement complet, sauf configuration de champs masqués.

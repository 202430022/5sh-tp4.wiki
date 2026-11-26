Une règle d'accès ne se vérifie pas en la relisant : elle se vérifie en envoyant les mêmes requêtes avec des comptes de rôles différents. Ce guide crée deux comptes, récupère leurs jetons et compare les réponses.

## Préparer deux comptes

Dans la console, ouvrir la collection `membres`, puis créer deux enregistrements avec **New record**.

| Champ | Compte A | Compte B |
|---|---|---|
| `email` | `etudiant@exemple.test` | `technicien@exemple.test` |
| `password` | `<MOT_DE_PASSE>` | `<MOT_DE_PASSE>` |
| `passwordConfirm` | identique | identique |
| `nom` | Alice Etudiante | Benoît Technicien |
| `role` | `etudiant` | `technicien` |

Les valeurs entre chevrons sont fictives. Ne jamais publier un mot de passe réel.

## Récupérer les jetons

Dans PowerShell, définir l'adresse de base, puis s'authentifier pour chaque compte.

```powershell
$base = "http://127.0.0.1:8090/api"

$corpsAlice = @{ identity = "etudiant@exemple.test"; password = "<MOT_DE_PASSE>" } | ConvertTo-Json
$alice = Invoke-RestMethod -Method Post -Uri "$base/collections/membres/auth-with-password" -ContentType "application/json" -Body $corpsAlice

$corpsBenoit = @{ identity = "technicien@exemple.test"; password = "<MOT_DE_PASSE>" } | ConvertTo-Json
$benoit = Invoke-RestMethod -Method Post -Uri "$base/collections/membres/auth-with-password" -ContentType "application/json" -Body $corpsBenoit
```

Chaque réponse contient un champ `token`. Le jeton se transmet ensuite dans l'en-tête `Authorization`.

## Comparer les réponses

Le tableau donne les résultats attendus avec les règles du projet.

| Requête | Jeton | Résultat attendu |
|---|---|---|
| `GET /api/collections/membres/records` | aucun | 403, accès réservé aux superusers |
| `GET /api/collections/equipements/records` | aucun | 200, liste complète |
| `GET /api/collections/prets/records` | Alice | 200, seulement les prêts d'Alice |
| `GET /api/collections/prets/records` | Benoît | 200, tous les prêts |
| `POST /api/collections/equipements/records` | Alice | 400, création refusée |
| `POST /api/collections/equipements/records` | Benoît | 200, enregistrement créé |

Exemple pour la lecture des prêts avec le compte d'Alice :

```powershell
$entetes = @{ Authorization = $alice.token }
Invoke-RestMethod -Uri "$base/collections/prets/records" -Headers $entetes | Select-Object -ExpandProperty totalItems
```

Le nombre renvoyé doit correspondre aux prêts dont Alice est la membre associée. Avec le jeton de Benoît, le même appel renvoie tous les prêts.

## Lire un refus correctement

Deux refus différents apparaissent pendant le test.

```text
{"data":{},"message":"Only superusers can perform this action.","status":403}
```

```text
{"data":{},"message":"Failed to create record.","status":400}
```

Le premier vient d'une règle verrouillée : la lecture de `membres` n'est accordée à personne sauf aux superusers. Le second vient d'une règle d'écriture qui refuse la requête ; il ne signifie pas que les champs sont invalides. La différence entre les deux est expliquée dans [Application d'une règle](Application-dune-regle).

## Si un résultat ne correspond pas

Vérifier d'abord la valeur exacte de la règle dans [Règles d'accès](Regles-dacces), puis le rôle du compte dans la collection `membres`. Un rôle mal orthographié, par exemple `technicien` suivi d'un espace, fait échouer l'expression sans message explicite. Le cas est détaillé dans [Accès refusé](Depannage-acces-refuse).

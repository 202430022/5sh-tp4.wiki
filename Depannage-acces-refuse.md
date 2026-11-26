## Symptôme

Une requête est refusée alors que le compte semble valide et que le jeton est bien envoyé. Le refus prend deux formes : un 403 explicite en lecture, ou un 400 générique en écriture.

## Messages complets

```text
{"data":{},"message":"Only superusers can perform this action.","status":403}
```

```text
{"data":{},"message":"Failed to create record.","status":400}
```

## Cause

Les deux messages viennent d'une règle d'accès, mais dans deux situations différentes.

Le 403 signifie que l'opération est réservée aux superusers : la règle vaut `null`, donc aucun accès n'est accordé aux comptes ordinaires. C'est le cas de la lecture de la collection `membres` dans ce projet.

Le 400 signifie que la règle d'écriture a refusé la requête, ou que les données ne passent pas la validation. PocketBase ne distingue pas les deux cas dans la réponse, pour ne pas révéler la structure des règles.

Trois causes fréquentes produisent ce résultat :

| Cause | Vérification |
|---|---|
| Le rôle du compte ne correspond pas | Ouvrir `membres` et lire le champ `role` |
| Le jeton est absent, expiré ou mal transmis | Vérifier l'en-tête `Authorization` |
| La règle exige un champ que la requête ne fournit pas | Comparer la règle et le corps envoyé |

## Solution — Vérifier la règle, puis le compte

1. Lire la règle exacte de la collection dans [Règles d'accès](Regles-dacces).
2. Vérifier la valeur du champ `role` du compte connecté. Un espace en trop, une majuscule ou une faute de frappe suffit à faire échouer l'expression sans message.
3. Rejouer la requête avec un compte qui satisfait la règle. Si elle passe, la cause est bien l'autorisation, pas la validation.

Exemple de vérification du rôle :

```powershell
$base = "http://127.0.0.1:8090/api"
$alice = Invoke-RestMethod -Method Post -Uri "$base/collections/membres/auth-with-password" -ContentType "application/json" -Body (@{ identity = "etudiant@exemple.test"; password = "<MOT_DE_PASSE>" } | ConvertTo-Json)
$alice.record | Select-Object email, nom, role
```

La commande affiche le rôle tel qu'il est stocké. Si `role` est vide ou contient une valeur inattendue, la règle `@request.auth.role = "technicien"` ne peut pas être vraie.

## Vérifier le jeton

Un jeton mal transmis produit un 401 avant l'évaluation de la règle. Vérifier que l'en-tête est bien construit :

```powershell
$entetes = @{ Authorization = $alice.token }
Invoke-RestMethod -Uri "$base/collections/prets/records" -Headers $entetes
```

Sans le préfixe `Bearer`, la valeur reste acceptée par PocketBase dans ce cas d'usage, mais un jeton recopié avec des guillemets ou un retour à la ligne ne l'est pas. En cas de doute, refaire l'authentification et utiliser directement la propriété `token` de la réponse.

## Quand la lecture est filtrée sans erreur

Une règle de lecture qui ne correspond à aucun enregistrement renvoie un code 200 avec une liste vide, pas une erreur. Si l'application affiche « aucun résultat », vérifier d'abord les données avec un compte technicien, puis la règle. Le comportement est expliqué dans [Application d'une règle](Application-dune-regle).

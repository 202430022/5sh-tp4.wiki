## Symptôme

La création d'une sauvegarde échoue, depuis la console ou par l'API. La réponse est un code 400, alors que le serveur fonctionne et que le compte est bien superuser.

## Messages complets

Nom sans extension `.zip` :

```text
{"data":{"name":{"code":"validation_match_invalid","message":"Must be in a valid format."}},"message":"An error occurred while validating the submitted data.","status":400}
```

Nom déjà utilisé :

```text
{"data":{"name":{"code":"validation_backup_name_exists","message":"The backup file name is invalid or already exists."}},"message":"An error occurred while validating the submitted data.","status":400}
```

## Cause

Le champ `name` de la requête doit respecter deux contraintes : se terminer par `.zip`, et ne pas correspondre à un fichier déjà présent dans `pb_data/backups/`. Le premier message signale un format invalide, le second un doublon.

Le second cas surprend parce qu'il peut se produire sans qu'on ait conscience d'avoir créé la sauvegarde : une requête interrompue côté client peut avoir été traitée côté serveur. Le fichier existe alors, même si l'affichage a échoué.

## Solution — Choisir un nom unique

Utiliser un nom qui décrit le moment, et vérifier la liste avant de recommencer.

```powershell
$base = "http://127.0.0.1:8090/api"
$superuser = Invoke-RestMethod -Method Post -Uri "$base/collections/_superusers/auth-with-password" -ContentType "application/json" -Body (@{ identity = "<COURRIEL>"; password = "<MOT_DE_PASSE>" } | ConvertTo-Json)
$entetes = @{ Authorization = $superuser.token }

Invoke-RestMethod -Uri "$base/backups" -Headers $entetes
```

La réponse liste les sauvegardes avec leur clé. Choisir un nom absent de la liste :

```powershell
Invoke-WebRequest -Method Post -Uri "$base/backups" -Headers $entetes -ContentType "application/json" -Body (@{ name = "avant-remise-2026-11-25.zip" } | ConvertTo-Json) -UseBasicParsing
```

Un code 204 sans contenu signifie que la sauvegarde a été créée. Ce n'est pas une erreur : le corps de la réponse est simplement vide.

## Vérifier le résultat

```powershell
Get-ChildItem pocketbase\pb_data\backups
```

Le fichier doit apparaître avec une taille non nulle. Une sauvegarde de quelques centaines de kilo-octets pour une base presque vide est normale ; une taille de zéro ne l'est pas.

## Prévention

Nommer les sauvegardes avec une date, par exemple `avant-remise-2026-11-25.zip`, évite les doublons. Et vérifier la liste après chaque création, plutôt que de supposer que l'opération a réussi : c'est la seule manière de savoir qu'une sauvegarde existe réellement.

La procédure complète, y compris la restauration, est dans [Sauvegarder et restaurer](Sauvegarder-et-restaurer).

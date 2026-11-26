Une sauvegarde de PocketBase contient la base SQLite, les fichiers déposés et les journaux. Ce guide montre comment la créer, où elle se trouve et comment restaurer.

## Ce qu'une sauvegarde contient

PocketBase sauvegarde le dossier `pb_data/` : la base `data.db`, le dossier `storage/` des fichiers déposés, et les journaux. Le schéma des collections n'est pas dans la sauvegarde au sens où il serait perdu : il est dans `pb_migrations/` et se rejoue tout seul. Une sauvegarde protège donc les **données**, pas la structure.

## Créer une sauvegarde depuis la console

1. Ouvrir la console sur `/_/` et se connecter comme superuser.
2. Aller dans **Settings**, puis **Backups**.
3. Cliquer sur **Create backup**.
4. Donner un nom qui se termine par `.zip`, par exemple `avant-remise.zip`.

Le fichier apparaît dans la liste et sur le disque, dans `pb_data/backups/`.

## Créer une sauvegarde par l'API

La même opération est disponible par l'API, ce qui permet de l'automatiser.

```powershell
$base = "http://127.0.0.1:8090/api"
$superuser = Invoke-RestMethod -Method Post -Uri "$base/collections/_superusers/auth-with-password" -ContentType "application/json" -Body (@{ identity = "<COURRIEL>"; password = "<MOT_DE_PASSE>" } | ConvertTo-Json)
$entetes = @{ Authorization = $superuser.token }

Invoke-WebRequest -Method Post -Uri "$base/backups" -Headers $entetes -ContentType "application/json" -Body (@{ name = "avant-remise.zip" } | ConvertTo-Json) -UseBasicParsing
```

La réponse est un code 204, sans contenu : c'est le comportement normal. Pour vérifier que le fichier existe :

```powershell
Invoke-RestMethod -Uri "$base/backups" -Headers $entetes
```

La réponse est une liste d'objets avec les champs `key`, `size` et `modified`. Le nom doit se terminer par `.zip` et ne pas déjà exister ; sinon, voir [Nom de sauvegarde refusé](Depannage-sauvegarde).

## Restaurer une sauvegarde

### Depuis la console

1. Arrêter le serveur dans le terminal, avec `Ctrl+C`.
2. Le redémarrer : `.\pocketbase.exe serve --http=127.0.0.1:8090`.
3. Ouvrir **Settings**, puis **Backups**.
4. Dans la ligne de la sauvegarde, choisir **Restore** et confirmer.
5. Se reconnecter : la restauration remplace aussi les comptes.

La console redémarre le serveur après la restauration. Les données reviennent à l'état de la sauvegarde ; les modifications faites après sont perdues.

### Par copie manuelle

Cette méthode sert quand la console n'est plus accessible. Elle exige que le serveur soit arrêté : copier une base SQLite pendant une écriture produit un fichier incohérent.

```powershell
# Serveur arrêté
Rename-Item pocketbase\pb_data pocketbase\pb_data.ancien
New-Item -ItemType Directory pocketbase\pb_data
Expand-Archive pocketbase\pb_data.ancien\backups\avant-remise.zip -DestinationPath pocketbase\pb_data
```

L'archive contient `data.db`, `auxiliary.db` et `types.d.ts`, à la racine. Après extraction, `pb_data/data.db` doit exister. Vérifier ensuite que le serveur démarre et que les collections sont présentes.

## Ce qu'il ne faut pas versionner

`pb_data/` contient des données réelles, des comptes et parfois des fichiers déposés par des utilisateurs. Il est exclu par `.gitignore` et ne doit jamais être poussé. Seul `pb_migrations/` se versionne : voir [pb_data et pb_migrations](pb_data-et-pb_migrations).

## Vérifier qu'une sauvegarde est utilisable

Une sauvegarde non testée n'est pas une sauvegarde. La procédure minimale consiste à restaurer la veille dans un dossier séparé, à démarrer le serveur sur un autre port et à vérifier le nombre d'enregistrements de chaque collection. Cette vérification prend cinq minutes et évite de découvrir un problème le jour où l'on en a besoin.

Ce tutoriel installe PocketBase 0.40.6 sur Windows, démarre le serveur et crée un premier équipement dans la console. Il se suit dans l'ordre, sans connaissance préalable de PocketBase. Compter vingt minutes.

## Avant de commencer

Il faut Git, PowerShell et une connexion réseau pour télécharger l'archive. Le dépôt du projet contient déjà les migrations : les collections seront créées automatiquement au premier démarrage.

## Étape 1 — Récupérer le dépôt

```powershell
git clone https://github.com/202430022/5sh-tp4.git
cd 5sh-tp4
```

Le dossier `pocketbase/` existe, mais il ne contient que `pb_migrations/`. L'exécutable n'est pas versionné : c'est l'objet de l'étape suivante.

## Étape 2 — Télécharger et extraire PocketBase

```powershell
Invoke-WebRequest "https://github.com/pocketbase/pocketbase/releases/download/v0.40.6/pocketbase_0.40.6_windows_amd64.zip" -OutFile pocketbase/pb.zip
Expand-Archive pocketbase/pb.zip -DestinationPath pocketbase
```

Le dossier contient maintenant `pocketbase.exe`, `LICENSE.md` et `CHANGELOG.md`. Ces trois fichiers sont ignorés par Git : ils ne doivent pas être poussés.

## Étape 3 — Créer le compte administrateur

```powershell
cd pocketbase
.\pocketbase.exe superuser create <COURRIEL> "<MOT_DE_PASSE>"
```

Remplacer les valeurs entre chevrons par un courriel et un mot de passe fictifs. Ce compte n'est pas un compte de la collection `membres` : c'est le super-utilisateur, celui qui accède à la console et contourne les règles d'accès. Ne jamais le publier ni le versionner.

La commande affiche :

```text
Successfully created new superuser "<COURRIEL>"!
```

## Étape 4 — Démarrer le serveur

```powershell
.\pocketbase.exe serve --http=127.0.0.1:8090
```

Le terminal affiche deux adresses : l'API sur `http://127.0.0.1:8090/api/` et la console sur `http://127.0.0.1:8090/_/`. Laisser le terminal ouvert : le serveur s'arrête avec lui.

Si le port 8090 est déjà utilisé, voir [Port déjà occupé](Depannage-port-occupe).

## Étape 5 — Vérifier les collections

Ouvrir [127.0.0.1:8090/_/](http://127.0.0.1:8090/_/) et se connecter avec le compte de l'étape 3. La barre latérale affiche trois collections :

| Collection | Type | Rôle |
|---|---|---|
| `equipements` | base | Inventaire du laboratoire |
| `membres` | authentification | Comptes des étudiants et des techniciens |
| `prets` | base | Prêts d'un équipement à un membre |

Ces collections viennent de `pocketbase/pb_migrations/`. Elles sont recréées à chaque démarrage si la base est vide. Si elles n'apparaissent pas, vérifier le dossier avec la procédure de [Rendre le projet reproductible](Rendre-le-projet-reproductible).

## Étape 6 — Créer un premier équipement

1. Ouvrir la collection `equipements`.
2. Cliquer sur **New record**.
3. Remplir les champs : `nom` = `Projecteur Epson EB-X49`, `categorie` = `projecteur`, `numero_serie` = `EPS-X49-001`, `etat` = `disponible`.
4. Cliquer sur **Create**.

L'enregistrement apparaît dans la liste. Il est aussi disponible par l'API, puisque la règle de lecture de cette collection est vide :

```powershell
Invoke-RestMethod "http://127.0.0.1:8090/api/collections/equipements/records"
```

La réponse contient un tableau `items` avec l'équipement créé. Si la réponse est une erreur, vérifier que le serveur tourne toujours dans le terminal.

## Et après

- [Changer le port d'écoute](Changer-le-port-decoute) pour éviter les conflits entre deux projets.
- [Vérifier les règles d'accès](Verifier-les-regles-dacces) avec deux comptes de rôles différents.
- [Sauvegarder et restaurer](Sauvegarder-et-restaurer) avant toute manipulation risquée.
- [Rendre le projet reproductible](Rendre-le-projet-reproductible) pour comprendre le rôle des migrations.

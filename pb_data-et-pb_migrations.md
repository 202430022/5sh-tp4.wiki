PocketBase crée deux dossiers à côté de l'exécutable : `pb_data/` et `pb_migrations/`. Ils n'ont pas le même rôle, et un seul des deux se versionne. Cette page explique ce qu'ils contiennent et pourquoi.

## Ce que contient pb_data

`pb_data/` est l'état du serveur sur un poste donné.

| Élément | Contenu |
|---|---|
| `data.db` | La base SQLite : collections, enregistrements, comptes, réglages |
| `auxiliary.db` | Les données auxiliaires, notamment les journaux |
| `storage/` | Les fichiers déposés, classés par collection et par enregistrement |
| `backups/` | Les archives de sauvegarde créées depuis la console ou l'API |
| `logs/` | Les journaux d'exécution |
| `types.d.ts` | Les types TypeScript générés pour les hooks |

Ce dossier contient des données réelles : courriels, rôles, fichiers déposés, parfois des informations personnelles. Il change à chaque écriture, il grossit, et il n'est pas portable d'une machine à l'autre sans précaution. C'est pourquoi il est exclu par `.gitignore`.

## Ce que contient pb_migrations

`pb_migrations/` contient le schéma sous forme de scripts JavaScript, un par modification de collection.

```text
pb_migrations/
├── 1795652614_created_equipements.js
├── 1795652614_created_membres.js
└── 1795652614_created_prets.js
```

Le nom commence par un horodatage, ce qui fixe l'ordre d'application. Chaque fichier contient une fonction `migrate` qui crée la collection, et une fonction de retour arrière qui la supprime. Les champs et les règles y sont écrits en clair.

```js
migrate((app) => {
  const collection = new Collection({
    "name": "prets",
    "type": "base",
    "listRule": "@request.auth.id != \"\" && (membre = @request.auth.id || @request.auth.role = \"technicien\")",
    // ... champs et autres règles
  })

  return app.save(collection)
}, (app) => {
  const collection = app.findCollectionByNameOrId("pbc_4190327953")

  return app.delete(collection)
})
```

Ce fichier est du code : il se relit, se compare dans une revue et se rejoue. C'est ce qui rend le projet reproductible.

## Pourquoi un seul des deux est versionné

Versionner `pb_data/` poserait trois problèmes. Le premier est la taille : la base et les fichiers déposés grossissent sans limite. Le deuxième est la fuite : les comptes et les données personnelles se retrouveraient dans l'historique Git, où ils resteraient même après suppression. Le troisième est le conflit : deux personnes qui modifient la même base produisent des fichiers binaires impossibles à fusionner.

Versionner `pb_migrations/` donne l'inverse : un historique lisible, des modifications comparables, et une structure qui se recrée à l'identique. Les données, elles, se protègent par une sauvegarde, pas par Git.

## Ce qui se passe sur un poste neuf

Au premier démarrage, PocketBase crée un `pb_data/` vide, puis applique les migrations présentes. Les collections apparaissent avec leurs champs et leurs règles, mais sans aucun enregistrement.

Trois choses ne reviennent pas :

- le compte superuser, qui n'est pas dans les migrations ;
- les comptes de la collection `membres` ;
- les équipements, les prêts et les fichiers déposés.

Il faut donc recréer le superuser avec `superuser upsert`, puis restaurer une sauvegarde si les données doivent revenir. La procédure complète est dans [Rendre le projet reproductible](Rendre-le-projet-reproductible).

## Ce qu'il ne faut pas faire

Ne pas modifier `pb_data/` à la main : une base SQLite éditée hors de l'application peut se corrompre. Ne pas copier `pb_data/` pendant que le serveur tourne : la copie peut être incohérente. Et ne pas éditer un fichier de migration déjà appliqué : l'historique de la base ne correspondrait plus au fichier. Pour changer une collection, passer par la console, qui génère une nouvelle migration.

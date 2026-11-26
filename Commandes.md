Cette page liste les commandes utilisées dans le projet et les options qui comptent. Elle est vérifiée avec PocketBase 0.40.6 sous Windows. Sous macOS ou Linux, remplacer `.\pocketbase.exe` par `./pocketbase`.

## Démarrer le serveur

| Commande | Effet |
|---|---|
| `.\pocketbase.exe serve` | Démarre sur `127.0.0.1:8090` |
| `.\pocketbase.exe serve --http=127.0.0.1:8091` | Démarre sur le port 8091 |
| `.\pocketbase.exe serve --http=0.0.0.0:8090` | Écoute sur toutes les interfaces du réseau |
| `.\pocketbase.exe serve --https=127.0.0.1:8443` | Ajoute un serveur HTTPS et redirige le HTTP |

Sans argument de domaine, l'adresse par défaut est `127.0.0.1:8090`. Avec un domaine en argument, le serveur écoute sur `0.0.0.0:80`. Les deux adresses affichées au démarrage — `/api/` et `/_/` — suivent le port choisi.

## Gérer les superusers

| Commande | Effet |
|---|---|
| `.\pocketbase.exe superuser create <COURRIEL> "<MOT_DE_PASSE>"` | Crée un superuser ; échoue si le compte existe |
| `.\pocketbase.exe superuser upsert <COURRIEL> "<MOT_DE_PASSE>"` | Crée le compte ou met à jour son mot de passe |

Le superuser n'appartient à aucune collection visible. Il accède à la console et contourne les règles d'accès. Il n'est pas recréé par les migrations : sur un poste neuf, il faut le créer explicitement.

## Gérer les migrations

| Commande | Effet |
|---|---|
| `.\pocketbase.exe migrate up` | Applique toutes les migrations en attente |
| `.\pocketbase.exe migrate down 1` | Annule la dernière migration appliquée |
| `.\pocketbase.exe migrate create <NOM>` | Crée un fichier de migration vide |
| `.\pocketbase.exe migrate collections` | Crée une migration avec l'instantané des collections locales |
| `.\pocketbase.exe migrate history-sync` | Retire de l'historique les références aux fichiers supprimés |

Les migrations s'appliquent automatiquement au démarrage du serveur. `migrate up` sert à les appliquer sans démarrer le serveur, ou à voir les erreurs d'application dans le terminal.

## Options globales

| Option | Valeur par défaut | Effet |
|---|---|---|
| `--dir` | `./pb_data` | Dossier des données |
| `--migrationsDir` | `./pb_migrations` | Dossier des migrations |
| `--publicDir` | `./pb_public` | Dossier des fichiers statiques |
| `--hooksDir` | `./pb_hooks` | Dossier des hooks JavaScript |
| `--dev` | désactivé | Affiche les journaux et les requêtes SQL |
| `--automigrate` | activé | Génère les migrations quand les collections changent |
| `--queryTimeout` | 30 | Délai maximal d'une requête SELECT, en secondes |
| `--encryptionEnv` | aucune | Variable d'environnement contenant la clé de chiffrement des réglages |

## Mettre à jour l'exécutable

```powershell
.\pocketbase.exe update
```

La commande télécharge la dernière version et remplace l'exécutable courant. Sauvegarder `pb_data/` avant, et relire le journal des versions : une montée de version peut changer un comportement dont les règles dépendent.

## Vérifier une version

```powershell
.\pocketbase.exe --version
```

La version documentée dans ce wiki est 0.40.6. Une version différente n'invalide pas les procédures, mais les messages d'erreur et certaines options peuvent varier.

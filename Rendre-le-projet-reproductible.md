Un projet reproductible est un projet qu'une autre personne peut relancer sans deviner. Ce guide décrit ce qui rend le dépôt reproductible, la procédure sur un poste neuf, et ce qui ne revient pas.

## Le principe : deux dossiers, deux rôles

| Dossier | Contenu | Versionné |
|---|---|---|
| `pocketbase/pb_migrations/` | Le schéma des collections, sous forme de scripts JavaScript | Oui |
| `pocketbase/pb_data/` | La base, les fichiers déposés, les journaux, les sauvegardes | Non |

Le premier décrit la structure ; le second contient l'état d'un poste. Un lecteur qui clone le dépôt récupère la structure et recrée sa propre base vide au premier démarrage.

## Procédure sur un poste neuf

```powershell
git clone https://github.com/202430022/5sh-tp4.git
cd 5sh-tp4
```

Télécharger et extraire PocketBase 0.40.6 comme dans [Premiers pas](Premiers-pas), puis créer un compte administrateur :

```powershell
cd pocketbase
.\pocketbase.exe superuser upsert <COURRIEL> "<MOT_DE_PASSE>"
```

`upsert` crée le compte s'il n'existe pas et met à jour son mot de passe s'il existe. C'est la commande à préférer sur un poste neuf, parce qu'elle ne échoue pas si le compte a déjà été créé.

Démarrer le serveur :

```powershell
.\pocketbase.exe serve --http=127.0.0.1:8090
```

Les migrations s'appliquent automatiquement. Ouvrir la console : les collections `equipements`, `membres` et `prets` sont présentes, avec leurs champs et leurs règles, mais sans aucun enregistrement.

## Vérifier que la structure est complète

Trois vérifications suffisent.

1. Les trois collections apparaissent dans la barre latérale.
2. La collection `prets` contient les champs `equipement`, `membre`, `date_debut`, `date_retour_prevue` et `retourne`.
3. Les règles de `prets` correspondent à la page [Règles d'accès](Regles-dacces).

Si une collection manque, vérifier que le dossier `pb_migrations/` contient bien les fichiers `.js` et que le serveur a été démarré depuis le dossier `pocketbase/`. La commande `.\pocketbase.exe migrate up` force l'application des migrations en attente et affiche les erreurs éventuelles.

## Ce qui ne revient pas

Les migrations recréent la structure, pas le contenu. Après un clone, il faut recréer :

- le compte administrateur, avec `superuser upsert` ;
- les comptes de la collection `membres` ;
- les équipements et les prêts ;
- les fichiers déposés dans `pb_data/storage/`.

C'est le comportement attendu. Une donnée de démonstration qui doit exister chez tous les lecteurs se crée par un script ou par une sauvegarde, pas par une migration de schéma.

## Ce que cela change pour l'équipe

La règle est simple : toute modification de collection se fait dans la console, puis le fichier de migration généré est commité avec le reste. Un champ ajouté sans commit de migration n'existe que sur le poste de son auteur, et le prochain clone ne le verra pas.

Pour les données, la sauvegarde est la bonne réponse : voir [Sauvegarder et restaurer](Sauvegarder-et-restaurer).

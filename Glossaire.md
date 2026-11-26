Chaque terme est défini en une phrase et renvoie à la page qui le détaille.

- **API REST** : interface HTTP qui expose les collections sous forme d'adresses et de méthodes standard. Voir [Commandes](Commandes).
- **Champ** : propriété d'une collection, avec un type, des contraintes et parfois une valeur par défaut. Voir [Modèle de données](Modele-de-donnees).
- **Collection** : ensemble d'enregistrements de même structure, l'équivalent d'une table. Voir [Modèle de données](Modele-de-donnees).
- **Collection d'authentification** : collection spéciale qui gère les comptes, les mots de passe et les jetons. Voir [Modèle de données](Modele-de-donnees).
- **Jeton** : chaîne renvoyée par l'authentification et envoyée dans l'en-tête `Authorization` pour prouver l'identité. Voir [Vérifier les règles d'accès](Verifier-les-regles-dacces).
- **Migration** : script JavaScript qui décrit une modification du schéma et peut être rejoué sur un autre poste. Voir [pb_data et pb_migrations](pb_data-et-pb_migrations).
- **pb_data** : dossier des données locales — base, fichiers déposés, journaux, sauvegardes — qui ne se versionne pas. Voir [pb_data et pb_migrations](pb_data-et-pb_migrations).
- **pb_migrations** : dossier des scripts de schéma, versionné avec le projet. Voir [pb_data et pb_migrations](pb_data-et-pb_migrations).
- **Règle d'accès** : expression évaluée à chaque requête pour autoriser ou refuser une opération. Voir [Règles d'accès](Regles-dacces).
- **Relation** : champ qui pointe vers un enregistrement d'une autre collection. Voir [Modèle de données](Modele-de-donnees).
- **Sauvegarde** : archive de `pb_data` créée depuis la console ou l'API, utilisée pour restaurer les données. Voir [Sauvegarder et restaurer](Sauvegarder-et-restaurer).
- **SQLite** : base de données contenue dans un fichier unique, utilisée par PocketBase. Voir [pb_data et pb_migrations](pb_data-et-pb_migrations).
- **Superuser** : compte administrateur qui accède à la console et contourne les règles d'accès. Voir [Commandes](Commandes).

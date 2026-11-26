Ce wiki est la base de connaissances du projet **PocketBase** mené dans le cadre du cours de veille technologique. Il documente un serveur d'application livré en un seul fichier, utilisé comme dorsale d'un scénario de prêt d'équipement de laboratoire.

Il ne raconte pas l'expérience : le récit, l'analyse et l'avis sont dans le [blogue](https://202430022.github.io/5sh-tp4/). Il ne décrit pas non plus l'organisation du dépôt : c'est le rôle du [README](https://github.com/202430022/5sh-tp4). Ici, on trouve des procédures, des références, des explications et du dépannage.

## Par où commencer

| Ce que vous cherchez | Page |
|---|---|
| Installer et créer un premier équipement | [Premiers pas](Premiers-pas) |
| Comprendre l'organisation des pages | [Guide de lecture](Home#guide-de-lecture) |
| Changer le port du serveur | [Changer le port d'écoute](Changer-le-port-decoute) |
| Vérifier qui a le droit de lire ou d'écrire | [Vérifier les règles d'accès](Verifier-les-regles-dacces) |
| Sauvegarder ou restaurer les données | [Sauvegarder et restaurer](Sauvegarder-et-restaurer) |
| Refaire le projet sur un autre poste | [Rendre le projet reproductible](Rendre-le-projet-reproductible) |
| Retrouver une commande ou une option | [Commandes](Commandes) |
| Connaître les champs et les relations | [Modèle de données](Modele-de-donnees) |
| Connaître la valeur exacte d'une règle | [Règles d'accès](Regles-dacces) |
| Comprendre le comportement d'une règle | [Application d'une règle](Application-dune-regle) |
| Comprendre ce que contiennent les dossiers | [pb_data et pb_migrations](pb_data-et-pb_migrations) |
| Résoudre une erreur précise | [Dépannage](Depannage-port-occupe) |
| Retrouver un terme | [Glossaire](Glossaire) |

## Guide de lecture

Le wiki suit les quatre types de documentation de Diátaxis, plus le dépannage et le glossaire.

1. **Tutoriel** : [Premiers pas](Premiers-pas). À lire une fois, dans l'ordre, sans rien sauter.
2. **Guides pratiques** : une tâche précise par page, pour quelqu'un qui sait déjà démarrer.
3. **Référence** : les valeurs exactes — commandes, champs, règles — à consulter sans lire en entier.
4. **Explication** : le pourquoi d'un comportement, à lire quand une réponse surprend.
5. **Dépannage** : un symptôme, un message complet, une cause, une solution.
6. **Glossaire** : huit termes et plus, chacun lié à la page qui les détaille.

## Version documentée

| Information | Valeur |
|---|---|
| PocketBase | 0.40.6 |
| Système vérifié | Windows 11, PowerShell 5.1 |
| Dernière vérification | 2026-11-25 |

Les commandes sont écrites pour PowerShell sous Windows. Sous macOS ou Linux, remplacer `.\pocketbase.exe` par `./pocketbase`.

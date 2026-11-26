PocketBase écoute sur le port 8090 par défaut. Ce guide montre comment démarrer sur un autre port, pourquoi le faire, et comment vérifier que le changement a pris effet.

## Quand changer de port

Trois situations justifient un autre port : un autre serveur occupe déjà 8090, deux projets PocketBase doivent tourner en même temps, ou un pare-feu ou un proxy n'autorise qu'une plage précise. Dans les trois cas, l'option `--http` suffit.

## Démarrer sur un autre port

```powershell
.\pocketbase.exe serve --http=127.0.0.1:8091
```

L'option prend l'adresse d'écoute complète, sous la forme `adresse:port`. Le terminal affiche alors les deux adresses correspondantes :

```text
Server started at http://127.0.0.1:8091
REST API:  http://127.0.0.1:8091/api/
Dashboard: http://127.0.0.1:8091/_/
```

L'API et la console suivent le port : il n'y a rien d'autre à configurer. Les clients qui appelaient 8090 doivent en revanche être mis à jour.

## Écouter sur toutes les interfaces

Pour rendre le serveur accessible depuis une autre machine du réseau local, remplacer `127.0.0.1` par `0.0.0.0` :

```powershell
.\pocketbase.exe serve --http=0.0.0.0:8090
```

Cette commande expose le serveur au réseau. Elle ne doit pas être utilisée sur un réseau non maîtrisé, et elle ne remplace pas une configuration de proxy inverse pour un usage réel.

## Vérifier ce qui occupe un port

Avant de changer de port, il est utile de savoir qui écoute déjà :

```powershell
Get-NetTCPConnection -LocalPort 8090 -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess
```

La colonne `OwningProcess` donne l'identifiant du processus. Pour l'identifier :

```powershell
Get-Process -Id <IDENTIFIANT>
```

Si le processus est un `pocketbase` resté actif, l'arrêter libère le port. Sinon, choisir un autre port est plus simple que de fermer un service dont on ne connaît pas l'usage.

## Si le port est déjà occupé

Le démarrage échoue avec un message qui vient de Windows, pas de PocketBase :

```text
listen tcp 127.0.0.1:8090: bind: Une seule utilisation de chaque adresse de socket (protocole/adresse réseau/port) est habituellement autorisée.
```

La cause et les solutions sont détaillées dans [Port déjà occupé](Depannage-port-occupe). Le port par défaut et les autres options sont dans la page [Commandes](Commandes).

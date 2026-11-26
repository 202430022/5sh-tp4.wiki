## Symptôme

Le serveur ne démarre pas. La commande `.\pocketbase.exe serve --http=127.0.0.1:8090` rend la main avec une erreur, et aucune adresse n'est affichée.

## Message complet

```text
2026/11/25 19:24:16 listen tcp 127.0.0.1:8090: bind: Une seule utilisation de chaque adresse de socket (protocole/adresse réseau/port) est habituellement autorisée.
```

## Cause

Le port 8090 est déjà utilisé par un autre processus. Le plus souvent, il s'agit d'un serveur PocketBase resté actif dans un autre terminal, ou d'un second projet lancé sur le même port. Le message vient de Windows : `bind` est l'opération qui attache une adresse à un socket, et elle échoue parce que l'adresse est prise.

Ce n'est ni un problème de pare-feu, ni un problème de carte réseau, malgré la mention « adresse réseau » dans le message.

## Solution 1 — Libérer le port

Identifier le processus qui écoute :

```powershell
Get-NetTCPConnection -LocalPort 8090 -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess
Get-Process -Id <IDENTIFIANT>
```

Si le processus est un `pocketbase`, l'arrêter. Sous Windows, la fenêtre du terminal qui l'a lancé suffit généralement : `Ctrl+C` arrête proprement le serveur. Sinon :

```powershell
Stop-Process -Id <IDENTIFIANT>
```

## Solution 2 — Changer de port

Quand le port est occupé par un service qu'on ne veut pas arrêter, démarrer sur un autre port :

```powershell
.\pocketbase.exe serve --http=127.0.0.1:8091
```

L'API et la console suivent le nouveau port. Les clients qui appelaient 8090 doivent être mis à jour. La procédure détaillée est dans [Changer le port d'écoute](Changer-le-port-decoute).

## Prévention

Avant de démarrer, vérifier que le port est libre :

```powershell
Get-NetTCPConnection -LocalPort 8090 -State Listen -ErrorAction SilentlyContinue
```

Aucune ligne ne doit apparaître. Prendre l'habitude de fermer le serveur avant d'en lancer un autre évite la majorité des cas. Pour deux projets simultanés, attribuer un port différent à chacun dès le départ.

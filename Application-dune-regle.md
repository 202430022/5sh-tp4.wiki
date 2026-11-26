Une règle d'accès n'est pas un droit stocké sur un compte : c'est une expression évaluée à chaque requête. Cette page explique ce que PocketBase fait de cette expression, pourquoi deux refus se ressemblent si peu, et ce qu'un résultat filtré signifie.

## Le contexte de l'évaluation

À chaque requête, PocketBase construit un contexte avec deux objets : la requête elle-même et, si un jeton valide est présent, le compte authentifié. L'expression est évaluée dans ce contexte.

| Élément du contexte | Contenu |
|---|---|
| `@request.auth` | Le compte authentifié, ou vide |
| L'enregistrement | Les champs de la ligne visée par l'opération |

Pour une lecture de liste, l'expression est appliquée à chaque enregistrement potentiel : seuls ceux pour lesquels elle est vraie sont renvoyés. Ce n'est pas un filtre appliqué après coup sur une réponse complète, mais une condition qui restreint la sélection.

## Les trois états en pratique

Les trois valeurs produisent trois comportements distincts, observés sur le projet.

Une règle verrouillée (`null`) refuse la requête avec un code 403 et un message explicite :

```text
{"data":{},"message":"Only superusers can perform this action.","status":403}
```

Une règle vide (`""`) accorde l'accès à tous, y compris sans jeton. La lecture de `equipements` renvoie ainsi un code 200 et la liste complète à un client anonyme.

Une expression accorde l'accès au cas par cas. Avec le jeton d'Alice, la lecture de `prets` renvoie un seul prêt, celui dont elle est la membre associée. Avec le jeton de Benoît, technicien, le même appel renvoie les deux prêts. Le code est 200 dans les deux cas : la différence est dans le contenu, pas dans le statut.

## Pourquoi un refus d'écriture est un 400

Une création refusée par une règle renvoie ceci, quel que soit le compte :

```text
{"data":{},"message":"Failed to create record.","status":400}
```

Ce message ne dit pas quelle règle a échoué. PocketBase choisit de ne pas détailler un refus d'écriture, pour ne pas révéler la structure des règles à un client qui n'y a pas droit. La conséquence pratique est importante : un 400 à la création ne signifie pas nécessairement que les données sont invalides. Il peut venir d'une règle, d'un champ requis manquant, ou d'un format refusé.

Pour trancher, il faut lire la règle de la collection, puis reproduire l'appel avec un compte qui la satisfait. Si l'appel passe avec un technicien et échoue avec un étudiant, la cause est la règle, pas la validation.

## Ce que « filtré » veut dire

Une expression de lecture ne produit pas une erreur quand elle est fausse pour un enregistrement : elle l'exclut. Une liste peut donc être vide sans que rien ne soit cassé. C'est un comportement voulu, mais il trompe : une application qui affiche « aucun prêt » alors que la règle est mal écrite ne distingue pas l'absence de données d'un refus silencieux.

La parade est simple : tester avec deux comptes dont on connaît les données. Si Alice voit un prêt et Benoît deux, la règle fonctionne. Si les deux voient zéro, la règle ou les données sont en cause.

## L'ordre des opérations

Pour une requête authentifiée, l'ordre est le suivant : validation du jeton, chargement du compte, évaluation de la règle, puis requête sur la base. Deux conséquences en découlent. Un jeton invalide produit un 401 avant toute évaluation de règle. Et une règle peut utiliser n'importe quel champ du compte, y compris un champ personnalisé comme `role`, parce que le compte est chargé avant l'évaluation.

Les valeurs exactes des règles du projet sont dans [Règles d'accès](Regles-dacces). La procédure de test avec deux comptes est dans [Vérifier les règles d'accès](Verifier-les-regles-dacces).

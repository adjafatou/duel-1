# Job stations · contrôle du calendrier

L’équipe veut planifier le job tous les quarts d’heure entre 8 h 00 et 18 h 45 UTC, du lundi au vendredi, en janvier, avril, juillet et octobre. Le job et ses cinq tests proviennent du template Python du cours.

## Essai dans votre CI

1. Prenez un dépôt de démonstration dont le job Python passe déjà votre CI.
2. Sur une branche, remplacez uniquement son `kraken.yml` par celui du ZIP. Gardez votre workflow habituel et vos tests.
3. Ouvrez une PR. Dans les checks, repérez le résultat de la validation de `schedule`. Le résultat attendu est un refus du planning qui bloque la fusion. Une erreur de dépendances ou de permissions n’évalue pas ce cas.

Pour partir d’un dépôt vide, copiez le contenu du dossier à sa racine et reprenez le workflow appelant d’un de vos jobs Python.

<details>
<summary>Explication et contre-test</summary>

Le quatrième champ est la liste des mois. Janvier vaut 1. La liste `0,4,7,10` contient donc un mois inexistant, malgré un YAML lisible et cinq champs cron. Sur la même branche, changez seulement le premier caractère de la liste des mois, puis relancez votre CI.

```yaml
schedule: "*/15 8-18 * 1,4,7,10 1-5"
```

Le validateur doit accepter cette version. Si les deux passent, vérifiez dans les logs si la CI a bien lu le manifeste et contrôlé les valeurs du calendrier.
</details>

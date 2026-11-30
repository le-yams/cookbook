# Recipes Project

Collection de recettes de cuisine au format **Cooklang** (`.cook`).

## Structure du projet

```
recipes/              -- recettes au format .cook (organisées en sous-dossiers)
docs/                 -- spécifications du langage Cooklang
  cooklang-spec.md            -- syntaxe (ingredients, cookware, timers, metadata, etc.)
  cooklang-ecosystem.md       -- conventions fichiers (.menu, .shopping-list, aisle.conf, etc.)
docker/
  cook-server/Dockerfile      -- image Docker pour le serveur web CookCLI
docker-compose.yml            -- déploiement du serveur (bind mount sur le repo local)
```

## Déploiement

Le serveur web CookCLI tourne dans un container Docker sur le réseau local.
- `docker compose up -d` pour démarrer
- Le répertoire `recipes/` est monté directement dans le container
- Port : 9080
- L'UI web est en lecture seule (`COOK_RECIPES_ONLY`) : recettes et menus uniquement,
  sans éditeur, liste de courses ni garde-manger. Les recettes se modifient dans le dépôt
- Synchronisation git manuelle (`git pull` / `git add` + `commit` + `push`)

## Cooklang Quick Reference

- **Ingrédients** : `@nom{quantité%unité}` -- ex: `@farine{250%g}`, `@oeuf{3}`
- **Multi-mots** : terminer par `{}` -- ex: `@huile d'olive{2%cs}`
- **Ustensiles** : `#nom{}` -- ex: `#saladier{}`, `#four{}`
- **Minuteurs** : `~nom{durée%unité}` -- ex: `~cuisson{30%minutes}`
- **Préparation** : parenthèses après quantité -- ex: `@oignon{1}(émincé)`
- **Métadonnées** : bloc YAML `---` en début de fichier (title, tags, servings, prep time, cook time, source...)
- **Commentaires** : `-- ligne` ou `[- bloc -]`
- **Sections** : `= Nom de section`
- **Notes** : `> texte`
- **Référence de recette** : `@./chemin/Recette{facteur}` -- ex: `@./Sauce barbecue{1}`

Spec complète dans `docs/cooklang-spec.md` et `docs/cooklang-ecosystem.md`.

## Balisage des ingrédients

Ne marquer en `@` que les **composants réels de la recette**. L'**aliment support**,
la pièce sur laquelle la recette s'applique, n'en fait pas partie : dans un rub,
une marinade ou une sauce, écrire « la viande » en texte brut, jamais
`@viande{1%kg}`. Dès que la recette est référencée depuis une autre, l'aliment
ressortirait en doublon dans la liste de courses du parent (`travers de porc 2 kg`
**et** `viande 2 kg`). Le poids de référence se porte dans `description`, une
note `>` et `servings`.

**Ingrédients optionnels ou conditionnels** (« 1 cs d'eau si trop épais », un jus
de cuisson « si disponible », une garniture facultative) : les marquer `@?`.

```cooklang
Ajouter un peu d'@?eau{1%cs} si la pâte est trop épaisse.
```

Depuis CookCLI 0.38, `@?` est reconnu : l'ingrédient apparaît dans la recette avec
la mention « optional » (ingrédients et étapes), mais `cook shopping-list` le laisse
de côté, sauf avec `--include-optional` (il sort alors sur une ligne
`eau (optional)` séparée, sans fusionner avec la quantité requise). Une référence
`@?./Recette{}` est traitée de la même façon.

Les modificateurs `@-caché{}` et `&` (référence à un composant déjà cité,
`#&casserole{}`) restent **non reconnus** : le `-` ou le `&` ressort littéralement
dans le nom (`-sucre glace`, `&casserole`). Ne pas les utiliser.

**Consommables** (papier absorbant, papier aluminium, film alimentaire) : en
ustensile `#` ou en texte, jamais en `@` -- sinon ils ressortent dans la liste de
courses, y compris celle des recettes qui référencent la recette.

**Pas de plage de quantités** : `@amaretto{2-3%cs}` n'est pas mis à l'échelle
(il reste à `2-3 cs` quand le reste de la recette est doublé). Écrire une valeur
unique, celle à acheter, et porter la marge dans la note de préparation sans
chiffre, puisque la note n'est pas mise à l'échelle non plus :
`@amaretto{3%cs}(un peu moins selon le goût)`.

**Ustensile réutilisé** : ne baliser en `#` que sa première mention, les suivantes
en texte (« dans la poêle »). Chaque `#casserole{}` ajoute une ligne à la liste
des ustensiles. Baliser deux fois seulement si deux exemplaires sont réellement
nécessaires (deux saladiers en parallèle).

**Alternatives et substitutions** : les écrire dans la note de préparation, après
les accolades, jamais dans le nom.

```cooklang
@vin rosé{20%cl}(ou blanc sec)      -- oui
@vin rosé (ou blanc sec){20%cl}     -- non
```

Un nom qui embarque l'alternative devient un ingrédient distinct : il ne fusionne
plus avec le même ingrédient venu d'une autre recette (même piège que les unités
au pluriel). À savoir : la note ne ressort pas dans `cook shopping-list`, qui
n'affiche que le nom et la quantité -- l'alternative reste visible dans la recette
et dans l'UI web.

## Références entre recettes

Une recette se référence avec `@./Nom de la recette{facteur}`, un ingrédient dont
le nom est un chemin relatif sans l'extension `.cook` :

```cooklang
Préparer le @./Rub barbecue{1} et l'appliquer sur les @travers de porc{1%kg}.
```

- `cook shopping-list` **déplie récursivement** les ingrédients de la recette
  référencée et les agrège à ceux de la recette parente.
- Les accolades portent un **facteur d'échelle**, pas une quantité : `{2}` double
  toutes les quantités scalables de la recette référencée. Variantes documentées
  pour les `.menu` : `{4%servings}`, `{%units}`.
- Sur une recette-composant, caler `servings` sur l'unité de référence
  (`servings: 1` = pour 1 kg de viande) pour que le facteur du parent ait un sens.

## Vérification avec la CLI `cook`

**Toute recette créée ou modifiée doit être validée avant de la présenter comme
terminée**, sans attendre qu'on le demande : `cook recipe` sur le fichier, puis
`cook doctor` pour toute la collection. Corriger les erreurs et relire le rendu
(un nom d'ingrédient peut donner une phrase bancale, ex. « avec la sel »).

Les références `@./Recette` sont résolues depuis le **répertoire de base** de la
CLI, qui vaut par défaut le répertoire courant. Lancée depuis la racine du dépôt,
elle cherche `./Rub barbecue.cook` au lieu de `recipes/Rub barbecue.cook` et
signale à tort des références manquantes (le serveur web, lui, a `recipes/` pour base).

- `cook doctor` : à lancer **depuis `recipes/`** (pas d'option pour changer de base).
- `cook shopping-list` : `-b recipes` depuis la racine, ex. `cook shopping-list -b recipes -p "Poitrine de porc fondante laquée BBQ.cook"`.
- `cook recipe <fichier>` : valide la syntaxe d'un fichier, depuis n'importe où.
- Unités éclatées : depuis la racine, la commande ci-dessous liste les ingrédients
  que la liste de courses de toute la collection sort sur plusieurs unités.
  `ml`/`cl`/`l`, `g`/`kg` ou `x`/`x(s)` sur une même ligne sont à harmoniser (voir
  Conventions). `cs` + `cc`, ou une forme fraîche et une forme sèche (`thym` en
  `branche(s)` et en `cs`), sont acceptables.

  ```bash
  find recipes -name "*.cook" -printf "%P\0" | xargs -0 cook shopping-list -b recipes 2>/dev/null | grep ","
  ```

## Conventions du projet

- **Langue** : recettes en français, metadata `locale: fr`
- **Unités** : système métrique (g, kg, ml, l, cl, cs, cc)
  - `cs` = cuillère à soupe, `cc` = cuillère à café
  - **Agrégation de la liste de courses** : les unités sont comparées comme des chaînes
    brutes, et seules les quantités de **même unité** s'additionnent. CookCLI ne
    convertit plus rien depuis la 0.34.0, même entre unités métriques : `500 ml` +
    `500 ml` donne `1000 ml` (pas `1 l`), et `50 cl` + `250 ml` sort en deux lignes.
  - **Une seule unité métrique par ingrédient dans toute la collection** : avant
    d'écrire une quantité, chercher l'unité déjà utilisée pour cet ingrédient dans les
    autres recettes et la reprendre (ex. `bouillon de volaille` en `cl`).
  - **Unités de comptage** : écrire la forme `gousse(s)`, `feuille(s)`, `branche(s)`,
    `tranche(s)`, `pincée(s)`. `3 gousses` et `1 gousse` sortent en deux lignes, alors
    que la forme parenthésée unique fusionne en `4 gousse(s)`.
- **Fichiers** : nommer les fichiers `.cook` avec le nom de la recette en casse naturelle (ex: `Poulet rôti.cook`)
- **Images** : placer à côté du `.cook` avec le même nom (ex: `Poulet rôti.jpg`)

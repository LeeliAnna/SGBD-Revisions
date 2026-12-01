# Mémo — Nommer en anglais

> Le code s'écrit en anglais (c'est la convention .NET, et ton prof la suit). Quand le mot ne vient pas, pars de **ce que contient** la variable ou de **ce que fait** la méthode, puis pioche ici.

## La méthode pour trouver un nom

1. Dis en français, en **une phrase courte**, ce que c'est : « la ligne de tirets au-dessus et en dessous ».
2. Garde le **nom principal** (ligne → *line*) et ce qui le **précise** (de bordure → *border*).
3. En anglais, le précisant vient **avant** : *border line*, puis en camelCase : `borderLine`.
4. Singulier si c'est **une** chose, pluriel si c'est une **collection** : `book` / `books`.

## Vocabulaire utile

### Affichage et texte

| Français | Anglais |
|---|---|
| titre | `title`, `heading`, `header` |
| encadré, entouré | `framed`, `boxed` |
| cadre, bordure | `frame`, `border` |
| ligne (de texte) | `line` |
| séparateur | `separator`, `divider` |
| souligné | `underline` |
| message | `message` |
| largeur, longueur | `width`, `length` |
| espace, marge | `padding`, `margin` |

### Verbes de méthodes

| Intention | Verbes |
|---|---|
| montrer à l'écran | `Display…`, `Show…`, `Print…`, `Write…` (choisis-en **un** et garde-le partout) |
| obtenir | `Get…`, `Find…`, `Search…` |
| créer | `Create…`, `Build…`, `Add…` |
| modifier | `Update…`, `Set…`, `Rename…` |
| supprimer | `Delete…`, `Remove…` |
| vérifier | `Is…`, `Has…`, `Can…` (pour un `bool`) |

### Résultats et états

| Français | Anglais |
|---|---|
| trouvé / non trouvé | `found` / `notFound` |
| résultat | `result` (mieux : précise lequel, `addedId`, `isDeleted`) |
| réussi | `success`, `succeeded`, `isSuccess` |
| supprimé, modifié, ajouté | `deleted`, `updated`, `added` |

## Règles de forme (C#)

| Élément | Convention | Exemple |
|---|---|---|
| variable locale, paramètre | camelCase | `framedTitle`, `borderLine` |
| méthode, propriété, classe | PascalCase | `DisplayTitle`, `PublishedYear` |
| champ privé | `_` + camelCase | `_books`, `_lastId` |
| booléen | une question | `isFound`, `hasBooks` |

## À éviter

- Le **type** dans le nom (`list`, `str`, `myString`) : dis ce que ça **contient** (`books`, `title`).
- Le **mélange** français/anglais dans le code (`encadre`, `lignes`) : les messages affichés à l'écran peuvent rester en français, les identifiants non.
- Les **abréviations** obscures (`ttl`, `brd`) : Visual Studio complète les noms longs pour toi.

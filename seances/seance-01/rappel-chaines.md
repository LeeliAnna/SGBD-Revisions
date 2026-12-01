# Rappel — Construire et mettre en forme des chaînes en C#

> Pour l'exercice D (`DisplayTitle`), mais tu t'en serviras partout : messages d'erreur, `ToString()`, requêtes SQL à la séance 2…
> Les exemples parlent de **films**, pas de livres : à toi de transposer.

## 1. Une chaîne, c'est une suite de caractères

```csharp
string titre = "Matrix";
int longueur = titre.Length;   // 6 : le nombre de caractères
char premier = titre[0];       // 'M' : un caractère, entre apostrophes
```

- `"..."` (guillemets) = une **chaîne** (`string`) ; `'.'` (apostrophes) = **un seul caractère** (`char`).
- Une chaîne est **immuable** : `titre.ToUpper()` ne modifie pas `titre`, elle **renvoie une nouvelle chaîne**. Il faut récupérer le résultat : `titre = titre.ToUpper();`.

## 2. Assembler des morceaux : 3 façons

```csharp
string film = "Matrix";
int annee = 1999;

// a) La concaténation avec + : marche, mais devient vite illisible
string a = "Film : " + film + " (" + annee + ")";

// b) L'interpolation avec $ : la plus lisible, c'est celle à utiliser
string b = $"Film : {film} ({annee})";

// c) string.Format : l'ancienne syntaxe, à savoir lire
string c = string.Format("Film : {0} ({1})", film, annee);
```

Les trois donnent `Film : Matrix (1999)`.

👉 Avec `$`, tout ce qui est entre `{ }` est du **code C#** évalué : une variable, mais aussi un calcul ou un appel de méthode.

```csharp
string d = $"{film} a {film.Length} lettres, sorti il y a {2026 - annee} ans";
// Matrix a 6 lettres, sorti il y a 27 ans
```

⚠️ Pour écrire une vraie accolade dans une chaîne `$`, on la double : `$"{{ {film} }}"` donne `{ Matrix }`.

### Un objet dans une chaîne : `ToString()` est appelé pour toi

```csharp
Film? film = repo.GetFilmById(1);   // une classe qui redéfinit ToString()

string a = film.ToString();   // 💥 NullReferenceException si film est null
string b = film?.ToString();  // null si film est null (et le type devient string?)
string c = $"{film}";         // "" (chaîne vide) si film est null : jamais d'exception
```

- `Console.WriteLine(film)` et `$"{film}"` appellent **automatiquement** `ToString()`. C'est pour ça que redéfinir `ToString()` dans ta classe change ce qui s'affiche.
- Un objet `null` dans une interpolation devient une chaîne **vide**, sans planter.
- `?.` (opérateur conditionnel null) : « appelle la méthode seulement si l'objet n'est pas `null`, sinon donne `null` ».

## 3. Répéter un caractère

```csharp
string etoiles = new string('*', 5);   // "*****"
string ligne   = new string('=', titre.Length);   // autant de '=' que de lettres dans titre
```

- Le **premier** paramètre est un `char` (apostrophes !), le **second** le nombre de répétitions.
- `new string("*", 5)` ne compile pas : `"*"` est une chaîne, pas un caractère.

C'est la clé pour un cadre qui **s'adapte** au texte : la longueur n'est plus comptée à la main, elle est **calculée**.

```csharp
string film = "Matrix";
Console.WriteLine(new string('~', film.Length));
Console.WriteLine(film);
Console.WriteLine(new string('~', film.Length));
// ~~~~~~
// Matrix
// ~~~~~~
```

Change `"Matrix"` en `"Le Seigneur des anneaux"` : le soulignement suit tout seul. C'est exactement ce que tes tirets comptés à la main ne faisaient pas.

## 4. Compter ce qu'on ajoute autour

Si on entoure le texte, il faut **ajouter** la longueur des décorations :

```csharp
string film = "Matrix";
string encadre = $"< {film} >";        // "< Matrix >"
// longueur = 2 ("< ") + 6 + 2 (" >") = 10
Console.WriteLine(encadre.Length);    // 10
```

Deux façons d'obtenir la bonne longueur pour la ligne du dessus :
- **calculer** : `film.Length + 4` (il faut savoir compter les décorations, et penser à changer le 4 si on change les décorations) ;
- **mesurer** : construire d'abord la ligne du milieu, puis utiliser **sa** `.Length` (rien à compter : plus robuste).

## 5. Aligner du texte (bonus, utile pour des tableaux)

```csharp
Console.WriteLine($"[{film,10}]");    // [    Matrix]  : aligné à droite sur 10 caractères
Console.WriteLine($"[{film,-10}]");   // [Matrix    ]  : aligné à gauche
Console.WriteLine(film.PadRight(10, '.'));   // Matrix....
Console.WriteLine($"{3.14159:F2}");   // 3.14         : 2 décimales
```

- `{valeur,largeur}` : un nombre **positif** aligne à droite, **négatif** à gauche.
- `{valeur:format}` : `F2` = 2 décimales, `D3` = entier sur 3 chiffres (`007`), `dd/MM/yyyy` pour une date.

## 6. Les méthodes les plus utiles

| Méthode | Exemple | Résultat |
|---|---|---|
| `Length` (propriété) | `"Matrix".Length` | `6` |
| `ToUpper()` / `ToLower()` | `"Matrix".ToUpper()` | `"MATRIX"` |
| `Trim()` | `"  Matrix  ".Trim()` | `"Matrix"` |
| `Contains(x, StringComparison.OrdinalIgnoreCase)` | déjà vu dans `SearchByTitle` | `true`/`false` |
| `StartsWith(x)` | `"978-2".StartsWith("978")` | `true` |
| `Replace(a, b)` | `"a-b-c".Replace("-", "/")` | `"a/b/c"` |
| `Substring(debut, longueur)` | `"Matrix".Substring(0, 3)` | `"Mat"` |
| `PadLeft(n, c)` / `PadRight(n, c)` | `"7".PadLeft(3, '0')` | `"007"` |
| `string.IsNullOrWhiteSpace(s)` | déjà vu dans `SearchByTitle` | `true`/`false` |
| `string.Join(sep, liste)` | `string.Join(", ", new[] {"a","b"})` | `"a, b"` |

## 7. Mini-exercices (5 min, dans un projet console jetable ou l'*Interactive C#* de VS)

Sans regarder plus haut si possible :

1. Avec `string ville = "Bruxelles";`, affiche `Bruxelles compte 9 lettres` **sans écrire le 9**.
2. Affiche la ville soulignée par des `^` de la **même longueur**, puis change la ville pour `"Liège"` et vérifie que ça suit.
3. Affiche `*** Bruxelles ***` en dessous d'une ligne de `*` exactement aussi longue que cette phrase.
4. Affiche le nombre `5` sous la forme `005`, de deux façons différentes.

<details><summary>Indice 3</summary>Construis d'abord la phrase du milieu dans une variable. Ensuite, combien de <code>*</code> faut-il ? Sa <code>.Length</code>.</details>

<details><summary>Indice 4</summary>Une méthode du tableau du § 6, et un format du § 5. Attention : l'une travaille sur une chaîne, l'autre sur un nombre.</details>

## Et pour `DisplayTitle` ?

Tu as maintenant toutes les pièces : un paramètre `string`, l'interpolation `$`, `new string('-', …)` et `.Length`. La seule question à te poser : **combien de caractères les `"| "` et `" |"` ajoutent-ils ?** (ou : mesure la ligne du milieu, § 4).

## Questions de défense

1. Différence entre `"a"` et `'a'` ?
2. Pourquoi `titre.ToUpper();` seul, sur une ligne, ne change-t-il rien ?
3. Pourquoi l'interpolation `$"..."` est-elle préférée à la concaténation `+` ?
4. Pourquoi calculer la longueur d'un cadre plutôt que la compter à la main ?

<details><summary>Éléments de réponse</summary>

1. `"a"` est une `string` (une chaîne d'un caractère) ; `'a'` est un `char` (un seul caractère). `new string(…)` attend un `char`.
2. Les chaînes sont immuables : la méthode renvoie une **nouvelle** chaîne, qu'on ne récupère pas.
3. Plus lisible (on voit la phrase finale), moins d'erreurs d'espaces et de guillemets.
4. Si le texte change, le cadre suit tout seul : pas de duplication d'une information (la longueur) qu'on oublierait de mettre à jour. C'est encore DRY.
</details>

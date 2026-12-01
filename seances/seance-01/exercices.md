# Séance 1 — Exercices

> Ordre conseillé : A → B → C. Ouvre les indices **seulement si tu bloques plus de 5 minutes**.
> Pas de corrigé complet : tu me montres ton code et on le relit ensemble.

---

## A. Trouver les bugs (10 min)

Ce repository contient **5 problèmes**. Trouve-les et explique pourquoi chacun pose problème.

```csharp
class Book
{
    public int id { get; set; }
    public string Title { get; set; }
}

public class FakeBookRepository : IBookRepository
{
    public List<Book> _books = new() { new Book { id = 1, Title = "Dune" } };

    public Book GetBookById(int id)
    {
        return _books.Find(b => b.id == id);
    }

    public bool DeleteBook(int id)
    {
        _books.RemoveAll(b => b.id == id);
        return true;
    }
}
```

<details><summary>Indice 1</summary>Regarde la visibilité des types et des champs.</details>
<details><summary>Indice 2</summary>Regarde les conventions de nommage, la valeur par défaut des chaînes et ce que renvoie <code>Find</code>.</details>
<details><summary>Indice 3</summary>Que renvoie <code>DeleteBook(42)</code> si le livre 42 n'existe pas ?</details>

---

## B. Écrire les cas de test sur papier (15 min)

Sur papier, ou dans un fichier `notes/seance-01-tests.md` de ton repo d'exercices. Sans coder, liste **tous** les tests nécessaires pour couvrir ces méthodes. Pour chacun, note le nom du test, les données et le résultat attendu.

- `GetAllBooks()`
- `GetBookById(int id)`
- `AddBook(Book book)`
- `UpdateBook(Book book)`
- `DeleteBook(int id)`
- `SearchByTitle(string text)` : renvoie les livres dont le titre **contient** le texte, **sans tenir compte de la casse**

Ensuite, entoure les tests qui **modifient** les données. Ceux-là auront besoin de leur propre instance de repository.

<details><summary>Indice : nommage des tests</summary>Convention pratique : <code>Méthode_Situation_RésultatAttendu</code>, par exemple <code>GetBookById_UnknownId_ReturnsNull</code>.</details>
<details><summary>Indice : combien de tests ?</summary>Vise au moins 12 tests. <code>SearchByTitle</code> à lui seul en mérite 4 : texte trouvé, casse différente, aucun résultat, texte vide.</details>

---

## C. Fil rouge `LibraryApp` — étape 1 (60 min)

> Le code va dans **ton repo d'exercices**, pas dans `SGBD-Revisions`. Ce repo-ci ne contient que le cours : planning, fiches et consignes.

### C0. Mise en place Git (10 min)

1. Si ce n'est pas encore fait, crée ton repo d'exercices (par exemple `SGBD-Exercices`, **privé**) et clone-le dans `C:\Users\admin\source\repos`.
2. Ajoute son lien dans la section « Mon code » du README de `SGBD-Revisions`.
3. Dans le repo d'exercices, crée l'issue **« Étape 1 : Book, repository fake et tests »**, avec une ligne de contexte et une ligne d'objectif.
4. Crée la branche depuis l'issue (*Development → Create a branch*), puis `git fetch` et `git checkout` sur cette branche.

### C1. La solution (5 min)

À la racine du repo d'exercices :
- une solution `LibraryApp` ;
- un projet console `LibraryApp` (.NET 10) ;
- un projet *xUnit Test Project* `LibraryApp.Tests` qui référence `LibraryApp`.

👉 Fais un premier commit dès que la solution compile.

### C2. Le modèle `Book` (5 min)

Dans `Models/Book.cs` :

| Propriété | Type | Remarque |
|---|---|---|
| `Id` | `int` | |
| `Title` | `string` | jamais `null` |
| `Isbn` | `string` | jamais `null`. On le rendra unique en base à la séance 2 |
| `PublishedYear` | `int` | |

Redéfinis `ToString()` pour afficher les quatre champs.

### C3. L'interface et le fake (15 min)

- `Repositories/IBookRepository.cs` : les 5 méthodes CRUD (même logique que `IProductRepository`), plus `SearchByTitle`.
- `Repositories/FakeBookRepository.cs` : une liste privée de **3 livres** codés en dur.
- `AddBook` renvoie le nouvel Id. **C'est le repository qui le choisit**, pas l'appelant.

<details><summary>Indice : calculer le nouvel Id</summary>Le plus grand Id existant + 1. Pense au cas d'une liste vide : regarde ce que fait <code>Max()</code> sur une liste vide, et ce que permet <code>DefaultIfEmpty()</code>.</details>
<details><summary>Indice : recherche sans casse</summary><code>string.Contains</code> accepte un deuxième paramètre de type <code>StringComparison</code>.</details>

👉 Commit.

### C4. Les tests (20 min)

Code **tous** les tests de ta liste de l'exercice B. Utilise au moins une `[Theory]`.

👉 Commit et push. Tout doit être vert dans l'Explorateur de tests.

### C5. Le programme (5 min)

Dans `Program.cs`, déclare `IBookRepository repo = new FakeBookRepository();`, puis fais le scénario suivant en affichant la liste après chaque étape : ajout, recherche par Id, modification, recherche par titre, suppression.

### C6. Clôture

1. Ouvre la **pull request** et écris `Closes #1` dans sa description.
2. Merge dans `main`, puis supprime la branche.
3. Reviens sur `main` en local et fais un `git pull`.

---

## D. Factoriser `Program.cs` (30 min)

> Objectif : appliquer **DRY** (*Don't Repeat Yourself*) sur ton programme de démonstration. Le comportement ne change pas : seule l'organisation du code change. C'est un **refactoring**.

### Repérer les répétitions

Avant de coder, relis ton `Program.cs` et note sur papier **ce qui se répète** :
1. Le **titre encadré** (3 `Console.WriteLine` à chaque section). Les tirets sont comptés à la main : si tu changes un titre, le cadre ne correspond plus.
2. L'**affichage d'une liste de livres** (un `foreach` + `Console.WriteLine`), présent deux fois.
3. Le **« succès ou échec »** : un `if/else` qui affiche un message selon un `bool` (Update, Delete), ou selon un `null` (GetById).

### Ce que tu dois obtenir

> 📖 Mal à l'aise avec les chaînes (`$"..."`, `new string`, `.Length`) ? Fais d'abord le [rappel sur les chaînes](rappel-chaines.md) (15 min). En panne de mots anglais pour nommer tes variables ? Voir le [mémo nommage](nommage.md).

- Des **méthodes `static` privées** dans la classe `Program`, à côté de `Main`, une par répétition.
- `Main` devient une **suite lisible d'étapes** : on lit le scénario comme une histoire, sans détail d'affichage.
- La sortie console est **identique** avant et après (sauf si tu améliores volontairement le cadre).

### Démarche Git (comme pour le reste)

1. Issue « Factoriser Program.cs », puis branche depuis l'issue.
2. **Avant de toucher au code**, lance le programme et copie sa sortie dans un fichier texte : c'est ta référence.
3. Un commit par méthode extraite. Après chaque extraction, relance et compare avec la référence.
4. PR ouverte **dès le premier commit**, en **brouillon** : sur GitHub, flèche à côté de *Create pull request* → **Create draft pull request**. Une PR brouillon signale « travail en cours, ne pas merger » : la CI tourne quand même à chaque push, et l'historique de la PR raconte toute la progression. Quand tout est fini, clique sur **Ready for review**, puis merge quand la CI est verte.
   - Tu peux aussi n'ouvrir la PR qu'à la fin : la CI tourne déjà à chaque push grâce au déclencheur `push`. Tu perds seulement la vue « progression » dans la PR.

<details><summary>Indice 1 : la signature des méthodes</summary>Demande-toi ce qui <strong>change</strong> d'un appel à l'autre : c'est ça qui devient un paramètre. Pour le titre, seul le texte change. Pour la liste, seule la collection change. Quel type de paramètre accepte à la fois une <code>List&lt;Book&gt;</code> et le résultat de <code>repo.GetAll()</code> ?</details>

<details><summary>Indice 2 : un cadre qui s'adapte au titre</summary>Le constructeur <code>new string(caractère, nombre)</code> répète un caractère. La longueur d'une chaîne est donnée par <code>.Length</code>. Combien de caractères ajoutent <code>"| "</code> et <code>" |"</code> ?</details>

<details><summary>Indice 3 : succès ou échec</summary>Une méthode qui reçoit un <code>bool</code> et le message à afficher en cas de succès. Le <code>if/else</code> peut même devenir un ternaire dans un seul <code>Console.WriteLine</code>. Pour GetById, que vaut l'expression <code>foundBook != null</code> ?</details>

<details><summary>Indice 4 : ce qu'on ne factorise pas</summary>Les appels au repository (<code>AddBook</code>, <code>DeleteBook</code>…) restent dans <code>Main</code> : c'est le <strong>scénario</strong>. On n'extrait que la <strong>présentation</strong>, qui se répète.</details>

### Petits nettoyages au passage

- `Id = 0` dans le `new Book()` de l'ajout : est-il utile, sachant que c'est le repository qui choisit l'Id ?
- `}else` : mets un espace, ou laisse Visual Studio reformater (`Ctrl+K`, `Ctrl+D`).
- Les noms `b` et `book` pour la même chose dans deux boucles : la méthode extraite règle ce point toute seule.

### Questions de défense

1. Qu'est-ce qu'un refactoring ? Comment prouves-tu que tu n'as rien cassé ?
2. Pourquoi le paramètre de ta méthode d'affichage est-il un `IEnumerable<Book>` plutôt qu'une `List<Book>` ?
3. Pourquoi tes méthodes sont-elles `static` ?
4. Qu'est-ce que DRY, et quel est le risque concret d'un code dupliqué (pense au cadre du titre) ?

---

## Défi facultatif : la CI

Ajoute `.github/workflows/dotnet.yml`, dans ton repo d'exercices. Il fait `dotnet build` puis `dotnet test` sur `LibraryApp.slnx` (ou `.sln`) à chaque push et à chaque PR. Ensuite :
1. Casse volontairement un test et pousse : la PR doit passer au rouge.
2. Répare : elle repasse au vert.
3. Active la protection de `main` : PR obligatoire et CI verte requise.

👉 Explications détaillées, bloc par bloc, pièges et questions de défense : [`defi-ci.md`](defi-ci.md).

---

## ✅ Checklist de fin de séance

- [ ] Je sais expliquer chaque ligne de `FakeBookRepository`
- [ ] Au moins 12 tests, tous verts
- [ ] Au moins 4 commits avec des messages clairs
- [ ] Une issue, une branche, une PR mergée
- [ ] Questions de défense de `fiche.md` : je réponds sans regarder
- [ ] J'ai demandé une relecture à Claude

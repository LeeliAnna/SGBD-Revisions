# Séance 3 — Exercices

> ⚠️ Docker Desktop doit être **lancé**. Le code va dans **ton repo d'exercices**.

---

## A. Où va le SQL ? (5 min)

Pour chaque fichier, donne la bonne *Build Action* ou le bon *Copy to Output Directory*, et explique pourquoi :

| Fichier | Réglage | Pourquoi |
|---|---|---|
| `appsettings.json` | | |
| `SQL/GetAllBooks.sql` | | |
| `sql/01-create-books.sql` (script d'installation de la base) | | |

---

## B. Lire un test d'intégration (10 min)

Ce test **échoue au hasard**. Trouve les **3 problèmes**.

```csharp
public class AdoNetBookRepositoryTests
{
    private static readonly MsSqlContainer Container = new MsSqlBuilder().Build();
    private readonly IBookRepository _repository;

    public AdoNetBookRepositoryTests()
    {
        Container.StartAsync();
        var cs = Container.GetConnectionString();
        new SqlCommand("CREATE TABLE Books (...)", new SqlConnection(cs)).ExecuteNonQuery();
        _repository = new AdoNetBookRepository(cs);
    }
}
```

<details><summary>Indice 1</summary>Regarde ce qui manque devant <code>StartAsync</code>, et l'interface que la classe devrait implémenter.</details>
<details><summary>Indice 2</summary>Dans quelle base la table est-elle créée ?</details>
<details><summary>Indice 3</summary>La connexion est-elle ouverte ? Et que se passe-t-il au deuxième test, avec un conteneur <code>static</code> et une table déjà créée ?</details>

---

## C. Fil rouge `LibraryApp` — étape 3 (75 min)

Issue : **« Étape 3 : SQL incorporé, procédure stockée et tests d'intégration »**.

### C1. SQL incorporé (20 min)

1. Crée un dossier `SQL/` avec **un fichier par méthode** : `GetAllBooks.sql`, `GetBookById.sql`, `AddBook.sql`, `DeleteBook.sql`, `SearchByTitle.sql`.
2. Règle-les en **Embedded Resource**.
3. Crée une classe **abstraite** `BaseRepo` avec `LoadFileFromAssembly(string fileName)`. Écris-la toi-même à partir de la fiche, sans la recopier.
4. `AdoNetBookRepository` hérite de `BaseRepo` et ne contient plus aucune chaîne SQL.
5. Vérifie : aucun fichier `.sql` dans `bin/Debug`, et le programme fonctionne toujours.

👉 Commit.

<details><summary>Indice : lister les ressources pour déboguer</summary>Pose un breakpoint après <code>GetManifestResourceNames()</code> et regarde les noms complets.</details>

### C2. Procédure stockée pour l'update (15 min)

1. Écris `Book_Update` (paramètres `@Id`, `@Title`, `@Isbn`, `@PublishedYear`) dans un fichier `sql/02-proc-book-update.sql`, puis crée-la dans `LibraryDb`.
2. `UpdateBook` l'appelle en `CommandType.StoredProcedure`.
3. Teste à la main : modifier un livre existant renvoie `true`, et un Id inexistant renvoie `false`.

<details><summary>Indice : ça renvoie toujours false</summary>Relis le piège de la fiche, section 2.</details>

👉 Commit.

### C3. Tests d'intégration (40 min)

1. Ajoute `Testcontainers.MsSql` et `Microsoft.Data.SqlClient` au projet de tests.
2. Crée `AdoNetBookRepositoryTests`, qui implémente `IAsyncLifetime`.
3. `InitializeAsync` démarre le conteneur, crée la base **`LibraryTest`** (pas `master` !), change l'`InitialCatalog`, crée la table `Books`, son index unique et la procédure `Book_Update`, puis obtient le repository **par la Factory**.
4. Écris au minimum ces tests :
   - ajouter puis relire par Id ;
   - **ISBN en double** → `SqlException` avec le bon numéro (2601 ou 2627 ? vérifie lequel, et explique pourquoi) ;
   - **« dune » trouve « Dune »** avec `SearchByTitle`. ⚠️ Quelle est la collation du conteneur ? Le test passe-t-il ? Que faudrait-il faire ?
   - `UpdateBook` existant → `true`, inexistant → `false` ;
   - `DeleteBook` existant → `true`, inexistant → `false`.

👉 Commit, push, puis PR.

<details><summary>Indice : changer de base dans la connection string</summary><code>new SqlConnectionStringBuilder(cs) { InitialCatalog = "LibraryTest" }.ConnectionString</code></details>
<details><summary>Indice : CREATE PROCEDURE échoue</summary><code>CREATE PROCEDURE</code> doit être <strong>seul</strong> dans sa commande. Envoie-le dans un <code>SqlCommand</code> séparé, sans <code>GO</code>.</details>
<details><summary>Indice : collation du conteneur</summary>Le conteneur utilise la collation par défaut <code>SQL_Latin1_General_CP1_CI_AS</code> : insensible à la casse, mais <strong>sensible aux accents</strong>. Tu peux créer ta base de test avec <code>COLLATE French_CI_AI</code>.</details>

### Défi : la CI

Si tu as fait le défi CI de la séance 1 : les tests Testcontainers tournent-ils sur GitHub Actions ? (Indice : les runners `ubuntu-latest` ont Docker.)

---

## ✅ Checklist

- [ ] Plus aucune chaîne SQL dans le C#
- [ ] Procédure `Book_Update` sans le piège `NOCOUNT`
- [ ] Au moins 6 tests d'intégration verts, sur une base dédiée (pas `master`)
- [ ] Je sais expliquer l'erreur 2601 et l'erreur 2627
- [ ] Questions de défense : je réponds sans regarder
- [ ] Relecture demandée à Claude

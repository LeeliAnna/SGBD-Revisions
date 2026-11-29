# Séance 6 (weekend 3) — Exercices

> On continue dans `LibraryApi`. Le code va dans **ton repo d'exercices**.

---

## A. Écrire la requête N-N (10 min)

Tu vas ajouter des **auteurs** à la bibliothèque : un livre peut avoir plusieurs auteurs, et un auteur plusieurs livres.

1. Écris le script `sql/03-create-authors.sql` :
   - table `Authors` (`Id`, `FirstName`, `LastName`) ;
   - table de liaison `BookAuthors` (`BookId`, `AuthorId`), avec **clé primaire composée** et **2 clés étrangères**.
2. Écris la requête « un livre **avec** ses auteurs », avec des **alias** qui correspondent à tes futures propriétés C#.
3. Où mets-tu le `splitOn` ? Pourquoi un `LEFT JOIN` ?

<details><summary>Indice : clé primaire composée</summary><code>CONSTRAINT PK_BookAuthors PRIMARY KEY (BookId, AuthorId)</code>, et pour chaque colonne : <code>REFERENCES dbo.Books(Id)</code>.</details>

---

## C. Fil rouge — étape 6 : Dapper (80 min)

Issue : **« Étape 6 : Dapper, auteurs N-N, tests par couche »**.

### C1. Passer à Dapper (25 min)

1. Dans Infrastructure :
   - le package `Dapper` ;
   - `IDbConnectionFactory` + `SqlConnectionFactory` ;
   - `DapperBookRepository`, avec les **mêmes** fichiers `.sql` (ajoute les alias si nécessaire).
2. Crée `Infrastructure/DependencyInjection.AddInfrastructure(configuration)` : la fabrique en **Singleton**, le repository en **Scoped**.
3. Change **une seule ligne** dans `Program.cs`, ou rien du tout grâce à `AddInfrastructure`. **Aucun use case ne doit changer.** Si un use case a dû changer, note pourquoi : c'est le signe d'un problème de couches.

👉 Commit : « Remplace ADO.NET par Dapper ».

<details><summary>Indice : garder ADO.NET à côté ?</summary>Tu peux garder <code>AdoNetBookRepository</code> et choisir l'implémentation avec un service à clé ou avec la configuration. Ce n'est pas obligatoire.</details>

### C2. Les auteurs (25 min)

1. Domain :
   - `Author.Create(...)`, avec ses règles ;
   - dans `Book`, une liste **privée** d'auteurs exposée en `IReadOnlyList`, avec `AddAuthor(Author)` qui **ignore les doublons**.
2. Application : `GetBookWithAuthorsUseCase` → `BookDetailsDto`, qui contient la liste des noms complets des auteurs.
3. Infrastructure : `GetByIdWithAuthorsAsync` avec **multi-mapping**.
4. Api : `GET api/books/{id}/details`.

👉 Commit.

### C3. Les tests d'infrastructure, version du prof (30 min)

1. `SqlServerFixture` + `[CollectionDefinition("SqlServer")]`.
2. Un fichier **unique** `CreateTables.sql`, incorporé au projet de tests (ou à l'Infrastructure), qui crée tout le schéma.
3. `DapperBookRepositoryTests` dans `[Collection("SqlServer")]` : **une base `test_{Guid}` par test**, supprimée dans `DisposeAsync`.
4. Tests minimum :
   - ajouter puis relire ;
   - ISBN en double → exception ;
   - un livre avec 2 auteurs → `Authors.Count == 2` ;
   - un livre **sans** auteur est quand même renvoyé ;
   - suppression d'un livre inexistant → `false`.

👉 Commit, push, puis PR.

<details><summary>Indice : DROP DATABASE échoue (« in use »)</summary>Le pool garde des connexions ouvertes. Appelle <code>SqlConnection.ClearPool(...)</code> avant, ou <code>ALTER DATABASE … SET SINGLE_USER WITH ROLLBACK IMMEDIATE</code>.</details>

### Bonus : un test de contrôleur

Teste `BookController.GetById` en lui donnant un use case construit avec un repository **mocké** : un livre existant donne `OkObjectResult`, un livre inexistant donne une exception `NotFoundException`.

---

## ✅ Checklist

- [ ] Passage à Dapper **sans** modifier un seul use case
- [ ] Je sais expliquer chaque alias SQL
- [ ] Multi-mapping fonctionnel (un livre avec 0, 1 ou 2 auteurs)
- [ ] Un seul conteneur pour tous les tests, une base par test
- [ ] Questions de défense : je réponds sans regarder
- [ ] Relecture demandée à Claude

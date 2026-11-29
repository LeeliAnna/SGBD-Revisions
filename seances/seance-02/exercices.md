# Séance 2 — Exercices

> Ouvre les indices **seulement si tu bloques plus de 5 minutes**. Le code va dans **ton repo d'exercices**.

---

## A. Jouer avec SQL Server (15 min)

Dans SSMS, sur ton instance `EPHEC_SGBD` :

1. Crée la base `LibraryDb`. Vérifie sa collation (*Properties → General*) : si ce n'est pas `French_CI_AI`, recrée-la avec `COLLATE French_CI_AI`.
2. Écris **toi-même** le script de la table `Books` :
   - `Id` : clé primaire technique, IDENTITY ;
   - `Title` : obligatoire, 200 caractères Unicode maximum ;
   - `Isbn` : obligatoire, 13 caractères, **unique** (index nommé) ;
   - `PublishedYear` : obligatoire.
3. Range ce script dans `sql/01-create-books.sql` de ton repo d'exercices.
4. Fais ces expériences et **note le résultat** de chacune :
   - a. `INSERT` d'un livre sans `Title` ;
   - b. deux livres avec le même ISBN ;
   - c. trois insertions dont une qui échoue au milieu : quels Id obtiens-tu ?
   - d. `SELECT * FROM Books WHERE Title = 'DUNE'` alors que le titre est « Dune » ;
   - e. `SELECT * FROM Books WHERE Title LIKE '%etoile%'` alors qu'un titre contient « Étoile ».

<details><summary>Indice : syntaxe de l'index unique</summary><code>CREATE UNIQUE INDEX IX_Books_Isbn ON dbo.Books(Isbn);</code></details>

---

## B. Choisir la bonne méthode (10 min)

Pour chaque méthode de `IBookRepository`, donne la requête SQL **et** la méthode `Execute…`. Justifie chaque choix en une phrase.

| Méthode | SQL | `Execute…` | Pourquoi |
|---|---|---|---|
| `GetAllBooks` | | | |
| `GetBookById` | | | |
| `AddBook` (renvoie le nouvel Id) | | | |
| `UpdateBook` (renvoie bool) | | | |
| `DeleteBook` (renvoie bool) | | | |
| `SearchByTitle` | | | |

Bonus : avec la collation `CI_AI`, ta méthode `SearchByTitle` du fake (qui ignorait la casse) et celle d'ADO.NET se comportent-elles **exactement** pareil ? Pense aux accents.

---

## C. Fil rouge `LibraryApp` — étape 2 (65 min)

Issue : **« Étape 2 : repository ADO.NET et Factory »**, puis une branche dédiée.

### C1. Le repository ADO.NET (35 min)

1. Ajoute le package `Microsoft.Data.SqlClient` au projet `LibraryApp`.
2. Crée `Repositories/AdoNetBookRepository.cs`, qui implémente `IBookRepository`.
3. Le constructeur reçoit la connection string et **lève une exception** si elle est vide.
4. Implémente les 6 méthodes avec des **requêtes paramétrées**.
5. `AddBook` utilise `OUTPUT INSERTED.Id` et renvoie le nouvel Id.

👉 Commit après `GetAll` et `GetById`, puis un autre après le reste.

<details><summary>Indice : lire une colonne</summary><code>reader.GetInt32(reader.GetOrdinal("Id"))</code>, ou <code>(int)reader["Id"]</code>. Pour une chaîne : <code>reader.GetString(…)</code>.</details>
<details><summary>Indice : ExecuteScalar renvoie un object</summary>Il faut le convertir : <code>Convert.ToInt32(command.ExecuteScalar())</code>.</details>
<details><summary>Indice : recherche partielle paramétrée</summary>Le <code>%</code> va dans la <strong>valeur</strong> du paramètre, pas dans le SQL : <code>AddWithValue("@Text", $"%{text}%")</code> avec <code>WHERE Title LIKE @Text</code>.</details>

### C2. Factory + configuration (20 min)

1. Une enum `RepositoryType { Fake, AdoNet }` et une classe `BookRepositoryFactory.Create(...)`.
2. Un fichier `appsettings.json` avec `Repository:Type` et `ConnectionStrings:DefaultConnection`, en **Copy if newer**.
3. `Program.cs` lit la configuration, demande le repository à la factory et rejoue le scénario de la séance 1.
4. Vérifie : en passant `"AdoNet"` → `"Fake"` dans le JSON, le programme fonctionne sans recompiler la logique.

👉 Commit.

<details><summary>Indice : packages de configuration</summary><code>Microsoft.Extensions.Configuration.Json</code>, puis <code>new ConfigurationBuilder().SetBasePath(AppContext.BaseDirectory).AddJsonFile(...).Build()</code>, et enfin <code>config.GetConnectionString("DefaultConnection")</code>.</details>

### C3. Réflexion tests (10 min)

Lance tes tests de la séance 1 : ils testent toujours le **fake**. Écris dans `notes/seance-02.md` **pourquoi** on ne peut pas simplement faire tourner les mêmes tests sur `AdoNetBookRepository` avec ta base locale. Pense aux données partagées, à l'ordre des tests et à la CI GitHub. C'est le problème que résout la séance 3.

👉 PR, puis merge.

---

## ✅ Checklist

- [ ] Script SQL versionné dans le repo
- [ ] Les 5 expériences SQL notées, avec le résultat
- [ ] `AdoNetBookRepository` : 6 méthodes, uniquement des requêtes paramétrées
- [ ] Factory + `appsettings.json` : je bascule Fake/AdoNet sans changer le code
- [ ] Questions de défense : je réponds sans regarder
- [ ] Relecture demandée à Claude

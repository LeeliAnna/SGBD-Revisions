# Séance 6 (weekend 3) — Dapper, relations N-N, tests par couche

> Sources : cours du 19 et du 21 novembre ([19/11](../../sources/2026-11-19-clean-architecture-tests-par-couche.md), [21/11](../../sources/2026-11-21-use-case-dapper-pubs.md)), et `Pubs.Infrastructure` / `Pubs.Tests` du repo du prof.
> Le prof abandonne ADO.NET (*« vu en théorie, pas utilisé en production »*) au profit de **Dapper**. Pour le projet, le choix est libre : ADO.NET, Dapper ou EF.

## Déroulé des 2h

| Durée | Quoi |
|---|---|
| 20 min | Lire cette fiche et répondre aux questions de défense |
| 10 min | Exercice A |
| 80 min | Exercice C : fil rouge, étape 6 |
| 10 min | PR, merge, puis relecture avec Claude |

---

## 1. Dapper : ADO.NET sans la boucle

Dapper est une petite surcouche d'ADO.NET (souviens-toi du schéma de la séance 2). Elle ajoute des méthodes d'extension sur `IDbConnection` :

| Dapper | Équivaut à (ADO.NET) |
|---|---|
| `QueryAsync<T>(sql, param)` | `ExecuteReader` + la boucle `while (reader.Read())` qui remplit les objets |
| `QuerySingleOrDefaultAsync<T>` | `ExecuteReader` + `if (reader.Read())` |
| `ExecuteAsync(sql, param)` | `ExecuteNonQuery` (nombre de lignes affectées) |
| `ExecuteScalarAsync<T>` | `ExecuteScalar` |

```csharp
public async Task<IReadOnlyList<Author>> GetAllAsync(CancellationToken ct = default)
{
    using var connection = _connectionFactory.Create();
    var rows = await connection.QueryAsync<Author>(
        new CommandDefinition(LoadFileFromAssembly("GetAllAuthors.sql"), cancellationToken: ct));
    return rows.ToList();
}

// paramètres : un objet anonyme… ou l'entité elle-même (@Id ← author.Id, @LastName ← author.LastName)
await connection.ExecuteAsync(new CommandDefinition(sql, new { Id = id }, cancellationToken: ct));
```

- Les **paramètres** passent **toujours** par `@Nom`, donc pas d'injection SQL.
- Dapper sait utiliser le **constructeur privé** et les **setters privés** de l'entité.

### ⚡ 🎯 Les alias SQL = les noms des propriétés

> *« Attention, attention… ces champs-là **doivent** correspondre au nom de votre objet »*

Dapper associe les colonnes aux propriétés **par leur nom**. La table `authors` a `au_lname`, l'entité a `LastName` : **c'est le SQL qui s'adapte**.

```sql
SELECT au_id AS Id, au_lname AS LastName, au_fname AS FirstName FROM dbo.authors;
```

Sans alias, la propriété reste vide, **sans aucune erreur**.

## 2. La fabrique de connexions

```csharp
public interface IDbConnectionFactory { IDbConnection Create(); }

public sealed class SqlConnectionFactory(string connectionString) : IDbConnectionFactory
{
    public IDbConnection Create() => new SqlConnection(connectionString);
}
// Infrastructure/DependencyInjection.cs
services.AddSingleton<IDbConnectionFactory>(new SqlConnectionFactory(connectionString));  // Singleton
services.AddScoped<IAuthorRepository, DapperAuthorRepository>();                           // Scoped
```

`using var cn = …` : à la fin du bloc, `Dispose()` rend la connexion au **pool**. Ce n'est pas une vraie fermeture.

## 3. Relation N-N et multi-mapping

Un auteur a plusieurs livres, et un livre a plusieurs auteurs : il faut une **table de liaison** (`titleauthor` dans pubs).

```sql
SELECT a.au_id AS Id, a.au_lname AS LastName, …,
       t.title_id AS Id, t.title AS Name, …          -- 2e « Id » = début de l'objet Title
FROM dbo.authors a
LEFT JOIN dbo.titleauthor ta ON ta.au_id = a.au_id   -- LEFT : un auteur sans livre est quand même renvoyé
LEFT JOIN dbo.titles t       ON t.title_id = ta.title_id
WHERE a.au_id = @Id;
```

```csharp
Author? author = null;
await cn.QueryAsync<Author, Title?, Author>(command,
    (a, title) =>
    {
        author ??= a;                          // l'auteur est répété sur chaque ligne : on garde le 1er
        if (title is not null) author.AddTitle(title);
        return author;
    },
    splitOn: "Id");                            // colonne où commence le 2e objet
```

Côté domaine, la liste est **privée** et exposée en **lecture seule** :
`private readonly List<Title> _titles = []; public IReadOnlyList<Title> Titles => _titles;`

## 4. La stratégie de test complète 🎯

> *« Et là, c'est très important, on va tester toutes les couches »*

| Couche | Comment | Outil |
|---|---|---|
| **Domain** | règles de `Create` | xUnit |
| **Application** | use cases avec repository **mocké** | xUnit + Moq |
| **Api (contrôleur)** | instancier le contrôleur avec des use cases ou services mockés | xUnit + Moq |
| **Infrastructure** | **vraie** base SQL Server dans un conteneur | Testcontainers |
| **Intégration** | vraie requête HTTP sur toute la chaîne | `WebApplicationFactory` |

### Infrastructure : un serveur, une base par test

```csharp
public sealed class SqlServerFixture : IAsyncLifetime          // démarré UNE fois
{
    private readonly MsSqlContainer _container = new MsSqlBuilder().Build();
    public string ServerConnectionString { get; private set; } = null!;
    public async Task InitializeAsync() { await _container.StartAsync(); ServerConnectionString = _container.GetConnectionString(); }
    public Task DisposeAsync() => _container.DisposeAsync().AsTask();
}

[CollectionDefinition("SqlServer")]
public sealed class SqlServerCollection : ICollectionFixture<SqlServerFixture>;

[Collection("SqlServer")]
public class DapperAuthorRepositoryTests(SqlServerFixture fixture) : IAsyncLifetime
{
    // InitializeAsync : CREATE DATABASE test_{Guid}, puis le schéma (CreateTables.sql incorporé), puis le repository
    // DisposeAsync : DROP DATABASE
}
```

- 🎯 *« toutes les classes marquées collection SqlServer utilisent la même instance »* de serveur.
- xUnit **recrée la classe de test pour chaque test**, donc chaque test a **sa** base.
- Le prof garde le schéma dans **un seul** fichier `CreateTables.sql`, utilisé à la fois par les tests et par l'installation. C'est une **source unique**.

### Contrôleur : mocker ce qu'il reçoit

Si le contrôleur reçoit des classes concrètes, il faut construire toute la chaîne (*« double injection »*). Avec des interfaces (ou des use cases dont on mocke le repository), le test reste simple.

### Intégration (aperçu)

`WebApplicationFactory<Program>` démarre **tout** le serveur en mémoire. On envoie de vraies requêtes (`client.GetAsync("/api/books")`) et on vérifie le JSON. Le prof l'utilise d'abord avec un repository mocké, puis avec une vraie base.

---

## Questions de défense

1. Qu'apporte Dapper par rapport à ADO.NET ? Sur quoi repose-t-il ?
2. Ta requête renvoie des auteurs, mais `LastName` est toujours vide, sans erreur. Pourquoi ?
3. Pourquoi la fabrique de connexions est-elle Singleton alors que le repository est Scoped ?
4. Pourquoi un `LEFT JOIN` et pas un `INNER JOIN` pour « un auteur et ses livres » ?
5. À quoi sert `splitOn` ? Pourquoi l'auteur est-il « répété » ?
6. Pour chaque couche, comment la testes-tu et pourquoi ?
7. Pourquoi une fixture partagée plutôt qu'un conteneur par classe de test ?
8. Le prof exige des tests **dans la CI avec couverture**. Lesquels de tes tests demandent Docker ?

<details><summary>Éléments de réponse</summary>

1. Il supprime la boucle de lecture et le remplissage manuel. Il repose sur ADO.NET, via des méthodes d'extension sur `IDbConnection`.
2. Il manque l'alias `au_lname AS LastName` : Dapper associe les colonnes par leur nom.
3. La fabrique ne garde qu'une chaîne de connexion, sans état par requête : une instance suffit pour toute l'application. Le repository vit le temps d'une requête HTTP.
4. Pour renvoyer aussi un auteur qui n'a aucun livre (les colonnes du livre sont alors NULL).
5. Il indique la colonne où commence le second objet. Le JOIN produit une ligne par livre, donc les colonnes de l'auteur se répètent.
6. Domain : xUnit. Application et contrôleur : mocks. Infrastructure : vraie base dans un conteneur. Intégration : `WebApplicationFactory`.
7. Démarrer SQL Server coûte cher. Un seul serveur, et une base par test pour l'isolation.
8. Les tests d'infrastructure (Testcontainers), et l'intégration si elle utilise une vraie base.
</details>

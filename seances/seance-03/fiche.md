# Séance 3 — SQL hors du code, procédures stockées, Docker et Testcontainers

> Source : cours du 15 octobre ([résumé](../../sources/2026-10-15-sql-embarque-procedures-testcontainers.md)). Temps de lecture : ~25 min.
> ⚠️ **Prérequis : Docker Desktop installé et lancé.** Sans lui, les tests restent grisés et ne s'exécutent pas.

## Déroulé des 2h

| Durée | Quoi |
|---|---|
| 20 min | Lire cette fiche et répondre de tête aux questions de défense |
| 15 min | Exercices A et B |
| 75 min | Exercice C : fil rouge, étape 3 |
| 10 min | PR, merge, puis relecture avec Claude |

---

## 1. Sortir le SQL du code : les fichiers `.sql` incorporés

Le prof n'aime pas le SQL écrit dans des chaînes C# : c'est illisible dès que la requête grandit.

- Un fichier par requête, dans un dossier `SQL/`, **avec le même nom que la méthode** : `AddProduct` → `AddProduct.sql` (*« comme ça on ne se perd pas »*).
- Propriété du fichier : *Build Action* = **Embedded Resource**. Le fichier est alors copié **dans la DLL**. On ne le trouve plus dans `bin/Debug`, et le client ne voit pas le SQL.
  - 🎯 *« c'est comme l'appsettings.json »* : c'est encore une propriété de fichier à régler, sauf qu'ici on **cache** le fichier dans la DLL au lieu de le **copier** à côté.
- Le nom réel de la ressource est complet : `DemoRepo.Repositories.SQL.AddProduct.sql`. On la cherche donc avec **`EndsWith`**, et 🎯 *« le .sql est important »*.

```csharp
public abstract class BaseRepo
{
    protected string LoadFileFromAssembly(string fileName)
    {
        var assembly = Assembly.GetExecutingAssembly();
        string resourceName = assembly.GetManifestResourceNames()
            .FirstOrDefault(n => n.EndsWith(fileName, StringComparison.OrdinalIgnoreCase))
            ?? throw new FileNotFoundException($"Embedded resource '{fileName}' not found.");
        using Stream stream = assembly.GetManifestResourceStream(resourceName)!;
        using var reader = new StreamReader(stream);
        return reader.ReadToEnd();
    }
}
```

`abstract` : on ne peut pas instancier `BaseRepo`, on en **hérite** (`AdoNetProductRepository : BaseRepo, IProductRepository`).

## 2. Les procédures stockées

```sql
CREATE PROCEDURE dbo.Product_Delete
    @ProductId int
AS
BEGIN
    DELETE FROM dbo.Products WHERE ID = @ProductId;
END
```

Côté C# : `command.CommandType = CommandType.StoredProcedure;` et `CommandText = "Product_Delete"`.

| Procédure stockée | Requête dynamique (envoyée par le code) |
|---|---|
| ✅ Compilée : elle garde le plan d'exécution le plus rapide | Le chemin est recalculé à chaque fois (la différence se voit sur de gros volumes) |
| ✅ Réutilisable, modifiable **sans redéployer** l'application | Il faut redéployer pour changer le SQL |
| ✅ Couche d'abstraction devant les tables | Accès direct aux tables |
| ❌ Lourd à gérer au-delà de quelques milliers de procédures | ✅ Compatible avec le *Code First* (EF) |

🎯 *« normalement une application n'accède jamais à la base de données en direct. Jamais aux tables en direct. »*

### ⚡ Le piège `SET NOCOUNT ON`

SSMS génère les procédures avec `SET NOCOUNT ON`. Ce réglage **supprime le nombre de lignes affectées** : `ExecuteNonQuery()` renvoie alors **-1**, ton `> 0` est toujours faux, et `Delete` renvoie `false` même quand la suppression a réussi. Il faut **retirer** cette ligne. C'est un test d'intégration qui a révélé ce bug en cours : 🎯 *« Vous voyez que c'est important de faire des tests »*.

## 3. Pourquoi tester avec une vraie base, et pourquoi c'est difficile

🎯 C'est *« la partie la plus compliquée »*. Les fakes ne voient ni les contraintes, ni les index uniques, ni les procédures.

Une base de test partagée pose trois problèmes :
1. GitHub (la CI) ne peut pas y accéder.
2. Les données de chacun s'accumulent : la base n'est plus dans l'état attendu.
3. Elle doit avoir **la même structure** que la production (tables, index, procédures).

D'où deux étapes : **init database** (toute la structure) puis **init data** (le strict minimum pour le test). 🎯 *« structure complète, données minimales »*.

## 4. Docker et Testcontainers

- **Docker** fait tourner un programme (ici SQL Server) dans un **conteneur** jetable, sans l'installer sur ta machine. GitHub sait le faire aussi.
- 🎯 **Démarrer un SQL Server est l'opération la plus coûteuse.** L'idéal : **un seul serveur pour tous les tests, une base par test**.
- Package : **`Testcontainers.MsSql`**.
- La classe de test implémente **`IAsyncLifetime`** (🎯 *« ça c'est obligatoire »*) :
  - `InitializeAsync` : démarrer le conteneur avec `await` (🎯 sans `await`, le code continue avant que le serveur soit prêt), récupérer la connection string, créer la base, les tables et les procédures ;
  - `DisposeAsync` : détruire le conteneur.
- 🎯 **Jamais de tables de test dans `master`** (*« Master est une base de données système »*). On crée une base dédiée, puis on change l'`InitialCatalog` de la connection string.

```csharp
public class AdoNetProductRepositoryTests : IAsyncLifetime
{
    private readonly MsSqlContainer _container = new MsSqlBuilder().Build();
    private IProductRepository _repository = null!;

    public async Task InitializeAsync()
    {
        await _container.StartAsync();
        string serverConnectionString = _container.GetConnectionString();   // pointe sur master
        // 1. CREATE DATABASE … puis connection string avec InitialCatalog = nouvelle base
        // 2. CREATE TABLE … / CREATE PROCEDURE … (une commande par batch, pas de GO)
        // 3. _repository = Factory.Create(RepositoryType.AdoNet, testConnectionString);
    }

    public Task DisposeAsync() => _container.DisposeAsync().AsTask();
}
```

### Tester une violation de contrainte

```csharp
var ex = Assert.Throws<SqlException>(() => _repository.AddProduct(duplicate));
Assert.Equal(2627, ex.Number);   // 2627 = contrainte UNIQUE, 2601 = index unique
```

### Pour aller plus loin (version du prof, cours du 19 novembre)

Un **seul** conteneur partagé grâce à une *fixture* xUnit (`ICollectionFixture<SqlServerFixture>` + `[Collection("SqlServer")]`), et **une base au nom unique par test** (`test_{Guid}`), supprimée à la fin. C'est le paradigme « un serveur, une base par test ». On y reviendra à la séance 6.

---

## Questions de défense

1. Qu'est-ce qu'une *Embedded Resource* ? Où se trouve le fichier `.sql` après la compilation ?
2. Pourquoi chercher la ressource avec `EndsWith("AddBook.sql")` et pas `Contains("AddBook")` ?
3. Donne 2 avantages et 1 inconvénient des procédures stockées.
4. Ton `Delete` par procédure stockée renvoie toujours `false` alors que la ligne disparaît. Pourquoi ?
5. Pourquoi ne pas faire les tests sur ta base locale `LibraryDb` ?
6. À quoi servent `InitializeAsync` et `DisposeAsync` ? Que se passe-t-il sans `await` devant `StartAsync()` ?
7. Pourquoi ne jamais créer les tables de test dans `master` ?
8. Pourquoi « un serveur, une base par test » plutôt qu'« un serveur par test » ?

<details><summary>Éléments de réponse</summary>

1. Un fichier incorporé **dans la DLL**. Il n'est plus dans `bin/Debug`.
2. `Contains` peut trouver plusieurs fichiers ambigus (`AddBook.sql` et `AddBookAuthor.sql`). Le nom complet avec l'extension est précis.
3. Avantages : compilée (plan optimisé), modifiable sans redéployer, couche d'abstraction devant les tables. Inconvénients : lourde à gérer en grand nombre, mal compatible avec le *Code First*.
4. `SET NOCOUNT ON` : `ExecuteNonQuery` renvoie -1.
5. Pas accessible depuis la CI, données polluées par les tests précédents, ordre des tests non garanti.
6. Créer puis détruire l'environnement de test. Sans `await`, le test continue avant que le serveur soit prêt.
7. C'est une base système du serveur.
8. Démarrer un serveur coûte cher (temps et mémoire). Créer une base est rapide, et chaque test reste isolé.
</details>

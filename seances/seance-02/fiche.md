# Séance 2 — SQL Server, ADO.NET, Factory et `appsettings.json`

> Source : cours du 8 octobre ([résumé](../../sources/2026-10-08-sqlserver-adonet-factory.md)). Temps de lecture : ~25 min.

## Déroulé des 2h

| Durée | Quoi |
|---|---|
| 20 min | Lire cette fiche et répondre de tête aux questions de défense |
| 25 min | Exercices A et B : SQL et choix de la méthode `Execute…` |
| 65 min | Exercice C : fil rouge, étape 2 (`AdoNetBookRepository` + Factory) |
| 10 min | PR, merge, puis relecture avec Claude |

---

## 1. SQL Server : les réglages qui comptent

- **Instance** : un même PC peut faire tourner plusieurs serveurs SQL. Chacun est un **service Windows**, que tu dois savoir arrêter et redémarrer (🎯 *« vous devez absolument pouvoir jongler avec ça »*). Le tien s'appelle `EPHEC_SGBD`.
- 🎯 **Collation** : `French_CI_AI`, c'est-à-dire **C**ase **I**nsensitive et **A**ccent **I**nsensitive. Avec elle, « frère » = « frere » et « Toto » = « toto ». Elle s'applique aux **recherches** (`WHERE`) **et** aux **index uniques**.
- **Authentification mixte** : compte `sa` + utilisateur Windows.
- SSMS en **anglais** (le prof travaille toujours en anglais).

## 2. Tables, contraintes, index

```sql
CREATE TABLE dbo.Products (
    ID    int IDENTITY(1,1) NOT NULL CONSTRAINT PK_Products PRIMARY KEY,
    Name  nvarchar(100)     NOT NULL,
    Price decimal(10,2)     NOT NULL
);
CREATE UNIQUE INDEX IX_Products_UniqueName ON dbo.Products(Name);
```

- 🎯 Les contraintes sont vérifiées **par le serveur**, pas par ton programme. Un `INSERT` sans prix est refusé par SQL Server lui-même.
- La **clé primaire** est **technique** (un `int`). Ce n'est pas une donnée métier comme le nom.
- **IDENTITY** : l'Id s'incrémente tout seul, on ne le donne pas dans l'`INSERT`. ⚡ Un `INSERT` qui **échoue** consomme quand même une valeur, d'où des « trous » (1, 4, 8…). C'est normal.
- **Clé primaire** = ordre **physique** des lignes. **Index** = table **logique** à part, triée sur une autre colonne, qui pointe vers les lignes.
- `nvarchar` = Unicode, `varchar` = non Unicode.
- Convention du prof : préfixer les colonnes par 3 lettres de la table (`MNG_ID`, `MNG_LastName`). Ce n'est pas obligatoire, mais si tu l'adoptes, sois **cohérent·e**.

## 3. L'architecture ADO.NET 🎯

> *« c'est vraiment l'image qu'il faut vraiment retenir »* · *« quand on a compris comment fonctionne ADO.NET, on a tout compris »*

```
Application .NET
      │
Surcouches : Entity Framework · Dapper · DataSet
      │
ADO.NET  (SqlConnection, SqlCommand, SqlDataReader…)
      │
Providers : SQL Server (le plus rapide) · OLE DB · ODBC
      │
Bases de données
```

Toutes les surcouches reposent sur ADO.NET. Package NuGet : `Microsoft.Data.SqlClient`.

## 4. Les 3 objets et les 3 `Execute…`

| Objet | Rôle |
|---|---|
| `SqlConnection` | La connexion. ⚡ La créer **n'ouvre rien** : les erreurs (serveur, login…) arrivent au `Open()`. |
| `SqlCommand` | L'ordre SQL : texte, connexion, `CommandType`, paramètres. |
| `SqlDataReader` | La lecture, en **forward only** et **read only**. C'est le plus rapide, mais il ne connaît pas le nombre de lignes à l'avance. |

| Méthode | Quand | Retour |
|---|---|---|
| `ExecuteReader()` | `SELECT` qui renvoie des lignes | un `SqlDataReader`, à parcourir avec `while (reader.Read())` |
| `ExecuteNonQuery()` | `INSERT`, `UPDATE`, `DELETE` | le **nombre de lignes affectées** (→ `> 0` pour obtenir un `bool`) |
| `ExecuteScalar()` | une **seule** valeur | `object` (exemple : le nouvel Id avec `OUTPUT INSERTED.ID`) |

```csharp
using var connection = new SqlConnection(_connectionString);
using var command = new SqlCommand("SELECT ID, Name, Price FROM dbo.Products WHERE ID = @Id", connection);
command.Parameters.AddWithValue("@Id", id);      // requête paramétrée = « query dynamique »
connection.Open();                                // le plus tard possible
using var reader = command.ExecuteReader();
if (reader.Read()) { /* construire l'objet */ }
```

- **Toujours des paramètres** (`@Id`), jamais de concaténation de chaînes, pour éviter l'injection SQL.
- On ouvre la connexion **le plus tard possible** et on la ferme **le plus tôt possible**. `using` s'en charge.
- Insertion avec récupération de l'Id :
  `INSERT INTO dbo.Products(Name, Price) OUTPUT INSERTED.ID VALUES(@Name, @Price)`, puis `ExecuteScalar`.

## 5. Le pattern Factory 🎯

> *« cette notion qui est importante pour moi »*

Le programme **ne crée pas lui-même** son repository. Il le **demande** à une factory :

```csharp
public enum RepositoryType { Fake, AdoNet }

public static class ProductRepositoryFactory
{
    public static IProductRepository Create(RepositoryType type, string? connectionString = null) => type switch
    {
        RepositoryType.Fake   => new FakeProductRepository(),
        RepositoryType.AdoNet => new AdoNetProductRepository(connectionString!),
        _ => throw new ArgumentOutOfRangeException(nameof(type))
    };
}
```

Le constructeur d'`AdoNetProductRepository` **lève une exception** si la connection string est vide.

## 6. `appsettings.json`

```json
{
  "Repository": { "Type": "AdoNet" },
  "ConnectionStrings": {
    "DefaultConnection": "Server=.\\EPHEC_SGBD;Database=sgbd2026;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

- Lecture avec `ConfigurationBuilder` : `.AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)`. Packages : `Microsoft.Extensions.Configuration.Json` (et `.Binder` pour lire des sections).
- `Enum.Parse<RepositoryType>(valeur, ignoreCase: true)`.
- Il suffit de passer `"AdoNet"` à `"Fake"` dans le fichier pour changer d'implémentation **sans toucher au code**.
- ⚡ Propriété du fichier : **Copy to Output Directory = Copy if newer**. Sans ça, il n'est pas dans `bin/Debug/net10.0`, et l'exécutable ne le trouve pas. 🎯 *« c'est quand même important »*

---

## Questions de défense

1. Pourquoi choisir la collation `French_CI_AI` ? Donne un effet sur un index unique **et** un effet sur une recherche.
2. Pourquoi y a-t-il des trous dans les Id d'une colonne IDENTITY ?
3. Différence entre clé primaire et index ?
4. Dessine de mémoire le schéma de l'architecture ADO.NET.
5. Quelle méthode `Execute…` pour `GetAll`, `Delete`, `Add` ? Pourquoi ?
6. Pourquoi des paramètres `@Id` plutôt que `"... WHERE ID = " + id` ?
7. À quoi sert la Factory ? Qu'est-ce qui change dans `Program.cs` quand on passe de Fake à AdoNet ?
8. Le programme plante : « appsettings.json introuvable ». Que vérifies-tu ?

<details><summary>Éléments de réponse</summary>

1. Pour que la casse et les accents ne comptent pas. Index unique : « Dune » puis « dune » est refusé comme doublon. Recherche : `WHERE Title = 'dune'` trouve « Dune ».
2. Une insertion qui échoue consomme quand même une valeur d'identité.
3. La clé primaire fixe l'ordre physique des lignes. L'index est une structure logique à part qui pointe vers les lignes.
4. Bases de données → providers → ADO.NET → surcouches (EF, Dapper) → application.
5. `ExecuteReader` (des lignes), `ExecuteNonQuery` (nombre de lignes affectées → bool), `ExecuteScalar` (une seule valeur : le nouvel Id).
6. Contre l'injection SQL, et parce que le serveur réutilise le plan d'exécution.
7. Elle décide quelle implémentation créer, à la place du programme. Dans `Program.cs`, rien ne change : seul le mot dans `appsettings.json` change.
8. La propriété *Copy if newer*, et que le fichier est bien dans `bin/Debug/net10.0`.
</details>

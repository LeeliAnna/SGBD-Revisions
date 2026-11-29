# Séance 4 (weekend 1) — Web API, clean architecture, injection de dépendances

> Sources : cours du 5 et du 19 novembre ([5/11](../../sources/2026-11-05-webapi-clean-architecture-injection.md), [19/11](../../sources/2026-11-19-clean-architecture-tests-par-couche.md)) et la solution `Sample.*` du repo du prof.
> 🎯 *« tous vos codes dans le futur avec des API seront faits de cette manière-là. C'est l'architecture standard »*. C'est **la base du projet d'examen**.

## Déroulé des 2h

| Durée | Quoi |
|---|---|
| 25 min | Lire cette fiche et répondre aux questions de défense |
| 15 min | Exercices A et B : placer les éléments et lire `Program.cs` |
| 70 min | Exercice C : fil rouge, étape 4 (nouvelle solution `LibraryApi`) |
| 10 min | PR, merge, puis relecture avec Claude |

---

## 1. La big picture 🎯

> *« si vous n'avez pas compris cette big picture, ça va vous poser des problèmes »*

```
 Clients : Angular · WinForms · mobile         ← logique d'AFFICHAGE seulement
        │  HTTP(S) + JSON
        ▼
 Web API (.NET)                                 ← TOUTE la logique MÉTIER
        │
 Base(s) de données, fichiers, mail, Office 365…
```

🎯 *« C'est cette découpe du business »* : vérifier un NISS, l'unicité d'un nom ou un barème d'annulation, c'est le rôle de **l'API**. Le client peut doubler une règle simple pour le confort de l'utilisateur, mais **l'API la vérifie toujours**.

## 2. Les 4 couches

```
        ┌──────────────── Api (présentation) ────────────────┐
        │  ┌──────────── Infrastructure ──────────────────┐  │
        │  │  ┌──────── Application ──────────────────┐   │  │
        │  │  │  ┌──── Domain ────┐                   │   │  │
        │  │  │  │ entités,       │  use cases /      │   │  │
        │  │  │  │ règles,        │  services,        │   │  │
        │  │  │  │ exceptions     │  interfaces, DTO  │   │  │
        │  │  │  └────────────────┘                   │   │  │
        │  │  └───────────────────────────────────────┘   │  │
        │  │   repositories (SQL Server, Dapper…), mail, fichiers │
        │  └──────────────────────────────────────────────┘  │
        │   contrôleurs, Program.cs, gestion d'erreurs globale │
        └─────────────────────────────────────────────────────┘
```

| Couche | Contient | Type de projet |
|---|---|---|
| **Domain** | entités, règles métier, enums métier, **exceptions métier** | Class Library |
| **Application** | services ou use cases, **interfaces** (`IProductRepository`), **DTO**, mapping | Class Library |
| **Infrastructure** | implémentations tournées vers l'extérieur : repositories, mail, fichiers | Class Library |
| **Api** | contrôleurs, `Program.cs`, configuration | ASP.NET Core Web API (le seul exécutable) |

🎯 **Où placer un élément ?** Pose-toi la question *« si je change de technologie, qu'est-ce qui change ? »* :
- rien ne change : c'est une règle métier, qui va dans le **Domain** ;
- ça organise le travail : **Application** ;
- ça dépend du stockage, des fichiers ou du mail : **Infrastructure** ;
- ça dépend du web ou de HTTP : **Api**.

On met **un maximum** de choses dans le Domain, parce que c'est la partie qui ne bouge jamais.

## 3. Les références entre projets et l'inversion de dépendance

```
Domain  ←  Application  ←  Infrastructure
               ↑
              Api  (référence aussi Infrastructure, uniquement pour l'enregistrer dans Program.cs)
```

- Domain ne référence **rien**.
- 🎯 **L'interface appartient à la couche qui l'UTILISE** : `IProductRepository` est dans **Application**, son implémentation dans **Infrastructure**.
- C'est donc **Infrastructure qui référence Application** : c'est l'**inversion de dépendance**. 🎯 *« si l'application référençait l'infrastructure, ce serait catastrophique »* : passer d'ADO.NET à Dapper casserait tout.
- 🎯 *« c'est vraiment big tuyau, si vous n'avez pas compris ça c'est la cata »*

## 4. L'injection de dépendances 🎯

> *« c'est le concept le plus important »*

**Plus de `new`.** Chaque classe reçoit ce dont elle a besoin **par son constructeur** :

```csharp
public class ProductService : IProductService
{
    private readonly IProductRepository _productRepository;
    public ProductService(IProductRepository productRepository) => _productRepository = productRepository;
}

[ApiController]
[Route("api/products")]
public class ProductController : ControllerBase
{
    private readonly IProductService _productService;
    public ProductController(IProductService productService) => _productService = productService;
}
```

Le conteneur doit savoir **quelle classe créer** pour chaque interface. 🎯 *« ces deux lignes-là… c'est lui qui tient tout »* :

```csharp
builder.Services.AddScoped<IProductRepository, AdoNetProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();
```

| Durée de vie | Une instance… | Exemple |
|---|---|---|
| `AddSingleton` | pour **toute** l'application | une fabrique de connexions |
| `AddScoped` | **par requête HTTP** (le plus courant) | repositories, services, use cases |
| `AddTransient` | **à chaque** injection (le plus coûteux) | rarement utile |

**Deux implémentations pour une même interface ?** Utilise les **services à clé** : `AddKeyedScoped<IProductRepository, FakeProductRepository>("fake")`, puis `[FromKeyedServices("fake")]` côté consommateur.

## 5. Les contrôleurs et le routage

- `[ApiController]` + héritage de `ControllerBase`. Chaque action porte un verbe : `[HttpGet]`, `[HttpGet("{id}")]`, `[HttpPost]`, `[HttpPut("{id}")]`, `[HttpDelete("{id}")]`.
- Retour `IActionResult` : `Ok(...)`, `NotFound()`, `BadRequest()`, et `CreatedAtAction(nameof(GetById), new { id }, dto)` pour un POST.
- `[Route("api/[controller]")]` prend le nom de la classe sans `Controller`. On peut aussi l'écrire en dur : `api/products`.
- 🎯 *« c'est là le secret »* : le routeur choisit l'action selon le **verbe** et les **paramètres**. Deux `[HttpGet]` sans paramètre dans le même contrôleur sont impossibles, c'est ambigu.
- `[FromRoute]` lit `/api/products/9`. `[FromQuery]` lit `?id=9`. `[FromBody]` lit le JSON envoyé.
- Un POST ne se teste pas dans le navigateur : utilise le fichier `.http` de Visual Studio, ou OpenAPI.

## 6. Async partout et `CancellationToken`

- Avec une API, **tout** est asynchrone : `async Task<…>`, avec un nom qui finit par **`Async`**.
- `await` attend la réponse avant de passer à la ligne suivante.
- Le **`CancellationToken`** est le dernier paramètre de chaque méthode. Le système le donne au contrôleur, qui le **propage** au service puis au repository (`= default` dans les signatures).

## 7. Configuration typée : le pattern Options

```csharp
public class DatabaseOptions
{
    [Required] public string ConnectionString { get; set; } = string.Empty;
    [Range(1, 600)] public int CommandTimeoutSeconds { get; set; } = 30;
}
// Program.cs
builder.Services.Configure<DatabaseOptions>(builder.Configuration.GetSection("Database"));
// Repository
public AdoNetProductRepository(IOptions<DatabaseOptions> options) => _options = options.Value;
```

## 8. Les règles métier dans le domaine

🎯 Les exceptions **font partie du domaine**.

```csharp
public abstract class DomainException : Exception
{
    protected DomainException(string message) : base(message) { }
}
public class ProductNameRequiredException : DomainException
{
    public ProductNameRequiredException() : base("Le nom du produit est obligatoire.") { }
}

public class Product
{
    private string _name = string.Empty;
    public int Id { get; private set; }
    public string Name => _name;                 // plus de setter public
    public decimal Price { get; private set; }

    public Product(string name, decimal price)   // seul moyen de créer → validation garantie
    {
        if (string.IsNullOrWhiteSpace(name)) throw new ProductNameRequiredException();
        _name = name;
        Price = price;
    }
    public Product(int id, string name, decimal price) : this(name, price) => Id = id;  // chaînage
}
```

Résultat : **aucun `Product` invalide ne peut exister**. Au-delà du service, seuls des **DTO** circulent (`record ProductDto(int Id, string Name, decimal Price)`).

---

## Questions de défense

1. Où va la logique métier : dans le client ou dans l'API ? Donne un exemple tiré du projet d'examen.
2. Cite les 4 couches et ce que chacune contient. Où ranges-tu `IBookRepository` ? `BookTitleRequiredException` ? `AdoNetBookRepository` ?
3. Dessine les références entre projets. Pourquoi Application ne référence-t-elle jamais Infrastructure ?
4. Explique l'injection de dépendances à quelqu'un qui ne connaît que `new`.
5. Que se passe-t-il si tu oublies `AddScoped<IBookRepository, …>` ?
6. Singleton, Scoped, Transient : différence ? Lequel pour un repository ?
7. Pourquoi propager un `CancellationToken` ?
8. Pourquoi valider le titre dans le constructeur de `Book` plutôt que dans le service ?

<details><summary>Éléments de réponse</summary>

1. Dans l'API. Par exemple, la validation du NISS, le barème d'annulation ou les 5 personnes maximum. Le client peut afficher un message, mais l'API vérifie toujours.
2. Domain (entités, règles, exceptions), Application (use cases/services, interfaces, DTO), Infrastructure (implémentations externes), Api (contrôleurs, `Program.cs`). `IBookRepository` → Application. L'exception → Domain. `AdoNetBookRepository` → Infrastructure.
3. Domain ← Application ← Infrastructure, et Api → Application (+ Infrastructure pour l'enregistrement). Si Application dépendait de la technique, changer d'ADO.NET à Dapper casserait le métier.
4. Au lieu de créer moi-même mes dépendances, je les demande dans mon constructeur, et le conteneur me les fournit déjà construites, selon ce qui est enregistré dans `Program.cs`.
5. Une exception au démarrage ou à la requête : le conteneur ne sait pas quoi créer.
6. Une instance globale, une par requête, une à chaque injection. Scoped pour un repository.
7. Pour arrêter le travail (requête SQL comprise) si le client abandonne la requête.
8. Pour que la règle soit garantie partout, sans duplication : aucun `Book` invalide ne peut exister.
</details>

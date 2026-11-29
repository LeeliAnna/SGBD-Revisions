# SGBD — Séance du 5 novembre : Web API .NET, Clean Architecture et injection de dépendances

### 1. En-tête

| Champ | Valeur |
|---|---|
| Matière | SGBD (contenu de la séance : développement d'API web en .NET / C#) |
| Thème de la séance | Web API ASP.NET Core, Clean Architecture, injection de dépendances, CRUD complet sur `Product` |
| Durée | 02:16 |
| Densité du cours | élevée |
| Fiabilité de la transcription | moyenne |

### 2. Résumé exécutif

La séance reprend le projet `DemoRepo` d'il y a deux semaines et le transforme en API web structurée. Le professeur crée d'abord un projet ASP.NET Core Web API en .NET 10. Il le lance avec l'exemple `WeatherForecast` pour montrer qu'un contrôleur hérité de `ControllerBase` renvoie du JSON. Il présente ensuite la Clean Architecture en quatre couches concentriques. Au centre se trouve le domaine (entités, règles et exceptions métier), qui ne dépend de rien. Autour viennent l'application (use cases, interfaces, DTO), puis l'infrastructure (accès SQL Server, fichiers, messagerie) et enfin la présentation (l'API). Chaque couche devient un projet séparé de type *Class Library*, sauf l'API. Pour savoir où placer un élément, on se demande ce qui changerait si l'on changeait de technologie. Le cours insiste sur la règle des références : l'application référence le domaine, et l'infrastructure référence l'application (inversion de dépendance), jamais l'inverse. Le professeur introduit ensuite l'injection de dépendances par constructeur et l'enregistrement des services dans `Program.cs`, avec les trois durées de vie (Singleton, Scoped, Transient). Il rend tout le code asynchrone avec un `CancellationToken` transmis de couche en couche. Il câble la chaîne de connexion avec le pattern Options et implémente les points d'entrée GET, GET par id, POST, DELETE et PUT. La séance se termine par la validation des règles métier dans le constructeur de l'entité, avec des exceptions de domaine spécifiques. Selon le professeur, c'est l'architecture standard de tout projet API, en .NET comme en Java.

### 3. Plan du cours

```
1. Création d'un projet Web API [00:04]
   1.1 Projet Sample.Api (.NET 10, contrôleurs, OpenAPI) [00:06]
   1.2 Exécution et débogage de WeatherForecast [00:07]
   1.3 Contrôleurs, ControllerBase et Program.cs [00:09]
2. Clean Architecture [00:10]
   2.1 Les quatre couches et leur rôle [00:11]
   2.2 Création des projets Class Library [00:12]
   2.3 Critère de placement : « si je change de technologie… » [00:17]
   2.4 Contenu du domaine, de l'application et de l'infrastructure [00:18]
3. Migration du projet DemoRepo vers les couches [00:20]
   3.1 Product dans le domaine, IProductRepository dans l'application [00:20]
   3.2 Références entre projets [00:24]
   3.3 DTO sous forme de records [00:27]
4. Contrôleur, service et injection de dépendances [00:30]
   4.1 ProductController et GetAll [00:30]
   4.2 ProductService et injection par constructeur [00:33]
   4.3 Infrastructure et inversion de dépendance [00:40]
5. Asynchronisme et CancellationToken [00:42]
6. Enregistrement des services dans Program.cs [00:48]
   6.1 AddProblemDetails et enregistrement des couches [00:49]
   6.2 Durées de vie : Singleton, Scoped, Transient [00:53]
   6.3 Test en débogage [00:55]
7. Implémentation de l'accès aux données [00:59]
   7.1 Scripts SQL, classe abstraite BaseRepo, Microsoft.Data.SqlClient [00:59]
   7.2 Chaîne de connexion et pattern Options [01:10]
8. CRUD complet [01:22]
   8.1 POST et CreatedAtAction [01:22]
   8.2 GET par id, FromRoute et FromQuery [01:29]
   8.3 Routage et ambiguïtés [01:41]
   8.4 DELETE [01:46]
   8.5 PUT et PATCH [01:48]
9. Règles métier dans le domaine [01:54]
   9.1 Constructeur validant et encapsulation [01:57]
   9.2 DomainException et exceptions spécifiques [02:04]
   9.3 Chaînage de constructeurs [02:09]
```

### 4. Points clés par thème

#### Projet Web API et contrôleurs

- Le projet de départ se crée avec le modèle ASP.NET Core Web API (.NET 10), en cochant « utiliser les contrôleurs » et le support OpenAPI. Le modèle fournit un contrôleur d'exemple `WeatherForecast` qui renvoie des températures en JSON [00:06–00:09].
- Lancée sans chemin, l'URL de base ne trouve rien. Il faut ajouter le nom du contrôleur (`/weatherforecast`) pour obtenir une réponse [00:08].
- Dans une Web API, les contrôleurs sont les points d'entrée. Ils portent l'attribut `[ApiController]` et héritent de `ControllerBase` [00:09, 00:30].
- Le `Program.cs` minimal contient `AddControllers`, `AddOpenApi` et `Build` [00:10].
- Une méthode d'action doit porter un attribut de verbe HTTP (`[HttpGet]`, `[HttpPost]`, `[HttpPut]`, `[HttpDelete]`, `[HttpPatch]`), sinon elle n'est pas exposée correctement [00:32].
- Une action renvoie un `ActionResult`/`IActionResult` ⚠️ (transcrit : "migration result"). Cela permet de renvoyer `Ok`, `BadRequest`, `NotFound`, etc. [00:32].
- Un POST ne peut pas se tester dans un simple navigateur : il faut un autre outil [01:40].

> **En une phrase :** une Web API .NET expose ses fonctionnalités par des contrôleurs dérivés de `ControllerBase`, dont chaque action est liée à un verbe HTTP et renvoie un résultat d'action.

#### Clean Architecture

- La Clean Architecture découpe le projet en couches concentriques remplaçables : **domaine** au centre, puis application, infrastructure, et présentation (l'API) à l'extérieur [00:11, 00:39].
- Le domaine regroupe les objets métier « maîtres de l'application » (produit, facture, membre du personnel, étudiant). Il ne dépend d'aucune autre couche [00:11, 00:39].
- Le domaine contient aussi les value objects (ex. adresse), les règles métier, les énumérations métier (ex. commande *pending*, payée, livrée) et les exceptions métier [00:18].
- L'application (appelée aussi « services ») contient les use cases, les interfaces que la couche utilise (ex. `IProductRepository`), les DTO et le mapping [00:11, 00:19, 00:23].
- L'infrastructure contient les implémentations tournées vers l'extérieur : repositories SQL Server, ADO.NET, Dapper, accès aux fichiers, messagerie SMTP [00:12, 00:19].
- Chaque couche est un projet distinct (`Sample.Api`, `Sample.Application`, `Sample.Infrastructure`, `Sample.Domain`). Seule l'API est exécutable : les autres projets doivent être de type *Class Library* [00:12–00:14].
- Critère de placement, à appliquer systématiquement en se demandant « si je change de technologie, qu'est-ce qui change dans mon code ? » :
  - si rien ne change, c'est une règle métier, qui va dans le domaine ;
  - si cela organise le travail, cela va dans l'application ;
  - si cela dépend du stockage, des fichiers ou de la messagerie, cela va dans l'infrastructure ;
  - si cela dépend du web ou de HTTP, cela va dans la présentation [00:17].
- Le but est de mettre un maximum de choses dans le domaine, car c'est la partie qui ne bouge jamais [00:18].

> **En une phrase :** la Clean Architecture isole un domaine métier stable au centre, entouré de couches de plus en plus dépendantes de la technologie, que l'on peut remplacer sans toucher au cœur.

#### Références entre couches et injection de dépendances

- Règles de référence posées en cours [00:25–00:26, 00:40] :
  - le domaine ne référence rien ;
  - l'application référence le domaine ;
  - l'infrastructure référence l'application ;
  - l'API référence l'application.
- Si l'application référençait l'infrastructure, changer de technologie (ex. passer d'ADO.NET à Dapper) casserait tout. C'est pourquoi le sens est inversé : c'est l'**inversion de dépendance** [00:40].
- L'API ne doit pas utiliser directement le domaine ni l'infrastructure : elle passe par l'application. En pratique, elle référence quand même l'infrastructure pour enregistrer les implémentations dans `Program.cs` [00:26, 00:50].
- L'injection de dépendances remplace les `new`. Le système fournit au constructeur une instance qui implémente l'interface demandée [00:35, 00:37].
- Le service reçoit `IProductRepository` dans son constructeur et le stocke dans un champ `_productRepository`. Il ignore totalement comment le repository est implémenté [00:35–00:36].
- Le contrôleur reçoit de la même façon `ProductService` par son constructeur [00:36–00:37].
- L'injection « n'arrive pas toute seule » : il faut enregistrer chaque couche dans `Program.cs`. Au démarrage, le conteneur sait alors créer les instances et les fournir [00:48, 00:52–00:53].
- `AddProblemDetails` s'ajoute dans `Program.cs` pour renvoyer les erreurs au format standard d'une RFC ⚠️ (transcrit : "RFC je ne sais plus combien… 57 je pense") [00:49].

> **En une phrase :** les couches internes définissent des interfaces, les couches externes les implémentent, et le conteneur d'injection relie le tout au démarrage via `Program.cs`.

#### Durées de vie, asynchronisme et configuration

- Trois durées de vie existent pour un service enregistré [00:53–00:55] :
  - `AddSingleton` : une instance globale, l'équivalent d'une variable globale ;
  - `AddScoped` : une instance par requête HTTP ;
  - `AddTransient` : une instance à chaque injection, la plus coûteuse.
- `AddScoped` est le choix le plus courant [00:55].
- Avec les API, tout le code doit être asynchrone. Les méthodes sont marquées `async` et renvoient une `Task<…>`, ce qui libère des threads et permet de traiter plus de choses simultanément [00:42–00:43].
- `await` empêche de passer à la ligne suivante tant que l'appel asynchrone n'a pas répondu. Sans lui, le code continuerait avant la réponse [00:44–00:45].
- Par convention, le nom d'une méthode asynchrone se termine par `Async` (ex. `GetAllProductsAsync`) [00:45].
- Un `CancellationToken` sert d'annulation en multithread. On le passe en dernier paramètre à chaque méthode. Le système le fournit au contrôleur, qui le transmet au service puis au repository. On peut lui donner `= default` [00:43, 00:46–00:48].
- Le pattern Options lie une section du fichier `appsettings.json` à une classe typée (`DatabaseOptions`). Cette classe est injectée sous la forme `IOptions<DatabaseOptions>`, et on lit sa valeur via `.Value` [01:12–01:20].
- Les attributs de validation (`[Required]`, `[Range(1, 600)]` avec message d'erreur) sur `DatabaseOptions` rendent certaines options obligatoires ou bornées [01:13–01:14].

> **En une phrase :** les services sont enregistrés avec une durée de vie adaptée (Scoped par défaut), toute la chaîne est asynchrone avec un jeton d'annulation propagé, et la configuration est injectée de façon typée par le pattern Options.

#### Accès aux données et CRUD

- Les scripts SQL du projet précédent sont recopiés dans l'infrastructure sous forme de ressources incorporées (*embedded resources*), chargées depuis l'assembly [00:59–01:00].
- Le code commun de chargement est placé dans une classe `BaseRepo` déclarée `abstract`. Elle ne peut pas être instanciée et doit être dérivée par `AdoNetProductRepository` [01:00–01:02].
- Le package NuGet `Microsoft.Data.SqlClient` s'installe uniquement dans le projet infrastructure [01:04–01:05].
- `AdoNetProductRepository` doit implémenter `IProductRepository` pour pouvoir être enregistré [00:51].
- Le premier test plante faute de chaîne de connexion. Une fois `DatabaseOptions` câblé, le GET renvoie les 4 éléments de la base [01:09–01:21].
- POST : l'action reçoit un `CreateProductDto`, le service construit un `Product` et appelle `AddProductAsync`. L'action renvoie ensuite `CreatedAtAction`, qui pointe vers l'action de lecture par id [01:22–01:29].
- GET par id : la route `{id}` appelle `GetProductByIdAsync`. L'action renvoie `NotFound` si le produit est absent, `Ok(produit)` sinon [01:30].
- DELETE : l'action reçoit l'id par la route, le service renvoie `true`/`false` et le repository appelle une procédure stockée [01:46–01:48].
- PUT remplace l'objet entier et utilise `UpdateProductDto` (Id, Name, Price). PATCH ne modifie que les propriétés changées et sera traité la semaine prochaine [01:49–01:53].
- Une fois sorti du service, on ne manipule plus que des DTO. On reçoit des DTO et on renvoie des DTO, ce qui rend le cœur indépendant de la présentation [01:32].

> **En une phrase :** chaque verbe HTTP traverse la même chaîne contrôleur → service → repository, et seuls des DTO circulent au-delà du service.

#### Routage

- `[Route("api/[controller]")]` reprend le nom de la classe sans le suffixe `Controller` : `ProductController` répond donc à `api/product` [01:41].
- On peut figer la route en écrivant le nom en dur (ex. `api/products`). Le nom de la classe n'a alors plus d'importance [01:42, 01:45].
- Deux GET sans paramètre dans un même contrôleur sont impossibles, car le routeur ne sait pas lequel choisir. `[HttpGet]` et `[HttpGet("{id}")]` cohabitent parce que le second a un paramètre [01:42–01:43].
- Le routeur choisit l'action selon le verbe et le chemin : un GET sans paramètre va vers la liste, un GET avec un `int` vers la lecture par id, un POST vers la création [01:45].
- `[FromRoute]` lit la valeur dans le chemin (`/api/product/9`). `[FromQuery]` la lit dans la query string (`?id=9`) [01:35–01:37].
- La démonstration de `[FromQuery]` a échoué en séance et a été reportée à la semaine suivante [01:38–01:40].

> **En une phrase :** la route d'une action combine le préfixe du contrôleur, le verbe HTTP et les paramètres de chemin, et toute ambiguïté entre deux actions est interdite.

#### Règles métier dans le domaine

- Les règles comme « le nom est obligatoire » ou « le prix doit être positif » sont des règles métier. Elles se valident dans l'entité du domaine plutôt que dans le service, pour ne pas les répéter à chaque transformation [01:57].
- L'entité `Product` reçoit un constructeur `Product(string name, decimal price)`. Le setter public du nom est retiré au profit d'un champ privé `_name` : il faut obligatoirement passer par le constructeur, qui valide [01:58–02:02].
- La validation se fait dans une méthode dédiée (ex. `ValidateName`) appelée par le constructeur. Elle lève d'abord une `ArgumentException`, ensuite remplacée par une exception spécifique [02:02–02:03].
- `DomainException` est une classe abstraite placée dans un dossier `Exceptions` du domaine. Elle hérite de `Exception` et expose un constructeur `protected` qui transmet le message à `base` [02:04–02:05].
- `ProductNameRequiredException` est une classe publique qui hérite de `DomainException` et porte un message spécifique. On peut faire de même pour le prix [02:06–02:07].
- Conséquence : `new Product()` sans argument ne compile plus. Il faut écrire `new Product(dto.Name, dto.Price)`, et chaque création passe alors par la validation [02:08–02:09].
- Un second constructeur `Product(int id, string name, decimal price) : this(name, price)` sert à la modification (PUT) et à la reconstruction des listes renvoyées. Il réutilise la validation du premier sans la dupliquer [02:09–02:14].

> **En une phrase :** en encapsulant l'entité derrière un constructeur validant qui lève des exceptions de domaine, on garantit qu'aucun objet métier invalide ne peut exister.

### 5. Fiches de révision

---

### 📌 FICHE 1 — Clean Architecture
`Thème : Architecture` · `Difficulté : ●●○` · `[00:10–00:19 · 00:39]`

**Définition**
> La Clean Architecture découpe une application en couches concentriques remplaçables : domaine, application, infrastructure et présentation. Le domaine métier, au centre, ne dépend d'aucune autre couche.

**À retenir**
- Domaine : entités, value objects, règles, énumérations métier, exceptions métier. Aucune dépendance.
- Application : use cases, interfaces (ex. `IProductRepository`), DTO, mapping.
- Infrastructure : implémentations techniques (SQL Server, ADO.NET, Dapper, fichiers, SMTP).
- Présentation : l'API (contrôleurs, HTTP), seul projet exécutable. Les autres sont des *Class Library*.
- Le but est de placer un maximum de choses dans le domaine, la partie qui ne bouge jamais.

**Formule / schéma**
```
[ Présentation : Sample.Api ]
   [ Infrastructure : Sample.Infrastructure ]
      [ Application : Sample.Application ]
         [ Domaine : Sample.Domain ]
```
Critère de placement : « Si je change de technologie, qu'est-ce qui change ? »

| Ce dont l'élément dépend | Couche |
|---|---|
| Rien (règle métier stable) | Domaine |
| Organisation du travail, scénario | Application |
| Stockage, fichiers, messagerie | Infrastructure |
| Web, HTTP | Présentation |

**Exemple donné en cours**
Le projet `DemoRepo` est éclaté en quatre projets. `Product` va dans `Sample.Domain`, `IProductRepository` et les DTO dans `Sample.Application`, `AdoNetProductRepository` dans `Sample.Infrastructure`, et `ProductController` dans `Sample.Api` [00:20–00:30].

**Piège fréquent** ⚡
Créer les couches internes comme projets exécutables (API ou console) au lieu de *Class Library* : « sinon ça ne marchera pas » [00:13]. Autre piège : confondre les objets métier (domaine) avec les DTO (application) [00:39].

**Lien avec le reste du cours**
Prolonge le pattern Repository du projet `DemoRepo`. C'est le cadre de tous les projets API à venir, l'« architecture standard » en .NET comme en Java [00:38].

---

### 📌 FICHE 2 — Règle des dépendances et inversion de dépendance
`Thème : Architecture` · `Difficulté : ●●●` · `[00:24–00:26 · 00:40]`

**Définition**
> Les références entre projets pointent toujours vers le centre. L'infrastructure référence l'application, et non l'inverse : l'application définit l'interface, l'infrastructure l'implémente. C'est l'inversion de dépendance.

**À retenir**
- Le domaine ne référence rien.
- L'application référence le domaine.
- L'infrastructure référence l'application.
- L'API référence l'application et passe par elle pour atteindre les couches inférieures.
- Une interface se place dans la couche qui l'utilise. Elle est implémentée ailleurs [00:23].

**Formule / schéma**
```
Sample.Api ──► Sample.Application ──► Sample.Domain
                      ▲
Sample.Infrastructure ┘   (implémente IProductRepository)
```

**Exemple donné en cours**
Si l'application référençait l'infrastructure, passer d'ADO.NET à Dapper casserait tout : « je suis mort ». C'est donc l'infrastructure qui référence l'application [00:40].

**Piège fréquent** ⚡
Faire référencer l'infrastructure par l'application, ce qui serait « catastrophique ». En pratique, l'API doit tout de même référencer l'infrastructure pour enregistrer les implémentations dans `Program.cs` [00:50].

**Lien avec le reste du cours**
C'est ce qui rend l'injection de dépendances nécessaire (fiche 3). Les couches ne se connaissent que par interfaces.

---

### 📌 FICHE 3 — Injection de dépendances par constructeur
`Thème : Injection de dépendances` · `Difficulté : ●●○` · `[00:35–00:37 · 00:48–00:55]`

**Définition**
> L'injection de dépendances consiste à ne pas instancier soi-même ses dépendances avec `new`. Le conteneur fournit au constructeur une instance de l'implémentation enregistrée pour l'interface demandée.

**À retenir**
- La dépendance est reçue en paramètre du constructeur et stockée dans un champ privé (`_productRepository`).
- Le service utilise l'interface sans savoir comment elle est implémentée.
- Le contrôleur reçoit le service de la même manière.
- L'injection n'est pas automatique : chaque couche doit être enregistrée dans `Program.cs` de l'API.
- Au démarrage, le conteneur sait créer les instances et les transmet aux bons constructeurs.

**Formule / schéma**
```csharp
public class ProductService
{
    private readonly IProductRepository _productRepository;
    public ProductService(IProductRepository productRepository)
        => _productRepository = productRepository;
}

// Program.cs
builder.Services.AddScoped<ProductService>();
builder.Services.AddScoped<IProductRepository, AdoNetProductRepository>();
```

**Exemple donné en cours**
`ProductController` reçoit `ProductService`, qui reçoit `IProductRepository`, implémenté par `AdoNetProductRepository`. En débogage (F11), on vérifie qu'une instance de chaque objet est bien fournie à l'appel de `/api/product` [00:56–00:57].

**Piège fréquent** ⚡
Oublier l'enregistrement, ou oublier que `AdoNetProductRepository` doit implémenter `IProductRepository` : le conteneur ne peut alors rien résoudre [00:48, 00:51].

**Lien avec le reste du cours**
Repose sur l'inversion de dépendance (fiche 2). La durée de vie choisie à l'enregistrement fait l'objet de la fiche 4. Le pattern Options (fiche 6) passe aussi par l'injection.

---

### 📌 FICHE 4 — Durées de vie des services
`Thème : Injection de dépendances` · `Difficulté : ●●○` · `[00:53–00:55]`

**Définition**
> La durée de vie fixe quand le conteneur crée une nouvelle instance d'un service. Il en existe trois : une instance unique pour toute l'application (Singleton), une par requête HTTP (Scoped) ou une à chaque injection (Transient).

**À retenir**
- `AddSingleton` : une instance globale tant que l'application tourne, l'équivalent d'une variable globale.
- `AddScoped` : une instance par requête HTTP. C'est le plus utilisé.
- `AddTransient` : un nouvel objet à chaque injection. C'est le plus coûteux et le moins utilisé.

**Formule / schéma**

| Méthode | Portée de l'instance | Coût | Usage |
|---|---|---|---|
| `AddSingleton` | Application entière | Le plus faible | État global |
| `AddScoped` | Une requête HTTP | Moyen | Cas courant |
| `AddTransient` | Chaque injection | Le plus élevé | Rare |

**Exemple donné en cours**
`ProductService` et `IProductRepository → AdoNetProductRepository` sont enregistrés en Scoped [00:53, 00:55].

**Piège fréquent** ⚡
Confondre Scoped et Transient : Scoped crée une instance par requête HTTP, Transient en crée une à chaque injection.

**Lien avec le reste du cours**
Complète l'enregistrement des services (fiche 3).

---

### 📌 FICHE 5 — Méthodes asynchrones et CancellationToken
`Thème : Asynchronisme` · `Difficulté : ●●○` · `[00:42–00:48]`

**Définition**
> Une méthode asynchrone (`async`, retour `Task<T>`) libère le thread pendant les attentes d'entrée/sortie, ce qui permet de traiter plus de requêtes simultanément. Le `CancellationToken` permet d'annuler l'opération en cours.

**À retenir**
- Dans une API, toutes les méthodes de la chaîne sont asynchrones : contrôleur, service, interface et repository.
- `await` attend la réponse avant de passer à la ligne suivante.
- Le suffixe `Async` est la convention de nommage (`GetAllProductsAsync`).
- Le `CancellationToken` est passé en dernier paramètre, propagé à chaque couche, avec `= default` possible.
- C'est le système qui fournit le jeton au niveau le plus haut, le contrôleur.

**Formule / schéma**
```csharp
Task<IEnumerable<Product>> GetAllProductsAsync(CancellationToken ct = default);

[HttpGet]
public async Task<ActionResult<List<ProductDto>>> GetAll(CancellationToken ct)
    => Ok(await _productService.GetAllProductsAsync(ct));
```

**Exemple donné en cours**
Le jeton `ct` reçu par `ProductController` est transmis à `ProductService.GetAllProductsAsync`, puis au repository [00:46–00:47].

**Piège fréquent** ⚡
Omettre `await` : l'exécution continue « même avant que le GetAllProduct ait répondu ». Autre piège : oublier de passer le jeton à la couche inférieure.

**Lien avec le reste du cours**
S'applique à toutes les actions CRUD (fiche 7) et au repository ADO.NET.

---

### 📌 FICHE 6 — Pattern Options
`Thème : Configuration` · `Difficulté : ●●●` · `[01:10–01:21]`

**Définition**
> Le pattern Options lie une section de `appsettings.json` à une classe C# typée, enregistrée dans le conteneur et injectée sous la forme `IOptions<T>`. Des attributs de validation peuvent en contraindre les valeurs.

**À retenir**
- Une classe `DatabaseOptions` porte `ConnectionString` (`[Required]`) et `CommandTimeout` (`int`, 30 par défaut, `[Range(1, 600)]` avec message d'erreur).
- `appsettings.json` de l'API contient une section `Database` avec ces mêmes clés.
- `Program.cs` lie la section `Database` à `DatabaseOptions` avant l'ajout des contrôleurs.
- Le repository reçoit `IOptions<DatabaseOptions>` et stocke `options.Value` dans un champ `private readonly`.
- Le repository lève une erreur si la chaîne de connexion est vide, sinon il crée la `SqlConnection`.

**Formule / schéma**
```json
"Database": { "ConnectionString": "…", "CommandTimeout": 60 }
```
```csharp
builder.Services.Configure<DatabaseOptions>(
    builder.Configuration.GetSection("Database")); // syntaxe exacte ⚠️
```

**Exemple donné en cours**
Sans chaîne de connexion, l'appel au repository plante. Une fois les options câblées, le point d'arrêt montre `CommandTimeout` et `ConnectionString` renseignés, et le GET renvoie les 4 produits de la base [01:09–01:21].

**Piège fréquent** ⚡
Le nom de la section dans `appsettings.json` doit correspondre exactement à celui passé à `GetSection`. Sinon, les options restent vides (« sinon ce sera jamais » rempli) [01:19].

**Lien avec le reste du cours**
Remplace la `DefaultConnection` lue directement dans `DemoRepo`. Repose sur l'injection de dépendances (fiche 3).

---

### 📌 FICHE 7 — Verbes HTTP, routage et liaison des paramètres
`Thème : CRUD et routage` · `Difficulté : ●●○` · `[01:22–01:53]`

**Définition**
> Chaque action d'un contrôleur est sélectionnée par la combinaison de son verbe HTTP et de son chemin. Ses paramètres sont lus depuis la route (`[FromRoute]`) ou depuis la query string (`[FromQuery]`).

**À retenir**
- `[Route("api/[controller]")]` donne `api/product` pour `ProductController`. On peut aussi écrire la route en dur.
- Deux actions GET sans paramètre sont impossibles, car il y aurait ambiguïté.
- POST crée et renvoie `CreatedAtAction` vers la lecture par id.
- PUT remplace l'objet entier, PATCH ne modifie que les champs changés.
- Le contrôleur reçoit et renvoie des DTO, jamais d'entités.

**Formule / schéma**

| Verbe | Route | DTO / paramètre | Réponse |
|---|---|---|---|
| GET | `api/product` | — | `Ok(liste de ProductDto)` |
| GET | `api/product/{id}` | `id` (FromRoute) | `Ok(dto)` ou `NotFound` |
| POST | `api/product` | `CreateProductDto` (Name, Price) | `CreatedAtAction(GetById, id)` |
| PUT | `api/product/{id}` | `UpdateProductDto` (Id, Name, Price) | objet entier remplacé |
| PATCH | `api/product/{id}` | champs modifiés | semaine prochaine |
| DELETE | `api/product/{id}` | `id` (FromRoute) | selon le booléen renvoyé |

**Exemple donné en cours**
`/api/product/9` (FromRoute) comparé à `/api/product?id=9` (FromQuery). Le professeur montre aussi le passage de `api/[controller]` à `api/products` en dur : « j'aurais mis Toto et ce serait api/Toto » [01:34–01:45].

**Piège fréquent** ⚡
Confondre PUT (création selon un étudiant) et POST : la création, c'est POST [01:49]. La démo `[FromQuery]` a échoué à cause de l'id laissé dans la route [01:38–01:39].

**Lien avec le reste du cours**
Utilise les DTO de l'application et la chaîne contrôleur → service → repository. Le PATCH et `[FromQuery]` sont reportés à la semaine suivante.

---

### 📌 FICHE 8 — Entité de domaine validée et DomainException
`Thème : Règles métier` · `Difficulté : ●●●` · `[01:57–02:14]`

**Définition**
> Une entité de domaine protège ses invariants métier en n'étant constructible que par un constructeur qui valide les données. Une donnée invalide déclenche une exception de domaine spécifique, dérivée d'une `DomainException` abstraite.

**À retenir**
- Les règles métier (nom obligatoire, prix positif) se placent dans le domaine pour ne pas les répéter dans chaque service.
- Le setter public est retiré au profit d'un champ privé `_name` : le passage par le constructeur devient obligatoire.
- `DomainException` est abstraite, hérite de `Exception` et a un constructeur `protected` qui transmet le message.
- `ProductNameRequiredException` est publique et hérite de `DomainException`.
- Le second constructeur, avec l'id, chaîne vers le premier avec `: this(name, price)` : la validation reste écrite une seule fois.

**Formule / schéma**
```csharp
public abstract class DomainException : Exception
{
    protected DomainException(string message) : base(message) { }
}
public class ProductNameRequiredException : DomainException { … }

public class Product
{
    private string _name;
    public Product(string name, decimal price) { ValidateName(name); … }
    public Product(int id, string name, decimal price) : this(name, price) { … }
}
```

**Exemple donné en cours**
Après la modification, `new Product()` ne compile plus. Le service doit écrire `new Product(dto.Name, dto.Price)` : chaque création passe par la validation. Le constructeur avec id sert au PUT et à la reconstruction des produits renvoyés [02:08–02:14].

**Piège fréquent** ⚡
Laisser une `ArgumentException` générique au lieu d'une exception métier [02:03]. Autre piège : dupliquer la validation dans le second constructeur au lieu de chaîner avec `this(...)` [02:12].

**Lien avec le reste du cours**
Concrétise le principe « les exceptions font partie du métier, donc du domaine » [00:18]. La classe abstraite reprend la notion vue avec `BaseRepo` [01:01].

### 6. Signaux examen 🎯

| Élément | Signal donné | Horodatage |
|---|---|---|
| Critère de placement « si je change de technologie, qu'est-ce qui change ? » | *« Ça, c'est vraiment important de se poser les bonnes questions. »* | [00:17] |
| Les exceptions font partie du domaine | *« Ça, c'est vraiment important là-dedans. »* | [00:18] |
| Structure en couches comme modèle de tous les futurs projets API | *« tous vos codes dans le futur avec des API seront faits de cette manière-là. C'est l'architecture standard »* | [00:38] |
| L'application ne référence jamais l'infrastructure | *« ça ce serait catastrophique »* | [00:40] |
| Durées de vie Singleton / Scoped / Transient | Répétées deux fois, dans l'ordre | [00:53–00:55] |
| Enregistrement des services et chaîne d'injection | *« ça c'est super important ce qu'on vient de voir »* | [00:57] |
| Choix de l'action par verbe et paramètres de route | *« c'est là le secret »* | [01:41] |
| Révision de l'ensemble de la séance | *« essayez de bien revoir ça parce qu'on va continuer la semaine prochaine »* | [02:14] |

### 7. Informations pratiques

- Environnement : ASP.NET Core Web API en .NET 10, contrôleurs et OpenAPI activés [00:06].
- Package NuGet requis dans l'infrastructure uniquement : `Microsoft.Data.SqlClient` [01:04].
- Projet de référence à reprendre : `DemoRepo`, vu deux semaines plus tôt (scripts SQL, `AdoNetProductRepository`, `appsettings` avec `DefaultConnection`) [00:20, 01:00, 01:10].
- Semaine prochaine : suite de la séance, avec l'implémentation de PATCH et la liaison `[FromQuery]` / chemins différents [01:40, 01:53, 02:14].
- Le professeur conseille de revoir l'enregistrement vidéo de la séance [00:38, 00:58].
- Un étudiant a convenu d'un appel Teams avec le professeur, lundi après-midi vers 14 h, au sujet du stage [02:15].

### 8. Lexique

| Terme | Définition courte |
|---|---|
| `ActionResult` / `IActionResult` | Type de retour d'une action, qui permet de renvoyer `Ok`, `NotFound`, `BadRequest`, `CreatedAtAction`, etc. |
| ADO.NET | Technologie .NET bas niveau d'accès aux bases de données, utilisée dans l'infrastructure. |
| `AddProblemDetails` | Enregistrement qui formate les erreurs HTTP selon un standard RFC. |
| `AddScoped` | Durée de vie : une instance par requête HTTP. |
| `AddSingleton` | Durée de vie : une instance unique pour toute l'application. |
| `AddTransient` | Durée de vie : une nouvelle instance à chaque injection. |
| Application (couche) | Couche des use cases, interfaces, DTO et mapping. Elle référence le domaine. |
| `async` / `await` | Mots-clés de la programmation asynchrone : `await` attend le résultat sans bloquer le thread. |
| `CancellationToken` | Jeton propagé entre couches pour annuler une opération asynchrone. |
| Class Library | Type de projet non exécutable, imposé pour le domaine, l'application et l'infrastructure. |
| Classe abstraite | Classe non instanciable (`abstract`), qui doit être dérivée (ex. `BaseRepo`, `DomainException`). |
| Clean Architecture | Découpage en couches concentriques (domaine, application, infrastructure, présentation) autour d'un domaine indépendant. |
| Connection string | Chaîne de connexion à la base, lue depuis `appsettings.json`. |
| Contrôleur | Classe point d'entrée de l'API, dérivée de `ControllerBase` et marquée `[ApiController]`. |
| `CreatedAtAction` | Réponse de création qui référence l'action permettant de relire la ressource. |
| Dapper | Bibliothèque d'accès aux données, citée comme alternative à ADO.NET. |
| Domaine (couche) | Cœur métier : entités, value objects, règles, énumérations, exceptions. Il ne dépend de rien. |
| `DomainException` | Exception abstraite de base pour toutes les erreurs métier du domaine. |
| DTO | *Data Transfer Object* : objet de transport des données entre couches, en entrée et en sortie. |
| Embedded resource | Fichier (ici un script SQL) incorporé à l'assembly et chargé à l'exécution. |
| `[FromQuery]` | Lie un paramètre à la query string (`?id=9`). |
| `[FromRoute]` | Lie un paramètre à un segment du chemin (`/product/9`). |
| HTTP DELETE | Verbe de suppression d'une ressource. |
| HTTP GET | Verbe de lecture d'une ressource ou d'une liste. |
| HTTP PATCH | Verbe de modification partielle : seuls les champs changés sont envoyés. |
| HTTP POST | Verbe de création d'une ressource. |
| HTTP PUT | Verbe de remplacement complet d'une ressource. |
| Infrastructure (couche) | Implémentations techniques vers l'extérieur (base de données, fichiers, SMTP). Elle référence l'application. |
| Injection de dépendances | Fourniture des dépendances par le conteneur via le constructeur, au lieu de `new`. |
| Inversion de dépendance | Principe selon lequel la couche technique dépend de l'interface définie par la couche métier, et non l'inverse. |
| `IOptions<T>` | Interface d'injection d'une classe d'options typée, dont on lit la valeur via `.Value`. |
| Pattern Options | Liaison d'une section de configuration à une classe typée, validable par attributs. |
| Présentation (couche) | Couche la plus externe, liée au web et à HTTP : l'API. |
| `record` | Type C# concis, utilisé ici pour définir les DTO. |
| Repository | Abstraction de l'accès aux données (`IProductRepository`), implémentée dans l'infrastructure. |
| Use case | Scénario applicatif implémenté dans la couche application. |
| Value object | Objet du domaine défini par ses valeurs (ex. une adresse). |

### 9. Auto-évaluation

1. **Q :** Quelles sont les quatre couches de la Clean Architecture, du centre vers l'extérieur ?
   <details><summary>Réponse</summary>Domaine, application, infrastructure, présentation (l'API).</details>

2. **Q :** De quel type doivent être les projets domaine, application et infrastructure, et pourquoi ?
   <details><summary>Réponse</summary>Ce sont des *Class Library*. Seule l'API est exécutable : sinon, « ça ne fonctionnera pas ».</details>

3. **Q :** Citez quatre types d'éléments qui appartiennent au domaine.
   <details><summary>Réponse</summary>Les entités (objets métier), les value objects (ex. adresse), les règles et énumérations métier (ex. statut de commande), et les exceptions métier.</details>

4. **Q :** Quelle question faut-il se poser pour savoir dans quelle couche placer un élément ?
   <details><summary>Réponse</summary>« Si je change de technologie, qu'est-ce qui change ? » Si rien ne change, c'est le domaine ; si cela organise le travail, l'application ; si cela dépend du stockage, des fichiers ou de la messagerie, l'infrastructure ; si cela dépend de HTTP ou du web, la présentation.</details>

5. **Q :** Pourquoi est-ce l'infrastructure qui référence l'application et pas l'inverse ?
   <details><summary>Réponse</summary>Par inversion de dépendance : l'application définit les interfaces et l'infrastructure les implémente. Ainsi, changer de technologie (ex. passer d'ADO.NET à Dapper) n'oblige pas à modifier l'application.</details>

6. **Q :** Distinguez `AddSingleton`, `AddScoped` et `AddTransient`.
   <details><summary>Réponse</summary>Singleton : une instance globale pour toute la vie de l'application. Scoped : une instance par requête HTTP, l'option la plus courante. Transient : une nouvelle instance à chaque injection, la plus coûteuse.</details>

7. **Q :** Que se passe-t-il si l'on omet `await` devant un appel asynchrone, et à quoi sert le `CancellationToken` ?
   <details><summary>Réponse</summary>Sans `await`, l'exécution passe à la ligne suivante avant la réponse. Le `CancellationToken`, passé en dernier paramètre et propagé du contrôleur au repository, permet d'annuler l'opération.</details>

8. **Q :** Quelle est la différence entre PUT et PATCH, et quel DTO le cours associe-t-il au PUT ?
   <details><summary>Réponse</summary>PUT remplace l'objet entier, PATCH ne modifie que les propriétés changées. Le PUT utilise `UpdateProductDto` (Id, Name, Price).</details>

9. **Q :** Pourquoi un contrôleur ne peut-il pas contenir deux `[HttpGet]` sans paramètre, et comment le routeur distingue-t-il `GetAll` de `GetById` ?
   <details><summary>Réponse</summary>Avec deux GET sans paramètre, le routeur ne saurait pas lequel appeler. `GetById` porte un paramètre de route `{id}` : `api/product` va vers `GetAll`, `api/product/9` vers `GetById`.</details>

10. **Q :** Comment garantir qu'un `Product` au nom vide ne puisse jamais exister, sans dupliquer la validation entre le constructeur de création et celui de modification ?
    <details><summary>Réponse</summary>On retire le setter public au profit d'un champ privé et on valide le nom dans le constructeur `Product(name, price)`. En cas d'erreur, on lève `ProductNameRequiredException`, dérivée de la classe abstraite `DomainException`. Le constructeur `Product(id, name, price)` chaîne avec `: this(name, price)` et réutilise ainsi la même validation.</details>

### 10. Zones d'ombre

- Le professeur pose que l'API « ne va jamais accéder directement à l'infrastructure » [00:26], puis lui fait référencer l'infrastructure pour l'enregistrement dans `Program.cs` [00:50]. Cette référence est-elle une exception admise pour la configuration de l'injection, et faut-il l'isoler (ex. dans une méthode d'extension) ?
- Quel est le numéro exact de la RFC appliquée par `AddProblemDetails` ⚠️ (transcrit : "RFC je ne sais plus combien… 57 je pense") : RFC 7807 ou sa remplaçante ?
- Le type de retour des actions a été transcrit « migration result » ⚠️ [00:32]. S'agit-il de `IActionResult` ou de `ActionResult<T>`, et lequel faut-il privilégier ?
- Le `CommandTimeout` a été dit « mis à 60 secondes » dans `appsettings.json` [01:18–01:19], mais le débogage affiche 30 [01:21]. Quelle valeur est réellement lue, et pourquoi la valeur par défaut l'emporterait-elle ?
- Quelle est la syntaxe exacte d'enregistrement des options dans `Program.cs` ⚠️ (passage transcrit : "builder services database d'hommes jeunes… une autre manière d'écrire") [01:19–01:20] ? `Configure<T>` ou `AddOptions<T>().Bind(...)`, avec ou sans `ValidateDataAnnotations` ?
- Quel package ou quelle directive `using` a été ajouté pour `IOptions` ⚠️ (transcrit : "il faut que j'ai un peu moins que ça puis qu'action… les dernières version") [01:15] ?
- Passage [01:06–01:07] largement inaudible ("un baiser hippo l'auto implémentation", "le fichier notre femme") : [passage inaudible]. Comment `BaseRepo` charge-t-il exactement les scripts SQL depuis l'assembly ?
- Démonstration `[FromQuery]` inaboutie [01:37–01:40]. Quelle signature d'action et quelle route permettent d'appeler `api/product?id=9`, sans conflit avec `[HttpGet("{id}")]` ? Le terme « trompeau dit » ⚠️ [01:37] désignait-il `[FromBody]` ou une autre source de liaison ?
- Dans le DELETE et le repository, « from result » ⚠️ [01:48] désigne-t-il `Task.FromResult` ? Quelle réponse HTTP exacte (`NoContent`, `Ok`, `NotFound`) renvoie l'action selon le booléen ?
- L'énumération présente dans `IProductRepository` a été supprimée « pour l'instant » [00:25]. Appartenait-elle au domaine, et doit-elle y être réintégrée ?
- Le professeur s'est interrogé sur l'intérêt de renvoyer une liste d'entités depuis le repository [01:08], puis la phrase s'est perdue. Le repository doit-il renvoyer des entités du domaine ou des DTO ?
- Comment implémenter le PATCH, c'est-à-dire détecter les propriétés modifiées ? Le sujet est annoncé pour la semaine prochaine [01:53].

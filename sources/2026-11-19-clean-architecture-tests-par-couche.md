# SGBD — Architecture d'un Web API en clean architecture, injection de dépendance et tests par couche

## 1. En-tête

| Champ | Valeur |
|---|---|
| Matière | SGBD — Développement d'applications (back-end .NET) |
| Thème de la séance | Architecture moderne client / Web API, clean architecture, injection et inversion de dépendance, tests de chaque couche (mocks, Testcontainers, intégration) |
| Durée | 01:52 (contenu exploitable de [00:09] à [01:52]) |
| Densité du cours | élevée |
| Fiabilité de la transcription | moyenne |

## 2. Résumé exécutif

Le cours part de l'architecture standard des applications actuelles. Plusieurs clients (mobile, web Angular/Vue/React, Windows Forms) appellent un même Web API en HTTP ou HTTPS et reçoivent surtout du JSON. L'API accède ensuite à une ou plusieurs sources de données. Le principe central veut que toute la logique métier se trouve dans l'API, et non dans les clients. Les clients ne gèrent que la logique d'affichage. Le professeur découpe ensuite l'API selon une clean architecture. Le contrôleur est obligatoire et ne fait que transmettre. La couche application (services) porte le métier. La couche infrastructure (repositories) implémente tous les accès externes : base de données, fichiers, SharePoint, Microsoft Graph, etc. Le domaine regroupe les modèles et les exceptions. Le concept jugé le plus important vient ensuite : l'injection de dépendance. On n'écrit plus de `new` : le conteneur fournit les instances, configurées dans `Program.cs` par `AddScoped`. Elle s'appuie sur des interfaces définies dans la couche qui les utilise et implémentées par l'infrastructure : c'est l'inversion de dépendance. Le cas de plusieurs implémentations d'une même interface est résolu par les services à clé. La seconde moitié montre comment tester chaque couche. Le domaine se teste avec xUnit. L'application et le contrôleur se testent avec des mocks qui simulent les retours. L'infrastructure se teste contre une vraie base SQL Server lancée dans un conteneur. La séance annonce enfin les tests d'intégration complets avec `WebApplicationFactory`, puis la suite : Dapper, transactions, gestion globale des erreurs, pattern use case et base Northwind. C'est le socle du projet, dont le back-end devra obligatoirement être en .NET.

## 3. Plan du cours

```
1. Architecture globale des applications modernes [00:09]
   1.1 Clients multiples et appel HTTP(S)/JSON vers l'API [00:09]
   1.2 Logique métier dans l'API vs logique d'affichage [00:13]
   1.3 Technologies back-end : .NET, Spring Boot ; front : Angular, React [00:15]
2. Découpage de l'API : clean architecture [00:17]
   2.1 Contrôleur obligatoire, exposition des routes [00:17]
   2.2 Services (application), repositories (infrastructure), domaine [00:19]
   2.3 Correspondance avec la solution démo (API / Application / Infrastructure / Domain) [00:26]
3. Injection et inversion de dépendance [00:29]
   3.1 Injection par le constructeur, suppression des new [00:30]
   3.2 Interface comme abstraction, placée dans la couche qui l'utilise [00:37]
   3.3 Enregistrement dans Program.cs (AddScoped) [00:43]
   3.4 Réexplication schématique [00:46]
   3.5 Deux implémentations d'une même interface : services à clé [00:52]
4. Tests de chaque couche [01:05]
   4.1 Tests du domaine (xUnit) [01:05]
   4.2 Tests de l'application avec mocks [01:07]
   4.3 Tests du contrôleur, interface IProductServices [01:15]
   4.4 Tests de l'infrastructure avec vraie DB (Testcontainers, fixture) [01:22]
5. Suite du cours et projet [01:33]
   5.1 Récapitulatif, Dapper, transactions, gestion globale des erreurs, use case [01:33]
   5.2 Bases Northwind / AdventureWorks [01:36]
   5.3 Tests API avec WebApplicationFactory et intégration complète [01:39]
   5.4 Synthèse de la stratégie de test, consignes projet, prochain cours [01:44]
```

## 4. Points clés par thème

#### Architecture client / API

- Les applications modernes ne sont plus monolithiques. Plusieurs clients (application mobile, console web Angular, Vue ou React, Windows Forms) appellent un même **Web API** [00:09–00:12].
- Les clients appellent l'API en HTTP, ou en HTTPS pour un échange sécurisé. Le retour se fait la plupart du temps en JSON [00:11].
- L'API se connecte à une ou plusieurs bases de données ou sources externes pour obtenir l'information [00:11].
- Toute la **logique métier** (business logic) est dans l'API. Par exemple, vérifier un numéro de TVA ou l'unicité d'un couple nom-prénom n'est pas le rôle du client : celui-ci envoie les données, l'API les vérifie et renvoie un message [00:13–00:14].
- Le client ne porte que la logique d'affichage, par exemple une recherche dans une liste déroulante (combo). Une règle simple comme « nom de 5 caractères minimum » peut être doublée côté client, mais elle doit obligatoirement être vérifiée côté API [00:14].
- Les back-ends les plus répandus sont .NET et Spring Boot (Java). Côté client web, Angular et React sont à la mode. Blazor (.NET) permet aussi de générer le client [00:13–00:15].
- Au cours, l'API est développée en .NET. Le client est libre : console, Windows Forms, web ou mobile [00:12, 00:24].

> **En une phrase :** Tous les clients appellent une API unique en HTTP(S)/JSON, et c'est cette API, pas le client, qui détient toute la logique métier.

#### Découpage en couches (clean architecture)

- Le **contrôleur** est le seul composant obligatoire, en .NET comme en Spring Boot. Il expose les routes. Il ne fait « que de la tuyauterie », sans aucune logique métier [00:17–00:18, 00:23].
- On peut tout coder dans le contrôleur (requêtes comprises) pour un essai rapide. C'est possible mais déconseillé [00:18].
- Le découpage habituel suit des patterns : contrôleur → **services** (couche application, logique métier) → repositories (couche infrastructure, accès externes) → sources de données [00:19].
- Le repository gère tout appel externe : base de données, serveur de fichiers, CRM, mail, SharePoint, Active Directory, Office 365, logiciel tiers avec son propre API. Chaque source a son protocole : ADO.NET, Dapper ou LINQ pour une DB, Microsoft Graph API pour Office 365 et Active Directory [00:20–00:23].
- Le **domaine** contient les modèles et les exceptions [00:20–00:21].
- Dans la solution démo, il y a des projets séparés : API (contrôleurs), Application (DTO, services, interfaces), Infrastructure (repositories ADO.NET) et Domain [00:27–00:28, 00:35].
- La couche application ne sait pas que l'infrastructure utilise SQL Server. Elle ne connaît que l'interface [00:29].
- On pourrait tout mettre dans un seul projet, avec des répertoires. Des projets séparés rendent les frontières plus nettes [00:36].
- Les microservices sont un découpage supplémentaire de cette architecture. Le pattern use case (une classe par cas d'utilisation, par exemple « ajout produit ») est une autre manière d'organiser la couche application [00:25–00:26].

> **En une phrase :** La clean architecture sépare un contrôleur passif, une couche application métier, une infrastructure chargée des accès externes et un domaine de modèles et d'exceptions, chaque partie pouvant être testée séparément.

#### Injection de dépendance

- C'est présenté comme le concept le plus important, en .NET comme en Spring Boot [00:29].
- On n'instancie plus avec `new`. Le système passe l'instance nécessaire au constructeur de la classe : le but est que le code ne contienne plus de `new` [00:30–00:31].
- Le contrôleur `ProductController` reçoit le service. Le service `ProductServices` reçoit le repository. Le principe est le même dans toutes les couches [00:30–00:31].
- On injecte le plus souvent une interface, parfois la classe elle-même [00:50].
- L'association entre interface et implémentation se configure dans `Program.cs`, dans le projet API, par exemple `builder.Services.AddScoped<IProductRepository, AdoNetProductRepository>()`. Sans ces lignes, l'injection échoue : le système ne sait pas quelle instance créer [00:43–00:45].
- `ProductServices` a d'abord été enregistré sans interface, en tant que classe concrète [00:45].
- Avec deux implémentations enregistrées pour la même interface (`AdoNetProductRepository` et `FakeProductRepository`), le système ne sait plus laquelle choisir [00:55–00:58].
- Pour lever cette ambiguïté, on utilise les **services à clé**. On enregistre avec `AddKeyedScoped` et une clé (« adonet », « fake »), puis on choisit l'instance côté consommateur avec `[FromKeyedServices("…")]` [01:01–01:03].
- Une autre solution, utilisée lors du premier exercice, lit un fichier de configuration (« fake » ou ADO.NET) et choisit l'implémentation dans `Program.cs` [01:04].

> **En une phrase :** L'injection de dépendance remplace les `new` par des instances fournies par le conteneur, configuré dans `Program.cs`, ce qui demande une règle explicite dès qu'une interface a plusieurs implémentations.

#### Interfaces et inversion de dépendance

- Une **interface** est une abstraction. Elle définit les méthodes disponibles (add, delete, update, select…) sans dire comment elles sont implémentées [00:38, 00:47].
- L'application déclare « j'ai besoin de quelque chose qui traite les produits ». Elle ignore si derrière il y a une DB, un CRM, SharePoint, Office 365 ou une liste codée en dur [00:38].
- Règle : l'interface appartient à la couche qui l'utilise, pas à celle qui l'implémente. `IProductRepository` est donc dans Application, alors que son implémentation est dans Infrastructure [00:40–00:41].
- `AdoNetProductRepository` implémente `IProductRepository` et doit donc implémenter toutes les méthodes de l'interface [00:42].
- Le projet Infrastructure référence le projet Application, pour connaître l'interface à implémenter. C'est l'**inversion de dépendance** [00:42, 00:49].
- L'injection fournit une instance de l'interface, mais construite avec la bonne implémentation. Le choix se fait au niveau supérieur, dans l'API [00:43, 00:51–00:52].
- Une interface sur le service (`IProductServices`) rend le contrôleur plus facile à tester, parce qu'on peut la mocker. L'outil l'a créée dans le projet Application [01:18–01:20].

> **En une phrase :** L'interface, définie dans la couche qui l'utilise et implémentée par l'infrastructure qui la référence, découple le métier de la technique d'accès aux données.

#### Tests de chaque couche

- Chaque projet (API, Application, Domain, Infrastructure) a son propre projet de test. Tous les tests peuvent être lancés automatiquement, par exemple après un envoi sur GitHub [00:32, 01:05].
- Domaine : un projet xUnit vérifie les règles de l'entité `Product`, par exemple un nom ni nul ni vide. On utilise `[Theory]` avec `[InlineData]` et on vérifie qu'une exception est bien levée (throw) pour les valeurs invalides [01:05–01:07].
- Application : on ne veut pas toucher au vrai repository ni à une vraie DB. On **mocke** `IProductRepository` et on lui indique (setup) ce qu'il doit retourner : une liste de deux produits, une liste vide, `null` pour l'id 42, une exception de doublon [01:08–01:13].
- Avec un mock, on peut aussi vérifier qu'une méthode a été appelée une seule fois [01:13].
- Contrôleur : il reçoit le service. Tant que `ProductServices` était une classe sans interface, il fallait faire un `new ProductServices` avec un repository mocké, une « double injection ». Avec `IProductServices`, on mocke directement le service [01:16–01:21].
- Infrastructure : on teste contre une vraie base SQL Server lancée dans un conteneur (Testcontainers). Une fixture démarre le conteneur, fournit la connection string et le détruit à la fin [01:23].
- Les classes marquées de la collection SQL Server partagent la même instance de SQL Server, mais chaque test crée sa propre DB (DB, table, procédure stockée) via `TestDatabase.CreateDatabaseAsync` [01:23–01:24].
- xUnit recrée la classe de test pour chaque test. Avec `IAsyncLifetime`, l'initialisation crée donc la base et le repository avant chaque test, ce qui a été vérifié avec des points d'arrêt en debug [01:25–01:28].

> **En une phrase :** Le domaine se teste seul, l'application et le contrôleur avec des mocks, et l'infrastructure contre une vraie base dans un conteneur, ce qui permet de tester chaque couche isolément.

#### Tests d'API, intégration et suite du cours

- Les tests de contrôleur instancient le contrôleur comme une classe. Ils ne font pas de vrai appel web [01:40].
- `WebApplicationFactory` démarre tout le serveur. On peut ainsi envoyer de vraies requêtes HTTP (par exemple `PostAsJsonAsync`) et vérifier le JSON reçu [01:40–01:41].
- Dans la démo, `WebApplicationFactory` appelle le vrai contrôleur et le vrai service, mais un repository mocké, pour éviter d'instancier une base [01:41–01:42].
- L'**intégration complète** prévue pour la suite remplace le mock par une vraie base contenant 2 ou 3 enregistrements, pour parcourir toute la chaîne API → contrôleur → service → repo → DB [01:42–01:43, 01:50].
- La stratégie de test résumée : infrastructure avec vraie DB, domaine et application avec mocks. Pour l'API, il y a deux volets : tests du contrôleur avec mocks, et `ProductApiIntegrationTest` pour la chaîne complète [01:49–01:50].
- Certains protocoles, comme Microsoft Graph sur Office 365, sont difficiles à simuler. On cherche à rester aussi proche du réel que possible [01:49].
- La suite du cours : abandon d'ADO.NET (vu en théorie, pas utilisé en production) au profit de Dapper, transactions, gestion globale des erreurs, pattern use case, puis une base plus riche (Northwind, voire AdventureWorks) [01:34–01:39].

> **En une phrase :** Après les tests unitaires par couche viennent les tests HTTP avec `WebApplicationFactory`, puis l'intégration complète sur une vraie base, avant de passer à Dapper, aux transactions et à une base réelle comme Northwind.

## 5. Fiches de révision

---

### 📌 FICHE 1 — Architecture client / Web API
`Thème : Architecture globale` · `Difficulté : ●○○` · `[00:09]`

**Définition**
> Dans une architecture moderne, plusieurs applications clientes appellent un Web API commun en HTTP(S) et reçoivent le plus souvent du JSON. L'API porte toute la logique métier et accède aux sources de données.

**À retenir**
- Il y a plusieurs clients (mobile, web Angular/Vue/React, Windows Forms) pour une seule API.
- La logique métier est dans l'API ; le client n'a que la logique d'affichage.
- Une validation peut être doublée côté client, mais elle doit toujours exister dans l'API.
- Les back-ends courants sont .NET et Spring Boot.

**Formule / schéma**
$$ \text{Clients (mobile, web, WinForms)} \xrightarrow{\text{HTTP(S)}} \text{Web API} \xrightarrow{} \text{DB}_1, \text{DB}_2, \dots \qquad \text{Retour : JSON} $$

**Exemple donné en cours**
Vérifier un numéro de TVA, ou l'unicité du nom et du prénom, n'est pas le rôle de l'application web. Elle envoie les données à l'API, qui vérifie et renvoie un message. Une recherche dans une combo relève en revanche du client [00:14].

**Piège fréquent** ⚡
Mettre la règle métier uniquement dans le client. Une longueur minimale du nom peut être contrôlée à l'affichage, mais elle doit obligatoirement être vérifiée dans l'API.

**Lien avec le reste du cours**
C'est le cadre du projet : un Web API complet en .NET et un client au choix. Tout le découpage interne de l'API (fiche 2) découle de cette architecture.

---

### 📌 FICHE 2 — Clean architecture d'un Web API
`Thème : Découpage en couches` · `Difficulté : ●●○` · `[00:17 – 00:28]`

**Définition**
> La clean architecture découpe l'API en couches indépendantes. Le contrôleur expose les routes, l'application (services) porte le métier, l'infrastructure (repositories) implémente les accès externes, et le domaine contient les modèles et les exceptions.

**À retenir**
- Le contrôleur est obligatoire : il expose la route et ne fait aucune logique métier.
- Le service, dans la couche application, contient le métier et appelle le repository.
- Le repository, dans la couche infrastructure, gère tout accès externe (DB, fichiers, CRM, mail, SharePoint, Graph API) avec le protocole adapté.
- Le domaine regroupe les modèles et les exceptions.
- Chaque couche peut être testée de manière indépendante.

**Formule / schéma**
$$ \text{Controller (API)} \rightarrow \text{Service (Application)} \rightarrow \text{Repository (Infrastructure)} \rightarrow \text{DB / fichiers / CRM / Office 365} $$
*Le domaine (modèles, exceptions) est transversal. La solution démo comprend les projets API, Application, Domain et Infrastructure, chacun avec son projet de test.*

**Exemple donné en cours**
Dans la démo, `ProductController` appelle `productService.GetAllProductsAsync()`. Avec « Go to implementation », on arrive dans le projet Application (DTO, services), qui appelle le repository ADO.NET du projet Infrastructure [00:26–00:28].

**Piège fréquent** ⚡
Tout coder dans le contrôleur : c'est possible pour un essai rapide, mais déconseillé. Autre confusion signalée pendant le cours : le projet « API » ne se réduit pas au contrôleur. C'est l'enveloppe, la porte d'entrée, qui contient les contrôleurs et la configuration (`Program.cs`) [00:33].

**Lien avec le reste du cours**
Ce découpage rend nécessaires l'injection de dépendance (fiche 3) et les interfaces (fiche 4). Il permet les tests par couche (fiches 6 à 8). Les microservices et le pattern use case en sont des variantes.

---

### 📌 FICHE 3 — Injection de dépendance
`Thème : Injection de dépendance` · `Difficulté : ●●○` · `[00:29 – 00:45]`

**Définition**
> L'injection de dépendance consiste à recevoir par le constructeur les instances dont une classe a besoin, au lieu de les créer avec `new`. Le conteneur de services les fournit selon les associations déclarées au démarrage de l'API.

**À retenir**
- Le but est que le code ne contienne plus de `new`.
- Le contrôleur reçoit le service, et le service reçoit le repository.
- On injecte le plus souvent une interface, parfois la classe concrète.
- L'association interface → implémentation se déclare dans `Program.cs` du projet API.
- Sans cet enregistrement, l'injection ne fonctionne pas.

**Formule / schéma**
```csharp
builder.Services.AddScoped<IProductRepository, AdoNetProductRepository>();
builder.Services.AddScoped<ProductServices>();
```
*`AddScoped` : une instance est créée pour chaque requête vers le contrôleur.*

**Exemple donné en cours**
`ProductController` reçoit `ProductServices` dans son constructeur. `ProductServices` reçoit `IProductRepository`. Dans `Program.cs`, deux lignes indiquent que chaque utilisation de `IProductRepository` correspond à une instance de `AdoNetProductRepository` [00:30–00:45].

**Piège fréquent** ⚡
Oublier l'enregistrement dans `Program.cs`. Le système ne devine pas l'implémentation : « ce n'est pas Jésus qui crée des instances ».

**Lien avec le reste du cours**
C'est ce qui rend possible le remplacement d'une implémentation par un mock dans les tests (fiche 6). Le choix entre plusieurs implémentations fait l'objet de la fiche 5.

---

### 📌 FICHE 4 — Interface et inversion de dépendance
`Thème : Interfaces` · `Difficulté : ●●●` · `[00:37 – 00:52]`

**Définition**
> Une interface est une abstraction qui définit les méthodes disponibles sans leur implémentation. Elle appartient à la couche qui l'utilise. La couche qui l'implémente doit donc référencer la couche utilisatrice : c'est l'inversion de dépendance.

**À retenir**
- L'application ne connaît que l'interface (`IProductRepository`) et ignore la technique d'accès (SQL Server, CRM, liste en dur…).
- L'interface est définie dans Application, la couche qui l'utilise. L'implémentation est dans Infrastructure.
- Le projet Infrastructure référence le projet Application pour connaître l'interface.
- Une classe qui implémente l'interface doit en implémenter toutes les méthodes.
- C'est l'API, la couche supérieure, qui décide quelle implémentation est injectée.

**Formule / schéma**
$$ \text{Application : utilise } \texttt{IProductRepository} \;\longleftarrow\; \text{Infrastructure : } \texttt{AdoNetProductRepository : IProductRepository} \;(\text{référence Application}) $$
*Schéma du tableau [00:46–00:52] : l'application « utilise un accès aux produits » à travers l'interface (add, delete, update, select). L'infrastructure est l'implémentation de cette interface et référence l'application. L'API indique que l'implémentation de l'interface est X dans l'infrastructure.*

**Exemple donné en cours**
`ProductServices` utilise `IProductRepository` sans savoir ce qu'il y a derrière. Dans Infrastructure, `AdoNetProductRepository` déclare implémenter `IProductRepository`. Dans les dépendances du projet Infrastructure, on ajoute une référence au projet Application [00:39–00:42].

**Piège fréquent** ⚡
Placer l'interface dans la couche qui l'implémente (Infrastructure), ou croire que l'Application dépend de l'Infrastructure. C'est l'inverse : l'interface est là où on l'utilise, et la dépendance de projet va d'Infrastructure vers Application.

**Lien avec le reste du cours**
C'est indispensable pour mocker (fiche 6). Le même raisonnement a conduit à créer `IProductServices` pour tester le contrôleur.

---

### 📌 FICHE 5 — Plusieurs implémentations d'une interface : services à clé
`Thème : Injection de dépendance` · `Difficulté : ●●●` · `[00:52 – 01:04]`

**Définition**
> Quand plusieurs classes implémentent la même interface, le conteneur ne peut pas choisir seul. On enregistre chaque implémentation avec une clé (`AddKeyedScoped`), puis le consommateur précise la clé voulue (`[FromKeyedServices]`).

**À retenir**
- Deux enregistrements pour `IProductRepository` rendent le choix ambigu.
- `AddKeyedScoped` associe une clé à chaque implémentation.
- Le constructeur du consommateur indique la clé avec `[FromKeyedServices("…")]`.
- Inconvénient : la clé est codée en dur. Une alternative est de lire un fichier de configuration.

**Formule / schéma**
```csharp
builder.Services.AddKeyedScoped<IProductRepository, AdoNetProductRepository>("adonet");
builder.Services.AddKeyedScoped<IProductRepository, FakeProductRepository>("fake");

public ProductServices([FromKeyedServices("adonet")] IProductRepository repo) { … }
```

**Exemple donné en cours**
Une classe `FakeProductRepository : IProductRepository` est créée dans Infrastructure, avec ses méthodes générées par « Implement interface », qui lèvent `NotImplementedException`. Si on remplace l'enregistrement par la version fake, tous les appels plantent. Si on enregistre les deux, Morgan identifie le problème : « l'application ne saura pas quel chemin prendre » [00:53–00:56]. Le professeur règle ce cas avec des clés, mais la démo ne compile pas complètement, probablement à cause d'un `using` manquant [01:01–01:02].

**Piège fréquent** ⚡
Croire que le dernier enregistrement « gagne » sans conséquence, ou que le système trouve tout seul la bonne instance. Sans clé ni règle de configuration, il faut lui donner un moyen de la retrouver.

**Lien avec le reste du cours**
Cela rejoint le premier exercice, où un fichier de configuration (« fake » ou ADO.NET) déterminait l'implémentation dans `Program.cs`.

---

### 📌 FICHE 6 — Mock (simulation d'une dépendance)
`Thème : Tests` · `Difficulté : ●●○` · `[01:07 – 01:21]`

**Définition**
> Mocker, c'est simuler le comportement d'une dépendance en lui indiquant à l'avance ce qu'elle doit retourner. La couche testée appelle réellement ses méthodes, mais sans passer par l'implémentation réelle (repository, base de données).

**À retenir**
- On l'utilise pour tester l'application et le contrôleur sans vraie DB.
- Le setup définit le retour simulé : liste de deux produits, liste vide, `null`, exception.
- On peut vérifier qu'une méthode a été appelée exactement une fois.
- Cela ne fonctionne que si la dépendance est injectée, et plus simplement si elle est une interface.
- Une classe concrète sans interface (`ProductServices`) est difficile à mocker : il faut alors l'instancier avec un repository mocké.

**Formule / schéma**
```csharp
var repoMock = new Mock<IProductRepository>();
repoMock.Setup(r => r.GetAllProductsAsync()).ReturnsAsync(listeDeDeuxProduits);
var service = new ProductServices(repoMock.Object);
var result = await service.GetAllProductsAsync();
// Assert sur result ; repoMock.Verify(..., Times.Once)
```

**Exemple donné en cours**
Pour tester `GetAllProductsAsync` du service, on simule le retour du repository avec deux produits. Pour la liste vide, on simule une liste vide, au lieu de créer une base avec une table sans enregistrement. `GetProductByIdAsync(42)` est simulé pour retourner `null`, et on vérifie que le service retourne bien `null`. Pour un doublon, on simule l'exception de conflit et on vérifie qu'elle est bien gérée [01:09–01:13]. Résumé formulé par un étudiant et validé : « on appelle la vraie fonction, on crée un résultat qu'on attend et on compare » [01:15].

**Piège fréquent** ⚡
Oublier de définir le retour du mock. Autre piège : vouloir mocker une classe concrète injectée sans interface. D'où l'ajout de `IProductServices` pour le contrôleur [01:17–01:21].

**Lien avec le reste du cours**
Les mocks servent aux tests application et contrôleur, et au test `WebApplicationFactory` de la démo. L'infrastructure, elle, se teste avec une vraie DB (fiche 7).

---

### 📌 FICHE 7 — Test de l'infrastructure avec une vraie base (Testcontainers)
`Thème : Tests` · `Difficulté : ●●●` · `[01:22 – 01:32]`

**Définition**
> Les repositories se testent contre une vraie instance SQL Server lancée dans un conteneur. Une fixture partagée gère le cycle de vie du conteneur, et chaque test crée sa propre base de données.

**À retenir**
- La fixture démarre le conteneur, fournit la connection string et le détruit à la fin.
- Toutes les classes de la collection SQL Server partagent la même instance de SQL Server, mais avec des DB séparées.
- `TestDatabase` crée la DB, la table et la procédure stockée.
- xUnit recrée la classe de test pour chaque test. `IAsyncLifetime` (`InitializeAsync`) crée donc la base et le repository avant chaque test.
- La création du repository relève de la classe de test, pas de la création de la base : le professeur l'y a déplacée.

**Formule / schéma**
$$ \text{Fixture (conteneur SQL Server)} \rightarrow \text{[Collection SQL Server]} \rightarrow \text{par test : } \texttt{CreateDatabaseAsync} + \texttt{CreateRepository} \rightarrow \text{test} $$

**Exemple donné en cours**
Le professeur place des points d'arrêt dans le constructeur et dans `InitializeAsync`, puis lance le test `AddProduct` d'Infrastructure en debug depuis le Test Explorer. Le conteneur démarre, l'exécution s'arrête dans le constructeur, puis à la création de la base et du repository. En lançant tous les tests, l'arrêt se répète à chaque test, ce qui prouve que la classe est réinstanciée à chaque fois [01:26–01:28].

**Piège fréquent** ⚡
Croire qu'une instance de classe de test sert à tous les tests, ou que chaque test lance son propre SQL Server. En réalité, il y a un SQL Server partagé par la collection et une base distincte par test.

**Lien avec le reste du cours**
C'est le prolongement de la séance précédente (fixture, conteneur). Cela prépare l'intégration complète (fiche 8) et le passage à Dapper.

---

### 📌 FICHE 8 — Tests d'API avec WebApplicationFactory et intégration complète
`Thème : Tests` · `Difficulté : ●●●` · `[01:39 – 01:50]`

**Définition**
> `WebApplicationFactory` démarre l'API complète en mémoire pour lui envoyer de vraies requêtes HTTP et vérifier le JSON reçu. Le test d'intégration complète parcourt toute la chaîne jusqu'à une vraie base de données.

**À retenir**
- Un test de contrôleur instancie la classe, sans appel web. Un test `WebApplicationFactory` fait un véritable appel HTTP.
- Dans la démo, le contrôleur et le service sont réels et le repository est mocké.
- L'intégration complète remplace ce mock par une vraie DB contenant 2 ou 3 enregistrements, sans millions de lignes.
- Stratégie globale : infrastructure avec vraie DB, domaine et application avec mocks, API avec contrôleur mocké et test d'intégration.

**Formule / schéma**
$$ \text{Requête HTTP (JSON)} \rightarrow \text{API} \rightarrow \text{Contrôleur} \rightarrow \text{Service} \rightarrow \text{Repository} \rightarrow \text{DB} \rightarrow \text{Réponse JSON vérifiée} $$

**Exemple donné en cours**
Le test API de la démo envoie des appels (`PostAsJsonAsync`, etc.) à travers `WebApplicationFactory`. Le service reçoit un repository mocké pour éviter d'instancier une base. Il est prévu de le renommer `ProductApiIntegrationTest` et de le compléter avec une vraie base, par exemple pour un `GetAll` [01:40–01:43, 01:50].

**Piège fréquent** ⚡
Confondre test de contrôleur et test d'API : le premier ne passe pas par HTTP. Autre point signalé : certains protocoles (Graph API sur Office 365) ne se simulent pas toujours facilement.

**Lien avec le reste du cours**
L'intégration complète et la gestion globale des erreurs sont au programme de samedi. Elles seront ensuite appliquées sur Northwind avec Dapper.

## 6. Signaux examen 🎯

| Élément | Signal donné | Horodatage |
|---|---|---|
| Logique métier dans l'API, logique d'affichage dans le client | *« ça, c'est vraiment important. C'est cette découpe du business »* | [00:14] |
| Injection de dépendance | *« c'est le concept le plus important là-dedans »* | [00:29] |
| Injection dans toutes les couches et tests par couche | *« Ça, c'est vraiment la partie la plus importante »* | [00:32] |
| Big picture de l'architecture (API, couches) | *« si vous n'avez pas compris cette big picture, ça va vous poser des problèmes »* | [00:35] |
| Interface comme abstraction de l'implémentation | *« c'est vraiment big tuyau, si vous n'avez pas compris ça c'est la cata »* | [00:39] |
| L'interface appartient à la couche qui l'utilise (inversion de dépendance) | *« on dit toujours que l'interface appartient à la couche qui l'utilise »* (règle répétée) | [00:40] |
| Enregistrement dans `Program.cs` | *« ces deux lignes là […] c'est lui qui tient tout »* | [00:44–00:45] |
| Application utilise l'interface, infrastructure la référence | *« ça c'est vraiment la base »* | [00:48] |
| Tester toutes les couches | *« Et là, c'est très important, on va tester toutes les couches »* | [01:05] |
| Mocks dans les tests d'application | *« c'est un concept que vous devez vraiment comprendre »* | [01:07] |
| Collection SQL Server : même instance de serveur, DB séparées | *« et c'est important, c'est que toutes les classes marquées collection SQL Server utilisent la même instance »* | [01:23] |
| Stratégie de test : infrastructure avec vraie DB, domaine et application avec mocks | *« ce qui était important ici »* (répété) | [01:48–01:49] |

## 7. Informations pratiques

- Prochain cours : samedi, uniquement sur Teams, à 10 h (choix entre 10 h et 10 h 30, 10 h retenu). L'invitation sera envoyée [01:51–01:52].
- Programme de samedi : intégration complète, gestion globale des erreurs (Global Error), pattern use case. Les transactions viendront peut-être plus tard. Le passage à Dapper est annoncé [01:34–01:35, 01:42–01:45].
- Après samedi : un exemple complet à implémenter pour le jeudi suivant [01:45].
- Le code de la démo est sur GitHub, branche main : à relire, avec les questions à poser samedi [01:46–01:47].
- Le guide sera complété avec les notions vues rapidement [01:35].
- Projet : développer, d'après un cahier des charges, un Web API complet et un client (Windows Forms, web ou mobile) [00:24]. Le back-end est obligatoirement en .NET cette année. Le front-end peut être en Angular si un projet Angular existe déjà dans le cours de développement web [01:47–01:48].
- Bases de données annoncées pour la suite : Northwind, éventuellement AdventureWorks [01:36–01:38].

## 8. Lexique

| Terme | Définition courte |
|---|---|
| ADO.NET | Bibliothèque .NET d'accès aux bases de données utilisée jusqu'ici. Vue en théorie, elle sera remplacée par Dapper. |
| AddKeyedScoped | Enregistrement d'un service scoped associé à une clé, pour distinguer plusieurs implémentations d'une même interface. |
| AddScoped | Enregistrement d'un service dans le conteneur, avec une instance par requête. |
| API (projet) | Couche d'entrée de l'application, qui contient les contrôleurs et la configuration (`Program.cs`). |
| Application (couche) | Couche qui contient la logique métier : services, DTO, interfaces utilisées. |
| Clean architecture | Découpage de l'application en couches indépendantes et testables séparément. |
| Contrôleur | Composant obligatoire qui expose les routes de l'API et transmet les appels au service, sans logique métier. |
| Dapper | Micro-ORM .NET d'accès aux bases de données, qui sera utilisé dans la suite du cours. |
| Domaine | Couche des modèles (entités) et des exceptions métier. |
| DTO | Objet de transfert de données entre couches. |
| FromKeyedServices | Attribut qui indique, dans un constructeur, la clé du service à injecter. |
| IAsyncLifetime | Interface xUnit qui permet une initialisation et une libération asynchrones autour de chaque test. |
| Infrastructure (couche) | Couche qui implémente les accès externes (repositories). |
| Injection de dépendance | Fourniture par le système, via le constructeur, des instances dont une classe a besoin, sans `new`. |
| Interface | Abstraction qui définit les méthodes disponibles sans leur implémentation. |
| Inversion de dépendance | Principe selon lequel l'interface est définie dans la couche qui l'utilise, la couche qui l'implémente la référençant. |
| JSON | Format de données renvoyé le plus souvent par l'API. |
| Logique d'affichage | Traitements propres à l'interface utilisateur (filtrage d'une combo, contrôle de saisie de confort). |
| Logique métier (business logic) | Règles fonctionnelles de l'application (validation, unicité…), toujours dans l'API. |
| Microsoft Graph API | API d'accès aux services Office 365 et Active Directory. |
| Microservices | Découpage supplémentaire de l'architecture en services séparés. |
| Mock | Simulation d'une dépendance dont on définit à l'avance les retours. |
| Pattern | Règle d'implémentation reconnue pour organiser le code. |
| Pattern use case | Organisation de la couche application avec une classe par cas d'utilisation. |
| Repository | Classe qui implémente l'accès à une source externe (DB, fichiers, CRM…). |
| Service | Classe de la couche application qui porte la logique métier et appelle les repositories. |
| Testcontainers / fixture | Mécanisme de test qui démarre un conteneur (SQL Server) partagé, fournit sa connection string et le détruit à la fin. |
| Transaction | Ensemble d'opérations qui réussissent toutes ou échouent toutes. |
| WebApplicationFactory | Outil de test qui démarre l'API complète en mémoire pour lui envoyer de vraies requêtes HTTP. |
| xUnit | Framework de tests unitaires .NET (`[Fact]`, `[Theory]`, `[InlineData]`). |

## 9. Auto-évaluation

1. **Q :** Par quel protocole les clients appellent-ils l'API, et sous quel format reçoivent-ils généralement la réponse ?
   <details><summary>Réponse</summary>En HTTP, ou HTTPS pour un échange sécurisé. La réponse est le plus souvent en JSON.</details>

2. **Q :** Où doit être vérifiée l'unicité du couple nom-prénom d'un utilisateur, et pourquoi ?
   <details><summary>Réponse</summary>Dans l'API, parce que c'est de la logique métier. Le client envoie les données et l'API vérifie, puis renvoie un message. Le client ne gère que la logique d'affichage.</details>

3. **Q :** Quel est le seul composant obligatoire d'un Web API, et quel est son rôle ?
   <details><summary>Réponse</summary>Le contrôleur. Il expose les routes et transmet les appels au service, sans aucune logique métier.</details>

4. **Q :** Citez les quatre couches de la clean architecture vue en cours et leur contenu.
   <details><summary>Réponse</summary>API : contrôleurs et configuration. Application : services, DTO, interfaces, métier. Infrastructure : repositories et accès externes (DB, fichiers, Graph API…). Domaine : modèles et exceptions.</details>

5. **Q :** Qu'est-ce que l'injection de dépendance, et où configure-t-on l'implémentation injectée ?
   <details><summary>Réponse</summary>C'est la réception par le constructeur d'instances fournies par le système, au lieu de `new`. La configuration se fait dans `Program.cs` du projet API, par exemple `AddScoped<IProductRepository, AdoNetProductRepository>()`.</details>

6. **Q :** Dans quel projet se trouve `IProductRepository`, et pourquoi ?
   <details><summary>Réponse</summary>Dans Application. L'interface appartient à la couche qui l'utilise (le service), pas à celle qui l'implémente (Infrastructure).</details>

7. **Q :** Pourquoi le projet Infrastructure référence-t-il le projet Application, et comment s'appelle ce principe ?
   <details><summary>Réponse</summary>Pour connaître l'interface qu'il doit implémenter. C'est l'inversion de dépendance.</details>

8. **Q :** Que se passe-t-il si l'on enregistre `AdoNetProductRepository` et `FakeProductRepository` pour la même interface, et comment résoudre le problème ?
   <details><summary>Réponse</summary>Le système ne sait pas quelle implémentation injecter. Une solution consiste à enregistrer chaque implémentation avec une clé (`AddKeyedScoped`) et à choisir côté consommateur avec `[FromKeyedServices("…")]`. Une autre consiste à choisir dans `Program.cs` selon un fichier de configuration.</details>

9. **Q :** Comment teste-t-on le service `GetProductByIdAsync` pour un produit inexistant sans base de données ?
   <details><summary>Réponse</summary>On mocke `IProductRepository` et on configure le setup pour que l'appel avec l'id 42 retourne `null`. On appelle ensuite le service et on vérifie qu'il retourne `null`. On peut aussi vérifier que le repository a été appelé une seule fois.</details>

10. **Q :** Décrivez la stratégie de test complète par couche, en distinguant mocks, vraie DB et intégration.
    <details><summary>Réponse</summary>Domaine : tests xUnit des règles de l'entité, avec `[Theory]` et `[InlineData]` et des exceptions attendues. Application : mocks des repositories. Contrôleur : mock du service via `IProductServices`. Infrastructure : vraie SQL Server dans un conteneur, partagée par la collection, avec une DB par test créée dans `InitializeAsync` puisque la classe est recréée à chaque test. API : `WebApplicationFactory` pour de vrais appels HTTP/JSON, d'abord avec un repository mocké, puis en intégration complète API → contrôleur → service → repo → vraie DB avec quelques enregistrements.</details>

## 10. Zones d'ombre

- [00:13] Que signifie « Ça, c'est Kikif Buriko » ⚠️ (transcrit : "Kikif Buriko") à propos du back-end en .NET ou Spring Boot ? Le passage « on va mettre au 1200 ici, c'est plus moderne » ⚠️ (transcrit : "au 1200") est aussi incompréhensible.
- [00:15] Quelle version de Spring Boot a été évoquée ⚠️ (transcrit : "si c'est un amour") ?
- [00:25] Le pattern évoqué est-il bien le « pattern use case » ⚠️ (transcrit : "flat-term type use case") ? En quoi diffère-t-il du service « produit » avec ajout et suppression ?
- [00:20] La troisième technologie d'accès aux données citée est-elle bien LINQ ⚠️ (transcrit : "link"), ou Entity Framework ?
- [00:45] Quel est le nom exact de la classe de service : `ProductServices` ou `ProductService` ⚠️ (transcrit : "Product Service 6", "product services") ? Et de son interface : `IProductServices` ⚠️ (transcrit : "eProductService6") ?
- [01:01–01:03] La démo des services à clé n'a pas compilé (« je sais pas pourquoi ça marche pas », `using` manquant). Quel `using` faut-il, et quelle est la syntaxe exacte de `AddKeyedScoped` et `[FromKeyedServices]` ? Les clés citées sont « adonet » et « fake » ⚠️ (transcrit : "adeo.net", "pic").
- [01:06] Quel est le nom exact de l'exception du domaine ⚠️ (transcrit : "product Nébrico Exception", "valid name", "product name requirement") ? S'agit-il d'une exception de nom invalide ou de nom requis ?
- [01:18–01:22] Le professeur annonce que `IProductServices` irait dans l'API, « là où on l'utilise », mais l'outil l'a placée dans Application. Où doit-elle se trouver selon la règle du cours ?
- [01:21–01:22] L'explication de « pourquoi les interfaces des services sont dans l'application » est incohérente dans l'audio [passage inaudible]. Quelle est la justification exacte ? Pourquoi ne pas les mettre dans le domaine ?
- [01:12] Que désigne le cas « repository true / false » testé avec `InlineData` ?
- [01:34] Le cadriciel annoncé est-il bien Dapper ⚠️ (transcrit : "Dapr") ? Le contexte l'indique (remplacement d'ADO.NET), mais Dapr est une autre technologie.
- [01:38] Quelle est la troisième base d'exemple évoquée (« flight, flyway » ⚠️) ? Le second schéma montré était-il bien AdventureWorks ⚠️ (transcrit : "Adventure Wars"), que le professeur semble ensuite démentir ?
- [01:45] Le délai « pour le jeudi d'après » porte-t-il sur un livrable évalué ou seulement sur un exercice ? Quel est le contenu exact attendu ?
- [00:34] Le second schéma du tableau (API qui contient le contrôleur, échanges entre couches) est mal décrit à l'oral. Peut-on en obtenir une version écrite ou une photo ?

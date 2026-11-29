# Cours — Clean Architecture en .NET : pattern Use Case, exceptions du domaine, tests et Dapper (base pubs)

## 1. En-tête

| Champ | Valeur |
|---|---|
| Matière | Développement .NET / C# (architecture logicielle, accès aux données) |
| Thème de la séance | Clean Architecture appliquée à la base pubs : pattern Use Case, exceptions du domaine, DTO et mapping, tests unitaires (xUnit, Moq), infrastructure Dapper, API et client WinForms |
| Durée | 2 h 22 |
| Densité du cours | élevée |
| Fiabilité de la transcription | moyenne |

## 2. Résumé exécutif

La séance reconstruit pas à pas une solution en Clean Architecture sur la base d'exemple pubs. Les étudiants l'installent d'abord dans SQL Server. Le professeur annonce deux objectifs : la gestion d'erreurs et le **pattern Use Case**. Ce pattern remplace l'ancien service fourre-tout (`ProductService`) : chaque cas d'utilisation devient une classe unique dotée d'une méthode `ExecuteAsync`. La solution comprend cinq projets : Api, Application, Domain, Infrastructure et un seul projet de tests. Le cours part toujours du domaine. On y crée l'entité `Author`, avec un constructeur privé et une méthode statique `Create`. Cette méthode reprend dans le code les contraintes de la base (format de l'identifiant et du code postal, colonnes obligatoires, longueur maximale de 40). Elle lève une `DomainException`, puis une exception spécifique `InvalidLastNameException`. La couche Application définit ensuite le use case `GetAllAuthorsUseCase`, l'interface `IAuthorRepository`, le `AuthorDto` et la méthode de mapping `ToDto`. Ce **DTO** évite de renvoyer les objets du domaine aux couches supérieures. Avant même d'écrire l'infrastructure, le domaine et l'application sont testés : avec xUnit pour `Create`, avec Moq pour le use case, et par un test dédié pour le mapping. L'infrastructure implémente le repository avec Dapper et un fichier SQL embarqué. Les alias SQL doivent correspondre aux noms des propriétés de l'entité. Enfin, l'API expose `/api/authors` grâce à l'injection de dépendances, et un client WinForms indépendant consomme cette API en HTTP.

## 3. Plan du cours

```
1. Mise en place de la base pubs [00:03]
   1.1 Création de la base et exécution du script [00:03]
   1.2 Vérification des tables et des données [00:09]
2. Objectifs de la séance et pattern Use Case [00:11]
   2.1 Use cases visés et rappel de ProductService [00:11]
   2.2 Une classe = un use case, méthode ExecuteAsync [00:13]
3. Structure de la solution en Clean Architecture [00:15]
   3.1 Création des projets Api, Application, Infrastructure, Domain [00:15]
   3.2 Un projet de tests unique [00:19]
   3.3 Responsabilités des couches [00:20]
4. Couche Domaine [00:23]
   4.1 Entité Author, constructeur privé, méthode Create [00:24]
   4.2 DomainException [00:29]
   4.3 Erreurs de copier-coller et namespaces [00:33]
5. Couche Application [00:42]
   5.1 GetAllAuthorsUseCase et IAuthorRepository [00:42]
   5.2 Constructeurs primaires et constructeurs classiques [00:47]
   5.3 AuthorDto et AuthorMapping [00:48]
   5.4 Vue d'ensemble de la chaîne [00:54]
6. Tests unitaires [00:57]
   6.1 Tests du domaine (Create) [00:59]
   6.2 Exception spécifique InvalidLastNameException [01:06]
   6.3 Tests du use case avec Moq [01:12]
   6.4 Tests du mapping [01:22]
7. Infrastructure avec Dapper [01:32]
   7.1 Référence à Application, packages SqlClient et Dapper [01:33]
   7.2 DapperAuthorRepository et fichier SQL embarqué [01:35]
   7.3 Connection factory, BaseRepo, DatabaseOptions [01:40]
8. API et injection de dépendances [01:59]
   8.1 AuthorsController et HttpGet [01:59]
   8.2 Program.cs et méthode d'extension AddApplication [02:02]
   8.3 Exécution pas à pas au débogueur [02:07]
9. Nettoyage de la solution et client WinForms [02:11]
   9.1 Solution propre sur GitHub [02:12]
   9.2 Client WinForms par HttpClient, démarrage multiple [02:14]
```

## 4. Points clés par thème

#### Clean Architecture : structure et responsabilités

- La solution contient quatre projets de production : `PubsCourse.Api` (ASP.NET Core Web API), `PubsCourse.Application`, `PubsCourse.Domain` et `PubsCourse.Infrastructure` (bibliothèques de classes). S'y ajoute un projet de tests xUnit `PubsCourse.Tests` [00:15–00:19].
- Le **Domaine** connaît les entités, les règles métier et les exceptions métier. Il ne dépend d'aucun autre projet [00:20].
- L'**Application** connaît les use cases, les interfaces (repositories) et les DTO. Sa seule référence de projet est `PubsCourse.Domain` [00:20, 00:56].
- L'Infrastructure gère toutes les connexions vers l'extérieur : requêtes SQL, connexions, Dapper. Elle référence Application pour implémenter ses interfaces [00:21, 01:33].
- L'API gère les contrôleurs, l'injection de dépendances et la gestion d'erreurs globale [00:21].
- On commence toujours par le domaine. Le domaine et l'application peuvent être testés avant d'écrire la moindre ligne d'infrastructure [00:20, 00:57].
- Un seul projet de tests est préférable au départ : c'est plus simple à comprendre et tout se lance en une fois. Les tests sont rangés en sous-dossiers Application / Domain / Infrastructure, puis par entité (Authors, Titles…) [00:19, 01:24].
- La base pubs est une base existante, avec ses tables (authors, titles, sales, liaisons auteurs–titres) et ses contraintes. C'est une situation fréquente en entreprise : le code doit respecter des règles déjà implémentées dans la base [00:10, 00:27].

> **En une phrase :** chaque couche a une responsabilité unique, et les dépendances pointent vers le domaine, qui ne connaît personne.

#### Pattern Use Case

- Une classe correspond à un use case, et le nom de la classe est le nom du use case (ex. `GetAllAuthorsUseCase`) [00:13–00:14].
- Chaque use case reçoit ses dépendances (le repository) dans son constructeur. Il expose une seule méthode, `ExecuteAsync`, qui fait tout le travail. La même structure se répète partout [00:14].
- Ce pattern remplace l'approche précédente, où un `ProductService` regroupait toutes les opérations (GetAll, GetById, Add, Update…) [00:11].
- Les use cases sont regroupés par fonctionnalité (dossier `Authors`). Ils prolongent directement les cas d'utilisation vus en analyse UML [00:13].
- Les use cases visés pour pubs : lister les auteurs, insérer, mettre à jour, supprimer, retrouver les livres d'un auteur. Seul `GetAllAuthors` est réalisé dans cette séance [00:11, 00:42].
- Le contrôleur reçoit par injection de dépendances les use cases qu'il utilise, puis appelle leur `ExecuteAsync` [00:14, 02:01].

> **En une phrase :** un use case est une classe à responsabilité unique, nommée d'après l'action métier, qui expose uniquement `ExecuteAsync`.

#### Domaine : entité, validation, exceptions

- L'entité `Author` est proche de la table authors, mais ses propriétés n'ont pas à porter le même nom que les colonnes (`LastName` pour au_lname, `FirstName` pour au_fname) [00:24–00:25].
- Le constructeur par défaut est mis en `private`. Une méthode statique `Create` construit l'auteur et valide toutes les règles : en sortie, on obtient forcément un objet correct [00:26–00:31].
- Les règles reprennent les contraintes de la base. L'identifiant et le code postal ont un format imposé, vérifié par deux formats copiés dans le code. Les colonnes NOT NULL sont obligatoires. Le nom a une longueur maximale de 40 [00:27–00:32, 01:05].
- La contrainte est déjà vérifiée par la base, mais on peut et on doit aussi la vérifier dans le code [00:28].
- Les exceptions font partie du domaine. `DomainException` hérite simplement d'`Exception` et appelle le constructeur de base : c'est l'erreur générique [00:29–00:31].
- Une exception spécifique `InvalidLastNameException`, qui hérite de `DomainException`, porte la longueur maximale (40) et construit son message. Elle rend les erreurs plus précises et plus faciles à tester [01:06–01:11].
- Les exceptions peuvent être rangées dans un dossier `Exceptions` du domaine [00:41].
- Au copier-coller d'un projet à l'autre, il faut vérifier le namespace (`PubsCourse…` et non `Pubs…`). Il faut aussi éviter que deux classes portent le même nom [00:33, 00:40].

> **En une phrase :** l'entité protège sa propre validité grâce à une méthode `Create` qui lève des exceptions du domaine, génériques ou spécifiques.

#### Application : interface de repository, DTO et mapping

- Le use case doit accéder aux données sans les connaître. L'Application définit donc l'interface `IAuthorRepository` (ici `GetAllAsync`, qui renvoie une liste d'`Author`), et l'Infrastructure l'implémente [00:43–00:46].
- Les opérations prévues dans l'interface du projet de référence sont GetAll, GetById, Exists, AddAsync et DeleteAsync [00:12].
- Une interface propre à une entité se range avec elle (`Authors`). Une interface commune à tout le monde peut aller dans un dossier global [00:44].
- On ne renvoie pas les objets du domaine tels quels aux couches supérieures (contrôleurs…). On renvoie un **DTO** (Data Transfer Object), ici le record `AuthorDto` [00:48–00:49, 00:55].
- La transformation `Author` → `AuthorDto` relève de l'Application. Elle se fait dans une classe séparée `AuthorMapping`, par la méthode `ToDto`, qui peut porter des règles [00:51–00:53].
- Exemple de règle de mapping : `FullName` = prénom + espace + nom. Le DTO ne contient donc pas `FirstName` ni `LastName` séparés [01:29–01:30].
- Les constructeurs primaires (syntaxe C# récente) sont équivalents au constructeur classique qui stocke le repository dans un champ. Le professeur préfère la forme classique, qu'il juge plus lisible [00:47–00:48].

> **En une phrase :** l'Application orchestre via des interfaces et ne laisse sortir que des DTO produits par un mapping explicite.

#### Tests unitaires (xUnit, Moq)

- Le projet de tests doit référencer les projets qu'il teste : Domain pour l'entité, Application pour les use cases et `IAuthorRepository`. Sinon, rien ne compile [01:01, 01:16–01:17].
- Tests du domaine (`AuthorTests`) : un test de `Create` avec des valeurs valides (exemple : rue de la Loi, Bruxelles), puis un test par règle. Au moins sept tests sont possibles sur `Create` [00:58–01:02].
- Un helper `CreateWith` fournit des valeurs par défaut et ne remplace que le paramètre testé (ex. le nom). On l'utilise avec des données `InlineData` (null, chaîne vide, espaces) et on vérifie que l'exception attendue est levée [01:00, 01:03–01:04].
- Test de limite sur la longueur du nom : 41 caractères lèvent l'exception, exactement 40 passent [01:05].
- Après l'introduction d'`InvalidLastNameException`, les tests vérifient cette exception précise plutôt que `DomainException` [01:10–01:11].
- Tests du use case : le package **Moq** simule `IAuthorRepository.GetAllAsync`. On ne touche pas aux vraies données : une liste vide renvoie une liste vide, et deux auteurs fictifs (White et Green) renvoient deux DTO aux propriétés correctes [01:12–01:20].
- Le DTO lui-même n'a rien à tester. Le mapping, si : `AuthorMappingTests` vérifie avec `Assert.Equal` l'Id, le Phone et la concaténation du `FullName` [01:22–01:31].

> **En une phrase :** le domaine et l'application se testent isolément, la base de données étant remplacée par un mock du repository.

#### Infrastructure Dapper, API et client

- L'Infrastructure référence Application et ajoute les packages `Microsoft.Data.SqlClient` et `Dapper` [01:33–01:35].
- Dapper est plus simple qu'ADO.NET : `QueryAsync<Author>` construit directement la liste d'objets, sans boucle de lecture pour remplir les champs [01:34–01:39].
- Dapper ne traduit pas tout seul `au_lname` en `LastName`. Les alias de la requête SQL doivent correspondre exactement aux noms des propriétés de l'entité [01:37].
- La requête est stockée dans un fichier SQL embarqué (embedded resource) dans la DLL. Elle est chargée par une méthode de type `LoadFileFromAssembly` d'une classe `BaseRepo`, reprise du début de l'année. Elle renvoie 23 lignes [01:38–01:40, 01:51–01:53].
- La connexion est créée par une `IDbConnectionFactory` (implémentation SQL) placée dans un dossier partagé de persistance. Elle reçoit une chaîne de connexion et un timeout via des `DatabaseOptions` lues dans la configuration [01:40–01:43, 01:55–01:58].
- `AuthorsController` expose `HttpGet` sur `/api/authors`. Il reçoit le use case par son constructeur et renvoie `Ok(...)`. L'API référence Application [01:59–02:02].
- Dans `Program.cs`, on lit les options, on enregistre la factory et le repository (scoped) ainsi que les use cases. Ces derniers sont regroupés dans une méthode d'extension `AddApplication` sur `IServiceCollection`, dans une classe statique `DependencyInjection`. Une méthode `AddInfrastructure` est possible sur le même modèle [02:02–02:07].
- Le client WinForms appelle l'API avec `HttpClient` et désérialise le JSON. Il ne référence pas le Domaine : il possède son propre record de modèle. Il faut configurer un démarrage multiple (API puis client) [02:14–02:21].

> **En une phrase :** l'Infrastructure implémente le contrat de l'Application avec Dapper, l'API branche le tout par injection de dépendances, et tout client externe ne passe que par HTTP.

## 5. Fiches de révision

---

### 📌 FICHE 1 — Clean Architecture et responsabilités des couches
`Thème : Architecture` · `Difficulté : ●●○` · `[00:17 – 00:21]`

**Définition**
> La Clean Architecture découpe une application en couches concentriques : Domain, Application, Infrastructure, et une couche de présentation (ici l'API). Chaque couche a une responsabilité unique, et les dépendances pointent vers le domaine.

**À retenir**
- Domain : entités, règles métier, exceptions métier. Aucune dépendance.
- Application : use cases, interfaces (repositories), DTO. Ne référence que Domain.
- Infrastructure : accès externe (SQL, Dapper, connexions). Référence Application pour implémenter ses interfaces.
- API : contrôleurs, injection de dépendances, gestion d'erreurs globale.
- On commence toujours par le domaine. Un seul projet de tests, organisé en sous-dossiers par couche.

**Formule / schéma**
*Dépendances entre projets :* `Api → Application → Domain` · `Infrastructure → Application → Domain` · `Tests → Domain, Application (+ Infrastructure plus tard)`. Une image récapitulative a été envoyée dans la conversation du cours [00:22].

**Exemple donné en cours**
Solution `PubsCourse` : `PubsCourse.Api` (ASP.NET Core Web API), `PubsCourse.Application`, `PubsCourse.Infrastructure`, `PubsCourse.Domain` (bibliothèques de classes) et `PubsCourse.Tests` (xUnit).

**Piège fréquent** ⚡
Créer un projet de tests par couche : plusieurs projets à lancer, plus compliqué au départ. Autre piège : se tromper de projet quand la solution en contient plusieurs (ici, les projets de démonstration étaient mélangés à ceux du cours).

**Lien avec le reste du cours**
Prolonge la première application (`ProductService`). La gestion d'erreurs globale de l'API est annoncée pour la suite.

---

### 📌 FICHE 2 — Pattern Use Case
`Thème : Application` · `Difficulté : ●○○` · `[00:13 – 00:14]`

**Définition**
> Le pattern Use Case représente chaque cas d'utilisation par une classe unique, nommée d'après lui. Cette classe reçoit ses dépendances dans le constructeur et expose une seule méthode, `ExecuteAsync`.

**À retenir**
- Une classe = un use case. Nom de la classe = nom du use case.
- Le repository est injecté par le constructeur, et une méthode unique `ExecuteAsync` exécute le cas.
- Les use cases sont rangés par fonctionnalité (dossier `Authors`).
- Le use case renvoie des DTO, jamais des entités du domaine.
- Le contrôleur reçoit les use cases par injection de dépendances.

**Formule / schéma**
*Chaîne d'appel observée au débogueur [02:01, 02:08] :* `GET /api/authors → AuthorsController → GetAllAuthorsUseCase.ExecuteAsync → IAuthorRepository.GetAllAsync (Dapper → SQL) → ToDto → Ok(liste d'AuthorDto)`.

**Exemple donné en cours**
`GetAllAuthorsUseCase` : il reçoit `IAuthorRepository`, appelle `GetAllAsync`, transforme chaque `Author` avec `ToDto` et renvoie la liste d'`AuthorDto`.

**Piège fréquent** ⚡
Revenir à un service unique qui regroupe toutes les opérations, comme l'ancien `ProductService`. Autre point : le constructeur primaire est équivalent au constructeur classique, ce n'est qu'une question de lisibilité.

**Lien avec le reste du cours**
Correspond aux cas d'utilisation vus en analyse UML. Les use cases suivants sont annoncés : insert, update, delete, livres d'un auteur.

---

### 📌 FICHE 3 — Entité et méthode de fabrique `Create`
`Thème : Domaine` · `Difficulté : ●●○` · `[00:24 – 00:32]`

**Définition**
> Une entité du domaine se construit par une méthode statique `Create` qui valide toutes les règles métier avant de renvoyer l'objet. Le constructeur reste privé, donc tout objet obtenu est forcément valide.

**À retenir**
- Le constructeur par défaut est `private` et la construction passe obligatoirement par `Author.Create(...)`.
- Les règles reprennent les contraintes de la base : format de l'identifiant, format du code postal, colonnes NOT NULL obligatoires, longueur maximale.
- La base vérifie déjà ces contraintes, mais on les vérifie aussi dans le code.
- Les noms des propriétés peuvent différer de ceux des colonnes SQL.
- En cas d'erreur, on lève une exception du domaine.

**Formule / schéma**
$$ \text{LastName} \neq \text{null},\ \text{non vide},\ \text{longueur} \le 40 $$
*Identifiant et code postal : contrôlés par deux formats copiés à partir des contraintes CHECK de la base.*

**Exemple donné en cours**
L'entité `Author` (Id, LastName, FirstName, Phone, Address, City…), calquée sur la table authors de pubs. Le nom vide ou composé d'espaces lève une exception. Un nom de 41 caractères est refusé, un nom de 40 est accepté.

**Piège fréquent** ⚡
Se fier uniquement à la base pour la validation. Autre piège : en copiant les formats et les classes, garder un mauvais namespace (`Pubs` au lieu de `PubsCourse`), ce qui produit des erreurs de compilation difficiles à comprendre.

**Lien avec le reste du cours**
Les règles de `Create` sont la cible directe des tests du domaine (fiche 6) et produisent les exceptions de la fiche 4.

---

### 📌 FICHE 4 — Exceptions du domaine : générique et spécifique
`Thème : Domaine / gestion d'erreurs` · `Difficulté : ●●○` · `[00:29 – 00:31] · [01:06 – 01:11]`

**Définition**
> Les exceptions métier appartiennent au domaine. `DomainException`, qui hérite d'`Exception`, est l'erreur générique. Les exceptions spécifiques, comme `InvalidLastNameException`, héritent de `DomainException` et décrivent précisément la règle violée.

**À retenir**
- `DomainException` ne fait qu'appeler le constructeur de sa classe de base.
- Une exception spécifique porte ses propres données (ici la longueur maximale de 40) et construit son message.
- Comme elle hérite de `DomainException`, elle peut être interceptée de façon générique ou précise.
- Les tests peuvent vérifier le type exact de l'exception levée.
- On peut faire de même pour le prénom, le téléphone, etc.

**Formule / schéma**
*Hiérarchie :* `Exception ← DomainException ← InvalidLastNameException` (rangées dans un dossier `Exceptions` du domaine).

**Exemple donné en cours**
Dans `Author.Create`, le contrôle du nom levait d'abord une `DomainException` avec un message. Il lève ensuite `new InvalidLastNameException(...)`, et le test vérifie désormais ce type.

**Piège fréquent** ⚡
Une erreur uniquement générique est utile mais imprécise : on ne sait pas quelle règle a échoué. Autre piège : créer une classe dont le nom existe déjà dans le projet, ce qui provoque un conflit.

**Lien avec le reste du cours**
C'est la première partie de la « gestion d'erreurs » annoncée. La traduction des erreurs dans l'infrastructure et la gestion globale dans l'API viendront plus tard.

---

### 📌 FICHE 5 — DTO et mapping
`Thème : Application` · `Difficulté : ●○○` · `[00:48 – 00:56] · [01:29 – 01:30]`

**Définition**
> Un DTO (Data Transfer Object) est un objet de transport, ici un `record`, renvoyé aux couches supérieures à la place de l'entité du domaine. Le mapping est la transformation explicite de l'entité en DTO.

**À retenir**
- On ne renvoie pas les objets du domaine tels quels au contrôleur ou au client.
- `AuthorDto` est un `record` défini dans Application.
- Le mapping se fait dans une classe séparée `AuthorMapping`, par la méthode `ToDto` (`author.ToDto()`).
- Le mapping peut contenir des règles de transformation.
- Le DTO en soi n'a rien à tester, mais le mapping se teste.

**Formule / schéma**
$$ \text{FullName} = \text{FirstName} + \text{" "} + \text{LastName} $$

**Exemple donné en cours**
`AuthorDto` contient notamment Id, FullName et Phone. Au débogueur, la liste d'`Author` renvoyée par Dapper devient une liste d'`AuthorDto` avec FullName, affichée dans le navigateur.

**Piège fréquent** ⚡
Chercher `FirstName` ou `LastName` dans le DTO : ces propriétés n'y existent pas, elles sont fusionnées en `FullName`. Dans les tests, les propriétés de l'entité ne sont accessibles qu'en lecture (get) : impossible de les modifier directement.

**Lien avec le reste du cours**
Le client WinForms recrée son propre modèle à partir de ce DTO, sans référencer le domaine.

---

### 📌 FICHE 6 — Tests unitaires du domaine et de l'application
`Thème : Tests` · `Difficulté : ●●●` · `[00:58 – 01:31]`

**Définition**
> Un test unitaire vérifie une unité de code de façon isolée. Pour l'Application, on remplace le repository réel par un mock (Moq), qui renvoie des données fictives, afin de tester le use case sans base de données.

**À retenir**
- Le projet de tests doit référencer Domain et Application, et installer le package NuGet Moq.
- Domaine : un test valide, puis un test par règle de `Create`, en remplaçant une seule valeur à la fois grâce à `CreateWith` et `InlineData`.
- Tests de limite : 40 caractères passent, 41 échouent.
- Use case : on mocke `GetAllAsync`. Liste vide → liste vide ; deux auteurs → deux DTO aux bonnes propriétés.
- Mapping : `Assert.Equal` sur Id, Phone et FullName.

**Formule / schéma**
*Organisation :* `PubsCourse.Tests/Domain/AuthorTests` · `PubsCourse.Tests/Application/Authors/GetAllAuthorsUseCaseTests` · `…/AuthorMappingTests`.

**Exemple donné en cours**
Un auteur valide domicilié rue de la Loi, à Bruxelles. Deux auteurs fictifs, White et Green, renvoyés par le mock. Vérification que `white.Id == dto.Id` et que `FullName` vaut prénom + espace + nom.

**Piège fréquent** ⚡
Oublier la référence au projet Application : `IAuthorRepository` et le use case restent introuvables. Autre piège : vérifier encore `DomainException` alors que le code lève désormais `InvalidLastNameException`.

**Lien avec le reste du cours**
Les tests du contrôleur et de l'infrastructure (avec SQL Server) sont prévus jeudi prochain.

---

### 📌 FICHE 7 — Repository Dapper et SQL embarqué
`Thème : Infrastructure` · `Difficulté : ●●●` · `[01:33 – 01:58]`

**Définition**
> Dapper est un micro-ORM. Il exécute une requête SQL sur une connexion et transforme directement les lignes en objets (`QueryAsync<T>`), à condition que les alias de colonnes correspondent aux noms des propriétés.

**À retenir**
- Infrastructure : référence à Application, plus les packages `Microsoft.Data.SqlClient` et `Dapper`.
- `DapperAuthorRepository` implémente obligatoirement `IAuthorRepository`.
- Les alias SQL doivent correspondre exactement aux propriétés de l'entité.
- La requête vient d'un fichier `.sql` embarqué dans la DLL, chargé par `BaseRepo` (`LoadFileFromAssembly`).
- La connexion est créée par `IDbConnectionFactory`, configurée par `DatabaseOptions` (chaîne de connexion, timeout). La méthode doit être `async` dès qu'elle contient un `await`.

**Formule / schéma**
*Principe de la requête :* `SELECT au_id AS Id, au_lname AS LastName, au_fname AS FirstName, … FROM authors`. Les noms des colonnes renvoyées sont ceux des propriétés d'`Author`.

**Exemple donné en cours**
La requête GetAllAuthors, testée dans SQL Server, renvoie 23 lignes dont les colonnes portent les noms des propriétés. Avec ADO.NET, il fallait boucler sur le lecteur pour construire chaque objet. Dapper le fait seul.

**Piège fréquent** ⚡
Laisser les noms SQL d'origine (au_lname…) : Dapper ne fait pas la correspondance avec `LastName`. Oublier de marquer le fichier SQL comme ressource embarquée. Oublier `async` devant une méthode qui contient un `await`.

**Lien avec le reste du cours**
Reprend le chargement de fichiers embarqués et le `BaseRepo` du début de l'année, ainsi que `IOptions`/`DatabaseOptions` du `ProductRepository`. Remplace ADO.NET.

---

### 📌 FICHE 8 — Injection de dépendances et exposition par l'API
`Thème : API` · `Difficulté : ●●○` · `[01:59 – 02:10] · [02:14 – 02:21]`

**Définition**
> L'injection de dépendances fournit à chaque classe (contrôleur, use case, repository) les instances dont elle a besoin. Ces instances sont enregistrées dans `IServiceCollection` au démarrage, dans `Program.cs`, et regroupées par couche dans des méthodes d'extension.

**À retenir**
- `AuthorsController` : `HttpGet` sur `/api/authors`. Il reçoit `GetAllAuthorsUseCase` dans son constructeur et renvoie `Ok(...)`.
- L'API référence Application pour pouvoir utiliser les use cases.
- `Program.cs` : lecture des options de base de données, factory, repository en scoped, use cases.
- `DependencyInjection.AddApplication(this IServiceCollection services)` regroupe les use cases. On appelle `builder.Services.AddApplication()`, et on peut faire de même avec `AddInfrastructure`.
- Un client externe (WinForms) passe par `HttpClient` et JSON, sans aucune référence au Domaine.

**Formule / schéma**
*Client WinForms :* un bouton « Authors » et une `DataGridView`. Au clic : GET `http://localhost:…/api/authors`, désérialisation JSON dans un record local, puis affichage. Solution configurée en démarrage multiple : l'API puis le client.

**Exemple donné en cours**
Exécution pas à pas (F11/F10) : arrêt dans le contrôleur, puis dans le use case, puis dans le repository (création de la connexion, exécution de la requête, lignes renvoyées en `Author`). Retour au use case pour le `ToDto`, puis affichage des auteurs dans Firefox.

**Piège fréquent** ⚡
Oublier d'enregistrer les use cases : le contrôleur ne peut pas les recevoir. Lancer seulement le client sans configurer le démarrage multiple : « il n'y a rien qui se passe ». Faire référencer le Domaine par le client.

**Lien avec le reste du cours**
La gestion d'erreurs globale dans l'API et les tests du contrôleur sont prévus pour la suite.

## 6. Signaux examen 🎯

| Élément | Signal donné | Horodatage |
|---|---|---|
| Responsabilités de chaque couche (image envoyée dans la conversation) | *« pour vous souvenir de ce que j'ai raconté parce que c'est quand même important »* | [00:22] |
| Exceptions définies dans le domaine | *« ce qui est important, c'est que je vais pouvoir avoir des exceptions au niveau de mon domaine »* | [00:29] |
| Vérifier le namespace lors des copier-coller | *« c'est pour ça que de temps en temps il faut faire attention à ce qu'on fait, le namespace »* | [00:40] |
| Ne pas renvoyer les entités du domaine, mais des DTO | *« on ne retourne pas les objets du domaine tels quels »* (répété à [00:55]) | [00:48] |
| Chaîne use case → repository → mapping `ToDto` | *« ça c'est vraiment la partie importante »* | [00:56] |
| Références du projet de tests | *« regardez bien les dépendances […] sinon ça ne marchera pas »* | [01:01] |
| Implémentation de `IAuthorRepository` dans l'Infrastructure | *« ça, c'est obligatoire »* | [01:36] |
| Alias SQL = noms des propriétés pour Dapper | *« Attention, attention […] ces champs-là doivent, je dis bien doivent, correspondre au nom de votre objet »* | [01:37] |
| Démarrage multiple de la solution | *« sinon ça ne marchera pas »* (répété à [02:20]) | [02:18] |
| Client indépendant du Domaine | *« il aurait pu aller référencer le projet domaine, mais normalement il ne peut pas »* | [02:21] |

## 7. Informations pratiques

- Prérequis : SQL Server et Visual Studio installés et opérationnels.
- Dépôt GitHub commun : le projet complet a été poussé avant la séance pour récupérer du code en cas de retard. La version finale « solution propre » (Api, Application, Domain, Infrastructure, Tests) a été poussée en fin de séance.
- Le lien vers le script de création de la base pubs a été envoyé dans la conversation du cours. Il faut créer une base nommée exactement `pubs`, car le script y fait référence.
- Une image récapitulant les responsabilités des couches a été envoyée dans la conversation.
- Prochaine séance jeudi : tests du contrôleur et de l'infrastructure avec SQL Server.
- À faire : reprendre la matière après le cours, compléter les tests de `Create` pour toutes les propriétés. Restent à réaliser les use cases insert, update, delete et livres d'un auteur.

## 8. Lexique

| Terme | Définition courte |
|---|---|
| ADO.NET | API d'accès aux données .NET de bas niveau : il faut boucler sur le lecteur pour construire les objets. |
| `AddApplication` | Méthode d'extension sur `IServiceCollection` qui enregistre les services de la couche Application. |
| `Assert.Equal` | Assertion xUnit qui vérifie l'égalité entre une valeur attendue et une valeur obtenue. |
| Clean Architecture | Découpage en couches (Domain, Application, Infrastructure, présentation) dont les dépendances pointent vers le domaine. |
| Constructeur primaire | Syntaxe C# récente qui déclare les paramètres du constructeur directement après le nom de la classe. |
| Contrôleur | Classe de l'API qui reçoit les requêtes HTTP et appelle les use cases. |
| Dapper | Micro-ORM qui exécute du SQL et mappe automatiquement les lignes vers des objets. |
| `DataGridView` | Contrôle WinForms d'affichage tabulaire. |
| `DatabaseOptions` | Classe d'options (chaîne de connexion, timeout) lue dans la configuration et injectée via `IOptions`. |
| Démarrage multiple | Réglage des propriétés de la solution qui lance plusieurs projets en même temps (API et client). |
| `DomainException` | Exception générique du domaine, qui hérite d'`Exception`. |
| DTO | Data Transfer Object : objet de transport renvoyé aux couches supérieures à la place de l'entité. |
| Entité | Objet métier du domaine (ex. `Author`) qui porte ses règles de validité. |
| `ExecuteAsync` | Méthode unique d'un use case, qui exécute le cas d'utilisation. |
| Fichier embarqué (embedded resource) | Fichier (ici SQL) intégré dans la DLL et lu à l'exécution. |
| `HttpClient` | Classe .NET qui envoie des requêtes HTTP et reçoit les réponses. |
| `IDbConnectionFactory` | Interface de fabrique qui crée les connexions à la base à partir de la chaîne de connexion. |
| Injection de dépendances | Mécanisme qui fournit automatiquement à une classe les instances dont elle dépend. |
| `InlineData` | Attribut xUnit qui fournit plusieurs jeux de valeurs au même test paramétré. |
| `InvalidLastNameException` | Exception spécifique du domaine, levée quand le nom est vide ou dépasse 40 caractères. |
| Mapping | Transformation d'un objet en un autre (ici `Author` → `AuthorDto` via `ToDto`). |
| Mock / Moq | Objet simulé qui remplace une dépendance réelle ; Moq est la bibliothèque .NET utilisée pour en créer. |
| pubs | Base de données d'exemple de Microsoft (auteurs, titres, ventes) qui contient déjà des données. |
| `QueryAsync<T>` | Méthode Dapper qui exécute une requête et renvoie une collection de `T`. |
| Record | Type C# immuable et concis, utilisé ici pour les DTO. |
| Repository | Composant d'accès aux données, défini par une interface en Application et implémenté en Infrastructure. |
| Scoped | Durée de vie d'un service : une instance par requête HTTP. |
| Use case | Cas d'utilisation métier, implémenté par une classe unique nommée d'après lui. |
| xUnit | Framework de tests unitaires .NET. |

## 9. Auto-évaluation

1. **Q :** Quelles sont les quatre couches de production de la solution PubsCourse ?
   <details><summary>Réponse</summary>Api (ASP.NET Core Web API), Application, Domain et Infrastructure, plus un projet de tests xUnit unique.</details>

2. **Q :** Que contient la couche Domaine ?
   <details><summary>Réponse</summary>Les entités, les règles métier et les exceptions métier. Elle ne dépend d'aucun autre projet.</details>

3. **Q :** Quelles sont les trois caractéristiques du pattern Use Case ?
   <details><summary>Réponse</summary>Une classe par use case, nommée d'après lui ; les dépendances (repository) reçues dans le constructeur ; une méthode unique `ExecuteAsync`.</details>

4. **Q :** Pourquoi le constructeur d'`Author` est-il privé ?
   <details><summary>Réponse</summary>Pour forcer le passage par la méthode statique `Create`, qui valide toutes les règles. Tout objet `Author` obtenu est donc valide.</details>

5. **Q :** Pourquoi le use case renvoie-t-il des `AuthorDto` et non des `Author` ?
   <details><summary>Réponse</summary>Les objets du domaine ne doivent pas être renvoyés tels quels aux couches supérieures. Le DTO est un objet de transport découplé, produit par le mapping `ToDto`.</details>

6. **Q :** Quelle règle de transformation applique `ToDto` et comment la tester ?
   <details><summary>Réponse</summary>`FullName` = prénom + espace + nom. On la teste dans `AuthorMappingTests` en vérifiant avec `Assert.Equal` que `dto.FullName` vaut `FirstName + " " + LastName`, ainsi que l'Id et le Phone.</details>

7. **Q :** Quel est l'intérêt d'`InvalidLastNameException` par rapport à `DomainException` ?
   <details><summary>Réponse</summary>L'erreur générique ne dit pas quelle règle a échoué. L'exception spécifique (qui hérite de `DomainException`) porte la règle (longueur maximale de 40) et un message précis. Elle peut être vérifiée exactement dans les tests et reste interceptable de façon générique.</details>

8. **Q :** Comment tester `GetAllAuthorsUseCase` sans base de données, et que faut-il ajouter au projet de tests ?
   <details><summary>Réponse</summary>On mocke `IAuthorRepository.GetAllAsync` avec Moq pour renvoyer une liste vide ou deux auteurs fictifs (White, Green), puis on vérifie les DTO renvoyés. Il faut le package Moq et une référence au projet Application.</details>

9. **Q :** Quelle condition la requête SQL doit-elle respecter pour que Dapper remplisse correctement les objets `Author` ?
   <details><summary>Réponse</summary>Les alias de colonnes doivent correspondre exactement aux noms des propriétés de l'entité (ex. `au_lname AS LastName`). Dapper ne fait pas cette correspondance tout seul.</details>

10. **Q :** Décrivez le chemin complet d'un appel `GET /api/authors`, du client WinForms jusqu'à la base, en citant les dépendances de projet nécessaires.
    <details><summary>Réponse</summary>Le client envoie une requête par `HttpClient`, sans référence au Domaine. `AuthorsController`, qui référence Application, reçoit `GetAllAuthorsUseCase` par injection de dépendances (`AddApplication` dans `Program.cs`). Le use case appelle `IAuthorRepository.GetAllAsync`, implémenté par `DapperAuthorRepository` dans l'Infrastructure (qui référence Application). Ce repository crée la connexion via `IDbConnectionFactory` et `DatabaseOptions`, charge le fichier SQL embarqué par `BaseRepo` et exécute `QueryAsync<Author>`. Les `Author` sont mappés en `AuthorDto` par `ToDto`, puis renvoyés par `Ok(...)` en JSON et affichés dans la `DataGridView`. Il faut configurer le démarrage multiple.</details>

## 10. Zones d'ombre

- Le script de création s'appelle-t-il bien `instpubs.sql` ⚠️ (transcrit : "Ines Pups") ? [00:06]
- Quels formats exacts (expressions régulières) ont été copiés pour l'identifiant auteur et le code postal ? Ils n'ont pas été dictés [00:32].
- Le téléphone est-il soumis à une contrainte de format dans la base pubs, ou seulement à NOT NULL ? Le cours parle d'un « formatage pour le phone » sans le préciser [00:28].
- Quelle était la cause exacte de l'erreur de compilation sur les formats entre [00:33] et [00:39] ? Le passage est fait de débogage inaudible, et l'explication se limite à « il n'y avait pas le texte ici ».
- Dans le code de référence, les classes s'appellent-elles `Author…` ou `Auteur…` ⚠️ (transcrit : "Autor", "hauteur", "GetAllAuteurUseCase") ?
- Le helper de test s'appelle-t-il bien `CreateWith` ⚠️ (transcrit : "create du width") ? Le nom par défaut est-il « Doe » ⚠️ (transcrit : "doux") ? [01:00, 01:04]
- Quelle méthode désigne « transletto » ⚠️ (transcrit : "sans transletto") ? Le repository renvoie-t-il les `Author` sans traduction d'erreurs pour l'instant ? [01:46]
- Que désigne « Bluetooth Implementation » ⚠️ (transcrit : "Bluetooth Implementation") ? S'agit-il de l'implémentation `SqlConnectionFactory` qui crée la connexion avec la chaîne de connexion ? [01:55]
- À [01:56], le professeur dit « on va passer plutôt autrement » pour les options de connexion : quelle solution a finalement été retenue pour passer les `DatabaseOptions` à la factory ?
- Quel est le nom exact du fichier SQL embarqué (`GetAllAuthors.sql` ⚠️, transcrit : "GetAutorSQL", "get all autos") ?
- Le projet Api doit-il aussi référencer Infrastructure pour enregistrer le repository et la factory ? Le projet de référence le fait, mais seule la référence à Application a été ajoutée en direct [02:00]. Quelle durée de vie (scoped, transient…) faut-il donner aux use cases ?
- Comment fonctionne le composant de l'infrastructure qui « traduit les erreurs », annoncé pour plus tard [01:40] ? Comment se fera la gestion d'erreurs globale dans l'API, annoncée mais non traitée [00:21] ?
- Quelles propriétés exactes contient `AuthorDto` en plus de Id, FullName et Phone (Address, City…) [01:28–01:29] ?
- Quels sont les noms exacts du projet client et de ses contrôles : `WinPubsCourse.ApiClient` ⚠️ (transcrit : "Win Pub Course Pub Course API Client"), `btnLoadData` ⚠️ (transcrit : "bt l'eau data"), `dgvAuthors` ⚠️ (transcrit : "data grid autos") ? [02:14–02:16]
- La question d'un étudiant sur Docker et la sauvegarde de la base est [passage inaudible] [00:11] : la base doit-elle tourner dans Docker ou dans une instance SQL Server locale ?
- Que signifie la mention « WindowsForms.net » liée à l'image envoyée dans la conversation [00:23] ?

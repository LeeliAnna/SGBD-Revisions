# Séance 5 (weekend 2) — Pattern use case, entité qui se valide, DTO et mapping, tests avec Moq

> Sources : cours du 21 novembre ([résumé](../../sources/2026-11-21-use-case-dapper-pubs.md)), récapitulatif du 26 novembre, et la solution `PubsCourse.*` / `Pubs.*` du repo du prof.
> ⚠️ **Le pattern use case est obligatoire dans le projet d'examen**, dans la couche Application.

## Déroulé des 2h

| Durée | Quoi |
|---|---|
| 20 min | Lire cette fiche et répondre aux questions de défense |
| 15 min | Exercices A et B |
| 75 min | Exercice C : fil rouge, étape 5 (passage aux use cases) |
| 10 min | PR, merge, puis relecture avec Claude |

---

## 1. Du service fourre-tout au use case

Avant (séance 4), un seul `ProductService` contenait `GetAll`, `GetById`, `Add`, `Update`, `Delete`…

Maintenant : **une classe = un cas d'utilisation**. Son nom est le nom du cas, et elle a **une seule** méthode publique, `ExecuteAsync`.

```csharp
public class GetAllAuthorsUseCase
{
    private readonly IAuthorRepository _repository;
    public GetAllAuthorsUseCase(IAuthorRepository repository) => _repository = repository;

    public async Task<IReadOnlyList<AuthorDto>> ExecuteAsync(CancellationToken ct = default)
    {
        var authors = await _repository.GetAllAsync(ct);
        return authors.Select(a => a.ToDto()).ToList();
    }
}
```

- Les use cases sont **rangés par fonctionnalité** : `Application/Authors/GetAllAuthorsUseCase.cs`, `CreateAuthorUseCase.cs`…
- Ils prolongent **directement** les cas d'utilisation de l'analyse. Dans le projet d'examen, chaque use case du **cahier des charges** devient une classe `…UseCase` (🎯 *« ce qui est dans l'analyse doit se trouver dans le code »*).
- Le contrôleur reçoit **par injection** les use cases qu'il utilise et appelle leur `ExecuteAsync`.
- ⚡ Limite annoncée par le prof : un contrôleur peut finir par recevoir beaucoup de use cases. Une solution sera vue plus tard.

### Un use case qui fait plus que lire

```csharp
public async Task<AuthorDto> ExecuteAsync(CreateAuthorRequest r, CancellationToken ct = default)
{
    var author = Author.Create(r.Id, r.LastName, r.FirstName, ...);   // 1. règles métier → DomainException
    if (await _repository.ExistsAsync(author.Id, ct))                   // 2. règle applicative
        throw new ConflictException($"L'auteur '{author.Id}' existe déjà.");
    await _repository.AddAsync(author, ct);                             // 3. persistance
    return author.ToDto();
}
```

## 2. L'entité qui se valide : constructeur privé + `Create`

```csharp
public class Author
{
    public string Id { get; private set; } = default!;
    public string LastName { get; private set; } = default!;

    private Author() { }                     // privé : personne ne crée un Author « vide »
                                             // (Dapper, lui, sait l'utiliser)
    public static Author Create(string id, string lastName, ...)
    {
        if (string.IsNullOrWhiteSpace(lastName) || lastName.Length > 40)
            throw new InvalidLastNameException(lastName);
        // … une règle par contrainte de la table
        return new Author { Id = id, LastName = lastName.Trim(), ... };
    }
}
```

- Les règles **reprennent les contraintes de la base** (NOT NULL, longueurs, formats) : *« on peut et on doit aussi la vérifier dans le code »*.
- La base reste le **filet de sécurité**. Le code échoue **avant** d'y aller, avec un message clair.
- Une exception **spécifique** par règle (`InvalidLastNameException : DomainException`) rend les erreurs plus précises et **plus faciles à tester**.
- ⚡ Au copier-coller entre projets : vérifie le **namespace**.

## 3. DTO et mapping

🎯 *« on ne retourne pas les objets du domaine tels quels »*

```csharp
public record AuthorDto(string Id, string FullName, string Phone);

public static class AuthorMapping
{
    public static AuthorDto ToDto(this Author a) => new(a.Id, $"{a.FirstName} {a.LastName}", a.Phone);
}
```

- Le DTO ne contient **que l'utile** pour l'appelant, et il peut **calculer** (ici `FullName`).
- Le mapping vit dans **Application**, dans une classe séparée. Le DTO lui-même n'a rien à tester, mais **le mapping, si**.
- Le client de l'API (Angular, WinForms) a **ses propres** modèles. Il ne référence **jamais** le Domain.

## 4. Tester avant d'écrire l'infrastructure

🎯 On **commence toujours par le domaine**. Le domaine et l'application se testent **sans base de données**.

**Domain : xUnit pur.** Un test « tout est valide », puis un test par règle. Le prof utilise un helper qui ne change qu'un paramètre :

```csharp
private static Author CreateWith(string? lastName = "White") =>
    Author.Create("172-32-1176", lastName!, "Johnson", ...);

[Theory]
[InlineData(null)]
[InlineData("")]
[InlineData("   ")]
public void Create_InvalidLastName_Throws(string? lastName) =>
    Assert.Throws<InvalidLastNameException>(() => CreateWith(lastName: lastName));
```

Il teste aussi les **limites** : 40 caractères passent, 41 échouent.

**Application : Moq.** On **simule** le repository pour ne pas toucher à la base. 🎯 *« un concept que vous devez vraiment comprendre »*

```csharp
var repository = new Mock<IAuthorRepository>();
repository.Setup(r => r.GetAllAsync(It.IsAny<CancellationToken>()))
          .ReturnsAsync(new List<Author> { white, green });

var useCase = new GetAllAuthorsUseCase(repository.Object);
var result = await useCase.ExecuteAsync();

Assert.Equal(2, result.Count);
repository.Verify(r => r.GetAllAsync(It.IsAny<CancellationToken>()), Times.Once);
```

- `Setup(...).ReturnsAsync(...)` : ce que le faux repository renvoie. Avec `ThrowsAsync(...)`, il simule une erreur.
- `Verify(..., Times.Once)` : la méthode a bien été appelée une fois (*Times.Never* pour vérifier qu'elle ne l'a **pas** été).
- 🎯 Le projet de tests doit **référencer** Domain **et** Application (*« sinon ça ne marchera pas »*).

## 5. Ranger l'injection : `AddApplication()`

```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddScoped<GetAllAuthorsUseCase>();
        services.AddScoped<CreateAuthorUseCase>();
        return services;
    }
}
// Program.cs
builder.Services.AddApplication();
builder.Services.AddInfrastructure(builder.Configuration);
```

Le prof préfère les **constructeurs classiques** aux constructeurs primaires (`class X(IRepo repo)`), qu'il trouve moins lisibles. Les deux sont valides, mais **choisis un style et garde-le**.

---

## Questions de défense

1. Qu'est-ce qu'un use case dans le code ? Quelle différence avec un service ?
2. Comment relies-tu un use case du **cahier des charges** à une classe du code ?
3. Pourquoi un constructeur privé et une méthode `Create` ?
4. La base vérifie déjà `NOT NULL`. Pourquoi le revérifier dans `Create` ?
5. Pourquoi ne pas renvoyer `Author` directement au contrôleur ?
6. Qu'est-ce qu'un mock ? Pourquoi l'utiliser pour tester un use case ?
7. Comment vérifies-tu qu'`AddAsync` **n'est pas** appelé quand le livre existe déjà ?
8. Un étudiant a écrit `CreateBookUseCase` avec `GetAll`, `Add` et `Delete` dedans. Que lui dis-tu ?

<details><summary>Éléments de réponse</summary>

1. Une classe par action métier, avec une seule méthode `ExecuteAsync`. Un service regroupait toutes les opérations d'une entité.
2. Même nom, même règles : le use case UC-xx de l'analyse devient `XxxUseCase` et cite les règles R-xx qu'il applique.
3. Pour qu'on ne puisse créer **que** des objets valides : toutes les créations passent par la validation.
4. Pour échouer avant la base, avec une exception métier claire et testable. La base reste le filet de sécurité.
5. Pour ne pas exposer le domaine, ne renvoyer que l'utile, et pouvoir changer l'un sans casser l'autre.
6. Un faux objet qui imite une interface et renvoie ce qu'on lui dit. On teste la logique du use case sans base de données.
7. `repository.Verify(r => r.AddAsync(It.IsAny<Book>(), It.IsAny<CancellationToken>()), Times.Never);`
8. Un use case = une seule action. Il faut 3 classes.
</details>

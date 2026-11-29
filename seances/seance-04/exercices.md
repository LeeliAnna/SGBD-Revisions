# Séance 4 (weekend 1) — Exercices

> Le code va dans **ton repo d'exercices**. On commence une **nouvelle solution**, `LibraryApi`, qui reprend `LibraryApp` en clean architecture.

---

## A. Ranger les éléments (10 min)

Dans quel projet (Domain, Application, Infrastructure, Api) mets-tu chacun de ces éléments ? Justifie avec la question *« si je change de technologie… »*.

1. `Book` (l'entité)
2. `IBookRepository`
3. `AdoNetBookRepository`
4. `BookController`
5. `BookDto` / `CreateBookDto`
6. `IsbnInvalidException`
7. `DatabaseOptions`
8. `GetAllBooks.sql` (ressource incorporée)
9. Une règle « l'ISBN fait 13 chiffres »
10. La classe qui envoie un mail de rappel d'emprunt
11. *(projet d'examen)* Le calcul du remboursement « 2 % par heure de retard » (R-18)
12. *(projet d'examen)* La validation d'un NISS (R-21)

<details><summary>Indice pour 7</summary>Qui a besoin de la connection string ? Et qui la lit dans <code>appsettings.json</code> ?</details>

---

## B. Lire un `Program.cs` (5 min)

```csharp
builder.Services.AddControllers();
builder.Services.AddSingleton<IBookRepository, AdoNetBookRepository>();
builder.Services.AddScoped<BookService>();
```

```csharp
public BookController(IBookService service) { ... }
```

Trouve les **2 problèmes**. Que se passe-t-il à l'exécution ?

---

## C. Fil rouge — étape 4 : `LibraryApi` (70 min)

Issue : **« Étape 4 : Web API en clean architecture »**.

### C1. La solution (15 min)

1. Une solution `LibraryApi` avec 5 projets :
   - `LibraryApi.Api` : ASP.NET Core Web API, .NET 10, **contrôleurs** + OpenAPI ;
   - `LibraryApi.Application`, `LibraryApi.Domain`, `LibraryApi.Infrastructure` : Class Library ;
   - `LibraryApi.Tests` : xUnit.
2. Pose **les références** exactement comme dans la fiche, section 3.
3. Supprime `WeatherForecast`.

👉 Commit : « Structure clean architecture ».

### C2. Le domaine (15 min)

1. `Book` avec des **setters privés** et un constructeur validant :
   - titre obligatoire, 200 caractères maximum ;
   - ISBN de **13 chiffres** ;
   - année entre 1450 et l'année en cours.
2. Un second constructeur avec `id`, **chaîné** au premier.
3. `DomainException` (abstraite) + **une exception spécifique par règle**.
4. Tests xUnit du domaine : un cas valide, puis **un test par règle**, avec `[Theory]` pour les valeurs invalides.

👉 Commit.

<details><summary>Indice : tester que « 13 chiffres »</summary><code>isbn.Length == 13 &amp;&amp; isbn.All(char.IsDigit)</code>. Pense aux cas limites : 12 chiffres, 14 chiffres, des lettres, <code>null</code>.</details>

### C3. Application + Infrastructure (20 min)

1. Dans Application :
   - `IBookRepository`, en **async** avec `CancellationToken` ;
   - les DTO en `record` (`BookDto`, `CreateBookDto`, `UpdateBookDto`) ;
   - `IBookService` + `BookService`, qui transforme les DTO en `Book`.
2. Dans Infrastructure :
   - déplace `BaseRepo` et les fichiers `.sql` ;
   - `AdoNetBookRepository` en async (`OpenAsync`, `ExecuteReaderAsync`…), qui reçoit `IOptions<DatabaseOptions>`.

<details><summary>Indice : où va Microsoft.Data.SqlClient ?</summary>Uniquement dans Infrastructure. Si Application en a besoin, c'est qu'un élément est mal rangé.</details>

### C4. Api (20 min)

1. `BookController` sur `api/books` : GET, GET `{id}`, POST (`CreatedAtAction`), PUT `{id}`, DELETE `{id}`.
2. `Program.cs` :
   - `Configure<DatabaseOptions>` ;
   - `AddScoped` du repository et du service ;
   - `AddProblemDetails()`.
3. Teste **chaque route** avec le fichier `.http` : 200, 201, 404… Note les codes obtenus.
4. Essaie un POST avec un ISBN invalide. **Que renvoie l'API ?** Garde la réponse : on la corrigera à la séance 7 (gestion globale des erreurs).

👉 Commit, push, puis PR.

---

## ✅ Checklist

- [ ] 5 projets avec les bonnes références : Application **ne référence pas** Infrastructure
- [ ] Aucun `new` de service ou de repository dans le code de production (sauf dans `Program.cs`, via le conteneur)
- [ ] Tout est async, avec le `CancellationToken` propagé
- [ ] Un `Book` invalide ne peut pas exister (tests du domaine verts)
- [ ] Les 5 routes testées dans le `.http`
- [ ] Questions de défense : je réponds sans regarder
- [ ] Relecture demandée à Claude

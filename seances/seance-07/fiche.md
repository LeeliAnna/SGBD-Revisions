# Séance 7 (weekend 4) — Gestion globale des erreurs et transactions

> ⚠️ **Séance provisoire.** Ces deux sujets sont annoncés pour les prochains cours (*« Dapper dans la Web API, transactions, gestion globale des erreurs »*). Cette fiche s'appuie sur le **code déjà présent dans le repo du prof** (`Sample.API/ExceptionHandling/GlobalExceptionHandler.cs`, `Sample.Infrastructure/SqlExceptionTranslator.cs`, `Pubs.Infrastructure/Persistence/SqlErrorTranslator.cs`) et sur le récapitulatif du 26 novembre.
> **Elle sera ajustée quand tu me donneras les transcripts de ces cours.**

## Déroulé des 2h

| Durée | Quoi |
|---|---|
| 20 min | Lire cette fiche et répondre aux questions de défense |
| 10 min | Exercice A |
| 80 min | Exercice C : fil rouge, étape 7 |
| 10 min | PR, merge, puis relecture avec Claude |

---

## 1. Le problème

À la séance 4, un POST avec un ISBN invalide renvoyait sans doute une **500** avec une trace technique. C'est mauvais pour deux raisons :
- le client ne sait pas que **c'est sa faute** (ça devrait être une 400) ;
- une 500 peut **laisser fuiter** du SQL, des noms de tables ou une stack trace.

Mauvaise solution : un `try/catch` dans **chaque** action de **chaque** contrôleur.
Bonne solution : **un seul endroit** qui traduit chaque exception en réponse HTTP.

## 2. La chaîne de traduction

```
Domain          →  DomainException (règle métier violée)
Application     →  NotFoundException, ConflictException (règles applicatives)
Infrastructure  →  SqlException  ──traduite en──►  ConflictException / DataStoreUnavailableException
Api             →  GlobalExceptionHandler : exception → code HTTP + ProblemDetails
```

### Infrastructure : ne pas laisser sortir `SqlException`

Les couches supérieures ne doivent **pas** dépendre de `Microsoft.Data.SqlClient`. On traduit donc l'erreur SQL en exception de l'**Application** :

```csharp
internal static class SqlExceptionTranslator
{
    public static Exception Translate(SqlException ex) => ex.Number switch
    {
        2627 or 2601 => new ConflictException("Une donnée identique existe déjà.", ex),   // UNIQUE / index unique
        547          => new ConflictException("Donnée référencée ou contrainte violée.", ex), // clé étrangère, CHECK
        -2 or 1205   => new DataStoreUnavailableException("Base occupée, réessayez.", ex),  // timeout, deadlock
        _            => new PersistenceException("Erreur d'accès aux données.", ex)
    };
}
```

C'est le **filet de sécurité** dont parlait le prof : même si le use case vérifie déjà l'unicité, deux requêtes simultanées peuvent passer le contrôle. C'est alors l'index unique de la base qui tranche.

### Api : `IExceptionHandler` + ProblemDetails

```csharp
public sealed class GlobalExceptionHandler(IProblemDetailsService problemDetails, ILogger<GlobalExceptionHandler> logger)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext http, Exception exception, CancellationToken ct)
    {
        var (status, title) = exception switch
        {
            DomainException   => (400, "Requête invalide"),
            NotFoundException => (404, "Introuvable"),
            ConflictException => (409, "Conflit"),
            DataStoreUnavailableException => (503, "Service indisponible"),
            _                 => (500, "Erreur interne")
        };
        if (status >= 500) logger.LogError(exception, "Erreur serveur");
        else logger.LogWarning("Erreur client {Status} : {Message}", status, exception.Message);

        http.Response.StatusCode = status;
        return await problemDetails.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = http,
            ProblemDetails = { Status = status, Title = title,
                               Detail = status < 500 ? exception.Message : null }   // 5xx : on se tait
        });
    }
}
// Program.cs
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();      // en PREMIER dans le pipeline
```

Les règles du prof, écrites dans son code :
- on **classe** l'erreur : faute du client (4xx) ou du serveur (5xx) ;
- **4xx : on explique** avec un message écrit par nous. **5xx : on se tait**, pour éviter une fuite d'infos ;
- on **journalise tout**, mais pas au même niveau ;
- *« Pour gérer un nouveau cas, on ajoute une ligne ici, nulle part ailleurs. »*
- Les contrôleurs n'ont **aucun try/catch**.

**ProblemDetails** (RFC 9457) est le format JSON standard des erreurs : `type`, `title`, `status`, `detail`, `traceId`.

## 3. Les transactions

Le prof en a donné la définition le 26/11 : une transaction garantit qu'un ensemble d'opérations se fait **entièrement ou pas du tout**. Son exemple : supprimer une commande **et** ses lignes de commande.

```csharp
using var connection = _connectionFactory.Create();
connection.Open();
using var transaction = connection.BeginTransaction();
try
{
    var bookId = await connection.ExecuteScalarAsync<int>(insertBookSql, book, transaction);
    foreach (var authorId in authorIds)
        await connection.ExecuteAsync(insertBookAuthorSql, new { BookId = bookId, AuthorId = authorId }, transaction);
    transaction.Commit();       // tout est validé
}
catch
{
    transaction.Rollback();     // rien n'est gardé
    throw;
}
```

- ⚡ **Chaque** commande doit recevoir le paramètre `transaction`, sinon elle s'exécute en dehors.
- *(Version du cours à confirmer : le prof montrera peut-être `TransactionScope`, ou un pattern « Unit of Work ».)*
- **Dans le projet d'examen**, une réservation pour 5 personnes, ou un changement d'avion qui touche le vol et son coût, sont des cas typiques de transaction.

---

## Questions de défense

1. Pourquoi ne pas mettre de `try/catch` dans chaque contrôleur ?
2. Pourquoi traduire `SqlException` dans l'Infrastructure plutôt que dans l'Api ?
3. Que signifient les erreurs 2627, 2601 et 547 ?
4. Une `DomainException` donne quel code HTTP ? Une `ConflictException` ? Pourquoi ?
5. Pourquoi le détail d'une erreur 500 n'est-il pas renvoyé au client ?
6. Le use case vérifie déjà que l'ISBN n'existe pas. Pourquoi garder l'index unique **et** la traduction 2601 ?
7. Qu'est-ce qu'une transaction ? Donne un cas du projet d'examen qui en demande une.
8. Tu as oublié de passer `transaction` à la 2e commande. Que se passe-t-il ?

<details><summary>Éléments de réponse</summary>

1. Duplication, oublis, incohérences. Un seul point de traduction rend la politique d'erreurs lisible et testable.
2. Pour que les couches supérieures ne dépendent pas de SQL Server : l'Application ne connaît que ses propres exceptions.
3. Violation d'une contrainte UNIQUE (2627), violation d'un index unique (2601), clé étrangère ou CHECK (547).
4. 400 : le client a envoyé une donnée invalide. 409 : la donnée entre en conflit avec l'état actuel.
5. Il pourrait révéler du SQL, des noms de tables ou une stack trace. On le journalise côté serveur, et le `traceId` fait le lien.
6. Entre la vérification et l'insertion, une autre requête peut insérer le même ISBN : la base est le filet de sécurité.
7. Tout ou rien. Par exemple, une réservation et ses passagers, ou un changement d'avion avec la mise à jour du coût du vol.
8. Elle s'exécute hors de la transaction : un rollback ne l'annulera pas.
</details>

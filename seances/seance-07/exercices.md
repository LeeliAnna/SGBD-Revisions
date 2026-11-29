# Séance 7 (weekend 4) — Exercices

> ⚠️ Séance provisoire, à ajuster après les cours sur les erreurs et les transactions. Le code va dans **ton repo d'exercices**.

---

## A. Classer les erreurs (10 min)

Pour chaque situation, donne l'**exception levée**, la **couche** qui la lève et le **code HTTP** final :

| Situation | Exception | Couche | HTTP |
|---|---|---|---|
| ISBN de 12 chiffres | | | |
| GET d'un livre qui n'existe pas | | | |
| ISBN déjà présent (détecté par le use case) | | | |
| ISBN déjà présent (détecté par l'index unique, requêtes simultanées) | | | |
| Supprimer un auteur encore lié à un livre | | | |
| SQL Server éteint | | | |
| `NullReferenceException` dans un use case | | | |
| *(projet)* Annuler une réservation la veille du départ (R-16) | | | |
| *(projet)* 6 passagers dans une réservation (R-20) | | | |

---

## C. Fil rouge — étape 7 (80 min)

Issue : **« Étape 7 : gestion globale des erreurs et transactions »**.

### C1. Traduction des erreurs SQL (15 min)

1. Dans Application, `Exceptions/` contient :
   - `PersistenceException` (classe de base) ;
   - `ConflictException` ;
   - `DataStoreUnavailableException` ;
   - `NotFoundException` (déjà là).
2. Dans Infrastructure, un `SqlExceptionTranslator`. Chaque méthode du repository attrape **uniquement** les `SqlException` et relance la version traduite.

<details><summary>Indice : éviter de répéter le try/catch dans chaque méthode</summary>Le prof a une méthode <code>SqlErrorTranslator.RunAsync(async () =&gt; { … })</code> qui enveloppe le code. Regarde <code>Pubs.Infrastructure/Persistence/SqlErrorTranslator.cs</code> pour l'<strong>idée</strong>, puis écris ta version.</details>

### C2. Le gestionnaire global (25 min)

1. `Api/ExceptionHandling/GlobalExceptionHandler` implémente `IExceptionHandler`.
2. Il classe les exceptions (tableau de la fiche), répond en ProblemDetails et **ne révèle rien sur une 5xx**.
3. Le branchement dans `Program.cs` : `AddProblemDetails`, `AddExceptionHandler`, `UseExceptionHandler` **en premier**.
4. Retire **tous** les `try/catch` et les tests de `null` devenus inutiles dans le contrôleur.
5. Rejoue le POST invalide de la séance 4 : tu dois maintenant obtenir une **400** propre.

👉 Commit.

### C3. Tests (20 min)

- `SqlExceptionTranslator` : le prof teste la classification directement. Rends `Classify`/`Translate` `internal` et utilise `InternalsVisibleTo` pour le projet de tests.
- `GlobalExceptionHandler.Classify` : une `[Theory]` qui associe chaque exception à son code.
- Un test d'infrastructure : un ISBN en double doit lever **`ConflictException`**, et non plus `SqlException`.

👉 Commit.

### C4. Une transaction (20 min)

1. Crée `CreateBookWithAuthorsUseCase` : il crée un livre **et** ses liens vers des auteurs existants, en **une seule transaction**.
2. Test d'infrastructure : si un des `AuthorId` n'existe pas (erreur 547), **le livre ne doit pas exister** après l'échec.

👉 Commit, push, puis PR.

<details><summary>Indice : où vit la transaction ?</summary>Le plus simple : dans une méthode du repository, <code>AddWithAuthorsAsync(book, authorIds)</code>, qui ouvre la transaction. La façon de le faire au niveau du use case (Unit of Work) sera sans doute vue en cours.</details>

---

## ✅ Checklist

- [ ] Aucun `try/catch` dans les contrôleurs
- [ ] Aucune `SqlException` ne sort de l'Infrastructure
- [ ] 4xx expliquées, 5xx muettes, tout est journalisé
- [ ] La transaction est prouvée par un test (rollback vérifié)
- [ ] Tableau de l'exercice A complété
- [ ] Relecture demandée à Claude

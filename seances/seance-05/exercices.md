# Séance 5 (weekend 2) — Exercices

> On continue dans `LibraryApi`. Le code va dans **ton repo d'exercices**.

---

## A. Du cahier des charges aux use cases (10 min)

Prends les règles **R-12 à R-21** du projet d'examen ([`projet/README.md`](../../projet/README.md)).

1. Liste les **use cases** que tu en tires, avec des noms de classes : `SearchFlightsUseCase`, `CreateBookingUseCase`…
2. Pour chaque use case, note les **règles R-xx** qu'il applique.
3. Pour chaque règle, classe-la : vérifiée dans le **Domain** (dans `Create`) ou dans le **use case** (parce qu'elle a besoin de la base) ?

<details><summary>Indice</summary>« 5 personnes au maximum » ne dépend que de la réservation : c'est du Domain. « Pas 2 réservations simultanées » demande de chercher les autres réservations : c'est le use case (avec le repository).</details>

Garde cette liste : elle servira de brouillon pour ton cahier des charges en janvier.

---

## B. Écrire un mock sur papier (5 min)

Pour tester `DeleteBookUseCase` (qui renvoie `false` si le livre n'existe pas), écris :
1. le `Setup` qui simule « le livre 42 n'existe pas » ;
2. l'assertion sur le résultat ;
3. le `Verify` qui prouve que la suppression n'a **pas** été demandée au repository.

---

## C. Fil rouge — étape 5 : les use cases (75 min)

Issue : **« Étape 5 : pattern use case »**.

### C1. Le domaine passe à `Create` (15 min)

1. `Book` : constructeur **privé** et méthode statique `Create(...)`, avec les mêmes règles qu'à la séance 4.
2. Adapte tes tests du domaine avec un helper `CreateWith(...)` qui ne change qu'un paramètre.
3. Ajoute les tests **aux limites** : 200 et 201 caractères, 12, 13 et 14 chiffres.

👉 Commit.

### C2. Les use cases (30 min)

Dans `Application/Books/`, remplace `BookService` par :
- `GetAllBooksUseCase`
- `GetBookByIdUseCase` : **lève** une `NotFoundException` (exception de l'Application) au lieu de renvoyer `null` ;
- `CreateBookUseCase` : `Book.Create`, puis une **règle applicative « ISBN déjà existant »** qui lève une `ConflictException`, puis l'ajout ;
- `UpdateBookUseCase`, `DeleteBookUseCase`.

Ajoute aussi :
- `BookDto` avec un champ calculé `DisplayTitle` = « Titre (année) » ;
- `BookMapping.ToDto()` ;
- `DependencyInjection.AddApplication()`.

Le contrôleur reçoit les use cases et appelle leur `ExecuteAsync`.

👉 Un commit par use case, c'est un bon réflexe pour l'historique.

<details><summary>Indice : où mettre ConflictException et NotFoundException ?</summary>Ce ne sont pas des règles du domaine (elles dépendent de l'état de la base), mais elles ne sont pas techniques non plus : elles vont dans <code>Application/Exceptions</code>.</details>
<details><summary>Indice : vérifier l'existence d'un ISBN</summary>Ajoute <code>ExistsByIsbnAsync(string isbn, CancellationToken ct)</code> à <code>IBookRepository</code>, avec son fichier <code>.sql</code> : <code>SELECT CASE WHEN EXISTS(...) THEN 1 ELSE 0 END</code>.</details>

### C3. Les tests avec Moq (30 min)

Ajoute le package `Moq` au projet de tests. Organise les tests en dossiers `Domain/`, `Application/Books/`…

Tests minimum :
- `GetAllBooksUseCase` : liste vide → liste vide ; 2 livres → 2 DTO corrects ;
- `GetBookByIdUseCase` : inexistant → `NotFoundException` ;
- `CreateBookUseCase` :
  - données invalides → l'exception du domaine, **et** `AddAsync` jamais appelé ;
  - ISBN existant → `ConflictException`, **et** `AddAsync` jamais appelé ;
  - cas valide → `AddAsync` appelé **une fois** ;
- `BookMapping` : `DisplayTitle` correct.

👉 Commit, push, puis PR.

---

## ✅ Checklist

- [ ] Plus de `BookService` : un use case par action
- [ ] `Book` ne peut être créé que par `Create`
- [ ] Aucun objet du domaine ne sort de l'Application : le contrôleur ne voit que des DTO
- [ ] Au moins 8 tests avec Moq, dont des `Verify(..., Times.Never)`
- [ ] Liste use cases ↔ règles du projet d'examen faite (exercice A)
- [ ] Relecture demandée à Claude

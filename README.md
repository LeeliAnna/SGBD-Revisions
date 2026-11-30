# SGBD — Révisions et fil rouge

Repo de rattrapage du cours **Programmation orientée SGBD** (C# / .NET 10 + SQL Server).
Objectif : réussir le **projet d'examen** (gestion des vols d'un aéroport, remise le **dimanche 30 mai 2027 à 23h**) et savoir **défendre** chaque ligne à l'oral.

👉 **Tout sur le projet : [`projet/README.md`](projet/README.md)** (règles métier R-01 à R-24, exigences techniques, livrables, questions à poser au prof)

## Règles du jeu

- **Je code tout à la main.** Pas de copier-coller depuis le repo du prof ni depuis mes anciens projets.
- **Workflow Git obligatoire** (le prof évalue l'historique, et le projet exige work items, branches et merge requests) : issue → branche → commits → push → pull request → merge dans `main`.
- Chaque séance = **fiche** (comprendre) + **exercices** (s'entraîner) + **étape du fil rouge** (construire).
- Après chaque séance : je fais relire mon code et je réponds aux questions « style défense ».

## Carte des notions

| Cours | Notions | Source |
|---|---|---|
| 1 oct. | Modèle, interface Repository, Fake, tests xUnit, workflow Git, CI | [résumé](sources/2026-10-01-repository-tests-git.md) |
| 8 oct. | SQL Server (collation, contraintes, index), ADO.NET, Factory, `appsettings.json` | [résumé](sources/2026-10-08-sqlserver-adonet-factory.md) |
| 15 oct. | SQL incorporé, procédures stockées, Docker + Testcontainers | [résumé](sources/2026-10-15-sql-embarque-procedures-testcontainers.md) |
| 5 nov. | Web API, clean architecture (4 couches), injection de dépendances, Singleton / Scoped / Transient, async + `CancellationToken`, pattern Options, CRUD, règles métier dans le domaine | [résumé](sources/2026-11-05-webapi-clean-architecture-injection.md) |
| 19 nov. | Inversion de dépendance (l'interface appartient à la couche qui l'utilise), services à clé, **tests par couche** (xUnit, mocks, Testcontainers) | [résumé](sources/2026-11-19-clean-architecture-tests-par-couche.md) |
| 21 nov. (samedi, Teams) | **Pattern use case**, entité avec `Create` + exceptions du domaine, DTO + mapping, Moq, **Dapper** (alias SQL = propriétés), base pubs | [résumé](sources/2026-11-21-use-case-dapper-pubs.md) |
| 26 nov. | **Énoncé du projet d'examen** + récapitulatif théorique | [résumé](sources/2026-11-26-projet-examen-recap.md) |
| à venir | Dapper dans l'API (insert/update/delete), **transactions**, **gestion globale des erreurs**, Entity Framework, sécurité des endpoints (Auth0) | annoncé |

## Le fil rouge : `LibraryApp`

Une petite gestion de bibliothèque pour **apprendre chaque notion avant de l'appliquer au projet**. Les étapes 4 à 7 suivent la structure du prof (solution Pubs) :

| Étape | Notion | Ce que j'ajoute |
|---|---|---|
| 1 | Repository + tests | `Book`, `IBookRepository`, `FakeBookRepository`, tests xUnit |
| 2 | SQL Server + ADO.NET | table `Books`, `AdoNetBookRepository`, Factory, `appsettings.json` |
| 3 | SQL hors du code | fichiers `.sql` incorporés, procédure stockée, tests d'intégration (Testcontainers) |
| 4 | Clean architecture + Web API | projets Api / Application / Domain / Infrastructure / Tests, injection de dépendances, async |
| 5 | Pattern use case | `Book.Create` + exceptions du domaine, `GetAllBooksUseCase`, DTO + mapping, tests Moq |
| 6 | Dapper | `DapperBookRepository`, `Author` en N-N (multi-mapping), tests de l'infrastructure |
| 7 | Erreurs + transactions | gestionnaire global (`ProblemDetails`), traduction des `SqlException`, transaction |

## Planning

**Semaine de vacances : 3 × 2h** (les bases : indispensables pour comprendre la suite)

- [ ] Séance 1 — Fondations : repository, fake, tests xUnit, workflow Git → [`seances/seance-01`](seances/seance-01)
- [ ] Séance 2 — SQL Server, ADO.NET, Factory, `appsettings.json` → [`seances/seance-02`](seances/seance-02)
- [ ] Séance 3 — SQL incorporé, procédure stockée, Docker + Testcontainers → [`seances/seance-03`](seances/seance-03)

**Décembre : 2h par weekend** (rattraper les cours de novembre)

- [ ] Weekend 1 (séance 4) — Clean architecture + Web API + injection de dépendances → [`seances/seance-04`](seances/seance-04)
- [ ] Weekend 2 (séance 5) — Pattern use case, domaine qui valide, DTO, tests avec Moq → [`seances/seance-05`](seances/seance-05)
- [ ] Weekend 3 (séance 6) — Dapper, auteurs en N-N, tests par couche → [`seances/seance-06`](seances/seance-06)
- [ ] Weekend 4 (séance 7) — Gestion globale des erreurs + transactions *(provisoire, à ajuster après les cours)* → [`seances/seance-07`](seances/seance-07)

**Janvier : le cahier des charges du projet**

- [ ] Use cases et règles avec identifiants (à partir de [`projet/README.md`](projet/README.md))
- [ ] Schéma entité-association (Looping ou draw.io), à montrer au prof en début de cours
- [ ] Choix techniques : front, Dapper ou EF, SQL Server, Auth0

**De février à mai : coder le projet**

- [ ] Une branche par work item, tests et couverture dans la CI, Auth0
- [ ] Permanences du samedi (10h-12h) pour les questions
- [ ] **30 mai, 23h : remise sur Moodle**

## À préparer

- [ ] Docker Desktop installé (indispensable pour la séance 3)
- [ ] Installer la base **pubs** dans SQL Server (script dans la conversation du cours, base nommée exactement `pubs`)
- [ ] Looping (outil de schéma EA, en .zip sur Teams) ou draw.io
- [ ] Décider : projet seul·e ou à 2 ?
- [ ] Transcrire les prochains cours au fil de l'eau (aucun cours manquant à ce jour : pas de cours les 22 et 29 oct. ni le 12 nov.)

## Mon code

Ce repo contient le **cours** : planning, fiches et consignes. Le **code** des exercices et du fil rouge `LibraryApp` est dans un repo séparé :

- Repo d'exercices : https://github.com/LeeliAnna/LibraryApp (local : `C:\Users\admin\source\repos\SGBD-Exercices`, branche principale `master`)

Sur chaque PC, les deux repos sont côte à côte dans `C:\Users\admin\source\repos`.

## Autre cours

- Révisions Web (séparé) : https://github.com/LeeliAnna/WEB-Revisions

## Sources

- **Repo du prof** : https://github.com/VFIBXL/SGBD2026_DemoRepo

  Pour l'avoir en local sur un nouveau PC (à côté de ce repo, sans le mélanger) :
  ```powershell
  cd C:\Users\admin\source\repos
  git clone https://github.com/VFIBXL/SGBD2026_DemoRepo.git
  ```
  Pour récupérer ses nouveautés après un cours :
  ```powershell
  cd C:\Users\admin\source\repos\SGBD2026_DemoRepo
  git pull
  ```
- Résumés de cours : [`sources/`](sources) (1, 8, 15 oct. ; 5, 19, 21, 26 nov.)
- Énoncé du projet : [`projet/README.md`](projet/README.md)
- [`CLAUDE.md`](CLAUDE.md) : contexte et consignes pour les sessions Claude (sur tous mes PC)

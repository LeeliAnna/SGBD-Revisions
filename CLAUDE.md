# CLAUDE.md — SGBD-Revisions

Repo de rattrapage du cours **Programmation orientée SGBD** (EPHEC, 2026-2027) : C# / .NET 10 + SQL Server.
Ce fichier sert de mémoire partagée entre les sessions Claude, sur tous mes PC. **Le tenir à jour** à chaque évolution importante.

## Contexte

- J'ai pris du retard et je reprends tout depuis le début.
- **Examen** : le projet « Gestion des vols d'un aéroport et réservations », tout est dans `projet/README.md`. Remise sur Moodle le **dimanche 30 mai 2027 à 23h** (sources, cahier des charges, script DB), puis un oral d'1h. Seul·e ou à 2. Backend .NET, clean architecture, pattern use case, Auth0, tests + couverture dans la CI, Git avec work items et merge requests. Je dois comprendre et savoir expliquer chaque ligne.
- Le cahier des charges doit refléter exactement le code (*« ce qui est dans l'analyse doit se trouver dans le code, et inversement »*). Les règles métier sont numérotées R-01 à R-24 dans `projet/README.md` : réutiliser ces identifiants.
- Le prof évalue aussi **l'historique Git** (issues, branches, PR) : *« montrez-moi vos lignes du temps »*.
- **Temps disponible** : environ 2h par semaine pour ce cours (2h par jour le weekend, partagées avec le cours Web). Pendant les vacances, 6h sur la semaine.
- Le cours Web a son propre repo, https://github.com/LeeliAnna/WEB-Revisions (local : `C:\Users\admin\source\repos\WEB-Revisions`) : ne pas mélanger les deux.
- Ce repo-ci : https://github.com/LeeliAnna/SGBD-Revisions

## Règles pédagogiques (importantes)

- **Je code à la main** pour prendre les réflexes. Claude n'écrit **pas** le code des exercices ni du fil rouge à ma place.
- Claude explique, propose des exercices avec des **indices progressifs** (dans des `<details>`), **relit** mon code (pointer le problème et expliquer pourquoi, sans tout réécrire) et pose des **questions de défense**.
- Pas de corrigé complet dans les fiches : la correction se fait en relisant mon code.
- Réponses en français.

## Comment me répondre (important)

- **Les explications vont directement dans le repo**, sans attendre que je le demande. Quand j'ai besoin d'une explication de cours (une notion, un rappel, un défi), Claude l'écrit dans le fichier qui convient (`seances/seance-NN/…`), committe, puis dans le chat donne un **court résumé + le lien** vers le fichier. Je ne veux pas avoir à redemander « mets ça dans le repo ».
- Les **relectures de mon code** restent dans le chat (elles sont propres à mon code du moment), sauf si une notion générale en ressort : elle va alors aussi dans la fiche.
- **Pas de HTML dans le chat** (`<details>`, `<summary>`, `<code>`, `<strong>`…) : le chat l'affiche en texte brut avec les balises. Dans le chat, uniquement du Markdown simple ; les indices s'écrivent « Indice 1 : … », « Indice 2 : … ». Les `<details>` restent autorisés **dans les fichiers `.md`** du repo (ils s'affichent bien sur GitHub).

## Organisation des repos

- **Ce repo-ci = le cours** : `README.md` (planning), `seances/seance-NN/fiche.md` et `exercices.md`, `sources/` (résumés de cours).
- **Mon code** (exercices + fil rouge `LibraryApp`) est dans un **repo séparé** : https://github.com/LeeliAnna/LibraryApp, cloné dans `C:\Users\admin\source\repos\SGBD-Exercices` (racine Git ; la solution console est dans `LibraryApp/`, la future `LibraryApi` ira à côté). Branche principale : `main` (renommée depuis `master` le 1er décembre 2026). Repo public, ruleset « Build et Tests » sur `main` (PR + `build-and-test` requis). Pour une relecture : lire les fichiers, `dotnet build` puis `dotnet test`, et regarder l'historique Git (issues, branches, PR).
- Repo du prof : https://github.com/VFIBXL/SGBD2026_DemoRepo (cloné localement dans `C:\Users\admin\source\repos\SGBD2026_DemoRepo`). `prof-repo/` est une copie locale ignorée par Git.
- Ancien travail : `C:\Users\admin\source\repos\Ephec_SGBD` contient déjà le devoir `Manager` (fake, ADO.NET, Testcontainers). C'est pour ça que le fil rouge porte sur un autre domaine : la bibliothèque (`Book`, puis `Author` en N-N).

## Sources

- `sources/AAAA-MM-JJ-sujet.md` : résumés de cours générés depuis mes transcriptions (outil « Transcriptor »). Format : en-tête, résumé, plan, points clés, fiches, signaux examen 🎯, infos pratiques, lexique, quiz, zones d'ombre.
- Cours transcrits : 1, 8 et 15 octobre ; 5, 19, 21 (samedi, Teams) et 26 novembre. Les cours ont lieu le **jeudi**.
- Pas de cours le 22 octobre, le 29 octobre ni le 12 novembre (confirmé).
- Projet seul·e ou à 2 : **pas encore décidé**.
- Prochains cours annoncés : Dapper dans l'API (insert/update/delete), transactions, gestion globale des erreurs, puis Entity Framework et sécurité. Dernier cours le 25 février 2027.
- Documents bruts : `C:\Users\admin\Downloads\SGBD - Sources` (transcripts, énoncé `projet sgbd.docx`, notes `explications.docx`, exemple de cahier des charges `Cdc-FifaManager…pdf`).

## Quand je donne un nouveau transcript

1. Lire le résumé `.md` (et `transcription.txt` en cas de doute), puis le **copier** dans `sources/` sous la forme `AAAA-MM-JJ-sujet.md`.
2. Croiser avec le repo du prof (`git pull` puis `git log`) pour retrouver le code de la séance.
3. Mettre à jour la carte des notions et le planning du `README.md`. Si nécessaire, réécrire les fiches déjà prévues qui s'appuyaient seulement sur le code du prof.
4. Créer ou ajuster `seances/seance-NN/fiche.md` et `exercices.md`, sur le modèle de la séance 1 (déroulé de 2h, fiche, questions de défense, exercices A/B/C avec indices, étape du fil rouge, checklist).
5. Signaler les 🎯 signaux examen du prof dans la fiche.
6. Committer (message en français), puis demander avant de pousser.

## Environnement (PC principal)

- .NET SDK 9 et 10, instance SQL Server `EPHEC_SGBD`, Git. Pas de `gh` CLI.
- Docker Desktop **à installer** avant la séance 3 (Testcontainers).

## Avancement

- [x] Séance 1 préparée (fiche + exercices)
- [ ] Séance 1 faite : étape 1 du fil rouge mergée (PR #2 de LibraryApp, 18 tests). Défi CI fait (PR #4 et #6 : `dotnet.yml`, ruleset actif sur `main`, test rouge puis vert ; le merge bloqué n'a pas encore été vu en direct car la PR #6 a été ouverte après les deux commits). Reste : la factorisation de `Program.cs` (titres et affichages dupliqués)
- [x] Séances 2 à 7 préparées : 2 ADO.NET/Factory, 3 SQL incorporé/Testcontainers, 4 clean archi/API/DI, 5 use case/DTO/Moq, 6 Dapper/N-N/tests par couche, 7 erreurs/transactions
- [ ] **Séance 7 provisoire** : à réajuster dès que les transcripts des cours sur la gestion globale des erreurs et les transactions arrivent
- [ ] Séances 2 à 7 faites
- [ ] Janvier : cahier des charges du projet. Février à mai : code du projet.

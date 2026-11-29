| Champ | Valeur |
|---|---|
| Matière | SGBD / développement backend .NET (intitulé exact de l'UE à préciser) |
| Thème de la séance | Présentation du projet d'examen (gestion des vols d'un aéroport), puis rappel théorique : accès aux données, injection de dépendance, clean architecture |
| Durée | 2 h 33 d'enregistrement (cours de [00:13] à [02:33]) |
| Densité du cours | moyenne |
| Fiabilité de la transcription | moyenne |

### 2. Résumé exécutif

La séance se divise en deux parties. La première pose le cahier des charges du projet qui sert d'unique évaluation de l'UE : une application de gestion des vols d'un aéroport et de réservation. Côté compagnies, elle couvre les aéroports, les lignes avec ou sans escales, les horaires, la flotte d'avions, le chiffre d'affaires et le coût des vols, ainsi que les retards répercutés en cascade. Côté clients, elle couvre la recherche de vols, la réservation pour cinq personnes au maximum identifiées par leur numéro national, la modification taxée, l'annulation remboursée selon un barème et le remboursement des retards. Le professeur fixe ensuite les contraintes techniques. Le backend en .NET est obligatoire, tout comme la clean architecture, le pattern use case, Git avec merge requests, les tests avec couverture de code et l'authentification Auth0. Le cahier des charges est obligatoire et les modalités de remise et d'oral sont précisées. La règle centrale est qu'avec le cahier des charges, un développeur doit savoir quoi faire. Tout ce qui est dans l'analyse doit se retrouver dans le code, et inversement. La seconde partie récapitule la théorie vue depuis le début de l'année. Elle passe par ADO.NET, Dapper et Entity Framework, puis la notion de transaction et le repository. Elle aborde ensuite l'injection de dépendance (`AddScoped`, `AddSingleton`), la découpe API / Application / Domaine / Infrastructure, les DTO et l'inversion de dépendance. Elle se termine sur les tests et les limites du pattern use case. Cette architecture servira jusqu'à la fin du cours et se retrouve dans tous les langages modernes.

### 3. Plan du cours

```
1. Ouverture de la séance [00:13]
2. Projet d'examen : règles métier [00:15]
   2.1 Choix du thème : gestion des vols d'un aéroport [00:16]
   2.2 Partie compagnie–aéroport : lignes, flotte, coûts, retards [00:18]
   2.3 Partie clients : recherche, réservation, annulation, remboursements [00:30]
   2.4 Gestion des bagages [00:43]
3. Projet d'examen : exigences techniques et modalités [00:45]
   3.1 Front libre, back .NET, DB, clean architecture, pattern use case [00:45]
   3.2 Remise, oral, seconde session, groupes [00:48]
   3.3 Contenu du cahier des charges, ligne directrice analyse ↔ code [00:55]
   3.4 IA, Git, tests, authentification Auth0 [01:01]
   3.5 Taux de réussite et travail personnel [01:14]
   3.6 Exemple de cahier des charges (FIFA manager) [01:21]
   3.7 Encadrement et outils de modélisation (draw.io, Looping) [01:31]
4. Rappel théorique [01:36]
   4.1 Accès aux données : ADO.NET, Dapper, Entity Framework, transactions [01:37]
   4.2 Repository et chaîne de connexion [01:41]
   4.3 Injection de dépendance [01:43]
   4.4 Web API, contrôleurs, clean architecture, DTO [01:47]
   4.5 Program.cs, Scoped / Singleton, équivalent Spring Boot [01:56]
   4.6 Inversion de dépendance [02:03]
   4.7 Transformation en DTO et listes d'objets [02:10]
   4.8 Comparaison avec Spring Boot, client de l'API [02:17]
   4.9 Tests backend et frontend [02:24]
   4.10 Limites du pattern use case, programme des prochaines séances [02:28]
```

### 4. Points clés par thème

#### Projet — partie compagnie–aéroport

- L'application gère plusieurs **aéroports** situés dans des pays différents. Chaque compagnie est rattachée à un ou plusieurs aéroports. [00:18]
- Chaque compagnie possède des **lignes**, définies par un aéroport de départ et un aéroport d'arrivée, en vol direct ou avec escales. [00:18]
- Chaque ligne a ses horaires pour le mois. Un même vol peut avoir lieu plusieurs fois par jour. [00:20]
- Chaque compagnie possède une flotte d'avions à gérer (achat, rattachement à la compagnie). Chaque avion a un nombre de places par classe : affaires, première classe et économie. [00:21]
- Si un avion prévu est indisponible, il faut en attribuer un autre de la même compagnie, avec au minimum les mêmes caractéristiques. [00:22]
- Le **chiffre d'affaires** d'un vol est la somme des réservations réalisées. Le **coût** d'un vol est défini au niveau de la ligne. Il peut subir un supplément en pourcentage, par exemple 3 ou 4 % en cas de changement d'avion. Le CA reste alors inchangé. [00:24]
- Les retards au décollage et à l'atterrissage sont gérés. Pour un vol direct, c'est l'aéroport cible qui indique le retard. Si un avion fait plusieurs rotations dans la journée, avec 30 minutes entre chaque rotation, un retard d'une heure se répercute **en cascade** sur les rotations suivantes. [00:27]
- Une avance ou un retard rattrapé doit aussi être signalé. Les retards se répercutent dans les deux sens. [00:29]

> **En une phrase :** la partie compagnie gère aéroports, lignes, flotte et vols. L'essentiel métier tient au remplacement d'avion, au coût majoré en pourcentage et à la répercussion des retards en cascade.

#### Projet — partie clients et réservations

- Le client cherche les vols disponibles d'après les dates aller et retour, le lieu de départ et la destination. [00:30]
- Il choisit son vol puis le gère ensuite grâce à un identifiant de type **GUID**. Un prix lui est proposé par classe, et ce prix est géré au niveau du vol. [00:31]
- S'il accepte, une simulation de paiement a lieu. Toute modification entraîne une taxe de X %, dont le pourcentage est fixé par la compagnie. [00:33]
- Délais : pas de modification dans les 5 jours avant le départ, pas de suppression dans le jour qui précède. Pour l'annulation, le remboursement diminue de 20 % par semaine. Il est de 100 % à plus de 5 semaines et de 80 % à 4 semaines. Le client perd tout à une semaine du départ. En cas de no-show, il perd 100 %. [00:34]
- En cas de retard, 2 % de la réservation sont remboursés par heure totale de retard, comptée en heures entières. Les escales entrent dans le calcul : 1 h de retard au départ plus 5 h d'attente de la correspondance donnent 6 h. [00:36]
- Un client ne peut pas avoir deux réservations simultanées. Il peut réserver pour 5 personnes au maximum sur un même vol. Les réservations sont à son nom et lui seul peut les annuler. [00:39]
- Chaque personne est identifiée par un **NISS** ⚠️ (transcrit : "NIS", "Nisvali", "à Nice") dont la validité doit être vérifiée par algorithme. La règle des vols concurrents s'applique aussi aux accompagnants, avec une vérification par le NISS. [00:40]
- Exigences complémentaires : création de compte et tableau public des arrivées et départs par aéroport. Une gestion des bagages a été ajoutée à la suggestion d'un étudiant : prix par valise et par personne, gestion des pertes (et des retards), « à discuter ». [00:42]

> **En une phrase :** la réservation client repose sur des règles de calcul (taxe, barème d'annulation, remboursement des retards) et de validation (délais, 5 personnes au maximum, NISS, absence de conflit).

#### Projet — exigences techniques et modalités

- Front libre (Windows Forms, web, Angular, Vue…). Le **backend** doit obligatoirement être en .NET. [00:45]
- Base de données au choix (SQL Server proposé). Accès aux données au choix : ADO.NET, Dapper ou Entity Framework. [00:46]
- La **clean architecture** est obligatoire, ainsi que le pattern use case dans la couche Application. [00:46]
- L'usage de Git est obligatoire (GitLab, GitHub, Azure DevOps…). Doivent y figurer les work items, leurs branches et les merge requests. [01:02]
- Les tests du backend sont obligatoires. Ils doivent tourner dans Git et s'accompagner d'une couverture de code. [01:03]
- Une authentification est demandée côté backend et frontend, via Auth0 et des JWT. Le rôle manager crée compagnies, avions, etc. Le rôle client accède aux API clients. La partie publique couvre le tableau des horaires et des retards. Le front s'adapte au rôle connecté. [01:06]
- L'IA est autorisée, à condition de comprendre ce qu'elle a généré : toute question à l'oral doit trouver une réponse. [01:01]
- Inutile de créer des écrans pour les tables de référence (avions, compagnies) : elles peuvent être alimentées directement en base. Seuls les cas business comptent : dashboards, retards en cascade, réservations, pourcentages. [00:53]

> **En une phrase :** backend .NET en clean architecture et use cases, testé et versionné sous Git, sécurisé par Auth0. L'évaluation porte sur les cas business.

#### Cahier des charges et ligne directrice

- Le cahier des charges contient au minimum les scénarios, les règles appliquées, les choix d'architecture et d'implémentation et le **schéma entité-association** de la base (notation Bachman ⚠️ (transcrit : "backman", "Pac-Man")). [00:55]
- Les use cases doivent être décrits, en UML ou en texte : aucune méthode d'analyse n'est imposée. Les use cases de l'analyse correspondent directement à ceux du pattern use case dans la couche Application. [00:58]
- S'y ajoutent une liste des règles, des maquettes d'écran et la liste des endpoints disponibles avec ce qu'ils font. [00:58]
- Principe directeur : « avec ce cahier des charges, le développeur doit savoir ce qu'il doit faire ». [01:04]
- Ce qui est dans l'analyse doit se trouver dans le code (et dans la DB), et inversement. Une règle de l'analyse non implémentée, ou une règle du code absente de l'analyse, est une faute. [01:05]
- La structure d'exemple (FIFA manager) comprend les fonctions attendues, l'analyse fonctionnelle (use cases) et les contraintes. Celles-ci se répartissent en règles de structure, de validation (ex. nombre de places par classe) et de calcul (ex. pourcentages). Viennent ensuite le schéma EA, le schéma relationnel, l'analyse technique (couches) et les scénarios business. [01:22]
- Le document reste **high level** : ni SQL, ni C#, ni Java. Chaque règle porte un identifiant, que les écrans et les use cases citent au lieu de la réécrire. [01:25]
- Choix différents de ceux du professeur acceptés, pourvu qu'ils soient cohérents et écrits dans le cahier des charges. [01:28]

> **En une phrase :** le cahier des charges est le ciment du projet. Il doit suffire à un développeur, et l'analyse et le code doivent se refléter exactement.

#### Accès aux données et injection de dépendance

- Trois technologies d'accès aux données : **ADO.NET** (vu en premier), Dapper (commencé la semaine passée) et Entity Framework (à venir). ADO.NET est « la mère de tous les autres » : Dapper et Entity Framework l'utilisent. [01:37]
- Fonctions de base à maîtriser pour tout accès aux données : créer une connexion, se connecter, faire un SELECT, écrire des queries dynamiques (paramètres `@id`), des INSERT / UPDATE / DELETE, et gérer les erreurs. [01:38]
- Une transaction garantit qu'un ensemble d'opérations se fait entièrement ou pas du tout. Exemple : supprimer une commande et ses lignes de commande. Ce point reste à voir. [01:40]
- Le repository isole l'accès à la base. La chaîne de connexion est placée dans le fichier JSON de configuration et lue pour le repository. [01:41]
- **Injection de dépendance** : on ne fait pas de `new`, le système crée et gère les instances. Elles sont reçues par le constructeur : le use case reçoit le repository, le contrôleur reçoit le use case. [01:43]
- En .NET, l'injection exige un enregistrement préalable par `AddScoped` ou `AddSingleton`, dans `Program.cs` ou une méthode `AddApplication`. Sans cela, elle ne fonctionne pas. [01:45]
- `AddScoped` crée une nouvelle instance à chaque requête HTTP, ce qui a été vérifié en debug. `AddSingleton` crée une instance globale au projet, comme la fabrique de connexions `IDbConnectionFactory` / `SqlConnectionFactory`. [01:57]
- Spring Boot obtient le même résultat avec des annotations (`@Service`, `@Repository`). [02:00]

> **En une phrase :** l'accès aux données passe par des repositories isolés, et le système injecte les instances enregistrées en Scoped ou Singleton, sans `new`.

#### Clean architecture, DTO, inversion de dépendance et tests

- La couche **Application** porte le business, c'est-à-dire les use cases. Le **Domaine** porte les entités, les objets métier. L'Infrastructure gère l'accès à l'extérieur (DB, envoi de mails, système de fichiers). L'API expose le tout, c'est « le front du backend ». [01:49]
- La solution compte 4 projets (Web API, Application, Infrastructure, Domaine), plus un projet de tests qui utilise une DB propre aux tests. [01:53]
- Des DTO circulent entre l'API et l'Application et entre l'Application et l'Infrastructure. Dans l'Application, on manipule des objets du domaine. [01:51]
- La transformation en DTO ne renvoie que l'utile, par exemple seulement l'ID, le nom et le prénom au lieu de toutes les propriétés. Elle peut aussi calculer, comme la concaténation nom + prénom. [02:12]
- Inversion de dépendance : l'Application définit les interfaces dont elle a besoin (ex. `IAuthorRepository`) et l'Infrastructure les implémente. C'est donc l'Infrastructure qui référence l'Application, et non l'inverse. `Program.cs` relie interface et implémentation. [02:04]
- Le client de l'API définit ses propres DTO d'après les JSON reçus. Il ne connaît pas le domaine du backend. [02:20]
- Tout est simulé dans les tests, sauf le repository qui interroge une vraie base. Le front se teste avec des endpoints simulés (Cypress, ici 461 tests visuels en CI GitHub). Il n'existe pratiquement pas d'outil de test pour les interactions Windows Forms. [02:24]
- Le pattern use case devient lourd quand un contrôleur doit recevoir de nombreux use cases injectés (`GetAuthorById`, `GetAuthorByName`…). Une manière de réduire ces injections sera vue plus tard. [02:30]

> **En une phrase :** la clean architecture sépare les responsabilités, isole le domaine derrière des DTO et inverse la dépendance vers l'Infrastructure. Elle se retrouve dans tous les langages.

### 5. Fiches de révision

---

### 📌 FICHE 1 — Cahier des charges et ligne directrice analyse ↔ code
`Thème : Projet` · `Difficulté : ●○○` · `[01:04]`

**Définition**
> Le cahier des charges est un document d'analyse de haut niveau. Il doit permettre à un développeur de savoir ce qu'il doit faire sans autre explication. Tout ce qui figure dans l'analyse doit être implémenté dans le code et la base de données, et tout ce qui est dans le code doit figurer dans l'analyse.

**À retenir**
- Contenu minimal : scénarios, règles, choix d'architecture et d'implémentation, schéma entité-association. S'y ajoutent les use cases, la liste des règles, les maquettes d'écran et la liste des endpoints.
- Les règles sont classées (structure, validation, calcul) et identifiées. Écrans et use cases citent leur identifiant.
- Aucun SQL ni code dans le document. Il se concentre sur le business, pas sur les tables de référence.

**Formule / schéma**
$$ \text{Analyse} \iff \text{Code} + \text{DB} $$
*Écrit « en rouge et en gras » par le professeur dans l'énoncé.*

**Exemple donné en cours**
Exemple de cahier des charges « FIFA manager » (sur Teams) : fonctions attendues, analyse fonctionnelle par use cases, règles numérotées, schéma EA, schéma relationnel, analyse technique et scénarios business. Les règles de pourcentage du projet sont des règles de calcul. Le nombre de places par classe d'un avion relève d'une règle de validation.

**Piège fréquent** ⚡
Ajouter dans le code une règle absente de l'analyse, ou décrire une règle jamais implémentée. Autre erreur : détailler longuement des évidences (« une compagnie a plusieurs avions ») au lieu des cas business.

**Lien avec le reste du cours**
Les use cases de l'analyse deviennent directement les use cases de la couche Application (fiche 8). Le schéma EA sera discuté en début de chaque cours.

---

### 📌 FICHE 2 — Accès aux données en .NET : ADO.NET, Dapper, Entity Framework
`Thème : Accès aux données` · `Difficulté : ●●○` · `[01:37]`

**Définition**
> ADO.NET est la couche d'accès aux données de base de .NET. Dapper et Entity Framework s'appuient sur lui. Le repository isole cet accès du reste de l'application.

**À retenir**
- Fonctions incontournables : connexion, SELECT, query dynamique avec paramètres `@id`, INSERT / UPDATE / DELETE, gestion des erreurs.
- La chaîne de connexion est stockée dans le fichier JSON de configuration et lue pour le repository.
- Progression du cours : ADO.NET, puis Dapper, puis Entity Framework.

**Formule / schéma**
$$ \text{Entity Framework},\ \text{Dapper} \;\rightarrow\; \text{ADO.NET} \;\rightarrow\; \text{DB} $$

**Exemple donné en cours**
Dans les SELECT, on écrivait `@id` pour passer un paramètre : c'est la query dynamique. Le projet de démo utilise un `DapperAuthorRepository` ⚠️ (transcrit : "Dapper Auto-Repository", orthographe exacte à vérifier dans le code).

**Piège fréquent** ⚡
Interroger la DB directement depuis le contrôleur. C'est possible, mais ce n'est pas une architecture correcte.

**Lien avec le reste du cours**
Séance suivante : Dapper dans la Web API (INSERT, UPDATE, DELETE), transactions, gestion globale des erreurs. Entity Framework viendra ensuite.

---

### 📌 FICHE 3 — Transaction
`Thème : Accès aux données` · `Difficulté : ●●○` · `[01:40]`

**Définition**
> Une transaction regroupe plusieurs opérations d'écriture qui doivent toutes réussir ou être toutes annulées. C'est le « tout ou rien ».

**À retenir**
- Elle évite les incohérences entre tables liées.
- Elle concerne toute suite d'INSERT / UPDATE / DELETE dépendants.
- Notion annoncée, pas encore pratiquée.

**Formule / schéma**
$$ \text{DELETE}(\text{lignes}) \wedge \text{DELETE}(\text{commande}) \quad \text{ou rien} $$

**Exemple donné en cours**
Supprimer une commande oblige à supprimer ses lignes de commande, soit deux DELETE sur deux tables. Si l'un réussit et l'autre échoue, la base est incohérente. Il faut donc supprimer les deux ensemble.

**Piège fréquent** ⚡
Enchaîner les opérations sans transaction en supposant qu'elles réussiront toutes.

**Lien avec le reste du cours**
Sera mise en œuvre avec Dapper au prochain cours. C'est utile dans le projet, par exemple pour une réservation de plusieurs personnes.

---

### 📌 FICHE 4 — Injection de dépendance
`Thème : Architecture` · `Difficulté : ●●●` · `[01:43]`

**Définition**
> L'injection de dépendance consiste à ne jamais instancier soi-même ses dépendances avec `new`. Le système crée et gère les instances, préalablement enregistrées, et les fournit via le constructeur.

**À retenir**
- En .NET, il faut obligatoirement un enregistrement `AddScoped` ou `AddSingleton`, sinon l'injection est impossible.
- `AddScoped` crée une nouvelle instance par requête HTTP. `AddSingleton` crée une instance unique et globale.
- Le principe existe dans tous les langages modernes, par exemple Spring Boot avec `@Service` et `@Repository`.

**Formule / schéma**
$$ \texttt{services.AddScoped<IAuthorRepository, DapperAuthorRepository>()} $$
*Chaîne d'injection : `Program.cs` enregistre → le contrôleur reçoit le use case → le use case reçoit le repository.*

**Exemple donné en cours**
Une `IDbConnectionFactory` est enregistrée en singleton via `SqlConnectionFactory` : c'est toujours la même instance partout. Le repository d'auteurs et `GetAllAuthorsUseCase` ⚠️ (transcrit : "GetAllAutorUseCase") sont enregistrés en scoped. En debug, un point d'arrêt était atteint à chaque appel HTTP, ce qui prouve la création d'une nouvelle instance à chaque fois.

**Piège fréquent** ⚡
Un `new` dans le code n'est pas de l'injection de dépendance. Oublier l'enregistrement dans `Program.cs` empêche aussi l'injection.

**Lien avec le reste du cours**
C'est le mécanisme qui rend possible l'inversion de dépendance (fiche 7). Le grand nombre d'injections que demande le pattern use case sera traité plus tard.

---

### 📌 FICHE 5 — Clean architecture
`Thème : Architecture` · `Difficulté : ●●○` · `[01:48]`

**Définition**
> La clean architecture découpe le backend en couches aux responsabilités séparées. L'API expose, l'Application porte le business (use cases), le Domaine contient les objets métier et l'Infrastructure gère l'accès à l'extérieur.

**À retenir**
- La solution compte 4 projets (Web API, Application, Domaine, Infrastructure) plus un projet de tests.
- L'Infrastructure couvre la DB, l'envoi de mails et le système de fichiers.
- Elle est obligatoire dans le projet et sera utilisée jusqu'à fin février.

**Formule / schéma**
*Schéma draw.io : API (contrôleurs / endpoints) au sommet, puis Application (use cases), puis Domaine (entités). L'Infrastructure (repositories) est à part et implémente les interfaces de l'Application.*

**Exemple donné en cours**
Projet de démo « auteurs / livres » : un contrôleur d'auteurs expose des endpoints GET, POST, PATCH et DELETE (CRUD). Il appelle un use case, qui passe par le repository. Spring Boot a la même découpe : endpoints, puis service (= Application), puis repository, avec un mapper vers les DTO.

**Piège fréquent** ⚡
Croire qu'une variante de placement (mapper « un peu plus à gauche ou à droite ») change l'architecture. Le principe de base reste le même partout.

**Lien avec le reste du cours**
Elle s'appuie sur les DTO (fiche 6), l'inversion de dépendance (fiche 7) et le pattern use case (fiche 8).

---

### 📌 FICHE 6 — DTO (Data Transfer Object)
`Thème : Architecture` · `Difficulté : ●●○` · `[01:51]`

**Définition**
> Un DTO est un objet de transfert qui circule entre deux couches. Il ne contient que les données utiles au destinataire, si bien que les objets du domaine ne sortent pas de l'Application.

**À retenir**
- Des DTO circulent entre l'API et l'Application, et entre l'Application et l'Infrastructure.
- Dans l'Application, on manipule des objets du domaine.
- Le client de l'API définit ses propres DTO d'après le JSON reçu.

**Formule / schéma**
$$ \text{Domaine}\{\text{nom},\ \text{prénom},\ \text{date},\ \text{sexe},\dots\} \;\longmapsto\; \text{DTO}\{\text{id},\ \text{nom}+\text{prénom}\} $$

**Exemple donné en cours**
`ExecuteAsync` du use case récupère des auteurs (objets du domaine) et les transforme en DTO. Le DTO concatène le nom et le prénom du domaine en une seule propriété.

**Piège fréquent** ⚡
Remonter les objets du domaine jusqu'à l'API, avec des propriétés nulles ou inutiles.

**Lien avec le reste du cours**
Au prochain cours, on verra comment renvoyer des listes imbriquées (auteur avec ses livres).

---

### 📌 FICHE 7 — Inversion de dépendance
`Thème : Architecture` · `Difficulté : ●●●` · `[02:03]`

**Définition**
> Dans l'inversion de dépendance, la couche Application définit dans des interfaces les fonctionnalités dont elle a besoin, et l'Infrastructure les implémente. La dépendance va donc de l'Infrastructure vers l'Application, à l'inverse de l'intuition.

**À retenir**
- Intuition fausse : API → Application → Infrastructure.
- Réalité : API → Application et Infrastructure → Application, pour obtenir les interfaces à implémenter.
- `Program.cs`, au niveau le plus haut, fait le lien entre l'interface et l'implémentation.

**Formule / schéma**
$$ \text{API} \rightarrow \text{Application} \leftarrow \text{Infrastructure} $$
*Schéma refait sous draw.io : la flèche Application → Infrastructure est retournée.*

**Exemple donné en cours**
L'Application définit `IAuthorRepository` ⚠️ (transcrit : "IOTOR repository", "e-AutorRepository") avec les méthodes nécessaires, comme le get all. Le use case reçoit une instance de l'interface sans savoir comment elle est implémentée. Le repository Dapper de l'Infrastructure implémente obligatoirement toutes ses méthodes.

**Piège fréquent** ⚡
Faire référencer l'Infrastructure par l'Application. Une autre erreur est de chercher le lien entre interface et implémentation ailleurs que dans `Program.cs`.

**Lien avec le reste du cours**
Elle repose sur l'injection de dépendance (fiche 4). D'autres interfaces seront implémentées à la séance suivante.

---

### 📌 FICHE 8 — Pattern use case
`Thème : Architecture / Projet` · `Difficulté : ●●○` · `[00:47]`

**Définition**
> Le pattern use case découpe la couche Application en classes dédiées chacune à un cas d'utilisation métier. Ces classes reflètent les use cases décrits dans l'analyse.

**À retenir**
- Il est obligatoire dans la couche Application du projet.
- Use cases de l'analyse et use cases du code sont en lien direct, ce qui permet de vérifier qu'un use case applique bien une règle donnée.
- Sa limite : un use case par opération signifie de nombreuses injections dans un contrôleur.

**Formule / schéma**
$$ \text{Contrôleur}(UC_1, UC_2, \dots, UC_n) \quad n \text{ injections} $$

**Exemple donné en cours**
`GetAllAuthorsUseCase` est injecté dans le contrôleur d'auteurs. Ajouter `GetAuthorById` et `GetAuthorByName`, soit une dizaine de use cases, impose de les passer tous en injection de dépendance, ce qui devient lourd.

**Piège fréquent** ⚡
Sous-estimer le nombre d'injections dans un contrôleur riche. Une technique de réduction sera présentée.

**Lien avec le reste du cours**
Il fait le lien entre le cahier des charges (fiche 1) et la clean architecture (fiche 5).

---

### 6. Signaux examen 🎯

| Élément | Signal donné | Horodatage |
|---|---|---|
| « Avec ce cahier des charges, le développeur doit savoir ce qu'il doit faire » | *« je vais noter cette phrase parce qu'elle sera importante et ce sera votre ligne directrice »* | [01:04] |
| Analyse ↔ code : tout ce qui est dans l'un doit être dans l'autre | *« c'est en rouge et en gras »*, *« le ciment de tout ça »*, répété | [01:05] · [01:29] |
| L'oral porte sur les cas business (dashboards, retards en cascade, réservations, pourcentages) | *« c'est les cas business qui m'intéressent »* | [00:53] |
| Chaque membre du binôme doit pouvoir tout expliquer | *« chacun devra pouvoir tout expliquer »* | [00:50] |
| Comprendre le code généré par l'IA | *« il faut vraiment comprendre ce qui a été généré »* | [01:01] |
| Remise des sources, de l'analyse et du script DB | *« cette remise est obligatoire pour présenter l'oral »* | [00:49] |
| Clean architecture et pattern use case | *« obligatoire »*, *« comme ça, c'est clair »* | [00:46] |
| Git (work items, branches, merge requests), tests avec couverture | *« obligatoire »* | [01:02] · [01:03] |
| Queries dynamiques (`@id`) | *« ça c'est important »* | [01:39] |
| Injection de dépendance | *« un mot important »* ; *« je te regarde parce que c'est important »* | [01:43] · [01:59] |
| Clean architecture applicable partout | *« il faut vraiment la maîtriser »*, *« partout, partout »* | [02:15] · [02:17] |
| Fonctions attendues dans le cahier des charges | *« ça c'est important »* | [01:22] |

### 7. Informations pratiques

- **Évaluation** : uniquement le projet (gestion des vols d'un aéroport), présenté à l'oral.
- **Groupes** : 2 personnes au maximum. Chacun doit pouvoir tout expliquer.
- **Remise** : sources, analyse (cahier des charges) et script de la DB, le dimanche avant l'examen à 23 h. Date annoncée : 30 mai ⚠️ (transcrit : « 30 mai », « 3 juin », « 3 mai »). La remise conditionne l'accès à l'oral.
- **Oral** : par Teams, par équipe, depuis un PC des étudiants qui partagent leur écran. Durée d'une heure. Il comprend l'exécution du projet sur les différents cas de figure, puis une défense du code, de l'analyse et de la DB.
- **Seconde session** : même projet, présenté en août.
- **Taux de réussite** évoqué : environ 10 étudiants en première session et 10 en seconde, sur une quarantaine d'inscrits (39 connectés), soit environ 50 %.
- **Dernier cours** : le 25 février.
- **Documents** sur l'équipe Teams (dossier partagé, en lecture seule) : enregistrements des cours, support de cours, énoncé Word du projet (modifié au fil des séances), exemples de cahiers des charges (FIFA manager, et un autre très complet avec UML et BPMN à venir), document Word de récapitulatif théorique, Looping en .zip.
- **Outils de modélisation** conseillés : draw.io et Looping (exécutable gratuit, vérifier s'il existe une version plus récente).
- **Suivi du projet** : 15 à 30 minutes de discussion en début de chaque cours (schéma EA, questions sur le cahier des charges).
- **Permanences** : de février à mai, le samedi matin de 10 h à 12 h, par Teams, sur rendez-vous pris à l'initiative de l'étudiant.
- **Travail demandé** : refaire entièrement l'exercice de la semaine passée. Relire le document de récapitulatif et repérer les notions mal comprises.
- **Table des matières** : rappel des notions vues en début ou en fin de cours, à rappeler au professeur s'il l'oublie.
- **Prochain cours (jeudi)** : Dapper dans la Web API (INSERT, UPDATE, DELETE), transactions, gestion globale des erreurs, renvoi de listes d'objets. Ensuite viendront Entity Framework, puis la sécurité des endpoints.

### 8. Lexique

| Terme | Définition courte |
|---|---|
| AddScoped | Enregistrement .NET qui crée une nouvelle instance à chaque requête HTTP |
| AddSingleton | Enregistrement .NET qui crée une instance unique, globale au projet |
| ADO.NET | Couche d'accès aux données de base de .NET, sur laquelle reposent Dapper et Entity Framework |
| Analyse fonctionnelle | Partie du cahier des charges décrivant les use cases |
| Auth0 | Service externe d'authentification qui délivre des tokens et gère les rôles |
| Bachman ⚠️ | Notation de schéma entité-association citée en cours |
| BPMN | Business Process Model and Notation : modélisation des processus métier |
| Cahier des charges | Document d'analyse permettant au développeur de savoir ce qu'il doit faire |
| Chaîne de connexion | Paramètres de connexion à la DB, stockés dans le fichier JSON de configuration |
| Clean architecture | Découpe du backend en API, Application, Domaine et Infrastructure |
| Code coverage | Mesure de la part du code couverte par les tests |
| Contrôleur | Classe de la Web API qui expose les endpoints |
| CRUD | Opérations de création, lecture, mise à jour et suppression (POST, GET, PATCH, DELETE) |
| Cypress | Outil de test du front-end web qui simule les clics de l'utilisateur |
| Dapper | Bibliothèque légère d'accès aux données basée sur ADO.NET |
| Domaine | Couche des entités et objets métier |
| draw.io | Outil de dessin de schémas |
| DTO | Objet de transfert entre couches, limité aux données utiles |
| Endpoint | Point d'entrée de l'API appelable de l'extérieur via HTTP |
| Entity Framework | ORM .NET basé sur ADO.NET, au programme des prochaines séances |
| Escale | Arrêt intermédiaire d'une ligne aérienne entre départ et arrivée |
| GUID | Identifiant unique global, utilisé ici pour qu'un client retrouve sa réservation |
| Infrastructure | Couche d'accès à l'extérieur : DB, mails, système de fichiers |
| Injection de dépendance | Fourniture par le système d'instances enregistrées, sans `new` |
| Inversion de dépendance | L'Infrastructure implémente les interfaces définies par l'Application |
| JPA | Couche de persistance Java (Spring Boot) qui génère le SQL depuis le nom des méthodes |
| JWT | JSON Web Token : jeton d'authentification transportant l'identité et les rôles |
| Looping | Exécutable gratuit de modélisation (entité-association, UML) |
| Merge request | Demande de fusion d'une branche dans Git |
| NISS ⚠️ | Numéro d'identification national servant d'identifiant pour chaque passager |
| No-show | Passager absent à l'embarquement ; il perd 100 % de sa réservation |
| Program.cs | Point d'entrée de la Web API qui lit la configuration et enregistre les instances |
| Query dynamique | Requête SQL paramétrée (ex. `@id`) |
| Repository | Classe qui isole l'accès à la base de données |
| Rotation | Nouveau vol effectué par un même avion dans la journée |
| Schéma entité-association | Modèle conceptuel de la base de données |
| Singleton | Instance unique partagée par toute l'application |
| Spring Boot | Framework Java dont l'architecture est équivalente (annotations `@Service`, `@Repository`) |
| Table de référence | Table de données de base (avions, compagnies) ne nécessitant pas d'écran |
| Transaction | Ensemble d'opérations exécutées entièrement ou pas du tout |
| Use case (pattern) | Classe de la couche Application dédiée à un cas d'utilisation métier |
| Web API | Projet .NET exposant des contrôleurs HTTP, « front du backend » |
| Work item | Tâche définie dans l'outil Git, à laquelle on associe une branche |

### 9. Auto-évaluation

1. **Q :** Quelles sont les quatre couches de la clean architecture vues en cours ?
   <details><summary>Réponse</summary>API (exposition, contrôleurs), Application (business, use cases), Domaine (entités, objets métier), Infrastructure (accès à l'extérieur : DB, mails, système de fichiers).</details>

2. **Q :** Quel lien existe entre ADO.NET, Dapper et Entity Framework ?
   <details><summary>Réponse</summary>ADO.NET est la base, « la mère de tous les autres ». Dapper et Entity Framework l'utilisent.</details>

3. **Q :** Qu'est-ce qu'une transaction ? Donnez l'exemple du cours.
   <details><summary>Réponse</summary>Un ensemble d'opérations exécutées toutes ou aucune. Exemple : supprimer une commande et ses lignes de commande. Si un seul des deux DELETE réussit, la base devient incohérente.</details>

4. **Q :** Quelle différence entre `AddScoped` et `AddSingleton` ?
   <details><summary>Réponse</summary>`AddScoped` crée une nouvelle instance à chaque requête HTTP. `AddSingleton` crée une seule instance, globale au projet (ex. la fabrique de connexions).</details>

5. **Q :** Pourquoi un `new` dans le use case n'est-il pas de l'injection de dépendance ?
   <details><summary>Réponse</summary>Avec l'injection, c'est le système qui crée et gère l'instance, enregistrée au préalable par `AddScoped` ou `AddSingleton`, puis la fournit via le constructeur. Avec un `new`, on l'instancie soi-même.</details>

6. **Q :** Pourquoi transformer les objets du domaine en DTO avant de les renvoyer à l'API ?
   <details><summary>Réponse</summary>Pour ne renvoyer que les données utiles (ex. ID, nom + prénom concaténés) sans propriétés nulles ou inutiles, et pour ne pas exposer le domaine aux couches supérieures.</details>

7. **Q :** En quoi consiste l'inversion de dépendance et où se fait le lien interface / implémentation ?
   <details><summary>Réponse</summary>L'Application définit les interfaces dont elle a besoin (ex. `IAuthorRepository`) et l'Infrastructure les implémente. L'Infrastructure référence donc l'Application. Le lien se fait dans `Program.cs`, au niveau de l'API.</details>

8. **Q :** Quelle est la ligne directrice du projet concernant l'analyse ?
   <details><summary>Réponse</summary>Avec le cahier des charges, le développeur doit savoir ce qu'il doit faire. Tout ce qui est dans l'analyse doit être dans le code (et la DB), et inversement.</details>

9. **Q :** Un client réserve un vol avec escale. Le premier vol a 1 h de retard et la correspondance suivante part 5 h plus tard. Quel remboursement reçoit-il ?
   <details><summary>Réponse</summary>Le retard est compté en heures totales : 1 h + 5 h = 6 h. Il reçoit donc 2 % × 6 = 12 % de sa réservation.</details>

10. **Q :** Un avion assure plusieurs rotations dans la journée avec 30 minutes entre chacune, et prend 1 h de retard. Que doit faire l'application, et pourquoi faut-il plusieurs requêtes pour afficher 1000 auteurs et leurs livres avec un endpoint par auteur ?
    <details><summary>Réponse</summary>Rotations : le retard doit être répercuté en cascade sur les rotations suivantes, et une avance ou un retard rattrapé doit aussi être signalé. Auteurs : un appel pour la liste plus un appel par auteur, soit 1001 appels. Un endpoint renvoyant auteurs et livres d'un coup est moins coûteux pour le serveur.</details>

### 10. Zones d'ombre

- Le barème d'annulation est-il cohérent ? Remboursement de 100 % à plus de 5 semaines, 80 % à 4 semaines, avec 20 % de moins par semaine : on aurait 20 % à 1 semaine. Or le professeur dit aussi que le client « perd toute sa réservation » à une semaine. Il avait d'abord parlé de 10 % par semaine. Quelle est la règle exacte ?
- Les délais se cumulent-ils avec le barème ? Pas de modification 5 jours avant le départ et pas de suppression 1 jour avant : comment s'articulent-ils avec la perte totale à une semaine ?
- Quelle est la date exacte de remise ⚠️ (transcrit : « 30 mai », « 3 juin », « 3 mai ») ? Quelle est la date de l'oral : fin mai ou juin (« l'examen de mai, pas de juin ») ?
- Que signifie « il se fera par un de voir Bouddhol » ⚠️ à propos de l'oral [00:49] ? Est-ce une précision sur l'organisation (Teams, horaire) ?
- Les accompagnants sont-ils identifiés par le NISS ⚠️ (transcrit : "NIS", "Nisvali", "à Nice") ? Quel algorithme de validation faut-il implémenter ?
- Qui signale le retard au décollage (aéroport de départ ?) et à l'arrivée d'un vol avec escales ? Seul le cas du vol direct a été tranché : l'aéroport cible [00:27].
- Les 30 minutes entre rotations sont-elles un temps minimum fixe à paramétrer, ou une valeur d'exemple ?
- Quel est le périmètre attendu pour les bagages (retards, pertes, indemnisation) ? Il était annoncé « à discuter ».
- « Un utilisateur ne peut pas faire deux réservations en même temps » : cela vise-t-il deux vols qui se chevauchent dans le temps, ou deux réservations sur un même vol ?
- Le remboursement des retards compte en heures entières : comment arrondir un retard de 50 minutes ou de 1 h 30 ?
- Que veut dire « les gens de l'Effec » ⚠️ dans l'exemple de sécurisation des endpoints [02:29] ?
- Quel est l'outil ou le dépôt cité comme exemple de tests front, « IT Toolkit » ⚠️ (transcrit : "IT Toolkit") [02:26] ?
- Notation « Bachman » ⚠️ (transcrit : "backman", "Pac-Man") : est-ce la notation attendue pour le schéma EA, ou une simple option de Looping ?
- Le terme entendu « domaine Riven » ⚠️ [01:26] désigne-t-il le Domain-Driven Design ?
- Quel scope Spring Boot applique-t-il par défaut à `@Service` : singleton ou une instance par requête ? Le professeur a dit « il faudra vérifier ».
- Quels sont les noms exacts des classes du projet de démo (`IAuthorRepository` ou `IAutorRepository`, `GetAllAuthorsUseCase`, `DapperAuthorRepository`) ?
- Calendrier : le dernier cours est annoncé le 25 février, mais la fin de séance dit « il nous reste trois cours ». Ces trois cours concernent-ils seulement la période avant Noël ?
- Les autres supports de cours sont-ils déjà disponibles sur Teams ? Un étudiant n'y trouvait que le dossier « projet SGBD ».

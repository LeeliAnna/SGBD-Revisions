# Séance 1 — Défi CI : GitHub Actions et protection de `master`

> Source : cours du 1er octobre, fiche 8 ([résumé](../../sources/2026-10-01-repository-tests-git.md)) et workflow du prof (`SGBD2026_DemoRepo/.github/workflows/dotnet-build-and-test.yml`).
> Le fichier va dans **ton repo d'exercices** (`LibraryApp`), pas ici. Écris-le toi-même : à l'oral, tu dois pouvoir expliquer chaque ligne.

## 1. Le principe

> La **CI** (intégration continue) compile et teste le code **automatiquement à chaque push**, sur un serveur de GitHub.

**Pourquoi, si je lance déjà les tests sur mon PC ?**
- Tu peux **oublier** de lancer les tests.
- *« Ça marche sur ma machine »* : le serveur part de zéro et prouve que le code compile **à partir du repo seul**. Un fichier oublié dans un commit fait échouer la CI.
- En binôme, la PR de l'autre est vérifiée aussi.
- Couplée à la **protection de branche**, une régression ne peut plus atteindre `master`.

Le prof l'a montré en jouant le « mauvais développeur » : il a cassé un message d'exception et poussé, la PR est passée au **rouge** en désignant le test fautif, puis elle est revenue au **vert** après correction.

🎯 Signal examen : *« c'est comme ça que vous devez travailler dans tous les projets »*. Le projet d'examen exige les **tests et la couverture dans la CI**.

## 2. Où mettre le fichier

```
SGBD-Exercices/              ← racine du repo
├── .github/
│   └── workflows/
│       └── dotnet.yml       ← ICI, et nulle part ailleurs
├── .gitignore
└── LibraryApp/
    ├── LibraryApp.slnx
    ├── LibraryApp/
    └── LibraryTests/
```

⚠️ Pièges :
- GitHub ne lit que le dossier `.github` situé **à la racine du repo**. Un `.github` placé dans un projet est ignoré.
- L'Explorateur de solutions de Visual Studio ne montre pas la racine du repo, et *Ajouter → Classe* crée une classe C#, même si on nomme le fichier `.yml`. Crée plutôt les dossiers et le fichier dans l'**Explorateur Windows** (un fichier texte renommé `dotnet.yml`), puis ouvre-le dans un éditeur.

## 3. Apprendre le YAML pas à pas (si tu bloques)

### 3.1 Les 3 seules règles de syntaxe à connaître

```yaml
# 1. Une clé et sa valeur, séparées par « : » suivi d'un espace
name: Mon workflow

# 2. L'indentation (2 espaces) dit « ceci appartient à la clé du dessus »
voiture:
  marque: Peugeot      # marque appartient à voiture
  moteur:
    puissance: 110     # puissance appartient à moteur

# 3. Un tiret « - » = un élément d'une liste
courses:
  - pain
  - lait
# Un élément de liste peut lui-même contenir plusieurs clés :
etudiants:
  - nom: Anna
    age: 20            # aligné sous « nom » : même élément de la liste
  - nom: Bob
    age: 22
```

Les `steps:` d'un workflow sont exactement le cas des `etudiants` : une **liste**, dont chaque élément a plusieurs clés (`name`, `uses` ou `run`, parfois `with`).

### 3.2 Étape 1 : un workflow « découverte », qui ne fait pas encore de .NET

Ce workflow ne compile rien : il dit bonjour, récupère le code et liste les fichiers. Il sert à voir **comment ça marche**, et à vérifier que ton fichier est au bon endroit.

```yaml
name: Découverte

on:
  push:
    branches:
      - '**'

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - name: Dire bonjour
        run: echo "Bonjour depuis GitHub Actions"

      - name: Récupérer le code du repo
        uses: actions/checkout@v5

      - name: Lister les fichiers
        run: ls -R
```

Lis-le avec les règles du 3.1 :
- `on` contient `push`, qui contient `branches`, qui est une **liste** d'un seul élément (`'**'` = toutes les branches) ;
- `jobs` contient **un** job nommé `hello` ;
- `steps` est une **liste de 3 étapes** : chaque `- name:` commence une nouvelle étape.

👉 **À faire** : écris-le dans `.github/workflows/dotnet.yml` (il est court, tape-le), commit, push, puis regarde l'onglet **Actions** sur GitHub. Clique sur l'étape « Lister les fichiers » : tu vois l'arborescence de ton repo **telle que la machine de GitHub la voit**. Repère où se trouve ton `.slnx`.

**Ce que tu vas voir dans *Actions*** :
- La page du run affiche d'abord un **résumé** (le job `hello` et ses annotations). Pour voir la sortie des commandes, clique sur le **job `hello`** à gauche, puis sur la flèche ▸ devant l'étape « Lister les fichiers » : elle se déplie et montre l'arborescence.
- Un avertissement jaune *« Node.js 20 actions are deprecated »* : ce n'est **pas une erreur** (le run reste vert). Les actions toutes faites (`checkout`, `setup-dotnet`) sont elles-mêmes des programmes JavaScript, exécutés avec Node.js ; la version `@v4` tourne sur Node 20, que GitHub abandonne. La version `@v5` tourne sur Node 24 : utilise `actions/checkout@v5` (et plus tard `actions/setup-dotnet@v5`) et l'avertissement disparaît. Le prof a écrit son fichier avant ce changement, d'où ses `@v4`/`@v3`.

### 3.3 Étape 2 : le transformer en ta CI

Modifie ce même fichier petit à petit. Après chaque changement : commit, push, regarde *Actions*.

1. Renomme le workflow et le job (par exemple `build-and-test`, c'est ce nom qui servira à la protection de branche).
2. Ajoute `pull_request` dans les déclencheurs, à côté de `push`, avec la même structure.
3. Supprime les étapes « bonjour » et « lister », mais **garde le checkout** (il doit rester en premier).
4. Ajoute les étapes suivantes en complétant les `???` :

```yaml
      - name: Installer .NET
        uses: ???                  # l'action officielle « setup-dotnet » (voir le tableau du § 4)
        with:
          dotnet-version: ???      # quelle version utilise ton projet ? (regarde TargetFramework)

      - name: Restaurer les packages
        run: dotnet restore ???    # le chemin de ton .slnx depuis la racine (vu à l'étape 1)

      - name: Compiler
        run: ???                   # build, sans refaire le restore

      - name: Lancer les tests
        run: ???                   # test, sans recompiler
```

⚠️ Les étapes ajoutées doivent être **alignées** sur le `- name:` du checkout. Un espace de trop ou de moins, et GitHub refuse le fichier (le message d'erreur apparaît dans *Actions*).

## 4. Le fichier YAML, bloc par bloc

Le YAML est un format de configuration où **l'indentation fait la structure** :
- **uniquement des espaces**, jamais de tabulation (erreur n°1) ;
- 2 espaces par niveau.

### La structure générale

| Bloc | Rôle | Remarque |
|---|---|---|
| `name:` | le nom affiché dans l'onglet *Actions* de GitHub | libre |
| `on:` → `push:` et `pull_request:` | les **déclencheurs** : quand lancer la CI | `branches: - '**'` signifie « toutes les branches » |
| `jobs:` → `build-and-test:` | un **job**, c'est-à-dire un ensemble d'étapes | ce nom sert à la protection de branche (§ 6) |
| `runs-on: ubuntu-latest` | la machine virtuelle utilisée (Linux) | |
| `steps:` | la liste des étapes, chacune commence par `- name:` | |

### Les étapes, dans l'ordre

| Étape | Ce qu'elle fait | Mot-clé |
|---|---|---|
| Checkout | télécharge ton repo sur la machine virtuelle, qui est vide au départ | `uses: actions/checkout@v5` |
| Setup .NET | installe le SDK .NET | `uses: actions/setup-dotnet@v5` avec `dotnet-version: '10.0.x'` |
| Restore | télécharge les packages NuGet (xUnit…) | `run: dotnet restore …` |
| Build | compile | `run: dotnet build … --no-restore` |
| Test | lance les tests | `run: dotnet test … --no-build` |
| *(facultatif)* Upload | garde le rapport des tests | à ignorer pour l'instant |

- `uses:` appelle une **action toute faite** (écrite par GitHub) ; `run:` exécute **une commande**, comme dans ton terminal.
- `--no-restore` et `--no-build` disent « ne refais pas l'étape précédente, elle est déjà faite ».
- Si tu ajoutes `--configuration Release` au build, mets-le **aussi** au test, sinon `--no-build` ne trouvera rien à tester.

### Le seul vrai point à adapter : le chemin de la solution

La CI s'exécute depuis la **racine du repo**, et ta solution n'y est pas.

<details><summary>Indice</summary>Depuis <code>SGBD-Exercices</code>, comment accèdes-tu à ton <code>.slnx</code> ? Sous Linux, le séparateur de dossiers est <code>/</code> et non <code>\</code>.</details>

<details><summary>Indice : vérifier en local</summary>Ouvre un terminal <strong>à la racine du repo</strong> et lance exactement les commandes <code>dotnet restore</code>, <code>build</code> et <code>test</code> que tu as écrites dans le YAML. Si elles marchent chez toi depuis ce dossier, le chemin est bon.</details>

### Erreurs fréquentes quand la CI tourne sous Linux

| Message dans *Actions* | Cause probable |
|---|---|
| `MSB1009: Project file does not exist` | le chemin vers le `.slnx` ou le `.csproj` est faux : faute de frappe, dossier manquant, ou mauvaise casse |
| le fichier existe chez toi mais pas pour la CI | Linux **distingue les majuscules** : `libraryapp.slnx` ≠ `LibraryApp.slnx`. Windows, lui, s'en moque, donc le test en local ne détecte pas l'erreur |
| chemin « collé » sans séparateurs | `\` n'est pas un séparateur sous Linux : le terminal (bash) le prend pour un caractère d'échappement. Utilise `/`, qui fonctionne **aussi** sous Windows |
| `--no-build` ne trouve pas les DLL | la `--configuration` du test n'est pas **exactement** la même que celle du build |

Méthode : dans *Actions*, ouvre l'étape **rouge** (la première qui échoue), lis la **dernière ligne d'erreur**, puis compare le chemin affiché caractère par caractère avec le résultat du `ls -R` de l'étape 1.

## 5. Tester ta CI

1. Commit et push sur ta branche, puis ouvre la PR.
2. Sur GitHub, onglet **Actions** : le workflow tourne (jaune), puis passe au vert ✅ ou au rouge ❌. Clique dessus pour voir le détail de chaque étape.
3. **Casse volontairement un test** (par exemple, attends 5 livres au lieu de 3), puis push : la PR doit passer au **rouge** et désigner le test.
4. Répare, puis push : elle repasse au **vert**.
5. **Seulement maintenant**, merge. Si tu merges avant l'étape 3, les commits rouge/vert arrivent sur une branche déjà fusionnée : aucune PR ne les montre, et tu ne vois pas le bouton *Merge* bloqué.

**Créer la PR quand le bandeau « Compare & pull request » a disparu** (il ne reste affiché qu'environ une heure après le push) : onglet **Pull requests → New pull request**, choisis `base: main` (la cible) et `compare: ta-branche` (la source), puis **Create pull request**. Autre chemin : onglet **Branches**, puis *New pull request* sur la ligne de ta branche.

## 6. La protection de `master`

Sur GitHub : **Settings → Branches → Add branch protection rule** (ou *Rules → Rulesets*, selon l'interface), pour la branche `master`. Les trois conditions du cours :
- ☑ **Require a pull request before merging** : plus de push direct sur `master` ;
- ☑ **Require status checks to pass** → cherche ton job `build-and-test` ;
- ☑ **Require branches to be up to date before merging** : la branche doit contenir le dernier `master`.

⚠️ Pièges cités au cours :
- le nom du contrôle requis doit être **exactement** le nom de ton job ;
- ce nom n'apparaît dans la liste qu'**après** que le workflow a tourné au moins une fois. Fais donc le § 5 avant.

⚠️ **Repo privé sur un compte gratuit** : GitHub te laisse créer la règle, mais affiche *« Your rulesets won't be enforced on this private repository »* : elle n'est **pas appliquée**. Deux solutions :
- rendre le repo **public** (*Settings → General → Danger Zone → Change visibility*) ;
- ou obtenir **GitHub Pro**, offert aux étudiants avec le *GitHub Student Developer Pack* (education.github.com), puis utiliser une règle classique (*Add classic branch protection rule*).

Vérifie aussi, dans ta règle :
- **Enforcement status** sur *Active* (et non *Disabled*) ;
- **Target branches** : ajoute la branche `master` (ou *Include default branch*). Sans cible, la règle ne s'applique à rien (« Applies to 0 targets »).

Remarque : si tu renommes la branche par défaut sur GitHub (*Settings → General → Default branch*, par exemple `master` → `main`), ta branche locale suit encore l'ancien nom. Après un `git fetch --prune`, `git branch -vv` affiche `[origin/master: gone]` ; rebranche-la avec `git branch -u origin/main main`, puis `git remote set-head origin -a`.

## Questions de défense

1. À quoi sert la CI si tu lances déjà les tests sur ton PC ?
2. Que se passe-t-il si le dossier `.github` n'est pas à la racine du repo ?
3. Quelle différence entre `uses:` et `run:` ?
4. Pourquoi faut-il une étape *Checkout* ?
5. À quoi servent `--no-restore` et `--no-build` ?
6. Quelles sont les trois conditions de la règle de protection, et pourquoi chacune ?
7. Pourquoi ton job n'apparaît-il pas dans la liste des contrôles requis juste après la création du fichier ?

<details><summary>Éléments de réponse</summary>

1. Oubli possible, preuve que le repo seul compile (« ça marche sur ma machine »), vérification du code des autres, et blocage des régressions avec la protection de branche.
2. GitHub l'ignore : aucun workflow ne se lance.
3. `uses:` exécute une action toute faite (checkout, installation de .NET) ; `run:` exécute une commande du terminal.
4. La machine virtuelle est vide : sans checkout, elle n'a pas ton code.
5. Éviter de refaire une étape déjà faite : le build ne refait pas le restore, et le test ne recompile pas.
6. PR obligatoire (pas de modification directe de `master`), branche à jour (on teste le code tel qu'il sera après le merge), CI verte (aucune régression).
7. GitHub ne connaît le nom d'un job qu'après sa première exécution.
</details>

## ✅ Checklist

- [ ] `.github/workflows/dotnet.yml` à la racine du repo, écrit à la main
- [ ] Le workflow passe au vert sur la PR
- [ ] Test cassé volontairement → rouge, puis réparé → vert (les deux commits sont dans l'historique)
- [ ] Protection de `master` activée avec les trois conditions
- [ ] Questions de défense : je réponds sans regarder
- [ ] Relecture demandée à Claude

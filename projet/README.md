# Projet d'examen SGBD — Gestion des vols d'un aéroport et réservations

> Sources : énoncé Word du prof (`projet sgbd.docx`, version reçue fin novembre 2026, **susceptible d'évoluer**) et cours du 26 novembre ([`sources/2026-11-26-projet-examen-recap.md`](../sources/2026-11-26-projet-examen-recap.md)).
> C'est **l'unique évaluation** de l'UE. Taux de réussite annoncé : environ 50 %.

## 📅 Dates clés

| Quoi | Quand |
|---|---|
| Dernier cours | 25 février 2027 |
| Suivi du projet | 15 à 30 min au début de chaque cours (schéma EA, cahier des charges) |
| Permanences | de février à mai, le samedi de 10h à 12h sur Teams, sur rendez-vous |
| **Remise** (sources + analyse + script DB) sur Moodle | **dimanche 30 mai 2027, 23h**. **Sans remise, pas d'oral.** |
| Oral | après la remise, 1h par équipe sur Teams, depuis un de nos PC |
| Seconde session | même projet, en août |

## 👥 Organisation

- Seul·e ou **à 2 au maximum**. **Chacun doit pouvoir tout expliquer.**
- L'oral comprend : la démo des différents cas de figure, puis la défense du **code**, de l'**analyse** et de la **DB**.

---

## Règles métier (énoncé)

> Les identifiants `R-xx` sont les miens : c'est la convention du prof (« chaque règle porte un identifiant »). Ils seront repris dans le cahier des charges.

### Aéroports, compagnies, lignes

- **R-01** On gère plusieurs **aéroports**, dans des pays différents.
- **R-02** Une **compagnie** est rattachée à un ou plusieurs aéroports.
- **R-03** Une compagnie possède des **lignes** (aéroport de départ et aéroport d'arrivée), en vol direct ou avec **escales**.
- **R-04** Chaque ligne a ses **horaires pour le mois**. Un vol peut avoir lieu **plusieurs fois par jour**.

### Flotte et vols

- **R-05** Une compagnie possède une **flotte d'avions**. Chaque avion a un nombre de places **affaires**, **première** et **économie**. Un vol hérite de ces caractéristiques, et on attribue un avion à un vol.
- **R-06** Si un avion est **indisponible**, on en attribue un autre **de la même compagnie**, avec **au minimum** les mêmes caractéristiques.
- **R-07** Le **chiffre d'affaires** d'un vol est la somme de ses réservations.
- **R-08** Le **coût** d'un vol est défini au niveau de la ligne. Un **supplément en %** s'ajoute en cas de changement d'avion. Le chiffre d'affaires, lui, ne change pas.

### Retards

- **R-09** On gère les **retards** au départ et à l'arrivée. Pour un vol direct, c'est l'aéroport cible qui indique le retard.
- **R-10** **Cascade** : si un avion fait plusieurs rotations dans la journée avec 30 min entre chacune, un retard d'1h se répercute sur les rotations suivantes.
- **R-11** Une **avance**, ou un retard rattrapé, doit aussi être signalée.

### Clients et réservations

- **R-12** Le client **recherche** des vols disponibles : date aller, date retour, lieu de départ, destination.
- **R-13** Il choisit un vol et gère ensuite sa réservation grâce à un identifiant de type **GUID**. Le prix est proposé **par classe**, et il est géré au niveau du vol.
- **R-14** S'il accepte, une **simulation de paiement** a lieu.
- **R-15** Toute **modification** entraîne une **taxe de x %**, fixée par la compagnie.
- **R-16** Aucune modification n'est possible **dans les 5 jours** avant le départ, aucune suppression **dans le jour** qui précède.
- **R-17** **Barème d'annulation** : le client perd 100 % à une semaine du départ, puis 20 % de moins par semaine d'avance. ⚠️ Le prof l'a expliqué oralement le 26/11 : 100 % remboursé à plus de 5 semaines, 80 % à 4 semaines… À confirmer avec lui.
- **R-18** **Remboursement des retards** : 2 % de la réservation par **heure** de retard totale. Les escales comptent (1h de retard au départ + 5h d'attente de correspondance = 6h).
- **R-19** Un utilisateur ne peut pas faire **2 réservations en même temps** (vols concurrents).
- **R-20** Une réservation couvre **5 personnes au maximum** sur le même vol. Elle est au nom du client, et lui seul peut l'annuler.
- **R-21** Chaque personne est identifiée par un **NISS valide** (vérifié par algorithme). La règle R-19 s'applique aussi aux accompagnants, en vérifiant leur NISS.

### Comptes, affichage, bagages

- **R-22** **Création de compte** pour gérer ses réservations.
- **R-23** **Tableau des arrivées et des départs** par aéroport (public).
- **R-24** **Bagages** : prix par valise et par personne, gestion des **pertes** (« à discuter » avec le prof).

---

## Exigences techniques

- [ ] **Backend en .NET obligatoire** (Web API)
- [ ] Front au choix : Windows Forms, web… Le prof accepte **Angular** si on fait déjà Angular dans le cours Web.
- [ ] Base de données au choix (SQL Server conseillé). Accès au choix : **ADO.NET, Dapper ou EF**.
- [ ] **Clean architecture obligatoire** : Api / Application / Domain / Infrastructure, plus les tests.
- [ ] **Pattern use case obligatoire** dans la couche Application (une classe par cas, avec `ExecuteAsync`)
- [ ] **Authentification Auth0** côté backend **et** frontend (JWT). Rôles : *manager* (compagnies, avions…), *client* (réservations), et une partie *publique* (tableau des horaires et des retards).
- [ ] **Git obligatoire** : **work items**, une branche par work item, **merge requests**
- [ ] **Tests backend obligatoires**, exécutés **dans le Git (CI)**, avec **couverture de code**
- [ ] L'IA est autorisée, mais il faut **comprendre tout ce qu'elle génère**.
- [ ] Pas besoin d'écrans pour les tables de référence (avions, compagnies…) : on peut les alimenter directement en base. **Ce sont les cas business qui comptent** : dashboards, cascade des retards, réservations, pourcentages.

## Livrables

- [ ] **Sources** de la solution
- [ ] **Script de la DB**
- [ ] **Cahier des charges** (l'analyse). Il doit contenir :
  - [ ] les **scénarios** et les **use cases** (UML ou texte), qui sont les mêmes que les use cases du code ;
  - [ ] les **règles** (structure, validation, calcul), avec un identifiant chacune ;
  - [ ] les **choix d'architecture et d'implémentation** ;
  - [ ] le **schéma entité-association** de la DB (Looping ou draw.io), plus le schéma relationnel ;
  - [ ] *bonus* : des **maquettes d'écrans** et la **liste des endpoints** avec ce qu'ils font.
- Le document reste **high level** : ni SQL ni C# dedans. Les écrans et les use cases **citent l'identifiant** d'une règle plutôt que de la réécrire.

> 🎯 **Ligne directrice** : *« Avec ce cahier des charges, un développeur sait ce qu'il doit faire. »*
> 🎯 *« Ce qui est dans l'analyse doit se trouver dans le code, et inversement »*. Une règle de l'analyse non codée, ou une règle du code absente de l'analyse, est une faute.

## Structure de l'exemple « FIFA Manager » (montré par le prof)

1. Contexte
2. Analyse métier
3. Fonctions attendues 🎯
4. Contraintes business (techniques)
5. Analyse fonctionnelle (use cases)
6. Contraintes fonctionnelles : règles de structure, de validation et de calcul
7. Description des entités
8. Schéma relationnel
9. Analyse technique (couches)
10. Scénarios business

Le prof accepte des choix différents des siens s'ils sont **cohérents et écrits** dans le cahier des charges.

## Questions à poser au prof

- [ ] Le barème exact d'annulation (R-17) : l'écrit et l'oral ne disent pas tout à fait la même chose.
- [ ] Le périmètre minimal attendu pour les bagages (R-24).
- [ ] Peut-on faire le front en Angular, en réutilisant ce qui est appris dans le cours Web ?

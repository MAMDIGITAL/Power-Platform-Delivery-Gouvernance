---
name: gouvernance-power-platform
description: >-
  Cadrer la gouvernance d'un tenant Power Platform : strategie d'environnements
  (et environment groups), politiques DLP (data loss prevention), ALM
  (solutions, Power Platform Pipelines, source control), Center of Excellence
  (CoE Starter Kit), strategie de licences et de connecteurs premium, et gestion
  de capacite. Utiliser ce skill des que l'utilisateur parle de gouvernance,
  d'environnements, de DLP, d'ALM, de pipelines de deploiement, de CoE, de
  licences Power Platform, de connecteurs premium, de capacite ou de quotas,
  meme sans dire "gouvernance".
---

# Gouvernance Power Platform

## Quand l'appliquer
Toute question de cadrage tenant : ou doivent vivre les apps, comment isoler les
donnees, comment deployer proprement, comment maitriser licences et capacite.

## Strategie d'environnements
- Separer par cycle de vie : Dev / Test / Prod au minimum pour toute solution
  geree.
- L'environnement par defaut n'est pas un environnement de production : le
  considerer comme un bac a sable ouvert et le restreindre.
- Utiliser des **environment groups** pour appliquer des regles communes
  (DLP, isolement, gestion) a un ensemble d'environnements.
- Nommer et documenter chaque environnement : objet, proprietaire, type
  (production/sandbox/dev), politique DLP appliquee.

## DLP (Data Loss Prevention)
- Classer chaque connecteur en : Business, Non-business, Bloque.
- Regle de base : ne jamais laisser un connecteur de donnees metier dans le meme
  groupe qu'un connecteur de diffusion grand public sans analyse.
- Definir une politique tenant par defaut restrictive, puis des politiques
  d'environnement plus fines.
- Tracer les exceptions (qui, pourquoi, jusqu'a quand).

## ALM (Application Lifecycle Management)
- Travailler en **solutions** ; livrer en solution **geree** en aval de Dev.
- Versionner les solutions ; exporter le source dans un depot (source control).
- Industrialiser le deploiement via **Power Platform Pipelines** ou un pipeline
  externe (ex. Azure DevOps), avec etapes Dev -> Test -> Prod.
- Bannir les modifications directes en production hors processus.
- Gerer les variables d'environnement et les references de connexion pour ne
  jamais coder en dur des valeurs propres a un environnement.

## Center of Excellence
- Le CoE Starter Kit donne l'inventaire (apps, flows, makers), la conformite et
  des tableaux de bord d'adoption.
- Le traiter comme un outil d'observabilite et de mise en conformite, pas comme
  un substitut a une politique de gouvernance ecrite.

## Licences et connecteurs premium
- Identifier tot ce qui bascule en premium : connecteurs premium, Dataverse,
  plans dedies.
- Mapper chaque app/flow a son besoin de licence avant le passage en production
  pour eviter une rupture a la mise en service.
- Distinguer usage standard et usage premium dans le design pour maitriser le
  cout.

## Capacite
- Surveiller la capacite Dataverse (base, fichiers, logs) et la consommation des
  flux.
- Definir des seuils d'alerte et un proprietaire de la capacite.

## Checklist de cadrage gouvernance
- [ ] Strategie d'environnements documentee (objet, type, proprietaire).
- [ ] Politique DLP tenant + politiques par environnement definies.
- [ ] Processus ALM ecrit, deploiement automatise, prod verrouillee.
- [ ] CoE en place pour l'inventaire et la conformite.
- [ ] Cartographie licences/premium validee avant prod.
- [ ] Capacite surveillee avec seuils et proprietaire.

## Fiabilite
Ne pas citer de prix de licence, de quota de capacite ou de nombre de credits de
memoire : ces grilles changent. Marquer "a verifier sur la grille Microsoft a
jour" et, si l'utilisateur le demande, proposer d'aller chercher la source
officielle.

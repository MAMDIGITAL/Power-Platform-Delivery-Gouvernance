---
name: architecture-d365
description: >-
  Concevoir et documenter l'architecture technique d'une solution Dynamics 365
  ou Power Platform : design de solution, HLD, LLD, ADR (Architecture Decision
  Records), choix d'un pattern d'integration Dataverse (plugin synchrone, Power
  Automate, dual-write, virtual tables, Service Bus / event), et modele de
  securite multi-business-units. Utiliser ce skill des que la demande porte sur
  l'architecture, la conception, un schema ou pattern d'integration, une
  decision d'architecture, un HLD, un LLD, le modele de securite ou le multi-BU
  d'une solution Dynamics 365, Power Platform ou Dataverse, meme sans employer
  le mot architecture.
---

# Architecture Dynamics 365 / Power Platform

## Quand l'appliquer
Toute demande de conception ou de documentation d'architecture sur l'ecosysteme
Power Platform / Dataverse : choix d'integration, decoupage de solution, modele
de securite, rediger un HLD/LLD/ADR.

Hors ecosysteme Microsoft Power Platform / Dynamics 365, ne pas appliquer ce
skill.

## Principe directeur
Toujours partir de l'exigence (fonctionnelle, volumetrie, latence, securite,
conformite) avant de choisir un composant. Documenter le *pourquoi* d'une
decision, pas seulement le *quoi*.

## Structure d'un HLD (High Level Design)
1. Contexte et objectifs de la solution.
2. Perimetre fonctionnel et hors-perimetre.
3. Vue d'ensemble logique (applications, Dataverse, integrations, identites).
4. Modele de donnees macro (tables principales et relations).
5. Integrations et flux de donnees (systemes amont/aval, direction, frequence).
6. Modele de securite macro (BU, roles, equipes).
7. Environnements et strategie ALM.
8. Exigences non-fonctionnelles (perf, volumetrie, disponibilite, RGPD).
9. Risques et hypotheses.

## Structure d'un LLD (Low Level Design)
1. Schema de donnees detaille (tables, colonnes, types, cles alternatives,
   relations, comportements de cascade).
2. Logique applicative (plugins, Power Automate, business rules, JS) avec
   declencheurs et etapes.
3. Specifications d'integration (contrats de message, mapping champ a champ,
   gestion d'erreur et reprise).
4. Securite detaillee (roles, privileges par table, securite niveau colonne,
   partage).
5. Configuration des environnements et du pipeline de deploiement.

## ADR (Architecture Decision Record)
Format court, un fichier par decision :
- **Titre** : decision en une phrase.
- **Statut** : propose / accepte / remplace.
- **Contexte** : contraintes et forces en presence.
- **Decision** : l'option retenue.
- **Consequences** : positives, negatives, dette assumee.
- **Alternatives ecartees** : et la raison.

## Choisir un pattern d'integration
Decider selon latence, couplage, volumetrie et fiabilite attendues.

| Besoin | Pattern a considerer |
|---|---|
| Logique metier transactionnelle, coherence immediate | Plugin synchrone (pre/post operation) |
| Orchestration, appels a des connecteurs, asynchrone tolerant | Power Automate (cloud flow) |
| Synchronisation bidirectionnelle Dataverse <-> Finance & Operations | Dual-write |
| Lecture de donnees externes sans copie dans Dataverse | Virtual tables |
| Decouplage, montee en charge, integration evenementielle | Publication d'evenements vers un bus (ex. Service Bus) |
| Volume eleve, traitement par lot | Ingestion batch / dataflow plutot que ligne a ligne |

Regles :
- Eviter la logique lourde dans un plugin synchrone (impact temps de reponse et
  timeout).
- Preferer l'asynchrone des que la coherence immediate n'est pas requise.
- Centraliser la gestion d'erreur et la reprise ; ne jamais avaler une exception
  d'integration silencieusement.

## Modele de securite multi-BU
- La hierarchie de Business Units porte la portee d'acces par defaut ; concevoir
  la hierarchie avant les roles.
- Pour un acces transverse maitrise entre BU, privilegier des **equipes
  proprietaires** (owner teams) dediees plutot que d'elargir les privileges de
  role au niveau organisation.
- Reserver la securite niveau colonne aux donnees reellement sensibles (cout en
  complexite et en maintenance).
- Documenter la matrice role x table x niveau de privilege (creer, lire, ecrire,
  supprimer, ajouter, attribuer, partager).

## Checklist de revue d'architecture
- [ ] Chaque integration a un contrat, une direction et une strategie d'erreur.
- [ ] Aucune logique synchrone bloquante non justifiee.
- [ ] Le modele de securite est exprime en matrice, pas en prose.
- [ ] Les ENF (volumetrie, latence, retention) sont chiffrees ou marquees
      "a confirmer".
- [ ] Chaque decision structurante a un ADR.

## Production du livrable
Pour generer le document Word/PowerPoint final, deleguer la mise en forme aux
skills de documentation (docx / pptx). Ce skill produit le fond et la structure,
pas la mise en page.

## Fiabilite
Ne jamais inventer un chiffre de limite de plateforme, un nom d'API ou un code
d'erreur. Si une limite (taille de message, quota, timeout) conditionne la
decision, la marquer "a verifier sur la documentation Microsoft a jour" plutot
que d'avancer une valeur de memoire.

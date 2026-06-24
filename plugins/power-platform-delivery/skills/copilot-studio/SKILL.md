---
name: copilot-studio
description: >-
  Concevoir, prompter et administrer des agents Microsoft Copilot Studio, et
  planifier la consommation associee. Couvre la conception d'agents (topics,
  orchestration generative, knowledge sources, actions et plugins, canaux), la
  redaction des instructions et prompts d'agent, l'administration
  (environnements, securite, publication, analytics, moderation) et le cadrage
  de la consommation (messages Copilot Studio, credits AI Builder). Utiliser ce
  skill des que l'utilisateur parle de Copilot Studio, d'agent ou de copilote,
  de topics, d'orchestration generative, de knowledge source, d'actions ou
  plugins d'agent, de prompt d'agent, d'AI Builder, de credits ou de capacite
  IA, meme sans dire "Copilot Studio".
---

# Copilot Studio

## Quand l'appliquer
Conception ou administration d'un agent conversationnel Copilot Studio, redaction
de ses instructions, ou cadrage de sa consommation.

## Conception d'un agent
- **Perimetre** : definir ce que l'agent doit faire et ne doit pas faire avant
  toute construction.
- **Topics** : reserver les topics explicites aux parcours deterministes
  (procedures, formulaires guides).
- **Orchestration generative** : l'activer quand l'agent doit raisonner sur
  plusieurs sources/actions ; garder des garde-fous (instructions claires,
  perimetre des connaissances borne).
- **Knowledge sources** : limiter aux sources fiables et pertinentes ; une
  source large et bruitee degrade la qualite des reponses.
- **Actions / plugins** : exposer les operations metier (lecture/ecriture) via
  des actions decrites precisement ; chaque action doit avoir une description
  sans ambiguite pour etre selectionnee correctement.
- **Canaux** : choisir le canal (Teams, web, etc.) selon l'audience et les
  contraintes d'authentification.

## Redaction des instructions d'agent
- Donner un role, un ton et des limites explicites.
- Specifier le comportement en cas d'incertitude (demander une precision, ne pas
  inventer).
- Lister les cas hors-perimetre et la conduite a tenir.
- Decrire chaque action et chaque source de connaissance dans les termes que
  l'utilisateur final emploierait.

## Administration
- Cloisonner les agents par environnement selon le cycle de vie.
- Definir l'authentification et le partage (qui peut utiliser, qui peut editer).
- Mettre en place la moderation et le suivi via analytics (sujets sans reponse,
  taux d'escalade, satisfaction).
- Publier de maniere controlee et versionner les evolutions.

## Cadrage de la consommation
- Identifier ce qui consomme : messages de l'agent, appels generatifs, usage
  d'AI Builder.
- Estimer le volume (utilisateurs x interactions x appels par interaction) pour
  dimensionner.
- Distinguer consommation incluse et consommation facturee dans le design.

## Checklist
- [ ] Perimetre et hors-perimetre ecrits.
- [ ] Topics deterministes vs orchestration generative arbitres.
- [ ] Knowledge sources bornees et fiables.
- [ ] Chaque action/source decrite sans ambiguite.
- [ ] Securite, publication et analytics configures.
- [ ] Modele de consommation estime.

## Fiabilite
Ne pas avancer de chiffre de consommation (nombre de messages, credits AI
Builder, tarifs) de memoire : ces baremes evoluent. Renvoyer vers la grille
Microsoft a jour et, si besoin, proposer de la verifier.

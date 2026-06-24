---
description: Redige un Architecture Decision Record (ADR) au format court.
argument-hint: [decision a documenter]
---

Redige un ADR pour la decision : **$ARGUMENTS**

Format (skill `architecture-d365`) :
- **Titre** : la decision en une phrase.
- **Statut** : propose / accepte / remplace.
- **Contexte** : contraintes et forces en presence.
- **Decision** : option retenue.
- **Consequences** : positives, negatives, dette assumee.
- **Alternatives ecartees** : et la raison de chaque rejet.

Si le contexte ne permet pas de trancher, ne tranche pas : liste les criteres de
decision manquants et demande-les. Ne propose pas plusieurs options comme
"decision" quand le resultat depend d'une donnee inconnue.

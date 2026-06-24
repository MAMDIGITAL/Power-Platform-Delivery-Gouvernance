---
description: Met en forme un compte-rendu de reunion actionnable a partir de notes brutes.
argument-hint: [notes de reunion]
---

Transforme ces notes en compte-rendu actionnable : **$ARGUMENTS**

Applique le format CR du skill `livrables` :
- En-tete : date, participants, objet (marquer "a confirmer" si absent).
- Decisions prises.
- Points discutes (synthese, pas verbatim).
- Actions : quoi / responsable / echeance.
- Points en suspens.

Reformule en synthese ; ne recopie pas les notes telles quelles. N'attribue pas
une action a une personne si le responsable n'est pas clair dans les notes :
marque "responsable a confirmer".

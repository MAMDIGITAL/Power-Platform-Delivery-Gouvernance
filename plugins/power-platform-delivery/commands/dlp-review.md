---
description: Produit une checklist de revue DLP et de cadrage d'environnements pour un tenant Power Platform.
argument-hint: [contexte tenant ou environnement, optionnel]
---

Mene une revue DLP / environnements pour : **$ARGUMENTS**

Applique le skill `gouvernance-power-platform`. Produis :
1. Un tableau de classement des connecteurs cites (Business / Non-business /
   Bloque) ; marque "a classer" ceux dont l'usage n'est pas connu.
2. Les ecarts detectes (connecteur metier expose, environnement par defaut non
   restreint, prod sans politique).
3. Les questions de cadrage manquantes (perimetre des environnements,
   proprietaires, exceptions).

Ne classe pas un connecteur "a l'aveugle" : si l'usage metier est inconnu,
demande-le. N'avance aucun quota ni prix de memoire.

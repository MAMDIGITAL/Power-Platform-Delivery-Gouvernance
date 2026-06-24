---
description: Genere le squelette d'un High Level Design (HLD) Dynamics 365 / Power Platform.
argument-hint: [perimetre ou nom de la solution]
---

Produis un HLD structure pour : **$ARGUMENTS**

Applique la structure du skill `architecture-d365` (sections 1 a 9). Pour chaque
section :
- remplir avec ce qui est connu du contexte de la conversation ;
- marquer "a confirmer" tout element manquant (volumetrie, latence, retention,
  systemes amont/aval) plutot que de l'inventer ;
- exprimer le modele de securite en matrice et les integrations sous forme de
  tableau (systeme, direction, frequence, strategie d'erreur).

Termine par la liste des points "a confirmer" a renvoyer au client.
Ne genere pas de fichier Word sauf demande explicite ; si demande, delegue au
skill docx.

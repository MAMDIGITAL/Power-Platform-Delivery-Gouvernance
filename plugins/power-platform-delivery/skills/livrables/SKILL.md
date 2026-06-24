---
name: livrables
description: >-
  Rediger des livrables ecrits professionnels en contexte conseil IT autour de
  Dynamics 365 et Power Platform : documentation technique, specifications
  fonctionnelles et techniques, comptes-rendus de reunion (CR), documentation
  d'exploitation et notes de cadrage. Utiliser ce skill des que l'utilisateur
  demande un compte-rendu, un CR, une spec, une specification, une documentation,
  une note de cadrage, un livrable ecrit, ou de mettre en forme un document
  professionnel de conseil. Pour produire le fichier Word/PowerPoint final,
  deleguer la mise en forme aux skills docx / pptx.
---

# Livrables de conseil

## Quand l'appliquer
Production d'un document ecrit destine a un client ou a une equipe :
specification, compte-rendu, note de cadrage, documentation d'exploitation.

## Principes communs
- Une idee = une phrase ; eviter le remplissage.
- Mettre la recommandation ou la conclusion en tete, puis le detail.
- Distinguer explicitement fait, hypothese et decision a prendre.
- Tout chiffre ou date non confirme est marque "a confirmer".

## Specification fonctionnelle
1. Objectif et contexte.
2. Acteurs et roles.
3. Regles de gestion (numerotees, testables).
4. Parcours utilisateur / cas d'usage.
5. Donnees (entites, champs, contraintes).
6. Exigences non-fonctionnelles.
7. Hors-perimetre et hypotheses.

## Specification technique
1. Rappel du besoin et reference a la spec fonctionnelle.
2. Conception (composants, flux, sequence).
3. Modele de donnees detaille.
4. Logique (declencheurs, etapes, gestion d'erreur).
5. Securite.
6. Deploiement et configuration.
7. Tests (cas et criteres d'acceptation).

## Compte-rendu de reunion (CR)
- En-tete : date, participants, objet.
- Decisions prises (qui a tranche, quoi).
- Points discutes (synthese, pas verbatim).
- Actions : quoi / responsable / echeance.
- Points en suspens.
Le CR doit etre actionnable : un lecteur absent doit savoir quoi faire ensuite.

## Note de cadrage
1. Probleme et enjeu.
2. Objectifs et criteres de succes.
3. Perimetre et hors-perimetre.
4. Approche proposee.
5. Risques et dependances.
6. Jalons macro.

## Documentation d'exploitation
- Procedures pas a pas reproductibles.
- Pre-requis, etapes, verification, rollback.
- Contacts et escalade.

## Production du fichier
Ce skill produit le fond et la structure. Pour le rendu Word, deleguer au skill
docx ; pour un support de presentation, au skill pptx. Ne pas mettre en page ici.

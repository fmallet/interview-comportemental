---
name: questions
description: Générer la banque de questions comportementales d'un poste à partir de ses attributs. Requiert des attributs définis via /attributs.
---

# /questions — Générer les questions d'entretien

Objectif : produire le questionnaire du poste, ancré dans les situations critiques de l'entreprise, et enrichir le référentiel réutilisable.

Prérequis : fiche de poste avec attributs spécifiés. Sinon, renvoie vers `/attributs`.

## Déroulé

1. Relis la fiche de poste, `memoire/methode/sequencage-star.md` et les fichiers existants de `memoire/referentiel-questions/` (réutilise et adapte ce qui existe plutôt que réinventer).

2. **Pour chaque attribut**, produis :
   - 2-3 questions d'ouverture de type « racontez-moi la dernière fois où... », ancrées dans une situation critique de l'entreprise transposée au passé du candidat. La situation doit être *transposable* : un candidat qui n'a jamais exercé ce métier précis doit quand même avoir vécu quelque chose de proche (client mécontent, incident à gérer seul...).
   - Au moins **une question sur un échec** par attribut éliminatoire.
   - Pour chaque attribut éliminatoire, prévois d'exiger un **deuxième exemple** (un exemple est une anecdote, deux font un comportement) — minutage 12-15 min au lieu de 8-10.
   - Les **relances spécifiques** à prévoir (au-delà des relances génériques de [[sequencage-star]]).
   - Les **signaux verts / rouges** à écouter, y compris le faux positif de l'attribut.

3. **Contrôle qualité** — vérifie chaque question contre ces règles, et corrige :
   - Zéro hypothétique (« que feriez-vous »), zéro question fermée, zéro question suggestive.
   - La question n'annonce jamais l'attribut évalué.
   - Réaliste : le candidat type du poste a une chance d'avoir vécu la situation.

4. **Assemble le kit d'entretien** dans le dossier du recrutement (`kit-entretien.md`) : ordre de passage des attributs, minutage (8-10 min/attribut, 12-15 pour les éliminatoires, 4-5 attributs max pour 1h), script d'accueil, questions + relances + signaux, séquence finale de *realistic job preview* (2-3 situations critiques réelles du poste présentées sans enjoliver), et grille de prise de notes (une section par attribut : faits/citations uniquement). Si le poste s'y prête, propose aussi un **échantillon de travail** dérivé d'une situation critique, avec sa grille d'observation ([[preuves-directes]]).

5. **Enrichis le référentiel** : toute nouvelle question générique va dans `memoire/referentiel-questions/<attribut>.md` (créer le fichier si besoin, mettre à jour l'INDEX).

6. Mets à jour `suivi.md` et propose `/interview` pour préparer la conduite d'entretien (surtout si c'est leur premier entretien comportemental).

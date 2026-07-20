---
name: fiche-poste
description: Établir la fiche d'un poste à pourvoir en questionnant l'utilisateur — première étape de tout recrutement.
---

# /fiche-poste — Établir la fiche de poste

Objectif : produire `memoire/postes/<poste>.md` et ouvrir le dossier de recrutement `memoire/recrutements/<poste>-<annee>/suivi.md`.

## Déroulé

1. Relis `memoire/entreprise/*` pour ancrer tes questions dans le contexte de l'entreprise. Si ces fichiers sont encore à l'état de gabarit, propose `/onboarding` d'abord (au moins l'étape d'identité).

2. Questionne l'utilisateur, une question à la fois, en creusant chaque réponse. À couvrir :
   - **Pourquoi ce poste, pourquoi maintenant ?** Création ou remplacement ? Si remplacement : pourquoi la personne est partie / n'a pas fonctionné ? (matière première pour les attributs)
   - **La semaine type** : concrètement, que fait cette personne lundi matin ? Sur combien de sites ? Seule ou accompagnée ? Qui la manage, à quelle fréquence la voit-il réellement ?
   - **Les situations critiques du poste** : parmi celles de `memoire/entreprise/situations-critiques.md`, lesquelles ce poste affrontera-t-il ? Lesquelles en plus ?
   - **La réussite à 12 mois** : à quoi voit-on que le recrutement est réussi ? Et raté ?
   - **Les contraintes factuelles** : compétences techniques indispensables, langues, permis, disponibilités, fourchette salariale.

3. **Challenge systématiquement** :
   - Une fiche de poste "mouton à cinq pattes" (tout est indispensable) → force la hiérarchisation : « si tu ne pouvais garder que 3 exigences ? »
   - Des attentes incompatibles avec le marché ou le salaire → dis-le.
   - Un poste flou ("il/elle aidera un peu partout") → dans une petite structure c'est parfois vrai, mais alors l'adaptabilité devient un attribut central à évaluer, pas un flou à ignorer.

4. Rédige la fiche : mission, responsabilités concrètes, semaine type, situations critiques du poste, critères de réussite à 12 mois, contraintes factuelles, et une section « Attributs comportementaux » vide avec la mention « à définir via /attributs ».

5. Crée le dossier `memoire/recrutements/<poste>-<annee>/` avec `suivi.md` (étape courante, prochaine action) et mets à jour `memoire/INDEX.md`.

6. Termine en proposant d'enchaîner sur `/attributs`.

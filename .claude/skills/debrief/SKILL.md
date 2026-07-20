---
name: debrief
description: Confronter les cotations séparées des évaluateurs, comparer les candidats et documenter la décision. Bloqué tant que les cotations séparées n'existent pas.
---

# /debrief — Débrief et décision

Objectif : une décision fondée sur les preuves, pas sur l'impression dominante — et documentée dans le dossier du recrutement.

## Garde-fou d'entrée (non négociable)

Vérifie qu'un fichier `cotation-<prenom>.md` existe pour CHAQUE évaluateur ayant participé à l'entretien. Sinon, **refuse de commencer** et explique pourquoi : dès que l'un donne son avis, l'autre est contaminé — c'est le biais le plus destructeur du process (voir `memoire/methode/biais-evaluateur.md`). Propose un modèle de cotation à remplir en 10 minutes, chacun de son côté.

## Déroulé

1. **Confrontation des cotations** : tableau attribut par attribut, une colonne de notes par évaluateur, avec les preuves citées par chacun.
   - **Concentre le débrief sur les écarts ≥ 1 point** : c'est là que se cache l'information. Pour chaque écart, retourne aux preuves : « quel fait fonde ton 4 ? et toi, qu'as-tu vu qui fonde ton 2 ? » Souvent, l'un a entendu un fait que l'autre a raté — ou l'un cote une impression.
   - Toute note défendue sans fait cité est requalifiée : « impression, pas preuve ».

2. **Croisement avec le profil de matching** (`/analyse`) : les points de vigilance du profil ont-ils été discutés ? Un point de vigilance qu'aucun des deux ne peut lever reste ouvert — il ne disparaît pas parce qu'on aime bien le candidat.

3. **Comparaison entre candidats** (si plusieurs) : toujours contre la grille du poste, jamais candidat contre candidat (effet de contraste). Un tableau comparatif attributs × candidats, avec niveaux de preuve.

4. **Décision et documentation** dans `suivi.md` :
   - La décision (poursuivre / offre / arrêter) et les 2-3 faits qui la fondent.
   - Les réserves explicites et comment elles seront gérées : prise de références structurée ciblée sur les points de vigilance ([[preuves-directes]]) — aucune offre ne part avec un point de vigilance non levé sans référence —, ou objectif explicite de période d'essai.
   - **Vérifie la cohérence** : un attribut éliminatoire à 1-2 avec preuve solide + décision « offre » ⇒ demande une justification écrite. Si la réponse est « on le sent bien », dis clairement que la décision contredit la méthode — ils restent libres, mais en connaissance de cause, et c'est tracé.

5. **Rétro méthode** (2 min) : quelles questions ont discriminé, lesquelles n'ont rien donné → mets à jour `memoire/referentiel-questions/`. Si le recrutement est clos : proposer d'archiver, et rappeler la purge des dossiers candidats non retenus à 2 ans.

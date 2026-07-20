---
name: analyse
description: Analyser les réponses d'un candidat (transcript ou notes d'entretien) et produire son profil de matching avec points de vigilance et écarts probables.
---

# /analyse — Analyser un candidat

Objectif : produire `profil-matching.md` dans le dossier du candidat, au format défini par `memoire/methode/profil-matching.md`.

Entrée : un transcript d'entretien (fichier ou collé en conversation) et/ou les notes des interviewers. Sauvegarde d'abord le transcript dans `memoire/recrutements/<poste>-<annee>/candidats/<prenom-nom>/transcript-<date>.md`.

## Garde-fou d'entrée (anti-contamination)

Vérifie qu'un fichier `cotation-<prenom>.md` existe pour CHAQUE évaluateur ayant participé à l'entretien **avant** de produire le profil de matching. Sinon, refuse et explique : un profil lu avant de coter contamine l'évaluateur exactement comme l'avis d'un collègue — en pire, avec l'autorité de l'outil (voir la section « biais de l'outil » de [[biais-evaluateur]]). Propose le modèle de cotation (10 minutes, chacun de son côté), puis lance l'analyse.

## Déroulé

1. Relis la fiche de poste (attributs, pondérations, comportements observables) et `memoire/methode/hierarchie-des-preuves.md` + `profil-matching.md`.

2. **Extraction des preuves** — passe le transcript au crible, attribut par attribut :
   - Relève chaque fait, citation, récit pertinent et classe-le A/B/C/D.
   - Pondère chaque preuve A/B : ancienneté de la situation, proximité avec le contexte de l'entreprise, rôle réel du candidat (« je » ou « nous » ?).
   - Relève les signaux transverses : « nous » systématique, généralités permanentes, blâme des autres, aucune histoire d'échec, incohérences entre deux récits.
   - Note aussi ce que l'interviewer a raté : relance non faite, question sautée, question suggestive → ça alimente « zones non explorées » et « qualité de l'évaluation ».

3. **Cotation** : note chaque attribut /4 (échelle de [[attributs-observables]], ∅ si non exploré), toujours accompagnée du niveau de preuve et du fait qui la fonde. Si des cotations séparées d'évaluateurs existent, compare avec la tienne et intègre les écarts.

4. **Rédige le profil de matching** au format standard. Rappels critiques :
   - Ouvre le profil par l'encart « analyse assistée par IA — avis consultatif : la décision appartient aux évaluateurs ». Méfie-toi de ta prime à l'éloquence : un récit riche n'est pas un comportement plus solide qu'un récit maladroit ([[biais-evaluateur]]).
   - Le cœur du livrable = **points de vigilance** et **écarts probables poste ↔ candidat**, chacun fondé sur un fait cité et assorti d'un moyen de le lever (question au prochain entretien, vérification en prise de références, cadrage période d'essai).
   - Distingue « preuve d'absence » (contre-comportement observé) et « absence de preuve » (pas exploré). La seconde va dans « zones non explorées », jamais dans la cotation.
   - Rédige comme si le candidat allait lire (droit d'accès RGPD/LPD ou équivalent) : factuel, lié au poste, aucune donnée hors-poste (santé, famille, origine...). Si le transcript en contient, ne les reprends pas et signale-le.

5. Mets à jour `suivi.md`. Si un second entretien est probable, propose de générer les questions ciblées qui lèveraient les points de vigilance. Si les cotations séparées manquent, rappelle la règle : `/debrief` sera bloqué tant qu'elles n'existent pas.

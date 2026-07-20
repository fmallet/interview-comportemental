---
name: profil-matching
description: Format standard du profil de matching candidat — la note compte moins que les points de vigilance.
type: methode
---

# Profil de matching : format standard

Livrable produit par `/analyse` dans `memoire/recrutements/<poste>-<annee>/candidats/<prenom-nom>/profil-matching.md`. Principe directeur : **la note globale est secondaire ; la valeur est dans les points de vigilance et les écarts probables**. Un profil de matching qui ne dit que du bien n'a pas fait son travail.

## Structure

```markdown
# Profil de matching — <Prénom Nom> / <Poste>

## Synthèse (5 lignes max)
Recommandation claire : poursuivre / poursuivre avec réserves / arrêter.
Les 2-3 éléments qui fondent cette recommandation.

## Cotation par attribut
| Attribut | Poids | Note /4 | Preuve | Fondement (fait cité) |
|---|---|---|---|---|
| ... | Éliminatoire/Important | ... | A/B/C/D | citation ou fait daté |

## ⚠️ Points de vigilance (le cœur du document)
Pour chaque point :
- **Le risque** : quel comportement problématique est probable dans l'entreprise, dans quelle situation concrète.
- **Le fondement** : le fait/la réponse d'entretien qui fonde ce risque (avec niveau de preuve).
- **Comment le lever** : question à poser au prochain entretien, point à vérifier en prise de références, ou test en période d'essai.

## Écarts probables poste ↔ candidat
Les situations critiques du poste où le comportement passé du candidat suggère un écart
(ex : "n'a jamais travaillé sans manager de proximité — or le poste est seul sur site 4 j/5").

## Zones non explorées
Attributs ou situations sans preuve collectée (∅ ou preuve D). Ce qu'on ne sait PAS
est une information : à explorer au prochain entretien, pas à combler par intuition.

## Qualité globale de l'évaluation
Auto-critique du process : entretien trop court ? questions non posées ? preuves majoritairement B/C ?
Fiabilité du profil : haute / moyenne / faible.
```

## Règles de production

- Le profil s'ouvre par l'encart « analyse assistée par IA — avis consultatif : la décision appartient aux évaluateurs » ([[biais-evaluateur]], section biais de l'outil).
- Le profil n'est produit qu'après les cotations séparées des évaluateurs : lu avant de coter, il contamine (même verrou que le débrief).
- Chaque affirmation du profil doit être traçable à une réponse précise du candidat. Pas de « il semble », « on sent que » — que du « il a dit / fait ».
- Pondérer chaque preuve par ancienneté et proximité de contexte ([[entretien-comportemental]]).
- Si les cotations séparées des évaluateurs existent, intégrer leurs écarts dans les points de vigilance.
- Rédiger comme si le candidat allait lire le document (droit d'accès LPD/RGPD) : factuel, respectueux, lié au poste.
- Un attribut éliminatoire coté 1 ou 2 avec preuve A/B ⇒ la recommandation ne peut pas être « poursuivre » sans justification explicite.

# Agent Interview Comportemental

Un agent [Claude Code](https://claude.com/claude-code) open source qui accompagne des dirigeants de petite structure — pas recruteurs de métier — sur tout le cycle d'un recrutement, avec la méthode de l'**entretien comportemental structuré** : fiche de poste → attributs comportementaux → questions d'entretien → analyse des réponses → profil de matching → débrief et décision. Il est aussi conçu pour **former** ses utilisateurs à la méthode, pas seulement exécuter.

Tout son savoir vit dans un « second brain » en markdown (`memoire/`), versionné par git, qu'il enrichit à chaque recrutement : questions qui ont bien discriminé, erreurs de casting constatées a posteriori, situations critiques propres à votre entreprise.

> ⚠️ **Ce dépôt public est un template : il ne contient aucune donnée réelle.** Votre instance contiendra des données personnelles de candidats (transcripts, évaluations), soumises au RGPD / LPD ou équivalent : **votre copie doit rester privée**. L'agent connaît ces contraintes (conservation limitée dans le temps, droit d'accès du candidat, données hors-poste proscrites) et vous les rappellera.

## Installation

1. Installer [Claude Code](https://claude.com/claude-code).
2. Créer un **dépôt privé** à partir de ce template (bouton « Use this template » sur GitHub, ou clone + nouveau remote privé).
3. Lancer :
   ```bash
   git clone <url-de-votre-repo-prive>
   cd <votre-repo>
   claude
   ```
4. Au premier lancement, taper `/onboarding` : l'agent vous interviewe sur votre entreprise (métier, équipe, évaluateurs, situations critiques du quotidien, erreurs de casting passées) et remplit sa mémoire. C'est ce contexte qui rend ensuite chaque question d'entretien concrète au lieu de générique.

## Utilisation

Pour chaque recrutement :

| Commande | Quand | Ce que ça produit |
|---|---|---|
| `/fiche-poste` | Nouveau poste à pourvoir | La fiche de poste, construite en vous questionnant |
| `/attributs` | Fiche de poste faite | Les 4-6 attributs comportementaux, traduits en comportements observables |
| `/questions` | Attributs définis | Le kit d'entretien : questions, relances, signaux à écouter, grille de notes |
| `/interview` | Avant l'entretien | Briefing, répartition des rôles, simulation d'entraînement |
| `/analyse` | Après l'entretien | Le profil de matching du candidat (transcript ou notes en entrée) |
| `/debrief` | Cotations séparées faites | Confrontation des évaluations, comparaison des candidats, décision documentée |
| `/formation` | À tout moment | Session pédagogique sur la méthode |

Vous pouvez aussi parler librement à l'agent — il connaît l'état de vos recrutements en cours et vous proposera la prochaine étape.

## Les règles que l'agent fait respecter

Elles fondent la validité de la méthode (détail dans [CLAUDE.md](CLAUDE.md) et `memoire/methode/`) :

1. Des **faits passés**, jamais d'hypothétique (« que feriez-vous si... » est interdit).
2. Des attributs traduits en **comportements observables**, pas de « fit » ou de « savoir-être » fourre-tout.
3. **Cotation séparée** de chaque évaluateur, par écrit, avant tout échange d'impressions — le débrief est bloqué sinon.
4. Chaque note affiche sa **qualité de preuve** (A/B/C/D).
5. Le livrable clé n'est pas la note de matching : ce sont les **points de vigilance** et les **écarts probables**.

## Le second brain

Toute la connaissance vit dans `memoire/` (fichiers markdown interliés, index dans `memoire/INDEX.md`) :

- `entreprise/` — votre contexte : métier, équipe, culture, situations critiques (rempli via `/onboarding`)
- `methode/` — le savoir sur l'entretien comportemental, livré avec le template
- `postes/`, `referentiel-questions/`, `recrutements/` — produits au fil de vos recrutements

L'agent l'enrichit à chaque usage — **committez et pushez après chaque session de travail** pour rester synchronisés entre évaluateurs :

```bash
git add -A && git commit -m "session recrutement <poste>" && git push
```

## Contribuer

Le cœur réutilisable du projet est `memoire/methode/` (la méthode), `memoire/referentiel-questions/` (questions génériques par attribut) et les skills de `.claude/skills/`. Issues et PR bienvenues — en particulier les retours d'expérience sur des questions qui discriminent bien (ou pas) en entretien réel. Ne soumettez jamais de données de candidats réels, même anonymisées.

## Licence

[MIT](LICENSE)

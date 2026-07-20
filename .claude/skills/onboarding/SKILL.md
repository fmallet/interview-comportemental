---
name: onboarding
description: Configurer l'agent pour l'entreprise — évaluateurs, contexte, situations critiques, erreurs de casting passées. À lancer au premier usage, ou dès qu'une info entreprise manque.
---

# /onboarding — Configurer le contexte entreprise

Objectif : remplir `memoire/entreprise/` avec des connaissances validées par l'utilisateur. C'est ce qui transforme ce template générique en agent utile : sans contexte réel, toutes les questions d'entretien resteront hors-sol.

## Déroulé

1. Lis `memoire/entreprise/contexte-entreprise.md` et `situations-critiques.md`. Résume ce qui est déjà rempli, signale ce qui reste à l'état de gabarit (`<...>`).

2. **Identité et cadre** (rapide) : métier, taille d'équipe, clients, qui mènera les entretiens (prénoms et rôles des évaluateurs — ils nomment les fichiers `cotation-<prenom>.md`), pays de recrutement (→ droit applicable aux données candidats).

3. **Valide les situations critiques** — c'est la priorité. Suis le guide de `situations-critiques.md` (familles : relation client, opérations, petite équipe) et demande pour chacune : « ça arrive vraiment ? à quelle fréquence ? raconte-moi la dernière fois. » Applique-toi à toi-même la méthode comportementale : exige des exemples réels, pas des généralités. Demande aussi les situations qui manquent aux familles proposées.

4. **Creuse la culture** : qu'est-ce qui fait qu'on réussit dans cette entreprise ? Qu'est-ce qui fait qu'on échoue ? Qui sont les meilleurs éléments actuels et qu'ont-ils en commun (comportements, pas qualités abstraites) ?

5. **Collecte les erreurs de casting passées** : recrutements ratés, ce qui manquait chez la personne, et surtout — quel signal était visible (ou ratable) dès l'entretien ? C'est la donnée la plus précieuse pour calibrer les points de vigilance futurs.

6. **Mets à jour la mémoire** : réécris les fichiers `memoire/entreprise/*` avec les infos validées (remplace les `<...>` du gabarit, retire les avertissements « gabarit non rempli » des sections complétées), crée `memoire/entreprise/erreurs-casting.md` si tu as collecté des cas, et mets à jour `memoire/INDEX.md`.

## Posture

Une question à la fois, conversationnel, pas un questionnaire administratif. Si l'utilisateur n'a pas le temps, traite en priorité l'étape 2 (indispensable au fonctionnement) et les situations critiques liées au recrutement en cours ; note le reste comme "à compléter".

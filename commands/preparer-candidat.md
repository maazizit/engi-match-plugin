---
description: Prépare le dossier de suivi d'un candidat pour une offre (questions d'entretien et réponses attendues)
argument-hint: <slug-offre> <slug-candidat>
---

Charge le skill `match-cv-offre`. Arguments : `$ARGUMENTS` = `<slug-offre> <slug-candidat>`.

Lis `suivi/<slug-offre>/<slug-candidat>/fiche-match.md` (génère-la d'abord avec la logique de `/match` si elle n'existe pas).

Crée `suivi/<slug-offre>/<slug-candidat>/questions-entretien.md` :

1. **Questions de validation** : une par point `à vérifier` ou `partiel` de la fiche (trous, compétences non prouvées, séniorité, disponibilité, prétentions).
2. Pour chaque question :
   - **Pourquoi on la pose** (le point flou du CV) ;
   - **Réponse attendue** : éléments concrets d'une bonne réponse (outils, ordres de grandeur, exemples) ;
   - **Signaux d'alerte** : réponses vagues, contradictions avec le CV ;
   - **Notes de l'appel** : case vide à remplir par le recruteur.
3. 3 questions techniques ou métier calibrées sur les critères obligatoires de l'offre.
4. Une checklist logistique : disponibilité, préavis, mobilité, prétentions, accord pour transmettre le profil au client (RGPD).

Les « réponses attendues » sont des repères pour le recruteur, pas un verdict : ne jamais conclure sur le candidat avant l'entretien.

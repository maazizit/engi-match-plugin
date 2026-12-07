---
description: Sourcing interne : cherche dans le vivier de CV les profils disponibles qui correspondent à une offre
argument-hint: <chemin de l'offre>
---

Charge le skill `match-cv-offre`.

1. Lis l'offre `$ARGUMENTS` et extrais les critères.
2. Parcours `cvs/` (et `sourcing/` s'il existe). Lis, si présent, un fichier `cvs/_index.csv` avec les métadonnées : `fichier, statut (actif|place|a_relancer|ne_pas_contacter), disponibilite, dernier_contact, pretentions, consentement`.
3. **Écarte avant tout matching** les candidats `place` ou `ne_pas_contacter`, ou sans consentement valide ; liste-les à part avec la raison.
4. Applique ensuite le même pipeline que `/match` aux profils restants et écris `suivi/<slug-offre>/00-sourcing.md` : classement + date de dernier contact + prochaine action suggérée (relance, nouvel entretien).

Pour chaque profil, garde la source et la date de collecte. Ne contacte personne : prépare seulement des brouillons.

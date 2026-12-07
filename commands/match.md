---
description: Compare une offre à tous les CV du dossier cvs/ et produit un classement expliqué
argument-hint: <chemin de l'offre, ex. offres/acme-dev-python.md> [dossier-cvs]
---

Charge le skill `match-cv-offre`.

1. Lis l'offre : `$ARGUMENTS` (premier argument). Dossier de CV : le second argument, sinon `cvs/`.
2. Liste les CV (PDF, DOCX, MD, TXT). Pour chacun, lance le sous-agent `cv-parser`.
3. Applique la grille du skill à chaque CV.
4. Écris dans `suivi/<slug-offre>/` :
   - `00-classement.md` : tableau trié par score + justification d'une ligne ;
   - `<slug-candidat>/fiche-match.md` pour chaque candidat au verdict `Fort` ou `Possible`.
5. Affiche le top 5 dans la conversation et indique où sont les fichiers.

Ne modifie jamais `cvs/` ni `offres/`. Si un CV est illisible, signale-le dans le classement au lieu de le scorer.

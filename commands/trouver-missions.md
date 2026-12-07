---
description: (Optionnel) Cherche sur Collective des offres/missions qui correspondent à un CV de ton vivier. Nécessite le connecteur Collective Job Search.
argument-hint: <chemin du CV>
---

Ce connecteur est **optionnel** et va dans le sens inverse du matching : il cherche des **offres** pour un profil, pas des profils pour une offre.

1. Vérifie que le connecteur MCP `collective-job-search` est disponible. S'il ne l'est pas, arrête-toi et renvoie vers `docs/USER-GUIDE.md` (section « Connecteur Collective »).
2. Lance le sous-agent `cv-parser` sur `$ARGUMENTS`.
3. Construis des recherches à partir du titre, des compétences clés, de la localisation et du mode remote.
4. Interroge le connecteur (lecture seule) et liste les offres trouvées avec lien et raison de la correspondance.
5. Pour les 3 meilleures, applique la grille `match-cv-offre` et écris `suivi/missions-<slug-candidat>.md`.

Rappel : le connecteur est lié à **un compte talent Collective**. Ne l'utilise que pour des profils dont le titulaire est d'accord, et vérifie les CGU de Collective avant un usage pour le compte de tiers.

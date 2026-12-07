---
description: Rédige le message d'envoi d'un profil au client (brouillon à relire, jamais envoyé automatiquement)
argument-hint: <slug-offre> <slug-candidat> [--nominatif]
---

Charge le skill `match-cv-offre`. Arguments : `$ARGUMENTS`.

Lis la fiche-match et les notes d'entretien éventuelles dans `suivi/<slug-offre>/<slug-candidat>/`.

Écris `message-client.md` : un email court (objet + corps) qui contient :
- un résumé du profil **adapté à l'offre** (3 à 5 lignes, preuves concrètes du CV) ;
- la correspondance avec les critères obligatoires, point par point ;
- disponibilité et conditions, uniquement si connues et validées par le candidat ;
- le prochain pas proposé (créneau d'entretien).

**RGPD, par défaut :**
- Message **anonymisé** : ni nom, ni coordonnées, ni employeurs identifiants. Référence : « Profil <slug> ».
- N'ajoute `--nominatif` / le CV complet qu'après avoir vérifié que l'accord du candidat est coché dans `questions-entretien.md`. Sinon, refuse et dis pourquoi.
- Ne jamais inventer une disponibilité, un tarif ou une compétence.

Termine en rappelant : brouillon à relire et à envoyer par le recruteur.

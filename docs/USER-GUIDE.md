# Guide utilisateur : EngiMatch (RH / ESN)

## 1. Ce qu'il te faut
- **Claude Code** (CLI, application desktop ou web) : les plugins y sont pris en charge.
- Un dossier de travail avec tes CV et tes offres (voir §3).
- Pour le connecteur Collective (optionnel) : un compte **talent** Collective.

## 2. Installer le plugin

Dans Claude Code :

```text
/plugin marketplace add maazizit/engi-match-plugin
/plugin install engi-match@engi-match-plugin
```

Le repo est privé : il faut que ton compte GitHub y ait accès (identifiants git configurés sur ta machine). Puis relance Claude Code ou tape `/reload-plugins`.

Vérifie : `/help` doit lister `/match`, `/preparer-candidat`, `/message-client`, `/sourcer`, `/trouver-missions`.

Test en local sans passer par GitHub :

```bash
claude --plugin-dir /chemin/vers/engi-match-plugin
```

## 3. Organiser ton espace de travail

```text
mon-espace-recrutement/
├── cvs/                  ← tes CV (PDF, DOCX, MD)
│   └── _index.csv        ← optionnel : statut, disponibilité, consentement
├── offres/               ← une offre par fichier .md
└── suivi/                ← généré par le plugin
```

`_index.csv` (utilisé par `/sourcer`) :

```csv
fichier,statut,disponibilite,dernier_contact,pretentions,consentement
dupont-marie.pdf,actif,2026-01-15,2026-11-20,550,oui
martin-karim.docx,place,2027-06-01,2026-09-02,600,oui
```

Statuts : `actif`, `place`, `a_relancer`, `ne_pas_contacter`.

**Ne commite jamais `cvs/` ni `suivi/` dans git** : ce sont des données personnelles. Le `.gitignore` du plugin les exclut, ajoute la même règle à ton propre espace.

## 4. Utiliser

| Commande | Rôle |
|---|---|
| `/match offres/acme.md` | Compare l'offre à tous les CV et écrit le classement dans `suivi/` |
| `/preparer-candidat acme marie-dupont` | Questions d'entretien + réponses attendues + notes |
| `/message-client acme marie-dupont` | Brouillon d'email client (anonymisé par défaut) |
| `/sourcer offres/acme.md` | Sourcing interne : écarte les profils placés / sans consentement, puis matche |
| `/trouver-missions cvs/dupont-marie.pdf` | (Optionnel) Cherche des offres sur Collective pour ce profil |

Le plugin ne contacte jamais personne : tout est brouillon, le recruteur relit et envoie.

## 5. Connecteur Collective (optionnel)

**À quoi il sert vraiment.** « Collective Job Search » est fait pour un **talent** qui cherche des offres : il recherche des offres et lit le profil du compte connecté, en lecture seule. Il ne permet **pas** de chercher des candidats. Pour une ESN, il sert à trouver des **missions** pour un consultant (`/trouver-missions`).

**Claude Code (CLI)** :

```bash
claude mcp add --transport http collective-job-search https://api.collective.work/mcp/talent
```

Puis dans Claude Code, `/mcp` → `collective-job-search` → s'authentifier avec ton compte talent Collective et approuver la connexion.

**Claude.ai / Claude Desktop** : Paramètres → Connecteurs → *Ajouter un connecteur personnalisé* → nom `Collective Job Search`, URL `https://api.collective.work/mcp/talent` → connecte-toi et approuve.

Le connecteur n'est volontairement **pas** activé par défaut dans le plugin : EngiMatch fonctionne sans.

**Avant d'utiliser** : le connecteur est rattaché à un compte talent personnel. Vérifie les CGU de Collective avant un usage pour le compte de tiers, et n'utilise que des profils dont le titulaire est d'accord.

## 6. RGPD, en bref
- Garde la source et la date de collecte de chaque profil.
- Informe les candidats et obtiens leur accord avant d'envoyer leur CV à un client ; le message est anonymisé par défaut.
- Supprime les CV qui n'ont plus de base légale (durée de conservation à fixer avec ton DPO).
- Le score est une aide : la décision reste humaine.

## 7. Dépannage
- **Commandes absentes** : `/reload-plugins` ou relance Claude Code ; vérifie `/plugin`.
- **CV illisible** (scan sans texte) : le plugin le signale sans le scorer ; fais un OCR ou fournis une version texte.
- **Connecteur Collective non disponible** : `/mcp`, puis refais l'authentification.

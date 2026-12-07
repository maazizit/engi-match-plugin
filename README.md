# EngiMatch : plugin Claude pour RH / ESN

Matching CV ↔ offres, préparation des entretiens, messages client, sourcing interne.

```text
/plugin marketplace add maazizit/engi-match-plugin
/plugin install engi-match@engi-match-plugin
```

| Commande | Rôle |
|---|---|
| `/match` | Classe les CV d'un dossier pour une offre, score expliqué |
| `/preparer-candidat` | Questions d'entretien + réponses attendues |
| `/message-client` | Brouillon d'email client, anonymisé par défaut |
| `/sourcer` | Sourcing dans le vivier interne (statut, consentement) |
| `/trouver-missions` | Optionnel : offres Collective pour un profil |

Documentation complète : [docs/USER-GUIDE.md](docs/USER-GUIDE.md).
Exemples fictifs : `examples/`.

**Données personnelles :** `cvs/` et `suivi/` sont ignorés par git. Ne commite jamais de vrais CV.

## Roadmap
- v1 : matching, suivi, message client, sourcing interne.
- v2 : connecteur ATS / base de profils sous licence, export DOCX.

Licence MIT.

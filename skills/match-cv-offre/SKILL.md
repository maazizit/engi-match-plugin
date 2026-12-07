---
name: match-cv-offre
description: Compare un CV à une offre d'emploi ou de mission et produit un score expliqué critère par critère, avec points forts, manques et points à vérifier. À utiliser pour tout matching CV ↔ offre côté RH/ESN, en français ou en anglais.
---

# Matching CV ↔ offre

## Principes
- **Ne rien inventer.** Si le CV ne dit pas quelque chose, c'est « à vérifier », jamais supposé ni pénalisé comme un manque avéré.
- **Chaque score est justifié** par une citation courte du CV et du critère de l'offre.
- **Le score aide la décision, il ne la remplace pas.** Le recruteur tranche.
- **Langue** : celle de l'offre (français ou anglais).
- **Équité** : ne jamais utiliser âge, genre, origine, photo, situation familiale ou état de santé. Les ignorer s'ils apparaissent dans le CV.

## Étape 1 : extraire les critères de l'offre
Classer en : **obligatoires** (éliminatoires), **souhaités**, séniorité / années d'expérience, langues, localisation et mode de travail (remote/hybride/site), contraintes (visa, habilitation, disponibilité, TJM/salaire), contexte métier.
Si l'offre est ambiguë, lister les hypothèses prises en haut du rapport.

## Étape 2 : normaliser le CV
Utiliser le sous-agent `cv-parser` pour obtenir un JSON : identité (interne uniquement), titre, compétences (avec niveau/années si présents), expériences, formations, langues, localisation, disponibilité, mobilité.

## Étape 3 : scorer (grille par défaut, sur 100)
| Critère | Poids |
|---|---|
| Compétences obligatoires | 40 |
| Séniorité / expérience pertinente | 20 |
| Compétences souhaitées | 15 |
| Contexte métier / secteur | 10 |
| Langues | 5 |
| Localisation / mode de travail / disponibilité | 10 |

Pour chaque critère : points obtenus, preuve (citation du CV), statut `OK` / `partiel` / `manquant` / `à vérifier`.
**Règle éliminatoire** : si un critère obligatoire est `manquant` (avéré, pas seulement absent du CV), plafonner le score à 49 et le dire explicitement.
Le recruteur peut fournir ses propres poids : les utiliser à la place.

## Étape 4 : rendu (fiche-match)
1. Verdict en une ligne : `Fort` (≥75) / `Possible` (50-74) / `Faible` (<50), avec le score.
2. Tableau critère par critère.
3. Points forts (3 max), manques et risques.
4. **À vérifier** : tout ce que le CV ne permet pas de conclure (devient des questions d'entretien).
5. Hypothèses prises.

## Classement (batch)
Pour plusieurs CV : un tableau trié par score (nom, score, verdict, critère bloquant éventuel, 1 ligne de justification), puis une fiche-match par candidat retenu.

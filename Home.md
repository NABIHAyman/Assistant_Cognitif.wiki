![Python](https://img.shields.io/badge/python-3.11-blue)
![Docker](https://img.shields.io/badge/docker-ready-blue)
![LLM](https://img.shields.io/badge/LLM-Gemini-orange)
![License](https://img.shields.io/badge/license-MIT-green)* 1. 

---

# Assistant Cognitif — Documentation

<img width="1200" height="654" alt="image" src="https://github.com/user-attachments/assets/91cffb2f-d143-4e68-82de-0b38ab524a71" />


Bienvenue sur le wiki du projet. Cette documentation couvre l'architecture technique, les décisions de conception, et les guides d'utilisation avancée.

---

# Table des matières

- [Architecture du système](#architecture-du-système)
- [Pipeline de traitement](#pipeline-de-traitement)
- [Configuration LLM — instructions.md](#configuration-llm--instructionsmd)
- [Orchestrateur — Référence](#orchestrateur--référence)
- [Exécuteur — Référence](#exécuteur--référence)
- [Recherche — Référence](#recherche--référence)
- [Consolidateur — Référence](#consolidateur--référence)
- [Gestion des quotas API](#gestion-des-quotas-api)
- [Arborescence mémoire](#arborescence-mémoire)
- [Décisions architecturales](#décisions-architecturales)
- [Roadmap](#roadmap)

---

# Architecture du système

Le système est organisé en deux couches distinctes.

## Couche de gouvernance

Gère le flux des propositions avant intégration dans la mémoire.

```
images/inbox/
    ↓
orchestrator_gemini.py  (analyse + classification)
    ↓
memory/proposals/*.json  (en attente de validation humaine)
    ↓
executor.py  (validation interactive)
    ↓
memory/**/*.md  (mémoire permanente)
```

## Couche de consultation

Permet de retrouver et d'entretenir la mémoire.

```
search.py        →  recherche full-text dans memory/
consolidate.py   →  fusion des fichiers thématiquement proches
```

---

# Pipeline de traitement

## 1. Optimisation de l'image

Avant tout appel API, l'image est optimisée en mémoire :

- Redimensionnement proportionnel si le plus grand côté dépasse **1200px**
- Compression en **WebP qualité 80**
- Aucune écriture disque

Cela réduit les tokens visuels d’un facteur **~10** sur les photos haute résolution.

---

## 2. Construction du prompt

Le prompt système est assemblé dynamiquement à chaque image.

```
instructions.md
+
liste des fichiers existants dans memory/
+
contrainte JSON absolue (format de sortie)
```

Coût approximatif :

```
~500 tokens par requête (texte seul)
```

---

## 3. Appel API avec retry + throttle

- **Throttle proactif** : 4 secondes entre chaque image  
  → ≤ 15 requêtes/minute (limite free tier)

- **Retry backoff** :  
  sur erreur `429`, le script lit `retryDelay` dans la réponse API et attend ce délai avant de retenter.

Nombre maximum de tentatives :

```
MAX_RETRIES = 3
```

---

## 4. Proposition JSON

Le LLM retourne un objet structuré.

```json
{
  "analyse_visuelle": "Description de l'image.",
  "valeur_extraite": "Information utile isolée.",
  "action_proposee": "append | create | ignore",
  "fichier_cible": "dossier/fichier.md",
  "tags": ["#tag1", "#tag2"],
  "justification": "Raison du choix.",
  "contenu_markdown": "Texte structuré prêt à fusionner.",
  "_meta": {
    "source_image": "1.jpg",
    "processed_at": "2026-03-05 10:58:48",
    "model": "gemini-2.5-flash-lite"
  }
}
```

---

## 5. Validation humaine

L’exécuteur présente :

- l’analyse
- le contenu proposé
- les métadonnées

La décision est **toujours humaine**.

Aucune écriture automatique dans la mémoire.

---

# Configuration LLM — `instructions.md`

Fichier situé dans :

```
assistant/core/instructions.md
```

C’est **le seul fichier à modifier** pour changer le comportement du système.

---

## Structure

```markdown
# MISSION
Contexte utilisateur et règle d'or.

# RÈGLES DE ROUTAGE
1. Filtre anti-bruit
2. append vs create
3. Fallback inbox.md
4. Règle watchlist
5. Convention de nommage

# TRAITEMENT ET STYLE DE RÉDACTION
- Style pédagogique
- Préservation du code
- Format watchlist
```

---

## Convention de nommage

```
[domaine]_[concept_principal]_[précision_optionnelle].md
```

Entre **3 et 5 mots**, jamais un mot seul.

Exemples :

```
python_decorators_use_cases.md
aspnet_mvc_vs_webapi.md
jwt_auth_microservices.md
```

Exemple invalide :

```
architecture.md
```

---

# Orchestrateur — Référence

Fichier :

```
src/orchestrator_gemini.py
```

Version :

```
V2.4
```

| Variable | Défaut | Description |
|---|---|---|
| DRY_RUN | true | Mode audit |
| THROTTLE_SECONDS | 4 | Pause entre images |
| MAX_RETRIES | 3 | Retry sur 429 |
| RETRY_BASE_DELAY | 60 | Délai minimum |

---

## Mode DRY_RUN=true

- aucun appel API
- log du prompt
- image conservée dans `inbox/`

## Mode DRY_RUN=false

- appel API réel
- image déplacée vers `archive/` ou `trash/`

---

# Exécuteur — Référence

Fichier :

```
src/executor.py
```

Version :

```
V2.1
```

Commandes disponibles :

| Touche | Action | Destination |
|---|---|---|
| o | Approuver | approved/ |
| n | Rejeter | rejected/ |
| s | Skip | skipped/ |
| q | Quitter | — |

Comportement spécial :

Si `create` est demandé mais que le fichier existe déjà :

```
bascule automatique vers append
```

---

# Recherche — Référence

Fichier :

```
src/search.py
```

Exemples :

```bash
python src/search.py "microservices"

python src/search.py "python" --tags

python src/search.py "Program.cs" --file tech/aspnet_mvc_vs_webapi.md

python src/search.py "API" --case-sensitive

python src/search.py --list
```

Chaque résultat affiche :

```
3 lignes de contexte autour du match
```

avec surlignage :

```
>>> terme <<<
```

---

# Consolidateur — Référence

Fichier :

```
src/consolidate.py
```

Algorithme de similarité :

```
60% tags (Jaccard)
40% mots-clés top 30
```

Seuil par défaut :

```
0.35
```

Commandes :

```bash
python src/consolidate.py --dry-run

python src/consolidate.py

python src/consolidate.py --threshold 0.5
```

Mode interactif :

```
f → fusionner
s → skip
r → renommer
q → quitter
```

---

# Gestion des quotas API

| Modèle | Req/jour | Usage |
|---|---|---|
| gemini-2.5-flash-lite | élevé | production |
| gemini-2.0-flash | ~1500 | fallback |
| gemini-2.5-flash | ~20 | cas difficiles |
| gemini-2.5-pro | faible | éviter |

---

## Stratégie pour 100+ images

1️⃣ `.env`

```
GEMINI_MODEL=gemini-2.5-flash-lite
```

2️⃣ throttle

```
THROTTLE_SECONDS=4
```

3️⃣ lancer le batch le soir.

---

## Diagnostic des modèles

```bash
docker exec -it cognition_phase1 python src/list_models.py
```

---

# Arborescence mémoire

```
memory/

├── inbox.md
├── culture/
│   └── watchlist.md
├── tech/
├── ai/
├── outils_ia/

├── proposals/
├── approved/
├── rejected/
└── skipped/
```

Les dossiers :

```
proposals
approved
rejected
skipped
```

sont des dossiers de **gouvernance** et contiennent uniquement des `.json`.

---

# Décisions architecturales

## Pourquoi JSON pour les proposals ?

Contrat de données propre entre :

```
orchestrator → executor
```

Le parsing JSON est plus robuste que du parsing Markdown.

---

## Pourquoi un seul `instructions.md` ?

Avant :

```
identity.md
rules.md
approval.md
```

Total :

```
~1343 tokens
```

Après consolidation :

```
~500 tokens
```

Soit **-63% de coût**.

---

## Pourquoi le throttle proactif ?

Le retry réactif déclenche des erreurs 429 répétées sur gros batch.

Le throttle proactif :

```
maintient un débit stable
```

et évite les quotas.

---

## Pourquoi 1200px ?

Bon compromis :

- lisibilité du texte
- économie de tokens

1024px économise ~20% mais peut perdre des caractères.

---

# Roadmap

| Phase | Statut | Contenu |
|---|---|---|
| Phase 1 | ✅ | pipeline complet |
| Phase 2 | ✅ | search + consolidate |
| Phase 3 | 🔲 | vector search / RAG |
| Phase 4 | 🔲 | interface web |

---
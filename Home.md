<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Assistant Cognitif — Documentation</h1>
<p>Bienvenue sur le wiki du projet. Cette documentation couvre l'architecture technique, les décisions de conception, et les guides d'utilisation avancée.</p>
<hr>
<h2>Table des matières</h2>
<ul>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#architecture-du-syst%C3%A8me">Architecture du système</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#pipeline-de-traitement">Pipeline de traitement</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#configuration-llm--instructionsmd">Configuration LLM — instructions.md</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#orchestrateur--r%C3%A9f%C3%A9rence">Orchestrateur — Référence</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#ex%C3%A9cuteur--r%C3%A9f%C3%A9rence">Exécuteur — Référence</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#recherche--r%C3%A9f%C3%A9rence">Recherche — Référence</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#consolidateur--r%C3%A9f%C3%A9rence">Consolidateur — Référence</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#gestion-des-quotas-api">Gestion des quotas API</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#arborescence-m%C3%A9moire">Arborescence mémoire</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#d%C3%A9cisions-architecturales">Décisions architecturales</a></li>
<li><a href="https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#roadmap">Roadmap</a></li>
</ul>
<hr>
<h2>Architecture du système</h2>
<p>Le système est organisé en deux couches distinctes.</p>
<p><strong>Couche de gouvernance</strong> — gère le flux des propositions avant intégration dans la mémoire.</p>
<pre><code>images/inbox/
    ↓
orchestrator_gemini.py  (analyse + classification)
    ↓
memory/proposals/*.json  (en attente de validation humaine)
    ↓
executor.py  (validation interactive)
    ↓
memory/**/*.md  (mémoire permanente)
</code></pre>
<p><strong>Couche de consultation</strong> — permet de retrouver et d'entretenir la mémoire.</p>
<pre><code>search.py        →  recherche full-text dans memory/
consolidate.py   →  fusion des fichiers thématiquement proches
</code></pre>
<hr>
<h2>Pipeline de traitement</h2>
<h3>1. Optimisation de l'image</h3>
<p>Avant tout appel API, l'image est optimisée en mémoire :</p>
<ul>
<li>Redimensionnement proportionnel si le plus grand côté dépasse 1200px</li>
<li>Compression en WebP qualité 80 (sans écriture disque)</li>
</ul>
<p>Cela réduit les tokens visuels d'un facteur ~10 sur les photos haute résolution.</p>
<h3>2. Construction du prompt</h3>
<p>Le prompt système est assemblé dynamiquement à chaque image :</p>
<pre><code>instructions.md
+
liste des fichiers existants dans memory/
+
contrainte JSON absolue (format de sortie)
</code></pre>
<p>Le coût est ~500 tokens par requête (texte seul, hors image).</p>
<h3>3. Appel API avec retry + throttle</h3>
<ul>
<li><strong>Throttle proactif</strong> : 4 secondes entre chaque image (≤ 15 req/min, limite free tier)</li>
<li><strong>Retry backoff</strong> : sur erreur 429, le script lit le <code>retryDelay</code> dans la réponse et attend ce délai avant de retenter (max 3 tentatives)</li>
</ul>
<h3>4. Proposition JSON</h3>
<p>Le LLM retourne un objet JSON structuré :</p>
<pre><code class="language-json">{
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
</code></pre>
<h3>5. Validation humaine</h3>
<p>L'exécuteur présente chaque proposition avec l'analyse complète, le contenu à insérer, et les métadonnées. La décision est humaine — jamais automatique.</p>
<hr>
<h2>Configuration LLM — <code>instructions.md</code></h2>
<p>Fichier unique situé dans <code>assistant/core/instructions.md</code>. C'est le seul fichier à modifier pour changer le comportement du système.</p>
<p><strong>Structure :</strong></p>
<pre><code class="language-markdown"># MISSION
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
</code></pre>
<p><strong>Convention de nommage des fichiers (règle 5) :</strong></p>
<pre><code>[domaine]_[concept_principal]_[précision_optionnelle].md
</code></pre>
<p>Entre 3 et 5 mots, jamais un mot seul. Exemples :</p>
<ul>
<li><code>python_decorators_use_cases.md</code> ✅</li>
<li><code>aspnet_mvc_vs_webapi.md</code> ✅</li>
<li><code>jwt_auth_microservices.md</code> ✅</li>
<li><code>architecture.md</code> ❌ (trop vague)</li>
</ul>
<hr>
<h2>Orchestrateur — Référence</h2>
<p><strong>Fichier :</strong> <code>src/orchestrator_gemini.py</code><br>
<strong>Version :</strong> V2.4</p>

Variable | Défaut | Description
-- | -- | --
DRY_RUN | true | Mode audit — aucun appel API
THROTTLE_SECONDS | 4 | Pause entre chaque image
MAX_RETRIES | 3 | Tentatives sur erreur 429
RETRY_BASE_DELAY | 60 | Délai plancher si absent de la réponse API

</body></html><!--EndFragment-->
</body>
</html># Assistant Cognitif — Documentation

Bienvenue sur le wiki du projet. Cette documentation couvre l'architecture technique, les décisions de conception, et les guides d'utilisation avancée.

---

## Table des matières

- [[Architecture du système](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#architecture-du-syst%C3%A8me)](#architecture-du-système)
- [[Pipeline de traitement](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#pipeline-de-traitement)](#pipeline-de-traitement)
- [[Configuration LLM — instructions.md](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#configuration-llm--instructionsmd)](#configuration-llm--instructionsmd)
- [[Orchestrateur — Référence](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#orchestrateur--r%C3%A9f%C3%A9rence)](#orchestrateur--référence)
- [[Exécuteur — Référence](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#ex%C3%A9cuteur--r%C3%A9f%C3%A9rence)](#exécuteur--référence)
- [[Recherche — Référence](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#recherche--r%C3%A9f%C3%A9rence)](#recherche--référence)
- [[Consolidateur — Référence](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#consolidateur--r%C3%A9f%C3%A9rence)](#consolidateur--référence)
- [[Gestion des quotas API](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#gestion-des-quotas-api)](#gestion-des-quotas-api)
- [[Arborescence mémoire](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#arborescence-m%C3%A9moire)](#arborescence-mémoire)
- [[Décisions architecturales](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#d%C3%A9cisions-architecturales)](#décisions-architecturales)
- [[Roadmap](https://claude.ai/chat/42066c56-5527-40d3-9566-e63978256477#roadmap)](#roadmap)

---

## Architecture du système

Le système est organisé en deux couches distinctes.

**Couche de gouvernance** — gère le flux des propositions avant intégration dans la mémoire.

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

**Couche de consultation** — permet de retrouver et d'entretenir la mémoire.

```
search.py        →  recherche full-text dans memory/
consolidate.py   →  fusion des fichiers thématiquement proches
```

---

## Pipeline de traitement

### 1. Optimisation de l'image

Avant tout appel API, l'image est optimisée en mémoire :
- Redimensionnement proportionnel si le plus grand côté dépasse 1200px
- Compression en WebP qualité 80 (sans écriture disque)

Cela réduit les tokens visuels d'un facteur ~10 sur les photos haute résolution.

### 2. Construction du prompt

Le prompt système est assemblé dynamiquement à chaque image :

```
instructions.md
+
liste des fichiers existants dans memory/
+
contrainte JSON absolue (format de sortie)
```

Le coût est ~500 tokens par requête (texte seul, hors image).

### 3. Appel API avec retry + throttle

- **Throttle proactif** : 4 secondes entre chaque image (≤ 15 req/min, limite free tier)
- **Retry backoff** : sur erreur 429, le script lit le `retryDelay` dans la réponse et attend ce délai avant de retenter (max 3 tentatives)

### 4. Proposition JSON

Le LLM retourne un objet JSON structuré :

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

### 5. Validation humaine

L'exécuteur présente chaque proposition avec l'analyse complète, le contenu à insérer, et les métadonnées. La décision est humaine — jamais automatique.

---

## Configuration LLM — `instructions.md`

Fichier unique situé dans `assistant/core/instructions.md`. C'est le seul fichier à modifier pour changer le comportement du système.

**Structure :**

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

**Convention de nommage des fichiers (règle 5) :**

```
[domaine]_[concept_principal]_[précision_optionnelle].md
```

Entre 3 et 5 mots, jamais un mot seul. Exemples :
- `python_decorators_use_cases.md` ✅
- `aspnet_mvc_vs_webapi.md` ✅
- `jwt_auth_microservices.md` ✅
- `architecture.md` ❌ (trop vague)

---

## Orchestrateur — Référence

**Fichier :** `src/orchestrator_gemini.py`  
**Version :** V2.4

| Variable | Défaut | Description |
|---|---|---|
| `DRY_RUN` | `true` | Mode audit — aucun appel API |
| `THROTTLE_SECONDS` | `4` | Pause entre chaque image |
| `MAX_RETRIES` | `3` | Tentatives sur erreur 429 |
| `RETRY_BASE_DELAY` | `60` | Délai plancher si absent de la réponse API |

**Mode DRY_RUN=true :** log du prompt uniquement, aucun appel API, image conservée dans `inbox/`.

**Mode DRY_RUN=false :** appel API complet, image déplacée vers `archive/` ou `trash/`.

---

## Exécuteur — Référence

**Fichier :** `src/executor.py`  
**Version :** V2.1

Commandes disponibles :

| Touche | Action | Destination du JSON |
|---|---|---|
| `o` | Approuver — fusionne dans memory/ | `approved/` |
| `n` | Rejeter | `rejected/` |
| `s` | Skip — reporte à la prochaine session | `skipped/` |
| `q` | Quitter — les proposals restantes restent dans `proposals/` | — |

**Comportement sur `create` si le fichier existe déjà :** alerte affichée, bascule automatique en `append`.

---

## Recherche — Référence

**Fichier :** `src/search.py`

```bash
# Recherche texte libre (toute la mémoire)
python src/search.py "microservices"

# Recherche par tag
python src/search.py "python" --tags

# Recherche dans un fichier spécifique
python src/search.py "Program.cs" --file tech/aspnet_mvc_vs_webapi.md

# Recherche sensible à la casse
python src/search.py "API" --case-sensitive

# Lister tous les fichiers avec stats
python src/search.py --list
```

Chaque résultat affiche 3 lignes de contexte autour du match, avec le terme recherché surligné (`>>> terme <<<`).

---

## Consolidateur — Référence

**Fichier :** `src/consolidate.py`

**Algorithme de similarité :**
- 60% — similarité des tags (Jaccard)
- 40% — similarité des mots-clés top 30 (Jaccard)
- Seuil par défaut : 35%

```bash
# Voir les candidats sans modifier (recommandé en premier)
python src/consolidate.py --dry-run

# Lancement standard
python src/consolidate.py

# Seuil plus strict
python src/consolidate.py --threshold 0.5
```

Commandes interactives : `[f]` Fusionner · `[s]` Skip · `[r]` Renommer avant fusion · `[q]` Quitter

---

## Gestion des quotas API

| Modèle | Req/jour (free) | Usage recommandé |
|---|---|---|
| `gemini-2.5-flash-lite` | Généreux | **Production — batches quotidiens** |
| `gemini-2.0-flash` | ~1500 | Fallback volumétrie |
| `gemini-2.5-flash` | ~20 | Images difficiles ponctuelles |
| `gemini-2.5-pro` | Faible | Ne pas utiliser |

**Stratégie pour 100+ images :**
1. `GEMINI_MODEL=gemini-2.5-flash-lite` dans `.env`
2. `THROTTLE_SECONDS=4` (déjà configuré par défaut)
3. Lancer le soir — tout est prêt le lendemain matin

**Diagnostiquer les modèles disponibles :**
```bash
docker exec -it cognition_phase1 python src/list_models.py
```

---

## Arborescence mémoire

```
memory/
├── inbox.md              ← Fallback et triage (#a_classifier)
├── culture/
│   └── watchlist.md      ← Films, séries, animes (une ligne par entrée)
├── tech/                 ← Notes techniques (code, frameworks, langages)
├── ai/                   ← Architecture d'agents, outils IA
├── outils_ia/            ← Outils IA spécifiques
├── proposals/            ← JSON en attente de validation
├── approved/             ← JSON validés (archive traçabilité)
├── rejected/             ← JSON rejetés (archive traçabilité)
└── skipped/              ← JSON reportés (traités à la prochaine session)
```

Les dossiers `proposals/approved/rejected/skipped/` sont des dossiers de **gouvernance** — ils ne contiennent que des `.json`. Ils sont ignorés par `get_existing_categories()` et n'apparaissent pas dans la liste des fichiers envoyée au LLM.

---

## Décisions architecturales

### Pourquoi JSON pour les proposals ?

Les proposals sont sauvegardées en `.json` (pas en `.md`) pour un contrat de données propre entre l'orchestrateur et l'exécuteur. Le parsing JSON natif est plus robuste que le parsing regex sur du Markdown.

### Pourquoi un seul `instructions.md` ?

Initialement le système utilisait trois fichiers (`identity.md`, `rules.md`, `approval.md`) pour ~1343 tokens. La consolidation en un seul fichier a réduit le coût à ~500 tokens (-63%) en conservant 95% de l'information utile.

### Pourquoi le throttle proactif plutôt que le retry réactif ?

Le retry réactif (attendre le 429 puis retenter) est adapté aux erreurs rares. Sur un batch de 1000 images, déclencher systématiquement le 429 crée une boucle d'attente inefficace. Le throttle proactif maintient un rythme constant sous le seuil et ne déclenche jamais le mécanisme de quota.

### Pourquoi 1200px pour le resize ?

Préserve suffisamment de détail pour lire du texte dense (code sur tableau blanc, légendes, titres de livres). Réduire à 1024px économise ~15-20% de tokens visuels mais risque de rater des caractères sur les photos de cours. Le gain marginal ne justifie pas le risque.

---

## Roadmap

| Phase | Statut | Contenu |
|---|---|---|
| Phase 1 | ✅ Complète | Pipeline orchestrator → proposals → executor |
| Phase 2 | ✅ Complète | `search.py` + `consolidate.py` |
| Phase 3 | 🔲 Planifiée | Vector Search / RAG (~50+ fichiers) |
| Phase 4 | 🔲 Planifiée | Interface web de consultation et validation |
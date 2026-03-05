<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Assistant Cognitif — Documentation</title>
    <style>
        html {
            scroll-behavior: smooth;
        }
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            max-width: 900px;
            margin: 0 auto;
            padding: 20px;
        }
        h2 {
            scroll-margin-top: 20px;
            border-bottom: 1px solid #ccc;
            padding-bottom: 5px;
        }
        pre {
            background-color: #f4f4f4;
            padding: 10px;
            border-radius: 5px;
            overflow-x: auto;
        }
        code {
            font-family: Consolas, monospace;
            background-color: #f4f4f4;
            padding: 2px 4px;
            border-radius: 3px;
        }
        table {
            border-collapse: collapse;
            width: 100%;
            margin-bottom: 20px;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: left;
        }
        th {
            background-color: #f2f2f2;
        }
    </style>
</head>
<body>

    <h1>Assistant Cognitif — Documentation</h1>
    <p>Bienvenue sur le wiki du projet. Cette documentation couvre l'architecture technique, les décisions de conception, et les guides d'utilisation avancée.</p>
    
    <hr>
    
    <h2>Table des matières</h2>
    <ul>
        <li><a href="#architecture">Architecture du système</a></li>
        <li><a href="#pipeline">Pipeline de traitement</a></li>
        <li><a href="#config-llm">Configuration LLM — instructions.md</a></li>
        <li><a href="#orchestrateur">Orchestrateur — Référence</a></li>
        <li><a href="#executeur">Exécuteur — Référence</a></li>
        <li><a href="#recherche">Recherche — Référence</a></li>
        <li><a href="#consolidateur">Consolidateur — Référence</a></li>
        <li><a href="#quotas">Gestion des quotas API</a></li>
        <li><a href="#arborescence">Arborescence mémoire</a></li>
        <li><a href="#decisions">Décisions architecturales</a></li>
        <li><a href="#roadmap">Roadmap</a></li>
    </ul>
    
    <hr>
    
    <h2 id="architecture">Architecture du système</h2>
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

    <h2 id="pipeline">Pipeline de traitement</h2>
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

    <h2 id="config-llm">Configuration LLM — instructions.md</h2>
    <p>Fichier unique situé dans <code>assistant/core/instructions.md</code>. C'est le seul fichier à modifier pour changer le comportement du système.</p>
    <p><strong>Structure :</strong></p>
<pre><code class="language-markdown"># MISSION
Contexte utilisateur et règle d'or.

#### RÈGLES DE ROUTAGE
1. Filtre anti-bruit
2. append vs create
3. Fallback inbox.md
4. Règle watchlist
5. Convention de nommage

#### TRAITEMENT ET STYLE DE RÉDACTION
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

    <h2 id="orchestrateur">Orchestrateur — Référence</h2>
    <p><strong>Fichier :</strong> <code>src/orchestrator_gemini.py</code><br>
    <strong>Version :</strong> V2.4</p>
    <table>
        <thead>
            <tr>
                <th>Variable</th>
                <th>Défaut</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>DRY_RUN</td>
                <td>true</td>
                <td>Mode audit — aucun appel API</td>
            </tr>
            <tr>
                <td>THROTTLE_SECONDS</td>
                <td>4</td>
                <td>Pause entre chaque image</td>
            </tr>
            <tr>
                <td>MAX_RETRIES</td>
                <td>3</td>
                <td>Tentatives sur erreur 429</td>
            </tr>
            <tr>
                <td>RETRY_BASE_DELAY</td>
                <td>60</td>
                <td>Délai plancher si absent de la réponse API</td>
            </tr>
        </tbody>
    </table>
    <p><strong>Mode DRY_RUN=true :</strong> log du prompt uniquement, aucun appel API, image conservée dans <code>inbox/</code>.</p>
    <p><strong>Mode DRY_RUN=false :</strong> appel API complet, image déplacée vers <code>archive/</code> ou <code>trash/</code>.</p>

    <h2 id="executeur">Exécuteur — Référence</h2>
    <p><strong>Fichier :</strong> <code>src/executor.py</code><br>
    <strong>Version :</strong> V2.1</p>
    <p>Commandes disponibles :</p>
    <table>
        <thead>
            <tr>
                <th>Touche</th>
                <th>Action</th>
                <th>Destination du JSON</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td><code>o</code></td>
                <td>Approuver — fusionne dans memory/</td>
                <td><code>approved/</code></td>
            </tr>
            <tr>
                <td><code>n</code></td>
                <td>Rejeter</td>
                <td><code>rejected/</code></td>
            </tr>
            <tr>
                <td><code>s</code></td>
                <td>Skip — reporte à la prochaine session</td>
                <td><code>skipped/</code></td>
            </tr>
            <tr>
                <td><code>q</code></td>
                <td>Quitter — les proposals restantes restent dans <code>proposals/</code></td>
                <td>—</td>
            </tr>
        </tbody>
    </table>
    <p><strong>Comportement sur <code>create</code> si le fichier existe déjà :</strong> alerte affichée, bascule automatique en <code>append</code>.</p>

    <h2 id="recherche">Recherche — Référence</h2>
    <p><strong>Fichier :</strong> <code>src/search.py</code></p>
<pre><code class="language-bash"># Recherche texte libre (toute la mémoire)
python src/search.py "microservices"

# Recherche par tag
python src/search.py "python" --tags

# Recherche dans un fichier spécifique
python src/search.py "Program.cs" --file tech/aspnet_mvc_vs_webapi.md

# Recherche sensible à la casse
python src/search.py "API" --case-sensitive

# Lister tous les fichiers avec stats
python src/search.py --list
</code></pre>
    <p>Chaque résultat affiche 3 lignes de contexte autour du match, avec le terme recherché surligné (<code>>>> terme &lt;&lt;&lt;</code>).</p>

    <h2 id="consolidateur">Consolidateur — Référence</h2>
    <p><strong>Fichier :</strong> <code>src/consolidate.py</code></p>
    <p><strong>Algorithme de similarité :</strong></p>
    <ul>
        <li>60% — similarité des tags (Jaccard)</li>
        <li>40% — similarité des mots-clés top 30 (Jaccard)</li>
        <li>Seuil par défaut : 35%</li>
    </ul>
<pre><code class="language-bash"># Voir les candidats sans modifier (recommandé en premier)
python src/consolidate.py --dry-run

# Lancement standard
python src/consolidate.py

# Seuil plus strict
python src/consolidate.py --threshold 0.5
</code></pre>
    <p>Commandes interactives : <code>[f]</code> Fusionner · <code>[s]</code> Skip · <code>[r]</code> Renommer avant fusion · <code>[q]</code> Quitter</p>

    <h2 id="quotas">Gestion des quotas API</h2>
    <table>
        <thead>
            <tr>
                <th>Modèle</th>
                <th>Req/jour (free)</th>
                <th>Usage recommandé</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td><code>gemini-2.5-flash-lite</code></td>
                <td>Généreux</td>
                <td><strong>Production — batches quotidiens</strong></td>
            </tr>
            <tr>
                <td><code>gemini-2.0-flash</code></td>
                <td>~1500</td>
                <td>Fallback volumétrie</td>
            </tr>
            <tr>
                <td><code>gemini-2.5-flash</code></td>
                <td>~20</td>
                <td>Images difficiles ponctuelles</td>
            </tr>
            <tr>
                <td><code>gemini-2.5-pro</code></td>
                <td>Faible</td>
                <td>Ne pas utiliser</td>
            </tr>
        </tbody>
    </table>
    <p><strong>Stratégie pour 100+ images :</strong></p>
    <ol>
        <li><code>GEMINI_MODEL=gemini-2.5-flash-lite</code> dans <code>.env</code></li>
        <li><code>THROTTLE_SECONDS=4</code> (déjà configuré par défaut)</li>
        <li>Lancer le soir — tout est prêt le lendemain matin</li>
    </ol>
    <p><strong>Diagnostiquer les modèles disponibles :</strong></p>
<pre><code class="language-bash">docker exec -it cognition_phase1 python src/list_models.py
</code></pre>

    <h2 id="arborescence">Arborescence mémoire</h2>
<pre><code>memory/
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
</code></pre>
    <p>Les dossiers <code>proposals/approved/rejected/skipped/</code> sont des dossiers de <strong>gouvernance</strong> — ils ne contiennent que des <code>.json</code>. Ils sont ignorés par <code>get_existing_categories()</code> et n'apparaissent pas dans la liste des fichiers envoyée au LLM.</p>

    <h2 id="decisions">Décisions architecturales</h2>
    <h3>Pourquoi JSON pour les proposals ?</h3>
    <p>Les proposals sont sauvegardées en <code>.json</code> (pas en <code>.md</code>) pour un contrat de données propre entre l'orchestrateur et l'exécuteur. Le parsing JSON natif est plus robuste que le parsing regex sur du Markdown.</p>

    <h3>Pourquoi un seul <code>instructions.md</code> ?</h3>
    <p>Initialement le système utilisait trois fichiers (<code>identity.md</code>, <code>rules.md</code>, <code>approval.md</code>) pour ~1343 tokens. La consolidation en un seul fichier a réduit le coût à ~500 tokens (-63%) en conservant 95% de l'information utile.</p>

    <h3>Pourquoi le throttle proactif plutôt que le retry réactif ?</h3>
    <p>Le retry réactif (attendre le 429 puis retenter) est adapté aux erreurs rares. Sur un batch de 1000 images, déclencher systématiquement le 429 crée une boucle d'attente inefficace. Le throttle proactif maintient un rythme constant sous le seuil et ne déclenche jamais le mécanisme de quota.</p>

    <h3>Pourquoi 1200px pour le resize ?</h3>
    <p>Préserve suffisamment de détail pour lire du texte dense (code sur tableau blanc, légendes, titres de livres). Réduire à 1024px économise ~15-20% de tokens visuels mais risque de rater des caractères sur les photos de cours. Le gain marginal ne justifie pas le risque.</p>

    <h2 id="roadmap">Roadmap</h2>
    <table>
        <thead>
            <tr>
                <th>Phase</th>
                <th>Statut</th>
                <th>Contenu</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Phase 1</td>
                <td>✅ Complète</td>
                <td>Pipeline orchestrator → proposals → executor</td>
            </tr>
            <tr>
                <td>Phase 2</td>
                <td>✅ Complète</td>
                <td><code>search.py</code> + <code>consolidate.py</code></td>
            </tr>
            <tr>
                <td>Phase 3</td>
                <td>🔲 Planifiée</td>
                <td>Vector Search / RAG (~50+ fichiers)</td>
            </tr>
            <tr>
                <td>Phase 4</td>
                <td>🔲 Planifiée</td>
                <td>Interface web de consultation et validation</td>
            </tr>
        </tbody>
    </table>

</body>
</html>
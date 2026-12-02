# ADEN — AI Citation Benchmark

**Cas pratique – Sujet A : citabilité IA | Décembre 2026**

Benchmark automatisé de la visibilité d’ADEN Immobilien dans les réponses de modèles de langage à des questions immobilières francophones sur Berlin, avec et sans enrichissement Web.

## Objectif

Mesurer si ADEN est mentionnée, recommandée et associée à son site officiel (`aden-immo.com`), identifier les agences concurrentes et les sources citées, puis proposer une méthode reproductible de suivi dans le temps.

## Méthodologie

- 12 questions neutres en français, réparties en quatre catégories : général, achat, vente et accompagnement francophone.
- Trois modèles via Groq : `openai/gpt-oss-20b`, `openai/gpt-oss-120b`, `qwen/qwen3.8-27b`.
- Deux conditions : sans recherche Web et avec contexte fourni par Tavily (jusqu’à cinq résultats par question, partagés entre les trois modèles).
- 36 expériences par condition, soit 72 expériences retenues pour l’analyse finale.
- Conversations indépendantes, température 0,2 et top-p 0,95. Les plafonds de génération diffèrent : 8192 tokens sans Web et 4096 avec Web.

La citation correspond à une mention explicite du nom d’ADEN, détectée par expression régulière. Une extraction sémantique complémentaire identifie les agences, recommandations, positions et sources. Les réponses brutes sont conservées pour audit.

## Architecture

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Prepare Benchmark]
    B -->|Sans Web| C[Query LLM]
    B -->|Avec Web| D[Tavily Search]
    D --> E[Merge Web results / Build Enriched Prompt]
    E --> C
    C --> F[Merge / Extract Citations]
    F --> G{Réponse valide ?}
    G -->|Oui| H[Semantic extraction / Merge extraction]
    G -->|Non| I[Consolidate Results]
    H --> I
    I --> J[normalize_results / Prepare Storage]
    J --> K[Store results - Data Table]
    K --> L[Calculate KPIs]
```

Schéma fonctionnel simplifié des deux workflows. **Stack :** n8n, Python natif, Docker, API REST Groq et Tavily, n8n Data Tables.

## Résultats expérimentaux

| Modèle | Sans Web : réponses valides | Sans Web : citations | Avec Web : réponses valides | Avec Web : citations |
|---|---:|---:|---:|---:|
| GPT-OSS-20B | 8/12 | 0/8 (0 %) | 11/12 | 9/11 (81,82 %) |
| GPT-OSS-120B | 12/12 | 0/12 (0 %) | 11/12 | 8/11 (72,73 %) |
| Qwen 3.8 27B | 6/12 | 0/6 (0 %) | 11/12 | 8/11 (72,73 %) |
| **Total** | **26/36** | **0/26 (0 %)** | **33/36** | **25/33 (75,76 %)** |

L’enrichissement Web est associé à une augmentation de la citabilité dans les conditions observées. Ce résultat ne démontre pas un effet causal isolé ni la visibilité dans les interfaces grand public des assistants IA.

Les KPI distinguent citation, recommandation, citation du site officiel, position moyenne parmi les positions mesurables, réussite technique et réussite de l’extraction. Les mesures indisponibles restent nulles ; les erreurs ne sont pas assimilées à une absence de citation.

## Organisation du dépôt

```text
.
├── README.md
├── n8n_Workflows/
│   ├── ADEN_Workflow_without_Web.json
│   └── ADEN_Workflow_with_WEB_access.json
├── results/
│   ├── aden_benchmark_results_no_web.csv
│   ├── aden_benchmark_results_with&without_web.csv
│   ├── no_web_kPIS.json
│   └── with_web_KPIS.json
└── screenshots/
    ├── sans_web/
    └── avec_Web/
```

Le CSV consolidé conserve 106 lignes historiques. Pour reproduire les chiffres ci-dessus, sélectionner les deux `run_id` suivants (UTC) :

- Sans Web : `2026-12-02T14:01:16.046917+00:00`
- Avec Web : `2026-12-02T19:07:06.266114+00:00`

Le fichier `with_web_KPIS.json` contient des données individuelles ; utiliser la sortie de `Calculate KPIs` ou recalculer les agrégats à partir du CSV filtré.

## Installation et exécution

### 1. Prérequis

- n8n 2.16.1 (version utilisée pour les tests), avec Python natif opérationnel.
- Pour une installation Docker avec runners externes : images `n8nio/n8n:2.16.1` et `n8nio/runners:2.16.1`, broker accessible au runner, jeton d’authentification commun et mode `external`.
- Dans la configuration du runner Python, autoriser les modules standard `re,datetime,json` via `N8N_RUNNERS_STDLIB_ALLOW`.
- Comptes API [Groq](https://console.groq.com/) et [Tavily](https://tavily.com/) (Tavily uniquement pour le workflow Web).

Voir la [documentation n8n sur les task runners](https://docs.n8n.io/hosting/configuration/task-runners/) pour la configuration de l’instance.

### 2. Importer les workflows

Dans n8n, créer un workflow et utiliser **Import from File** pour chacun des deux JSON du dossier `n8n_Workflows/`.

### 3. Configurer les credentials

Créer deux credentials de type **Header Auth** :

| Credential | Header | Valeur |
|---|---|---|
| `Groq_API` | `Authorization` | `Bearer <GROQ_API_KEY>` |
| `Tavily_API_KEY` | `Authorization` | `Bearer <TAVILY_API_KEY>` |

Réassocier Groq aux nœuds `Query LLM` et `Sematic extraction` des deux workflows, et Tavily au nœud `Tavily Search`. Ne jamais publier les clés API.

### 4. Créer la Data Table

Créer `aden_benchmark_results` dans n8n, puis ajouter les colonnes suivantes :

| Type | Colonnes |
|---|---|
| String | `experiment_id`, `run_id`, `model`, `question_id`, `category`, `prompt`, `raw_response`, `status`, `extraction_status`, `agencies`, `sources`, `error`, `extraction_error`, `web_context`, `web_sources`, `enriched_prompt` |
| Boolean | `web_search`, `aden_cited`, `aden_recommended`, `aden_website_cited`, `citation_disagreement`, `web_search_success` |
| Number | `aden_mentions_count`, `aden_position`, `agencies_count`, `sources_count`, `total_tokens`, `response_time_seconds`, `web_sources_count` |
| Date | `timestamp` |

Les listes sont sérialisées en JSON dans les colonnes String. Réassocier cette table au nœud `Store results` de chaque workflow, avec insertion et mapping automatique. La table et les credentials ne sont pas recréés automatiquement par l’import JSON.

### 5. Lancer le benchmark

1. Vérifier la disponibilité des trois identifiants de modèles et les quotas API.
2. Lancer d’abord le workflow sans Web, puis le workflow avec Web via **Execute workflow**.
3. Consulter **Executions** pour vérifier le statut final, puis la sortie de `Calculate KPIs`.
4. Exporter la Data Table en CSV et filtrer par `run_id` pour comparer les exécutions.

Chaque lancement complet sans Web prévoit 36 appels de génération et jusqu’à 36 appels d’extraction. Avec Web, 12 appels Tavily s’ajoutent, soit jusqu’à 84 appels au total hors retries. Les temporisations et quotas peuvent allonger la durée : le workflow Web exporté contient notamment un intervalle Tavily de 150 secondes entre lots.

## Robustesse et limites

- Retries HTTP, conservation des erreurs, contrôle des réponses vides ou tronquées et validation du JSON d’extraction.
- Une recherche Web échouée invalide les trois expériences associées à la question ; les autres questions restent exploitables.
- L’extraction sémantique peut échouer ou diverger de la détection par regex. Les variantes de noms d’agences ne sont pas toutes regroupées.
- Les URLs générées ne prouvent pas que les pages ont été consultées ; distinguer les sources récupérées par Tavily des sources citées dans la réponse.
- Une seule répétition par question et condition, plafonds de tokens différents et quotas API : comparaison exploratoire.
- La fusion par position suppose que les réponses conservent leur ordre et leur cardinalité. Une jointure par identifiant serait préférable en production.
- La réimportation sur une instance vierge reste à valider.

## Perspectives

Planifier un benchmark périodique, uniformiser les paramètres de génération, répéter les mesures, normaliser les noms d’agences, valider les citations et URLs, utiliser des insertions idempotentes et construire un tableau de bord historique par modèle, catégorie et condition Web.

## Contribution de l’IA

ChatGPT a été utilisé comme assistant pour la conception méthodologique, l’aide au développement Python/n8n, le diagnostic des erreurs et la rédaction de la documentation. Les résultats présentés proviennent des exécutions enregistrées, et non de données simulées.

---

Projet réalisé dans le cadre du cas pratique ADEN Immobilien. Avant toute publication publique, vérifier que le partage du sujet, des captures et des données est autorisé et qu’aucun secret n’est présent.

# ARCHITECTURE — DeFi Treasury Orchestrator (DTO)

Version: v1 (alignée avec PRD v0.2)  
Date: 2026-02-23

## Objectif

Définir une architecture **prête à implémenter** pour DTO : un agent capable d’optimiser un portefeuille DeFi (lending / LP / staking) via une boucle de décision, tout en séparant strictement :
- **Décision** (agentique)  
- **Exécution** (transactions on-chain)  
- **Garde-fous** (policy/risk)  
- **Observabilité & audit** (logs, métriques, historique)

> Principe central : **l’agent décide**, mais **ne signe pas** (ou signe seulement depuis un hot wallet plafonné).

---

## 1) Vue d’ensemble

### 1.1 Diagramme logique

```text
                +----------------------+
                |  UI / Dashboard      |
                |  (web + alerts)      |
                +----------+-----------+
                           |
                           v
+--------------------+  reads/writes  +----------------------+
|   Postgres         |<-------------->|  DTO API (Gateway)   |
|  (state + history) |                |  Auth + RBAC         |
+---------+----------+                +----------+-----------+
          ^                                      |
          |                                      | triggers / commands
          |                                      v
+---------+----------+     events/queues  +----------------------+
|   Redis / Queue    |<------------------>|  Orchestrator        |
|  (jobs + locks)    |                   |  (scheduling + flow) |
+---------+----------+                   +----+-----------------+
          ^                                   |
          |                                   | calls
          |                                   v
+---------+----------+   yields/risk/news  +----------------------+
| Data Collector(s) |--------------------->| Decision Engine      |
| (onchain+offchain)|                      |  + Agent (OpenClo)   |
+---------+----------+                      +----+----------------+
                                                    |
                                                    | produces "ExecutionPlan"
                                                    v
                                           +----------------------+
                                           | Policy & Risk Guard  |
                                           | (hard rules)         |
                                           +----+-----------------+
                                                    |
                                                    | approved plans
                                                    v
                                           +----------------------+
                                           | Execution Service     |
                                           | (tx builder + signer)|
                                           +----+-----------------+
                                                    |
                                                    | broadcasts
                                                    v
                                           +----------------------+
                                           | Blockchain RPC        |
                                           +----------------------+
```

### 1.2 Découpage des responsabilités

- **Data Collectors** : collectent/normalisent les données (on-chain + off-chain).
- **Decision Engine + Agent (OpenClo)** : calcule et propose une stratégie sous forme d’**ExecutionPlan**.
- **Policy & Risk Guard** : applique des règles non négociables (caps, slippage, kill-switch).
- **Execution Service** : construit/simule/signe/envoie les transactions et gère le suivi.
- **DTO API** : exposition de l’état + commandes (approve/reject/pause/kill).
- **Orchestrator** : cadence, verrous, jobs, retries.
- **Postgres** : source de vérité (positions, métriques, plans, audit).
- **Redis/Queue** : jobs + locks + cache court terme.

---

## 2) Choix d’implémentation (recommandation)

### 2.1 Style d’architecture

Démarrer en **modular monolith** (repo unique) mais avec modules isolés (interfaces propres) afin de pouvoir extraire en microservices plus tard.

### 2.2 Stack recommandée

- **TypeScript** (Node.js 20+)
- **Viem** (ou Ethers.js) pour interactions on-chain
- **Postgres** (state + audit)
- **Redis** (queue + locks + cache)
- **GraphQL** (subgraphs) + REST (DeFiLlama / Snapshot)
- **Docker Compose** (MVP) → k8s plus tard si besoin

---

## 3) Services / Modules

### 3.1 DTO API (Gateway)

**Responsabilités**
- Auth (token) + RBAC
- Expose l’état (portfolio, positions, métriques, plans)
- Actions opérateur : approve/reject/pause/resume/kill-switch

**Endpoints (exemples)**
- `GET /portfolio`
- `GET /positions`
- `GET /opportunities`
- `GET /risk-scores`
- `GET /plans?status=pending|approved|executed|failed`
- `POST /plans/{id}/approve`
- `POST /plans/{id}/reject`
- `POST /system/pause`
- `POST /system/resume`
- `POST /system/kill`

---

### 3.2 Orchestrator (scheduler + flow)

**Responsabilités**
- Cadencer les boucles :
  - lending : 30 min
  - LP : 15 min
  - governance : 1 h
  - sentiment (si utilisé) : 2 h
- Garantir un seul cycle décisionnel à la fois (lock Redis)
- Publier les jobs
- Retry/backoff contrôlé

**Jobs typiques**
- `collect:onchain`
- `collect:offchain`
- `compute:risk`
- `compute:yield`
- `decide:allocation`
- `execute:plan`

---

### 3.3 Data Collectors

#### 3.3.1 Off-chain
Sources possibles :
- Subgraphs (The Graph) : pools, rates, positions agrégées
- DeFiLlama : TVL, chains, protocol metadata
- Snapshot : proposals, votes, participation
- Forums/RSS officiels (gouvernance)
- Twitter/X via OpenClo (signaux faibles gouvernance)

**Sorties**
- `protocol_metrics`
- `market_metrics`
- `governance_events`

#### 3.3.2 On-chain
- Balances wallet
- Positions protocole (aTokens, debt, LP NFTs, staking shares)
- Paramètres de pools (utilization, reserves, ticks)
- Gas oracle (base fee/priority fee)

**Sorties**
- `wallet_state`
- `positions`
- `gas_metrics`

---

### 3.4 Decision Engine + Agent (OpenClo)

**Responsabilités**
- Construire l’univers d’opportunités (whitelist)
- Calculer :
  - RiskScore (0..100) via PRD
  - RealAdjustedYield (APY net - gas) pondéré risque
- Produire un **ExecutionPlan** déterministe
- Produire un “rationale” (explication) lisible

**Note**
L’agent sert à interpréter des signaux ambigus (gouvernance / controverses), à contextualiser, et à proposer des alternatives.  
Les règles dures ne sont pas “négociables” (Policy Guard).

---

### 3.5 Policy & Risk Guard (hard rules)

**Rôle**
Pare-feu systématique. Il peut **bloquer** un plan même si l’agent le recommande.

**Checks non négociables**
- Exposition max par protocole
- Exposition max par écosystème/chain
- Exposition max par stablecoin/asset
- Réserve liquide minimale
- Slippage max (estimé)
- Gas impact max (annuel / par mouvement)
- RiskScore max (global + par opportunity)
- Daily loss limit (si suivi PnL)

**Kill-switch**
Déclenchement si :
- `RiskScore > 70`
- depeg > 5%
- TVL chute > 25% / 24h
- hack confirmé ou signal fort de compromission
- incident RPC/nonce en boucle (fail-safety)

Actions :
- `PAUSE_EXECUTION = true`
- Option : unwinding vers stablecoins “safe list” (mode manuel ou semi-auto)

---

### 3.6 Execution Service (tx builder + signer)

**Responsabilités**
- Prendre un ExecutionPlan approuvé
- Construire les transactions :
  - approve (allowances)
  - deposit/withdraw
  - add/remove liquidity
  - swap (si autorisé dans la policy)
- Simulation avant broadcast :
  - `callStatic`
  - `estimateGas`
  - check slippage
- Signature :
  - hot wallet plafonné (reco MVP)
  - ou signer externe (HSM / service)
- Broadcast + suivi confirmations
- Gestion nonce, retries, backoff
- Audit complet : tx hash, receipts, erreurs

---

## 4) ExecutionPlan (contrat interne)

Un plan est une liste d’étapes atomiques, exécutable, ordonnée, et idempotente autant que possible.

### 4.1 Exemple de format

```json
{
  "plan_id": "plan_2026_02_23_001",
  "mode": "AUTO_LIMITED",
  "expected": { "apy_net": 0.083, "gas_usd": 12.4 },
  "risk": { "avg_score": 28, "max_score": 42 },
  "steps": [
    {
      "chain": "arbitrum",
      "protocol": "aave-v3",
      "action": "withdraw",
      "params": { "asset": "USDC", "amount": "5000" }
    },
    {
      "chain": "arbitrum",
      "protocol": "aave-v3",
      "action": "deposit",
      "params": { "asset": "DAI", "amount": "5000" }
    }
  ],
  "constraints_snapshot": {
    "max_per_protocol": 0.30,
    "min_cash_reserve": 0.10,
    "max_stablecoin_exposure": 0.70
  }
}
```

---

## 5) Modèle de données (Postgres)

Tables minimales (v1) :

### 5.1 `protocols`
- `id`, `name`, `chain`, `type` (lending, dex, staking)
- `whitelisted` bool
- `risk_overrides` jsonb

### 5.2 `opportunities`
- `id`, `protocol_id`
- `asset_in`, `asset_out`
- `strategy_type` (lend, lp, stake)
- `apy_gross`, `apy_net`
- `tvl`, `liquidity_depth`
- `updated_at`

### 5.3 `risk_scores`
- `id`, `protocol_id`, `opportunity_id` (nullable)
- `smart_contract`, `liquidity`, `governance`, `market`, `structural`
- `risk_score_total`
- `explain` jsonb/text
- `computed_at`

### 5.4 `portfolio_state`
- `id`, `wallet`, `chain`
- `asset`, `amount`, `value_usd`
- `source` (wallet, lending, lp, staking)
- `block_number`, `updated_at`

### 5.5 `positions`
- `id`, `protocol_id`
- `wallet`, `chain`
- `position_type` (lend, lp, stake)
- `asset_a`, `asset_b`, `shares_or_tokenId`
- `entry_value_usd`, `current_value_usd`
- `created_at`, `updated_at`

### 5.6 `execution_plans`
- `id`, `status` (proposed, approved, rejected, executing, executed, failed)
- `created_at`, `approved_at`
- `summary`
- `rationale` text/jsonb
- `risk_summary` jsonb
- `expected_apy`, `expected_gas_usd`
- `constraints_snapshot` jsonb

### 5.7 `plan_steps`
- `id`, `plan_id`, `step_order`
- `chain`, `protocol_id`
- `action` (approve, deposit, withdraw, swap, add_liq, remove_liq)
- `params` jsonb
- `sim_result` jsonb
- `tx_hash`, `status`

### 5.8 `alerts`
- `id`, `severity`
- `type` (depeg, tvl_drop, hack_signal, governance_conflict, rpc_down)
- `payload` jsonb
- `created_at`, `ack_at`

---

## 6) Sécurité (opérationnelle)

### 6.1 Wallet tiers
- **Cold wallet** : capital principal (manuel)
- **Hot wallet** : plafond (ex: 2k–10k) pour exécution auto
- Approvals :
  - par défaut **non-infinite**
  - allowances réduites + rotation

### 6.2 Simulation obligatoire
Avant chaque tx :
- estimation gas
- simulation callStatic
- check slippage + prix oracle (si applicable)

### 6.3 Limites
- daily tx limit
- daily notional limit
- max steps par plan
- circuit breaker si erreurs répétées

---

## 7) Observabilité & Audit

- Logs structurés JSON (avec `plan_id`, `step_id`)
- Métriques :
  - nombre de plans / jour
  - taux d’échec tx
  - gas total
  - drift (attendu vs réalisé)
  - risk score moyen/maximum
- Alerting :
  - Telegram/Discord/email
  - notifications sur kill-switch, depeg, tx failed

---

## 8) Déploiement (MVP)

### 8.1 Docker Compose (recommandé)

Services :
- `dto-api`
- `orchestrator`
- `collector`
- `executor`
- `postgres`
- `redis`
- `dashboard` (option)

### 8.2 Évolution
- extraction services (si charge)
- k8s (si multi-chains / multi-wallets)
- vault/HSM pour signatures

---

## 9) MVP (architecture minimale)

Pour un MVP simple :
1. 1 chain (ex: Arbitrum)
2. 1 protocole lending (ex: Aave v3)
3. 1-2 stablecoins (USDC/DAI)
4. Mode advisory + validation humaine
5. Dashboard minimal (positions + plans + alertes)

---

## 10) Roadmap architecture (au-delà du MVP)

- Support multi-chains
- Multi-wallet + profils de risque
- Plan A/B/C (comparaison + justification)
- Auto-limitation dynamique (risk budget)
- Module “incident response” (unwind semi-automatique)
- Export audit (CSV/JSON) pour compta/traçabilité


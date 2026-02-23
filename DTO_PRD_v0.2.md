# DeFi Treasury Orchestrator (DTO)

## Product Requirements Document v0.2

------------------------------------------------------------------------

# 1. Vision

Construire un agent intelligent capable de :

-   Surveiller en continu les opportunités de rendement en DeFi
-   Évaluer dynamiquement le risque protocolaire
-   Réallouer le capital de manière rationnelle
-   Orchestrer des scripts d'exécution on-chain
-   Optimiser le rendement ajusté au risque sur le moyen / long terme

L'agent ne signe pas directement les transactions.\
Il décide. Les scripts exécutent.

------------------------------------------------------------------------

# 2. Problème à résoudre

Aujourd'hui :

-   Les rendements DeFi évoluent constamment
-   Les risques protocole sont sous-estimés
-   Les décisions sont émotionnelles ou opportunistes
-   La surveillance manuelle est impossible à l'échelle

Objectif : créer un système autonome, discipliné, rationnel et
antifragile.

------------------------------------------------------------------------

# 3. Objectifs Business

## Court terme

-   Optimiser le rendement stablecoin
-   Réduire le temps de surveillance
-   Éviter les risques évidents

## Moyen terme

-   Surperformer une stratégie lending passive
-   Construire un moteur agentique réutilisable

## Long terme

-   Gestion multi-wallet
-   Stratégies packagées
-   Infrastructure commercialisable

------------------------------------------------------------------------

# 4. Modèle de scoring du risque protocolaire

Score global pondéré :

RiskScore = 0.25 SmartContractScore + 0.20 LiquidityScore + 0.20
GovernanceScore + 0.20 MarketRiskScore + 0.15 StructuralRiskScore

Score normalisé de 0 à 100.

------------------------------------------------------------------------

## 4.1 Smart Contract Score

Variables : - Nombre et qualité des audits - Historique d'exploits - Bug
bounty actif - Upgradeability proxy

------------------------------------------------------------------------

## 4.2 Liquidity Score

Variables : - TVL - Variation TVL 7j - Concentration whales - Slippage
estimé

------------------------------------------------------------------------

## 4.3 Governance Score

Variables : - Activité Snapshot - Concentration du vote - Présence
timelock - Conflits publics

------------------------------------------------------------------------

## 4.4 Market Risk Score

Variables : - Volatilité - Corrélation marché - Depeg stablecoin

------------------------------------------------------------------------

## 4.5 Structural Risk Score

Variables : - Dépendance oracle - Bridge cross-chain - Complexité
contrat

------------------------------------------------------------------------

# 5. Rendement ajusté au risque

AdjustedYield = APY_net × (1 − RiskScore/100)

Avec intégration gas :

RealAdjustedYield = (APY_net − GasCostImpact) × (1 − RiskScore/100)

------------------------------------------------------------------------

# 6. Logique décisionnelle

Cycle : 1. Scan protocoles whitelistés 2. Calcul RiskScore 3. Calcul
RealAdjustedYield 4. Simulation stress 5. Validation ou rejet

------------------------------------------------------------------------

# 7. Simulation Stress

Tests : - TVL -30% - Gas x3 - Depeg 3% - Volatilité extrême

------------------------------------------------------------------------

# 8. Règles d'allocation

-   Max 30% par protocole
-   Max 50% par écosystème
-   Max 70% par stablecoin
-   10% réserve liquide minimum

------------------------------------------------------------------------

# 9. Architecture Technique

## Stack

-   TypeScript
-   Ethers.js / Viem
-   RPC redondants
-   GraphQL Subgraphs
-   Postgres
-   Redis

## Modules

-   DataCollector
-   RiskEngine
-   YieldEngine
-   DecisionEngine
-   ExecutionBridge

------------------------------------------------------------------------

# 10. Sécurité

-   Cold wallet principal
-   Hot wallet limité
-   Limite journalière
-   Kill switch automatique

Conditions kill switch : - RiskScore \> 70 - Depeg \> 5% - TVL chute \>
25% - Hack détecté

------------------------------------------------------------------------

# 11. Gouvernance Agent

Modes : - Automatique limité - Validation humaine - Advisory only

------------------------------------------------------------------------

# 12. KPI

-   APY net réel
-   Max drawdown
-   Gas total
-   RiskScore moyen
-   Capital idle

------------------------------------------------------------------------

Fin du document v0.2

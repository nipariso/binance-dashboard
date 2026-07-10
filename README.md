# binance-dashboard

# Spécification Agent d'Investissement ETF

## Objectif

Construire un agent d'aide à la décision pour une stratégie
d'investissement long terme sur ETF (DCA), orienté PEA et ETF UCITS.

## Portefeuille de référence

  ISIN           Rôle                          Capital initial
  -------------- --------------------------- -----------------
  FR0011550185   Position principale                     911 €
  FR0011871128   Position secondaire                     460 €
  FR0011550193   Diversification Europe                  175 €
  FR001400U5Q4   Diversification Monde                   165 €
  LU1681043599   Achat semestriel (1 part)             \~604 €

Capital de référence : **2 315 €**

Versement mensuel cible : **250 €**.

## Philosophie

-   Investissement progressif (DCA).
-   Horizon supérieur à 10 ans.
-   Renforcer pendant les corrections.
-   Ne pas rechercher le point bas parfait.
-   Les ventes sont exceptionnelles (rééquilibrage, changement de
    stratégie ou besoin de liquidité).

## Données nécessaires

-   Prix actuel
-   Moyenne mobile 50 jours (MM50)
-   Moyenne mobile 200 jours (MM200)
-   RSI 14 jours
-   Indice VIX
-   Historique des cours

## Score Tendance

  Condition                      Score
  ---------------------------- -------
  Prix \> MM50 et MM200             +2
  Prix \> MM200 mais \< MM50        +1
  Prix \< MM50 mais \> MM200         0
  Prix \< MM200                     -1

## Score RSI

  RSI       Score
  ------- -------
  \<35         +2
  35-49        +1
  50-65         0
  66-75        -1
  \>75         -2

## Score VIX

  VIX       Score
  ------- -------
  \>30         +2
  20-30        +1
  15-19         0
  \<15         -1

## Calcul

Score total = Score tendance + Score RSI + Score VIX

## Décision

  Score     Signal         Action
  --------- -------------- ----------------------
  4 à 6     STRONG_BUY     Investir 300 à 400 €
  2 à 3     BUY            Investir 250 €
  0 à 1     CAUTIOUS_BUY   Investir 150 à 200 €
  -1 à -2   WAIT           0 à 100 €
  \<= -3    NO_BUY         Aucun achat

## Conditions de vente

Une vente n'est envisagée que si : - Rééquilibrage du portefeuille. -
Changement de conviction. - Besoin de liquidités. - Évolution
fondamentale majeure.

## Routine quotidienne

1.  Actualiser les cours.
2.  Calculer MM50, MM200, RSI.
3.  Lire le VIX.
4.  Calculer le score.
5.  Générer le signal.
6.  Proposer un ordre limite proche d'un support.

## Architecture recommandée

Sources : - Twelve Data (principal) - Yahoo Finance (secours) - Cache
local

## Vision Agent IA

L'agent doit : - mémoriser les positions ; - calculer automatiquement
les indicateurs ; - produire un score ; - proposer un montant
d'investissement ; - expliquer sa décision ; - conserver un historique
des signaux ; - afficher l'évolution du portefeuille.

## Évolutions futures

-   MACD
-   Drawdown
-   ATR
-   Fear & Greed Index
-   Calendrier macroéconomique
-   Backtesting
-   Optimisation de la répartition mensuelle

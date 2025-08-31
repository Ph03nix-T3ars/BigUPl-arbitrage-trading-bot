# BigUPl Arbitrage Trading Bot

Bot de trading arbitrage développé en React avec Tailwind CSS. Il permet de détecter automatiquement et d’exploiter des écarts de prix entre plusieurs exchanges de cryptomonnaies afin de générer des profits.

---

## Table des matières

- [Fonctionnalités](#fonctionnalités)
- [Installation](#installation)
- [Configuration](#configuration)
- [Utilisation](#utilisation)
- [Gestion des risques](#gestion-des-risques)
- [Contribution](#contribution)
- [Avertissement](#avertissement)
- [Support et contact](#support-et-contact)

---

## Fonctionnalités

- Surveillance en temps réel de multiples exchanges (Binance, KuCoin, Coinbase, Kraken, Bybit)
- Détection automatique d’opportunités d’arbitrage avec évaluation du spread et du risque
- Exécution automatique des trades avec contrôle de la taille des positions
- Interface utilisateur moderne, claire et interactive avec Tailwind CSS
- Pagination et historique des trades avec indicateurs visuels
- Configuration avancée des clés API, paires crypto, paramètres de risques personnalisables
- Notifications visuelles et tooltips pour guider l’utilisateur

---

## Installation

### Prérequi

- Node.js (version 16 ou supérieure)
- npm (généralement installé avec Node.js)

### Étapes

1. Clonez le dépôt :

git clone https://github.com/BigUP/BigUPl-arbitrage-trading-bot.git
cd BigUPl-arbitrage-trading-bot


2. Installez les dépendances :

npm install


3. Lancez l’application en mode développement :

npm start


4. Ouvrez votre navigateur à l’adresse [http://localhost:3000](http://localhost:3000)

---

## Configuration

- **Clés API Exchanges** : Saisissez vos clés API dans l’onglet "Configuration API" pour permettre au bot d’exécuter les trades.
- **Paires de Trading** : Sélectionnez et configurez les paires de cryptomonnaies que vous souhaitez surveiller.
- **Paramètres de Risques** : Ajustez la perte quotidienne maximale, l’exposition maximale, le stop loss, les pertes consécutives tolérées, et la taille des positions.
- **Autres Paramètres** : Configurez les montants maximums par trade, et activez ou désactivez les exchanges et options selon vos préférences.

---

## Utilisation

1. Démarrez le bot en cliquant sur le bouton **Démarrer**.

2. Surveillez le **Tableau de bord** pour voir :
   - Votre balance totale et profits cumulés
   - Les opportunités d’arbitrage actuelles avec détails achat/vente, spread, risque et profit potentiel
   - L’historique des trades réalisés

3. Ajustez en temps réel les configurations dans les onglets dédiés.

4. Pour arrêter le bot, cliquez sur **Arrêter**.

---

## Gestion des risques

La gestion des risques est fondamentale pour limiter les pertes potentielles :

- **Perte quotidienne maximale** : Le montant maximum que vous êtes prêt à perdre sur une journée.
- **Exposition maximale** : Le cumul maximum investi simultanément.
- **Stop loss** : Activation d’une clôture automatique pour limiter une perte sur un trade.
- **Pertes consécutives** : Limite du nombre de trades perdants successifs autorisés avant pause.
- **Volatilité** : Surveillance améliorée lors de fluctuations importantes du marché.

Il est fortement recommandé de commencer avec des montants faibles et de bien suivre les indicateurs de risques.

---

## Contribution

Les contributions sont chaleureusement invitées !

- Forkez ce dépôt
- Apportez vos améliorations ou corrections
- Envoyez une pull request détaillant vos changements

---

## Avertissement

Ce bot est fourni à titre éducatif.

Le trading comporte des risques significatifs, y compris la perte possible de l’intégralité de votre capital.

Testez toujours en environnement simulé avant utilisation réelle.

---

## Support et contact

Pour toute question ou problème, veuillez ouvrir une issue dans ce dépôt GitHub.

---

Merci d’utiliser BigUPl Arbitrage Trading Bot et bon trading ! 🚀





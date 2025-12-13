# Blockchain Flutter App

Une application Flutter qui interagit avec un smart contract Ethereum pour gérer des données sur la blockchain.

## Description du Projet

Cette application démontre l'intégration de Flutter avec la blockchain Ethereum. Elle permet d'interagir avec un smart contract déployé sur le réseau, offrant une interface utilisateur pour :
- Lire et afficher des données depuis le smart contract
- Envoyer des transactions pour modifier l'état du contract
- Visualiser les informations de la blockchain

## Fonctionnalités

- ✅ Connexion à un smart contract Ethereum
- ✅ Interface utilisateur intuitive
- ✅ Gestion des transactions blockchain
- ✅ Affichage en temps réel des données du contract

## Screenshots

### Écran d'Accueil
![Accueil](screenshots/Accueil.png)

### Configuration du Contract
![Contract](screenshots/contract.png)

### Définir un Nom
![Set Name](screenshots/Setname.png)

### Confirmation de Transaction
![Name Set Successfully](screenshots/name%20seted%20succefully.png)

### Informations de Block
![Block Info](screenshots/block.png)

### Détails de Transaction
![Transaction](screenshots/transaction.png)

## Technologies Utilisées

- **Flutter** - Framework de développement mobile
- **Dart** - Langage de programmation
- **Ethereum** - Blockchain
- **Solidity** - Langage pour smart contracts
- **Web3** - Bibliothèque pour l'interaction avec la blockchain

## Getting Started

### Prérequis

- Flutter SDK installé
- Un réseau Ethereum de test (Ganache, Sepolia, etc.)
- Truffle pour le déploiement des smart contracts

### Installation

1. Cloner le repository
```bash
git clone <votre-repo-url>
cd blockchain_flutter_app
```

2. Installer les dépendances
```bash
flutter pub get
```

3. Déployer le smart contract
```bash
truffle migrate
```

4. Lancer l'application
```bash
flutter run
```

## Ressources Flutter

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)
- [Documentation Flutter](https://docs.flutter.dev/)

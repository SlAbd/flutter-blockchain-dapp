# Rapport TP8 - Application Décentralisée avec Flutter et Truffle

**Nom:** [Votre nom]  
**Date:** 11 Décembre 2025  
**Sujet:** Développement d'une DApp "Hello World" avec Flutter et Blockchain

---

## 1. Initialisation du Projet

### 1.1 Création du projet Flutter
```powershell
flutter create blockchain_flutter_app
cd blockchain_flutter_app
```

**📸 Capture d'écran 1:** Structure initiale du projet Flutter  
*Légende: Arborescence du projet Flutter avec les dossiers lib/, android/, ios/, etc.*

### 1.2 Initialisation de Truffle
```powershell
truffle init
```

**📸 Capture d'écran 2:** Structure Truffle créée  
*Légende: Dossiers contracts/, migrations/, test/ et fichier truffle-config.js*

---

## 2. Création du Smart Contract

### 2.1 Fichier HelloWorld.sol
**Chemin:** `contracts/HelloWorld.sol`

```solidity
pragma solidity ^0.5.9;

contract HelloWorld {
    string public yourName;

    constructor() public {
        yourName = "Unknown";
    }

    function setName(string memory nm) public {
        yourName = nm;
    }
}
```

**📸 Capture d'écran 3:** Code du contrat HelloWorld.sol  
*Légende: Contrat Solidity avec la variable yourName, le constructeur et la fonction setName*

---

## 3. Configuration de Truffle

### 3.1 Fichier truffle-config.js
```javascript
module.exports = {
  networks: {
    development: {
      host: "127.0.0.1",
      port: 7545,
      network_id: "5777",
    },
  },
  contracts_build_directory: "./src/artifacts/",

  compilers: {
    solc: {
      optimizer: {
        enabled: false,
        runs: 200
      },
      version: "0.5.9",
      evmVersion: "byzantium"
    }
  },
};
```

**📸 Capture d'écran 4:** Configuration truffle-config.js  
*Légende: Configuration réseau, port 7545, network_id 5777 et compiler Solidity 0.5.9*

---

## 4. Script de Migration

### 4.1 Fichier 2_deploy_contracts.js
**Chemin:** `migrations/2_deploy_contracts.js`

```javascript
const HelloWorld = artifacts.require("HelloWorld");

module.exports = function (deployer) {
    deployer.deploy(HelloWorld);
};
```

**📸 Capture d'écran 5:** Script de migration  
*Légende: Script de déploiement du contrat HelloWorld*

---

## 5. Lancement de Ganache

### 5.1 Configuration Ganache
- **Port:** 7545
- **Network ID:** 5777
- **Hostname:** 127.0.0.1

**📸 Capture d'écran 6:** Interface Ganache au démarrage  
*Légende: Ganache affichant 10 comptes avec 100 ETH chacun, port 7545, network ID 5777*

---

## 6. Compilation et Migration

### 6.1 Compilation du contrat
```powershell
truffle compile
```

**📸 Capture d'écran 7:** Résultat de la compilation  
*Légende: Message "Compiled successfully using solc: 0.5.9" et création des artifacts*

### 6.2 Migration vers Ganache
```powershell
truffle migrate --reset
```

**📸 Capture d'écran 8:** Résultat de la migration  
*Légende: Détails du déploiement avec l'adresse du contrat (0x8932C4B4cc5089A9116Ed526510816735477d27A), coût en ETH, block number*

**📸 Capture d'écran 9:** Ganache après migration  
*Légende: Premier compte Ganache avec un solde légèrement réduit (environ 99.99 ETH) suite aux frais de gas*

---

## 7. Tests du Smart Contract

### 7.1 Fichier de test
**Chemin:** `test/helloWorld.js`

```javascript
const HelloWorld = artifacts.require("HelloWorld");

contract("HelloWorld", () => {
    it("Hello World Testing", async () => {
        const helloWorld = await HelloWorld.deployed();
        await helloWorld.setName("User Name");
        const result = await helloWorld.yourName();
        assert(result === "User Name");
    });
});
```

### 7.2 Exécution des tests
```powershell
truffle test
```

**📸 Capture d'écran 10:** Résultat des tests  
*Légende: Message "1 passing (627ms)" confirmant que le test est réussi*

---

## 8. Configuration Flutter

### 8.1 Dépendances dans pubspec.yaml
```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  provider: ^6.0.0
  web3dart: ^2.7.3
  http: ^1.1.0
  web_socket_channel: ^2.4.0

flutter:
  uses-material-design: true
  assets:
    - src/artifacts/HelloWorld.json
```

**📸 Capture d'écran 11:** Fichier pubspec.yaml  
*Légende: Dépendances web3dart, provider et déclaration de l'asset HelloWorld.json*

### 8.2 Installation des packages
```powershell
flutter pub get
```

**📸 Capture d'écran 12:** Installation réussie des packages  
*Légende: Message "Got dependencies!" confirmant l'installation*

---

## 9. Liaison avec le Smart Contract

### 9.1 Fichier contract_linking.dart
**Chemin:** `lib/contract_linking.dart`

Points clés du code:
- URL RPC: `http://127.0.0.1:7545`
- URL WebSocket: `ws://127.0.0.1:7545/`
- Clé privée: `4f3edf983ac636a65a842ce7c78d9aa706d3b113bce9c46f30d7d21715b23b1d`
- Fonctions: `initialSetup()`, `getAbi()`, `getCredentials()`, `getDeployedContract()`, `getName()`, `setName()`

**📸 Capture d'écran 13:** Code contract_linking.dart (partie 1)  
*Légende: Variables de configuration RPC, WebSocket et clé privée*

**📸 Capture d'écran 14:** Code contract_linking.dart (partie 2)  
*Légende: Fonctions getAbi() et getDeployedContract()*

---

## 10. Interface Utilisateur Flutter

### 10.1 Fichier helloUI.dart
**Chemin:** `lib/helloUI.dart`

Composants UI:
- AppBar avec titre "Hello World !"
- Text affichant "Hello [nom]"
- TextFormField pour saisir le nom
- ElevatedButton "Set Name"

**📸 Capture d'écran 15:** Code helloUI.dart  
*Légende: Widget build avec Scaffold, TextFormField et ElevatedButton*

### 10.2 Fichier main.dart
**Chemin:** `lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'package:blockchain_flutter_app/contract_linking.dart';
import 'package:blockchain_flutter_app/helloUI.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider<ContractLinking>(
      create: (_) => ContractLinking(),
      child: MaterialApp(
        title: "Hello World",
        theme: ThemeData(
            brightness: Brightness.dark,
            primaryColor: Colors.cyan[400],
            hintColor: Colors.deepOrange[200]),
        home: HelloUI(),
      ),
    );
  }
}
```

**📸 Capture d'écran 16:** Code main.dart  
*Légende: Configuration Provider et MaterialApp avec thème dark*

---

## 11. Exécution de l'Application

### 11.1 Lancement sur Windows
```powershell
flutter run -d windows
```

**📸 Capture d'écran 17:** Application au démarrage  
*Légende: Interface affichant "Hello Unknown" (valeur initiale du contrat)*

**📸 Capture d'écran 18:** Saisie du nom  
*Légende: Utilisateur saisissant un nom dans le champ TextFormField*

**📸 Capture d'écran 19:** Après clic sur "Set Name"  
*Légende: CircularProgressIndicator pendant l'envoi de la transaction*

**📸 Capture d'écran 20:** Nom mis à jour  
*Légende: Interface affichant "Hello [Nom Saisi]" après confirmation de la transaction*

### 11.2 Vérification sur Ganache

**📸 Capture d'écran 21:** Transactions dans Ganache  
*Légende: Liste des transactions affichant les appels à setName() avec les détails (gas used, block number)*

**📸 Capture d'écran 22:** Détails d'une transaction  
*Légende: Détails de la transaction setName montrant les données encodées, gas price, etc.*

---

## 12. Structure Finale du Projet

```
blockchain_flutter_app/
├── android/
├── ios/
├── lib/
│   ├── main.dart
│   ├── helloUI.dart
│   └── contract_linking.dart
├── contracts/
│   ├── HelloWorld.sol
│   └── Migrations.sol
├── migrations/
│   ├── 1_initial_migration.js
│   └── 2_deploy_contracts.js
├── src/
│   └── artifacts/
│       └── HelloWorld.json
├── test/
│   ├── helloWorld.js
│   └── widget_test.dart
├── truffle-config.js
└── pubspec.yaml
```

**📸 Capture d'écran 23:** Arborescence complète du projet  
*Légende: Structure finale avec tous les fichiers Flutter et Truffle*

---

## 13. Résumé des Résultats

### 13.1 Contrat Intelligent
- ✅ Contrat HelloWorld compilé avec succès
- ✅ Déploiement réussi sur Ganache (Network ID: 5777)
- ✅ Tests unitaires passent (1 passing)
- ✅ Adresse du contrat: `0x8932C4B4cc5089A9116Ed526510816735477d27A`

### 13.2 Application Flutter
- ✅ Connexion réussie à Ganache via web3dart
- ✅ Lecture de la variable `yourName` depuis le smart contract
- ✅ Modification de la variable via la fonction `setName()`
- ✅ Interface utilisateur réactive avec gestion d'état (Provider)

### 13.3 Tests Fonctionnels
| Test | Résultat | Description |
|------|----------|-------------|
| Affichage initial | ✅ | "Hello Unknown" affiché correctement |
| Saisie de texte | ✅ | Champ TextFormField fonctionnel |
| Envoi transaction | ✅ | setName() exécuté avec succès |
| Mise à jour UI | ✅ | Nom mis à jour après transaction |
| Interaction Ganache | ✅ | Transactions visibles dans Ganache |

---

## 14. Problèmes Rencontrés et Solutions

### 14.1 Connexion à Ganache
**Problème:** CONNECTION ERROR: Couldn't connect to node  
**Solution:** 
- Utilisation de `127.0.0.1` au lieu de `10.0.2.2` pour Windows/Web
- Vérification que Ganache écoute sur le port 7545
- Configuration correcte de `network_id` dans truffle-config.js

### 14.2 Versions des packages
**Problème:** Incompatibilité null safety avec anciennes versions  
**Solution:** Mise à jour vers:
- provider: ^6.0.0
- web3dart: ^2.7.3
- http: ^1.1.0
- web_socket_channel: ^2.4.0

---

## 15. Conclusion

Ce TP a permis de développer avec succès une application décentralisée complète combinant:
- **Backend blockchain** avec Solidity et Truffle
- **Frontend mobile/desktop** avec Flutter
- **Interaction Web3** via la bibliothèque web3dart

L'application démontre les concepts clés de la blockchain:
- Smart contracts immuables
- Transactions signées cryptographiquement
- État décentralisé et transparent
- Intégration avec des applications traditionnelles

**📸 Capture d'écran 24:** Écran final de l'application en fonctionnement  
*Légende: Application complète montrant l'interaction réussie entre Flutter et le smart contract sur Ganache*

---

## Annexes

### A. Commandes Utiles

```powershell
# Truffle
truffle compile              # Compiler les contrats
truffle migrate --reset      # Déployer les contrats
truffle test                 # Exécuter les tests
truffle develop              # Console de développement

# Flutter
flutter pub get              # Installer les dépendances
flutter run -d windows       # Lancer sur Windows
flutter run -d chrome        # Lancer sur Chrome
flutter devices              # Lister les appareils disponibles

# Ganache
npx ganache-cli --port 7545 --networkId 5777  # Lancer Ganache CLI
```

### B. Ressources

- Documentation Truffle: https://trufflesuite.com/docs/
- Documentation Flutter: https://flutter.dev/docs
- Documentation web3dart: https://pub.dev/packages/web3dart
- Solidity Documentation: https://docs.soliditylang.org/

---

**Fin du Rapport**

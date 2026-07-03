# Actual Widgets pour macOS

Extensions natives macOS pour [Actual Budget](https://actualbudget.org/), offrant des tableaux de bord financiers interactifs directement sur le bureau via le framework WidgetKit d'Apple.

## 🏗 Architecture Technique

Ce projet résout l'incompatibilité entre les frameworks multiplateformes et les widgets de bureau Apple en utilisant une architecture hybride :

* **Moteur de Données (Flutter / Dart) :** Interroge l'API locale d'Actual Budget (via `localhost:5006` avec authentification par Token) et traite la logique métier.
* **Pont de Communication (App Groups) :** L'application Flutter sérialise les données budgétaires sous forme de fichiers JSON légers, écrits dans un espace de stockage sécurisé partagé au niveau du système d'exploitation.
* **Rendu Visuel (Swift / SwiftUI) :** Les extensions WidgetKit lisent passivement le JSON partagé, garantissant un affichage natif, fluide et peu gourmand en ressources énergétiques.
* **Interactivité (App Intents) :** Les interactions utilisateur (clics sur les widgets) déclenchent du code Swift natif en arrière-plan, capable de taper directement dans l'API d'Actual sans réveiller l'interface de l'application Flutter.

## ✨ Catalogue des Widgets

1.  **Le Mini-Suivi (2x2) :** Focus sur une seule enveloppe budgétaire. Affiche le solde restant et la courbe de dépense du mois en cours. (Consultatif)
2.  **Le Ticker d'Enveloppes (2x4) :** Inspiré des widgets boursiers. Affiche l'état de 3 à 4 catégories avec des *sparklines* cumulatives et des indicateurs de tendance par rapport à la moyenne historique. (Consultatif)
3.  **Le Registre de Validation (2x4) :** Liste les dernières transactions importées par synchronisation bancaire. Intègre un bouton natif permettant d'approuver les transactions directement depuis l'écran d'accueil macOS. (Interactif)
4.  **Le Tableau de Bord Patrimoine (4x4) :** Suivi de la Valeur Nette (Net Worth) globale. Intègre un bouton d'action pour forcer une requête de synchronisation des comptes et actifs. (Interactif)

## 🚀 Prérequis

* Une instance d'[Actual Budget](https://actualbudget.org/) fonctionnelle.
* Un jeton d'accès (API Token) généré dans Actual Budget.
* macOS 14.0 (Sonoma) ou version ultérieure.
* Environnement de développement : SDK Flutter et Xcode (requis pour configurer les App Groups et compiler le code Swift).

## 🛠 Configuration de l'environnement de développement

*(Les instructions de build détaillées impliquant la configuration des `Team ID` et des `App Groups` dans Xcode seront ajoutées ici au fil de l'avancement).*

## 📋 Roadmap

- [x] Conception de l'architecture hybride.
- [x] Définition des 4 concepts visuels et interactifs.
- [ ] Initialisation du projet Flutter et de la target Widget Extension (Xcode).
- [ ] Création du client HTTP Dart pour l'API Actual.
- [ ] Implémentation du pont de données JSON via App Group.
- [ ] Développement des vues natives en SwiftUI.
- [ ] Câblage des méthodes de modification via Swift App Intents.

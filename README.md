# Candy Cake Manager

Application web installable (PWA) pour gérer les clients, commandes, coûts et indicateurs financiers de Candy Cake.

## Mise en ligne gratuite avec GitHub Pages
1. Crée un compte sur https://github.com si nécessaire.
2. Crée un dépôt public nommé `candy-cake-manager`.
3. Décompresse cette archive et téléverse les 4 fichiers (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) à la racine du dépôt.
4. Dans Settings > Pages, choisis `Deploy from a branch`, branche `main`, dossier `/ (root)`, puis Save.
5. Attends la publication. Ton site sera disponible à l'adresse `https://TON-PSEUDO.github.io/candy-cake-manager/`.

## Installation sur iPhone
1. Ouvre cette adresse dans Safari (pas dans un navigateur intégré).
2. Appuie sur Partager.
3. Choisis « Sur l'écran d'accueil » puis Ajouter.
4. Lance Candy Cake depuis son icône.

## Données et précautions
- Les données sont stockées localement dans le navigateur de cet appareil (localStorage).
- L'application peut fonctionner hors connexion après le premier chargement.
- Les données ne se synchronisent pas entre plusieurs appareils et ne sont pas envoyées sur GitHub.
- Utilise régulièrement « Sauvegarde » et conserve le fichier JSON dans iCloud Drive ou un autre emplacement sûr.
- Si tu effaces les données du site ou changes d'iPhone, restaure une sauvegarde.
- Pour une utilisation simultanée sur plusieurs téléphones, il faudra ajouter une base de données en ligne et une authentification.

## Calculs
- Chiffre d'affaires = somme des ventes confirmées, même si paiement partiel.
- Encaissements = sommes payées enregistrées.
- Reste à encaisser = chiffre d'affaires - encaissements.
- Coûts directs = quantité × coût unitaire de chaque article + autres coûts directs.
- Bénéfice brut = ventes - coûts directs.
- Bénéfice net estimé = ventes - coûts directs - charges générales saisies.

Les résultats sont des estimations de gestion : ils ne remplacent pas une comptabilité complète. Saisis les coûts réels et les charges pour obtenir des chiffres pertinents.


## Saisie simplifiée des produits (mise à jour)
Dans chaque commande, ajoute un ou plusieurs produits et saisis pour chacun :
- son nom libre (gâteau, jus, biscuits, prestation, etc.) ;
- la quantité ;
- le prix de vente unitaire ;
- le coût de réalisation unitaire.

Le chiffre d'affaires de la commande est calculé automatiquement à partir des produits. Le coût direct est calculé à partir des coûts de réalisation, auxquels s'ajoutent les éventuels autres coûts directs de commande. Le bénéfice brut est la différence entre les deux.


## Suppression des fiches clients et des ventes (mise à jour)
- Depuis le détail d'une fiche client, le propriétaire peut supprimer la fiche après confirmation.
- Les ventes historiques liées à ce client sont conservées dans la comptabilité et anonymisées (nom mémorisé sur chaque vente), afin de ne pas fausser le chiffre d'affaires et les bénéfices. Le client supprimé disparaît du répertoire et du classement.
- Depuis le détail d'une vente, le propriétaire peut supprimer définitivement la vente après une confirmation explicite. La vente est alors retirée du chiffre d'affaires, des bénéfices et des statistiques.
- Une suppression définitive ne peut être annulée que par restauration d'une sauvegarde antérieure.


## Mise à jour V4 — réinitialisation de l’accueil et suppression complète
- Le bouton « Réinitialiser l’accueil » remet l’affichage du tableau de bord à son état initial, efface les recherches/rapports temporaires et revient sur l’accueil. Il ne supprime aucune donnée commerciale.
- La suppression d’une commande retire l’enregistrement de la base locale `db.orders`. Elle disparaît donc de l’accueil, de l’historique des commandes, des historiques clients, des classements, des rapports et des exports. Les chiffres sont recalculés immédiatement.
- Une confirmation explicite est demandée avant chaque suppression. Une commande supprimée ne peut être récupérée que depuis une sauvegarde antérieure.

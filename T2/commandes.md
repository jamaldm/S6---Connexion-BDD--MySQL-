# Vérification de l'environnement MySQL & Workbench

## 1. Informations du service Windows MySQL
- **Nom du SGBDR :** MySQL Server 8.0.46 (installé via MySQL Installer)
- **Mode d'exécution :** Service Windows natif MySQL80 (démarrage automatique)
- **Hôte :** 127.0.0.1 (localhost)
- **Port d'écoute :** 3306
- **Utilisateur administrateur :** root
- **Mot de passe configuré :** Configuré lors de l'installation
- **Client d'administration :** MySQL Workbench 8.0.47

## 2. Requête de diagnostic exécutée
SELECT VERSION();

## 3. Résultat obtenu
- VERSION() : 8.0.46
- Message : 1 row(s) returned
- Connexion établie avec succès depuis MySQL Workbench.
- Le serveur MySQL répond correctement aux requêtes SQL.

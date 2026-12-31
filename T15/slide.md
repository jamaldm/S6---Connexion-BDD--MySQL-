# Veille technologique : Paramètres d'URL et méthode GET

- **Auteur :** [jamal dmami]
- **Session de réalisation :** S6
- **Session préparée :** S7 — Page Détail et filtrage dynamique
- **Lien public de la slide :** (https://docs.google.com/presentation/d/1lBC6zoAK1Rhytv4pqHGDMInqrzzEpLzJtRl68rIdcgc/edit?usp=sharing)

## Synthèse de ma veille technologique

- **Définition en une phrase :** La méthode GET transmet des données au serveur directement dans l'URL, après le `?`, sous forme de paires clé=valeur (ex : `?id=3`).
- **Problème résolu pour le projet :** Un seul fichier `article.php` peut afficher n'importe quel article du blog : PHP lit l'identifiant avec `$_GET['id']` et la requête SQL `WHERE id = 3` récupère uniquement l'article demandé.
- **Mes 3 mots-clés :** Query String (`?id=3`) — Superglobale `$_GET` — Ciblage d'enregistrement

# Assiette : PWA iPhone (liste de courses, recettes, courses faites)
- Réponses courtes en français, sans résumé ni code recopié dans le chat. Modifier par petits morceaux, chercher plutôt que tout relire.
- Pas de framework, de dépendance ni de build. Seulement `index.html` (HTML+CSS+JS), `manifest.webmanifest`, `sw.js` et les icônes fournies (ne pas les redessiner).
- Vérification minimale : la page s'ouvre sans erreur dans la console. Pas de tests lourds.
- Couleurs : vert sapin #03362D, crème #FAF6F0. Interface sobre, gros boutons, une main, 3 onglets : Planning (cœur de l'appli : semaine générée depuis « Chez moi », restes, midis dehors ; + Aujourd'hui + Courses faites), Liste (À acheter / Chez moi), Recettes.
- Données : un objet JSON `D` dans localStorage['assiette'] {plan, reglages, liste, stock (Chez moi : frais/fl/sec), frequents, recettes, courses, journal, aliments, objectifs}. Calories approximatives (table ALIMENTS_BASE, pour 100 g) ; produits de marque via search.openfoodfacts.org (gardés dans D.aliments). Objectifs saisis dans l'appli, jamais dans le code. Sauvegarde/restauration en fichier JSON.
- Hors ligne : `sw.js` (réseau d'abord, cache ensuite). Incrémenter VERSION à chaque mise en ligne.
- Rappels : raccourci « Assiette vers Rappels » (shortcuts://run-shortcut?...&input=text) ; retour via `#import=` (fusion sans doublons, clé = norm(nom)).
- Hébergement : GitHub Pages, dépôt public `assiette`. Aucune donnée perso dans le code.
- Contraintes de cuisine et repères alimentaires personnels : dans sa mémoire Claude (pas dans le dépôt, qui est public).

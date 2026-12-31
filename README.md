# Sonchieu Ange — Portfolio

Portfolio personnel bilingue (FR/EN), construit en HTML, CSS et JavaScript natifs.

## Lancer en local
Ouvrir `index.html` dans un navigateur moderne. Pour un serveur local :
```bash
python3 -m http.server 8000
```
Puis ouvrir http://localhost:8000.

## Déploiement GitHub Pages
1. Décompresser le ZIP.
2. Vérifier le rendu local.
3. Copier le contenu du dossier dans le dépôt cible (ou publier depuis une branche dédiée).
4. Dans GitHub > Settings > Pages, choisir la branche et le dossier de publication.

## Ressources externes
- Photo de profil chargée depuis le dépôt GitHub original via raw.githubusercontent.com.
- Polices Google Fonts.
- EmailJS Browser SDK pour le formulaire.
- Liens LinkedIn, YouTube, WhatsApp et GitHub. L'adresse email n'a pas été inventée ; le contact direct est assuré par WhatsApp et le formulaire.

## Formulaire de contact
Le formulaire utilise les identifiants EmailJS déjà présents dans le code source original. Les identifiants côté navigateur ne sont pas des secrets. Vérifier le modèle EmailJS et les paramètres anti-abus depuis le tableau de bord EmailJS avant publication.

## À compléter avant publication définitive
- Vérifier que la photo distante est accessible publiquement. Pour un site totalement autonome, télécharger l'image et la placer dans `assets/images/profile.png`, puis remplacer l'URL distante dans `index.html`.
- Ajouter les détails techniques et les résultats mesurables des projets lorsqu'ils sont documentés.
- Confirmer les détails fonctionnels du projet de gestion des diplômes et le périmètre exact de la contribution CBS.
- Vérifier le formulaire EmailJS avec un envoi réel.
- Ajouter un favicon et, si un domaine personnalisé est utilisé, le canonical, `sitemap.xml` et `robots.txt`.

## Structure
- `index.html` : page d'accueil
- `assets/css/style.css` : styles et responsive
- `assets/js/main.js` : navigation mobile, filtres, bilinguisme et formulaire
- `projects/` : pages de présentation des projets

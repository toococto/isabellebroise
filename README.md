# Site — Isabelle Broise, artiste peintre

Site vitrine one-page pour Isabelle Broise, prêt pour un déploiement sur **GitHub Pages**. Aucune dépendance à installer, un seul fichier `index.html` (HTML/CSS/JS autonome).

## Déployer sur GitHub Pages

1. Crée un nouveau dépôt GitHub (par ex. `isabelle-broise`).
2. Ajoute `index.html` à la racine du dépôt et pousse-le :
   ```bash
   git init
   git add index.html
   git commit -m "Site Isabelle Broise"
   git branch -M main
   git remote add origin https://github.com/TON-COMPTE/isabelle-broise.git
   git push -u origin main
   ```
3. Sur GitHub : **Settings → Pages → Branch : `main` / dossier `/ (root)`** → Save.
4. Le site sera en ligne à l'adresse `https://TON-COMPTE.github.io/isabelle-broise/` après 1-2 minutes.

## Ce qui est inclus

- **Fond noir, or et gris clair**, typographie impactante (Fraunces en display + Inter en texte courant) — chargée depuis Google Fonts.
- Hero plein écran avec toile en fond, bio complète, timeline des expositions (données réelles du site actuel), galerie filtrable par collection avec lightbox, section contact.
- Responsive (mobile, tablette, desktop), navigation mobile en menu latéral, focus clavier visible, `prefers-reduced-motion` respecté.
- Les images des tableaux pointent actuellement vers `isabellebroise.com` (hotlink) pour aller vite. **Recommandé** : télécharger ces images et les héberger dans le dépôt (dossier `/images`) pour ne pas dépendre de l'ancien site — dis-le moi et je peux le faire.

## Pour personnaliser

- Couleurs : variables CSS en haut du fichier (`--gold`, `--grey-light`, etc.).
- Texte du hero, bio, expositions : directement dans le HTML, sections bien identifiées par des commentaires (`<!-- ===== ... ===== -->`).
- Ajouter d'autres tableaux : dupliquer un bloc `.piece` dans `#grid`, avec `data-cat` correspondant à un des filtres (`80x80`, `voyages`, `street`, `people`, `interiors`) ou en créer un nouveau.

# Au Bois Dormant – Site vitrine (vanilla)

Site statique HTML/CSS/JS (sans base de données). 
Hébergement gratuit possible (Netlify, GitHub Pages, Cloudflare Pages).

## Personnaliser
- Remplacez le domaine dans `sitemap.xml` et `robots.txt` (actuellement `https://example.com`).
- Remplacez l'email (`contact@example.com`), le téléphone (`+33 6 00 00 00 00`) et l'adresse (`Adresse complète, 56250 Monterblanc, France`) dans les pages.
- Remplacez les images dans `assets/img/` par vos photos optimisées (WebP/JPEG). Gardez les mêmes noms de fichiers pour éviter de changer le HTML, ou adaptez les chemins.

## Déployer sur Netlify (recommandé)
1. Créez un compte sur Netlify (gratuit).
2. Glissez-déposez le dossier du site dans **Sites** (drag & drop) *ou* connectez un dépôt Git.
3. Dans **Forms**, vous verrez automatiquement le formulaire `reservation` (Netlify Forms).
4. Connectez votre **nom de domaine** : ajoutez un domaine custom, suivez les instructions DNS (CNAME/A). HTTPS est activé automatiquement.
5. Testez : soumettez une réservation, vérifiez que vous recevez l'email Netlify.

## Déployer sur GitHub Pages
1. Créez un dépôt Git et poussez le contenu.
2. Dans **Settings → Pages**, choisissez la branche `main` (ou `gh-pages`). L’URL sera `https://<votreuser>.github.io/<repo>/`.
3. Pour un domaine custom, ajoutez un fichier `CNAME` à la racine avec votre domaine.

## SEO
- Renseignez des titres et descriptions uniques par page (`<title>`, `<meta name="description">`).
- Les données structurées JSON‑LD (type *BedAndBreakfast*) sont déjà incluses dans les pages.
- `sitemap.xml` et `robots.txt` sont fournis.

## Calendrier de disponibilités
- Créez un Google Calendar public par chambre, puis intégrez l’iframe (voir `reservation.html`).

## RGPD & Légal
- Complétez les **Mentions légales**, **CGV** et **Confidentialité** avec vos infos exactes.
- Si vous n’ajoutez pas d’analytics ni de cookies, pas de bannière cookies nécessaire (informez-le dans la page).

Bon lancement !

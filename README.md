# architecte-commerce.fr — Kalya Architecte

> **Site arrêté le 05/12/2026 à la demande de Quentin** (« stope le site. il ne marche pas […] juste on stope on ne consomme plus »). Le domaine architecte-commerce.fr (et www) est redirigé chez IONOS (redirection HTTP) vers https://www.architecte-erp.fr/architecte-commerce-paris, certificat SSL Starter Wildcard inclus activé sur le domaine ; projet Vercel `prj_DyhhJCU7urMcRLXbWKDd4K8eROZp` mis en pause (rien supprimé : déploiements, domaines et dépôt conservés) ; tâche programmée « Pilote SEO architecte-commerce.fr » (`trig_01TaCosgZWSMx2QTZNk6QRaf`) désactivée. **Ne rien publier ni pousser.** Pour relancer : décision de Quentin, puis réactiver le projet Vercel, remettre chez IONOS les enregistrements A `@` et `www` → 216.150.1.1 (Vercel) à la place de la redirection, réactiver la tâche.

Site de Kalya Architecte (Quentin Piepszownik, architecte, Ordre des architectes d'Île-de-France n° 077297) consacré aux commerces à Paris et en Île-de-France : boutiques, restaurants, métiers de bouche, instituts, showrooms, enseignes.
HTML entièrement pré-rendu (contenu, liens, JSON-LD et canoniques lisibles sans JavaScript), sans cookie ni mesure d'audience ; seul script tiers : Cloudflare Turnstile sur les formulaires. Direction artistique « Devanture » (novembre 2026) : la page est une devanture parisienne — bandeau (le H1), vitrine éclairée avec rideau métallique, soubassement de faits sourcés, plaque de rue. Laque #0F201B, laiton #C49A5A, craie #F3F3EE ; Bodoni Moda (titres, axes wght et opsz) et Archivo (texte), auto-hébergées (OFL), sous-ensembles latins. Le script en ligne qui pose la classe `js` est autorisé par son empreinte SHA-256 dans la CSP (calculée par build.py).

## Structure
- `content/site.py` — identité, navigation, redirections, **sources datées** (`SOURCES`, lues le 9 octobre 2026).
- `content/home.py` — accueil : légende par activité, neuf points avant le bail, méthode, délais, FAQ.
- `content/pages.py` — projets (situations), activités, zones ; `content/guides.py` — onze guides ; `content/core.py` — hubs, méthode, références, l'architecte, contact, outils.
- `content/drawings.py` — dessins SVG générés : élévation de rue (la devanture change avec l'activité), vignettes de devantures, plan de local. Annotations = règles sourcées uniquement.
- `content/brand.py` — logo Kalya (symbole et mot-symbole vectorisés, repris de dossier-erp-paris.fr) ; `content/legal.py` — mentions légales, confidentialité.
- `src/templates/` — gabarits Jinja2 ; `src/static/` — CSS, JS (`site.js` : menus, dessin, sommaire ; `outils.js` : diagnostic de local, calcul d'effectif), police, logos, icônes, images de partage.
- `tools/check.py` — contrôles (liens, ancres, H1, JSON-LD, sitemap) ; `tools/assets.py` — icônes et images de partage ; `tools/serve.py` — serveur local ; `tools/n8n/formulaire.js` — workflow du formulaire.
- `build.py` — génère `dist/` (pages, sitemap.xml, robots.txt, llms.txt, site.webmanifest) et `vercel.json` (cleanUrls, redirections, en-têtes de sécurité).

## Publier une modification
```
python3 -I build.py          # dépendance : jinja2
python3 -I tools/check.py
git add -A && git commit -m "…" && git push
```
Vercel sert `dist/` tel quel (pas d'étape de construction). Auteur des commits : `327586153+quentinpiep1980-stack@users.noreply.github.com`.

## Formulaire
Workflow n8n « ARCHITECTE COMMERCE (Kalya Architecte) — formulaire de contact (production) » (su50ih0Q6dvATejB) : webhook `architecte-commerce-demande-5d8e2a71c4f9b036`, courriel vers contact@kalya-architecte.fr, accusé de réception, redirection vers `/etudier-mon-projet/merci`. Données d'exécution non conservées. Le diagnostic de local envoie son résumé par le même webhook.

## Liens éditoriaux
dossier-erp-paris.fr (Kalya Architecte, même architecte) et architecte-erp.fr : liens contextuels dans les pages ERP, bloc dédié sur l'accueil et le pied de page.

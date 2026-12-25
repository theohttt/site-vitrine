# Level Up

Site vitrine Astro pour le studio de création web Level Up.

## Structure

- `src/pages/` : accueil, services, réalisations, à propos, contact et mentions légales
- `src/components/` : en-tête, pied de page, cartes, appel à l’action
- `src/layouts/` : layout principal commun
- `src/styles/` : système de styles global
- `src/config/pricing.ts` : tarifs indicatifs centralisés
- `public/` : favicon, image sociale et robots.txt

## Commandes

```sh
npm install
npm run dev
npm run build
npm run preview
```

## Formulaire de contact (Formspree)

Le formulaire utilise Formspree depuis le navigateur, sans clé API secrète ni serveur Astro. L’identifiant du formulaire est un identifiant public d’endpoint.

1. Crée un formulaire dans Formspree et confirme l’adresse de réception.
2. Copie uniquement l’identifiant présent après `/f/` dans l’endpoint Formspree.
3. Copie `.env.example` vers `.env` et renseigne `PUBLIC_FORMSPREE_FORM_ID` avec cet identifiant.
4. Configure la même variable dans les variables d’environnement de build de l’hébergeur, puis redéploie le site.
5. Fais un envoi de test depuis le site publié et confirme la réception dans la boîte configurée.

Ne place jamais de mot de passe ni de clé API Formspree dans le dépôt. Tant que l’identifiant n’est pas défini, le bouton d’envoi reste désactivé et le site indique que la réception n’est pas connectée.

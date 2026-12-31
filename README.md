# Carte de visite numérique — Thomas Mellina

Version mobile de la carte de visite, construite en HTML et CSS natifs.

## Fichiers à publier

- `index.html` : page d'accueil du site.
- `assets/portrait.jpg` : portrait optimisé pour l'affichage mobile.
- `assets/logo-sncf.png` : logo SNCF fourni, conservé sans modification.
- `assets/favicon.png` : favicon du site.
- `Thomas_Mellina.vcf` : fiche de contact vCard 3.0 corrigée, incluse à la racine.

## Publication GitHub Pages

Déposer `index.html`, `Thomas_Mellina.vcf` et le dossier `assets/` dans le même répertoire de publication GitHub Pages. Le lien du VCF dans la page est relatif : `./Thomas_Mellina.vcf`. Le bouton utilise aussi l’attribut `download` comme indication de téléchargement ; selon iOS/Safari, le système peut plutôt proposer un aperçu de la fiche avant son ajout aux contacts.

Si le dépôt publie depuis la racine de la branche, ces éléments doivent être à la racine. Si GitHub Pages publie depuis `/docs`, placer les mêmes éléments dans `/docs`.

Le site ne nécessite ni framework, ni compilation, ni dépendance externe, ni JavaScript.

## Typographie

La charte SNCF de mars 2023 privilégie Avenir (Book, Medium, Black). Aucun fichier de police n'est fourni dans les archives reçues. La page utilise donc Avenir lorsqu'elle est installée sur le téléphone, puis des polices système équivalentes. Ne pas ajouter de fichier de police sans vérifier les droits d'intégration web associés à la licence SNCF.

## Vérification

Après publication, tester depuis au moins un iPhone avec Safari et un téléphone Android avec Chrome, puis vérifier l'ouverture du fichier VCF et les liens `mailto:`, `tel:` et LinkedIn.

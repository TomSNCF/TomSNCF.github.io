# Carte de visite numérique — Thomas Mellina (V4)

Carte professionnelle mobile, réalisée en HTML et CSS natifs pour GitHub Pages. Elle s'ouvre depuis le sticker NFC via l'URL publique du site. Le sticker et son UID d'authentification d'impression ne sont pas modifiés par cette publication.

## Arborescence à publier à la racine du dépôt

```text
TomSNCF.github.io/
├── .nojekyll
├── index.html
├── Thomas_Mellina.vcf
├── README.md
└── assets/
    ├── portrait-v4.jpg
    ├── logo-sncf.png
    ├── favicon.png
    ├── apple-touch-icon.png
    └── social-card-v4.jpg
```

## Contenu et coordonnées

- Identité : Thomas MELLINA.
- Fonction : Conducteur de travaux SES.
- Affiliation : SNCF Réseau · Infrapôle Rhodanien · UTM Drôme Ardèche · Groupe Organisation Production (GOP).
- Contact : téléphone mobile, e-mail professionnel et profil LinkedIn.
- Adresse professionnelle : 2 rue Clos Gaillard, 26000 Valence, 2e étage, bureau n° 211.
- Fiche contact : `Thomas_Mellina.vcf`, format vCard 3.0, incluant la photo JPEG intégrée dans le fichier.

Le nom et l'emplacement du fichier `Thomas_Mellina.vcf` restent inchangés. Le lien de la page ajoute le paramètre `?v=4` pour éviter de réutiliser une ancienne copie en cache. L'URL du site `https://tomsncf.github.io/` reste également inchangée pour le sticker NFC.

## Identité visuelle

La palette reprend les références de la charte SNCF de mars 2023 : blanc `#FFFFFF`, céruléen `#0084D4`, bleu horizon `#A4C8E1`, bleu marine `#00205B`, cobalt `#003865`, carbone `#3D3935` et gris `#D0D3D4`. Le logo iconique SNCF fourni est conservé sans recoloration, déformation ni recadrage.

La charte privilégie Avenir (Book, Medium et Black). Aucun fichier Avenir avec licence d'intégration web n'ayant été fourni, la page demande Avenir lorsqu'elle est installée puis utilise des polices système en solution de repli. Aucun fichier de police tiers n'est ajouté. Les pictogrammes de contact sont des SVG monochromes simples créés pour cette page ; ils ne sont pas présentés comme des pictogrammes officiels SNCF.

Le portrait est la photographie fournie pour la V4, convertie en JPEG optimisé pour le site et intégrée également dans la vCard. Aucune retouche de l'apparence du sujet n'a été appliquée.

## Publication GitHub Pages

Remplacer les fichiers existants à la racine du dépôt et ajouter le dossier `assets/` avec tous les fichiers listés ci-dessus. Vérifier que la source GitHub Pages publie bien depuis la racine de la branche `main`. `.nojekyll` est conservé pour désactiver le traitement Jekyll.

Aucun framework, compilation, serveur, service worker, bibliothèque JavaScript ou dépendance externe n'est nécessaire.

## Compatibilité et tests à effectuer

La page utilise du HTML/CSS standards et vise les navigateurs mobiles récents : Safari iOS, Chrome Android, Firefox et Edge. La compatibilité de rendu a été contrôlée localement avec Chromium à 280 px, 320 px, 390 px et 430 px de largeur ; cela ne remplace pas un essai sur appareils physiques.

Après publication, vérifier :
1. l'affichage du portrait et du logo ;
2. l'ouverture du fichier VCF et l'importation de sa photo sur iPhone et Android ;
3. les actions `mailto:`, `tel:` et LinkedIn ;
4. le rendu dans Safari, Chrome, Firefox et Edge mobiles.

Selon iOS/Safari, le bouton d'ajout aux contacts peut ouvrir un aperçu de la fiche plutôt qu'un téléchargement direct.

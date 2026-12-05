# ProCampus : Sciences d'observation CM2

Application de révision des 59 leçons de sciences d'observation du CM2 pour préparer le CEP au Burkina Faso. Un produit Pro Campus.

**Adresse de l'application :** https://igbcenter-boop.github.io/ProCampus-Sciences-d-observation-cm2/

## Ce que contient l'application

- 59 leçons : corps humain, santé et maladies, monde animal, plantes et agriculture, matière et énergie, puériculture.
- Pour chaque leçon : le cours lu par Madame Kaboré, trois façons de réviser avec les cartes et des exercices interactifs (choix, vrai ou faux, intrus, remettre dans l'ordre, relier, glisser et ranger, mots à emboîter). Les questions changent à chaque passage.
- Un examen blanc de 20 questions noté sur 20.
- Un espace élève libre et un espace parents protégé par mot de passe, avec le suivi de plusieurs enfants.
- Une activation par téléphone : chaque achat donne un code qui ne fonctionne que sur un seul téléphone.
- Installable sur le téléphone et utilisable sans connexion.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète |
| `manifest.webmanifest` | Nom et icônes pour l'installation sur le téléphone |
| `sw.js` | Fonctionnement sans connexion et mises à jour |
| `icon-192.png`, `icon-512.png` | Icônes de l'application |

## Mettre à jour

Après chaque changement de `index.html`, changer aussi le nom de version dans `sw.js` (ligne `const CACHE = ...`) pour que les téléphones reçoivent la nouvelle version.

Le générateur de codes d'activation est un outil privé de Pro Campus : il ne doit jamais être déposé dans ce dépôt.

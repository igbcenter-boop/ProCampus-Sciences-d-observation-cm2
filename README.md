# Œil de Parent by ProCampus

Plateforme de révision du CM2 pour préparer le CEP au Burkina Faso, avec le suivi des parents. Un produit Pro Campus.

**Adresse de l'application :** https://igbcenter-boop.github.io/oeil-de-parent/

## Les matières

| Groupe | Matière | Code produit |
|---|---|---|
| Éveil | Sciences d'observation | `PCCM2` |
| Éveil | Histoire | `PCHIST` |
| Éveil | Géographie | `PCGEOG` |
| Éveil | Éducation civique et morale | `PCECM` |
| Éveil | TIC (informatique) | `PCTIC` |
| Français | Grammaire | `PCGRAM` |
| Français | Conjugaison | `PCCONJ` |
| Français | Orthographe | `PCORTH` |
| Français | Vocabulaire | `PCVOCA` |
| Français | Expression écrite et orale | `PCEXPR` |
| Mathématiques | Arithmétique | `PCARIT` |
| Mathématiques | Géométrie | `PCGEOM` |
| Mathématiques | Système métrique | `PCMETR` |
| Toutes | Pack complet | `PCPACK` |

Une matière n'apparaît comme disponible que lorsque son fichier existe dans `matieres/`.

## Ce que contient l'application

- Un seul compte parent (mot de passe et code secret) et une seule liste d'enfants pour toutes les matières.
- Pour chaque leçon : le cours lu par Madame Kaboré, trois façons de réviser avec les cartes, et des exercices interactifs (choix, vrai ou faux, intrus, remettre dans l'ordre, relier, glisser et ranger, mots à emboîter, réponse écrite, dictée). Les questions changent à chaque passage.
- Un examen blanc de 20 questions noté sur 20 dans chaque matière.
- Un espace parents avec le bilan de chaque enfant, matière par matière.
- Une activation par téléphone et par matière : chaque code ne fonctionne que sur un seul téléphone. Le code du pack ouvre toutes les matières.
- Installable sur le téléphone et utilisable sans connexion.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Le moteur commun à toutes les matières |
| `matieres/catalogue.js` | La liste des matières, leurs couleurs et leurs codes produit |
| `matieres/<matière>.js` | Les leçons et exercices d'une matière |
| `manifest.webmanifest` | Nom et icônes pour l'installation sur le téléphone |
| `sw.js` | Fonctionnement sans connexion et mises à jour |
| `icon-192.png`, `icon-512.png` | Icônes de l'application |

## Codes d'activation

Un code d'activation est la signature, par la clé privée de Pro Campus, du texte `CODE PRODUIT|code du téléphone`, par exemple `PCHIST|PC-ABCDE-FGHJK` pour l'Histoire, ou `PCPACK|PC-ABCDE-FGHJK` pour toutes les matières. Les codes Sciences déjà vendus (`PCCM2`) restent valables.

Le générateur de codes d'activation est un outil privé de Pro Campus : il ne doit jamais être déposé dans ce dépôt.

## Mettre à jour

Après chaque changement, changer aussi le nom de version dans `sw.js` (ligne `const CACHE = ...`) et `APP_VERSION` dans `matieres/catalogue.js`, pour que les téléphones reçoivent la nouvelle version.

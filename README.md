# Œil de Parent by ProCampus

Plateforme de révision du CM2 pour préparer le CEP au Burkina Faso, avec le suivi des parents. Un produit Pro Campus.

**Adresse de l'application :** https://igbcenter-boop.github.io/oeil-de-parent/

## Les matières

| Groupe | Matières |
|---|---|
| Éveil | Sciences d'observation, Histoire, Géographie, Éducation civique et morale, TIC |
| Français | Grammaire, Conjugaison, Orthographe, Vocabulaire, Expression écrite et orale |
| Mathématiques | Arithmétique, Géométrie, Système métrique |

**Un seul code d'activation ouvre toutes les matières.** Le parent paie une fois et son enfant a accès à tout.

Une matière n'apparaît comme disponible que lorsque son fichier existe dans `matieres/`.

## Ce que contient l'application

- Un seul compte parent (mot de passe et code secret) et une seule liste d'enfants pour toutes les matières.
- Pour chaque leçon : le cours lu par Madame Kaboré, trois façons de réviser avec les cartes, et des exercices interactifs (choix, vrai ou faux, intrus, remettre dans l'ordre, relier, glisser et ranger, mots à emboîter, réponse écrite, dictée). Les questions changent à chaque passage.
- Réponse avec la voix (bouton micro) pour les questions de cours, les QCM, le vrai ou faux et les calculs ; jamais pour la dictée, l'orthographe et la conjugaison. Réglage dans l'espace parents. Nécessite internet.
- Un examen blanc noté sur 20 dans chaque matière : questions de cours à rédiger, puis exercices et problèmes.
- Un espace parents avec le bilan de chaque enfant, matière par matière.
- Une activation par téléphone : un seul code ouvre toutes les matières, et il ne fonctionne que sur le téléphone pour lequel il a été créé.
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

Un code d'activation est la signature, par la clé privée de Pro Campus, du texte `PCPACK|code du téléphone`, par exemple `PCPACK|PC-ABCDE-FGHJK`. Ce code ouvre toutes les matières.

Tout code signé valide reste accepté et ouvre lui aussi toutes les matières : les codes Sciences déjà vendus (`PCCM2|…`) et les éventuels codes par matière (`PCHIST|…`, etc.).

Le générateur de codes d'activation est un outil privé de Pro Campus : il ne doit jamais être déposé dans ce dépôt.

## Mettre à jour

Après chaque changement, changer aussi le nom de version dans `sw.js` (ligne `const CACHE = ...`) et `APP_VERSION` dans `matieres/catalogue.js`, pour que les téléphones reçoivent la nouvelle version.

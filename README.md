# TORA – Étude de la Torah

Application web pour étudier chaque jour le bloc de la parachat hachavoua, ou n'importe quelle parachat du Houmach. Elle fonctionne dans le navigateur, sans installation, et peut être ajoutée à l'écran d'accueil d'un téléphone.

Adresse du site : https://tinyvel.github.io/tora/

## Fonctions

**Page d'accueil** : titre, version (0.5 bêta), dates de la semaine, objectif, fonctions, auteurs, contact et origine des textes, avec un bouton « Entrée ».

**Écran principal**
- **Paracha de la semaine** : le bloc du jour (dimanche = 1er bloc, …, chabbat = 7e), avec des boutons pour lire un autre bloc.
- **Houmach** : les cinq livres, puis la liste des parachiot de chaque livre, puis la parachat avec les mêmes fonctions que celle de la semaine.
- **Marque-pages** : la liste enregistrée.
- **Chnayim mikra ve'ehad targoum** : chaque verset hébreu affiché deux fois, la seconde occurrence étant « sèche » (sans numéro, sans commentateurs, sans traduction ni appui), puis le Targoum et Rachi. Un **marque-page unique**, propre à cette activité, se pose par appui long sur un numéro de verset (un autre appui long le déplace, le même verset le retire). Sans marque-page, l'écran affiche le bloc du jour ; avec marque-page, le bloc du verset marqué, entier, ouvert sur ce verset (les versets précédents restent accessibles en remontant). Dans cette activité : ni notes, ni corrections, ni autres commentateurs ; les traductions du verset et de Rachi restent accessibles.
- **❓ Guide rapide** : mode d'emploi succinct, accessible depuis cet écran et les suivants.

**Pour chaque verset**
- Texte hébreu, Targoum Onkelos (araméen), commentaire de Rachi.
- Appui court sur un mot : sa traduction. Appui long puis glissement : sélection et copier-coller.
- Drapeaux 🇫🇷 / 🇬🇧 : langue des traductions.
- Clic sur le numéro de verset ou sur « Rachi » : traduction du verset ou du commentaire.
- Correction manuelle de la traduction de Rachi, conservée.
- Lampe : note personnelle sur le verset ou sur Rachi.
- Appui long sur le numéro de verset ou sur le nom d'un commentateur : ajout aux marque-pages (📍).

**Commentateurs favoris** (bouton « ⚙ Commentateurs favoris » en tête de l'écran principal et du Houmach ; ils s'appliquent aussi au Houmach)
- Jusqu'à **3 commentateurs près du verset**, choisis parmi : Or HaChaïm, Ramban, Ibn Ezra, Sforno, Kli Yakar, Rashbam, Hizkouni, Baal HaTourim, Torah Temimah.
- Jusqu'à **3 commentateurs près de Rachi**, choisis parmi : Siftei Chakhamim, Gur Aryeh, Mizrachi, Maskil LeDavid.
- Choix par défaut : Or HaChaïm, Ramban, Torah Temimah (verset) ; Siftei Chakhamim, Gur Aryeh (Rachi). Le choix est enregistré sur l'appareil, et inclus dans la sauvegarde/restauration.
- Seuls les favoris sont téléchargés ; un commentateur qui n'existe pas pour un verset n'affiche pas de bouton.
- Chaque bouton, au nom complet, ouvre une fenêtre avec l'hébreu en haut et le français en bas. Un appui sur un mot met en évidence son équivalent approximatif dans l'autre zone. La traduction française est modifiable et la correction est conservée.
- Torah Temimah : citation du Talmud ou du midrach, puis note de l'auteur, réunies dans la même fenêtre.
- Chaque commentateur est rangé « verset » ou « Rachi » dans l'application, car Sefaria ne fait pas cette distinction.

## Sources

- **Textes et calendrier : [Sefaria](https://www.sefaria.org)**. Parachat de la semaine, découpage en 7 blocs, texte hébreu, Onkelos, Rachi, les commentateurs proposés (voir ci-dessus), Torah Temimah (édition Vilna 1904, domaine public), listes des parachiot. Les textes sont téléchargés à chaque ouverture et ne sont pas stockés dans ce dépôt. Chaque texte a sa propre licence, indiquée sur Sefaria.
- **Siftei Chakhamim** : édition « Sifsei Chachomim Chumash », Metsudah Publications, 2009, selon Sefaria.
- **Traductions françaises** : automatiques, avec le traducteur en ligne de Google (adresse publique non officielle) et MyMemory en secours. L'application traduit en priorité l'anglais fourni par Sefaria, qui donne de meilleurs résultats que l'hébreu. Ces traductions peuvent contenir des erreurs et ne remplacent pas une traduction humaine.

## Données personnelles

Notes, corrections de traduction et marque-pages sont enregistrés dans le navigateur de chaque utilisateur, sur son appareil. Rien n'est envoyé à un serveur et rien n'est stocké dans ce dépôt. Les boutons de sauvegarde et de restauration, en bas de page, permettent de déplacer ou de protéger ces données.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète (page, styles et code) |
| `manifest.webmanifest` | Permet d'ajouter l'application à l'écran d'accueil |
| `sw.js` | Mise en cache du fichier de l'application |
| `icon-192.png`, `icon-512.png` | Icônes de l'application |

## Publier une nouvelle version

1. Dans le dépôt, onglet **Code**, cliquer sur **Add file**, puis **Upload files**.
2. Envoyer le nouvel `index.html` (même nom : il remplace l'ancien).
3. Cliquer sur **Commit changes**.
4. Attendre la coche verte dans l'onglet **Actions**, puis recharger le site avec Ctrl + F5.

Le site est publié par GitHub Pages depuis la branche `main`, dossier racine.

## Limites connues

- Les traductions automatiques sont approximatives, surtout pour l'hébreu rabbinique.
- La mise en évidence des mots équivalents est une estimation.
- Le découpage en 7 blocs peut manquer pour certaines parachiot doubles.
- Le fonctionnement hors connexion n'est pas prévu : les textes ont besoin de Sefaria.

## À faire

- Faire évoluer le guide rapide avec les prochaines versions.
- Optimiser le code : supprimer le code mort, regrouper les parties dupliquées, mettre en mémoire les textes déjà chargés.

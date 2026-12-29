<p align="center">
  <img src="docs/icon.png" width="176" alt="Icône de Librae Lens">
</p>

<h1 align="center">Librae Lens</h1>

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Français** · [Deutsch](README.de.md)

---

　　Librae Lens est une visionneuse de photos pour macOS. Chercher une image, l’ouvrir, en mettre deux côte à côte, en comparer jusqu’à quatre en même temps, ajouter aux favoris, supprimer, renommer : tout dans une seule fenêtre, sans jongler entre le Finder et Aperçu.

　　Pas de connexion à Internet, pas de compte à créer. Les prompts et paramètres de génération intégrés à une image sont lus sur votre Mac, rien de plus.

## Le mur de photos, en détail

<p align="center"><img src="docs/screenshots/picw.png" width="960" alt="Le mur de photos : paysages, portraits et images en hauteur disposés à leur vraie proportion"></p>

　　Inutile de recadrer de belles photos en petits carrés bien sages. Le mur de photos les dispose en une mosaïque de colonnes de même largeur, à leur vrai rapport d’aspect : chaque image va dans la colonne la plus courte du moment, et les paysages, les portraits comme les images très hautes gardent leur forme, sans jamais être recadrés.

　　Il reste propre même quand la fenêtre occupe tout l’écran : élargissez ou rétrécissez la fenêtre ou la barre d’aperçu, il se réorganise tout seul. Passez la souris un instant pour voir le nom du fichier ; ↑/↓ parcourt la colonne en cours, ←/→ suit l’ordre de la liste. Maintenez ⌘ en faisant défiler, ou pincez sur le trackpad, pour changer la largeur des colonnes ; le curseur de la barre du bas fait la même chose.

　　Des photos de voyage, des portraits, des captures d’écran mélangés ? Chacun garde ses proportions, et chercher une photo ne devient pas un casse-tête.

## Trouver ses photos : fini de fouiller les dossiers

<p align="center"><img src="docs/screenshots/llq.png" width="860" alt="Le navigateur de Librae Lens : dossiers et favoris à gauche, photos au milieu"></p>

　　La barre latérale contient les favoris, Images, Téléchargements, le Bureau et vos disques. Glissez-y vos propres dossiers pour les ajouter, sortez-les pour les retirer. Tout en bas, le bouton « ⍰ Raccourcis » liste les raccourcis utiles — un coup d’œil quand on en oublie un.

　　À l’ouverture, on arrive directement dans le navigateur : emplacements et favoris à gauche, photos au milieu, aperçu à droite. La barre d’adresse, en haut, découpe le chemin en tronçons : cliquez sur l’un d’eux pour y aller ; le champ à la fin permet de coller un chemin. En haut à droite, trois petits boutons : Double vue, Mode comparaison et Barre d’aperçu. ⌘R affiche ou masque le panneau d’infos ; ⇧⌘P fait de même avec la barre d’aperçu.

## Mode comparaison : jusqu’à quatre photos pour chipoter — avec les touches numériques

　　Pas envie de passer une rafale en revue image par image ? Appuyez sur **⌘B** ou **⌥B** pour entrer en Mode comparaison, jusqu’à quatre photos côte à côte. Vous pouvez aussi sélectionner les images à comparer dans la grille de vignettes, puis cliquer sur le bouton balance en haut à droite. On entre depuis le navigateur, le mur de photos, la visionneuse, la Double vue ou le plein écran.

<p align="center"><img src="docs/screenshots/d1.png" width="760" alt="Sélection de photos à comparer dans le mur de photos, puis clic sur la balance en haut à droite"></p>

<p align="center"><img src="docs/screenshots/d2.png" width="900" alt="Quatre photos côte à côte en Mode comparaison, avec des candidates à choisir à droite"></p>

- Deux photos côte à côte ; trois, une grande à gauche et deux empilées à droite ; quatre, une grille 2×2.
- Quand une image ne remplit pas sa case, elle s’aligne vers la séparation centrale ou la croix du centre, et le vide est repoussé vers l’extérieur.
- Chaque case porte un repère ①②③④. Appuyez sur **1–4** ou cliquez un repère pour verrouiller la case : elle ne sera plus remplacée par une candidate. Si les quatre sont verrouillées et que vous cliquez sur une candidate, les repères tremblent pour vous le rappeler.
- Si vous êtes entré depuis le navigateur avec deux images ou plus sélectionnées, celles-ci sont épinglées en haut et les autres sont assombries pour le moment. Cliquez sur le cadenas en haut à droite pour toutes les autoriser. Avec une seule image sélectionnée, ou aucune, toutes les images du dossier peuvent être candidates. Quand il y en a beaucoup, choisissez dans la colonne de candidates ; une fois les quatre cases remplies, les nouvelles images vont dans la case libre au numéro le plus élevé, et les cases verrouillées ne bougent pas.
- Passez la souris sur une image : une barre rapide surgit vers le bas au centre, avec flèches précédente/suivante, étoile de favori, Placer dans la corbeille, retirer de la comparaison, 1:1, infos (⌘R). Les flèches deviennent grises quand la case est verrouillée.
- ⌘R ouvre aussi des cartes d’infos compactes : résolution, mégapixels, taille, paramètres de prise de vue ou infos IA, logées dans les coins inférieurs tournés vers l’extérieur pour ne pas masquer les repères. Le prompt ne s’affiche pas ici : ouvrez le panneau d’infos en vue simple pour le voir.
- Le zoom et le déplacement sont liés ; en Mode comparaison, la molette sert toujours au zoom. Le double-clic bascule entre 100 % et Ajuster à la fenêtre, comme en vue simple.
- **⌫** retire seulement la case de la comparaison ; ça ne supprime pas le fichier. Pour vraiment supprimer, servez-vous de la corbeille dans la barre rapide ou de **⌘⌫**.

　　Appuyez sur **Esc / Return** pour quitter le Mode comparaison. Pendant la comparaison, le fond reste gris foncé même avec un thème clair.

## Les photos d’appareil : les réglages de prise de vue aussi

<p align="center"><img src="docs/screenshots/picinfo.png" width="330" alt="Panneau d’infos de la photo : appareil, objectif, focale, ISO, ouverture, vitesse et balance des blancs"></p>

　　Une photo, ce n’est pas que des pixels. Le panneau d’infos à droite réunit ce que l’appareil a enregistré : marque et modèle, objectif, focale, équivalent 35 mm, ISO, ouverture, vitesse, date de prise de vue, mesure, programme d’exposition, correction d’exposition, flash et balance des blancs. Le format du fichier, sa taille, ses dimensions, ses mégapixels et son espace colorimétrique sont dans la même colonne.

　　Les fichiers RAW d’appareil photo fonctionnent aussi. Plus besoin d’ouvrir une autre app juste pour vérifier les réglages.

## Voir en grand : le plus important, c’est que ça coule

　　Double-cliquez une photo pour ouvrir la visionneuse. Les petites images s’affichent d’abord à 1:1 ; les grandes s’ajustent à la fenêtre — il choisit tout seul.

- **↑ / ↓** : Zoom avant / arrière.
- **⌘0** : Pixels réels 1:1 ; **⌘9** : Ajuster à la fenêtre.
- **Double-clic** : bascule entre 1:1 et l’image entière, centrée sur le pointeur.
- **← / →** : photo précédente / suivante dans la bande ; avec une seule image, ces touches zooment.
- **Espace** : afficher ou masquer la capsule d’infos du fichier.
- **Esc / Return** : quitter la visionneuse. Vous avez fini ? Sortez tout simplement, pas besoin de chercher un bouton de fermeture.

　　La molette zoome par défaut. **Présentation ▸ Molette de la visionneuse** permet de faire tourner les pages avec la molette simple ; maintenez **⌘** ou **⌥** en défilant pour passer temporairement à l’autre action. Le défilement à deux doigts sur un trackpad suit ce même réglage ; le pincement zoome toujours.

　　Le zoom à la molette a son petit caprice : quand l’image arrive pile à **100 % de pixels réels** ou qu’elle remplit exactement la fenêtre, il marque une pause d’environ une demi-seconde avant de vous laisser continuer. C’est valable en vue simple, en plein écran et en Double vue ; avec deux images, dès que l’une atteint son point, ça s’arrête. Vous n’aimez pas ? Désactivez **Présentation ▸ Zoom molette magnétique** (activé par défaut). Le clavier, les boutons et le zoom par pincement ne sont pas concernés.

　　**⌥⌘F** passe en plein écran ; après avoir sélectionné une image dans le navigateur, le même raccourci l’ouvre directement en plein écran. **Le bouton central de la souris** fonctionne aussi. En plein écran, il ne reste que la photo ; approchez le pointeur du bas pour faire apparaître la barre de contrôle, du bord droit pour la bande de vignettes. Le Dock ne peut pas les recouvrir. **⌃⌘F**, c’est le plein écran natif de macOS, si c’est ce que vous cherchez.

## Double vue : deux photos côte à côte

<p align="center"><img src="docs/screenshots/st.png" width="860" alt="Double vue : deux images côte à côte, une barre de contrôle commune en bas et une bande de vignettes à droite"></p>

　　En vue simple, appuyez sur **⇧⌘D** pour activer ou désactiver la Double vue ; on peut aussi entrer par le bouton en haut à droite du navigateur ou par un clic droit avec deux images sélectionnées. Les deux images partagent une fenêtre, avec zoom et déplacement solidaires ; tourner les pages passe à la paire suivante.

- Chaque côté a son étoile de favori et sa corbeille, qui n’agissent que sur son image.
- La barre du bas affiche deux noms de fichier : l’image de gauche en haut, celle de droite en dessous.
- **Fenêtre ▸ Double vue** propose deux appariements :
  - **Paires verticales** : seules les images verticales reçoivent un partenaire ; les horizontales restent seules.
  - **Toutes les images** : appariez ce qui suit, quel que soit le sens.

　　En Double vue, le plein écran et le diaporama fonctionnent toujours.

## Diaporama : tout seul, lentement, au hasard

　　**Fenêtre ▸ Diaporama** (**⇧⌘F** pour démarrer) fait défiler vos photos tout seul. On peut même lancer la Double vue en diaporama et savourer un défilement lent et aléatoire. Choisissez 1 / 3 / 5 secondes ou saisissez votre intervalle ; l’ordre reprend l’ordre actuel ou passe au hasard. On peut aussi le lancer en plein écran ; Esc l’arrête.

## Les infos IA cachées dans vos images

<p align="center"><img src="docs/screenshots/ai.png" width="620" alt="Infos d’image IA : modèle, étapes, échantillonneur et prompt"></p>

　　Si vous avez généré des images avec ComfyUI, Stable Diffusion WebUI ou des outils similaires, vous connaissez la douleur du « où est passé mon prompt ? ». Si ces réglages sont inscrits dans l’image, le panneau d’infos à droite les affiche : prompt positif (avec un bouton pour le copier), modèle, étapes, CFG, échantillonneur, graine et LoRA actifs (trois au maximum). Les nœuds d’échantillonneur récents de ComfyUI et les nœuds LoraManager sont aussi reconnus.

　　Tout cela est simplement lu dans le fichier — rien n’est modifié, rien ne part sur Internet.

## Trois façons de regarder

- **⌘1 Liste** : une ligne par image — pratique quand on connaît le nom du fichier.
- **⌘2 Icônes** : une grille aux vignettes plus grandes.
- **⌘3 Grand (mur de photos)** : une mosaïque disposée selon les vrais rapports d’aspect ; déjà présentée plus haut.

## Chercher une photo sans quitter le clavier

　　Dans le navigateur, tapez le début d’un nom de fichier (lettres ou chiffres), ou les initiales pinyin d’un nom chinois : la sélection saute à la photo et la fait défiler jusqu’à l’écran. Par exemple, tapez `jiu` pour atteindre « 九寨沟 ». Continuez à taper la même lettre pour parcourir les correspondances ; après environ une seconde sans frappe, le préfixe s’efface et vous pouvez recommencer.

- ⌘A Tout sélectionner, F2 Renommage par lot
- Sélectionnez plusieurs images pour les couper, copier, mettre en favori, faire pivoter, renommer par lot ou mettre à la corbeille ensemble
- Liste, Icônes et Mur de photos gèrent tous la recherche en tapant

## Ranger : sans quitter l’app

　　Un mot d’abord : « couper » ici signifie déplacer un fichier, pas recadrer une image.

- **⌘X** : les images sélectionnées s’estompent en attendant le collage. Allez dans le dossier de destination et appuyez sur **⌘V** pour les y déplacer. Une fois collées, l’état de coupe s’efface ; **⌘Z** annule une erreur, **⇧⌘Z** rétablit.
- **⌘C** : copie. Le collage crée un exemplaire de plus ; l’original reste.
- Si un dossier seul est sélectionné, ⌘V dépose les images dedans ; sinon, elles vont dans le dossier en cours.
- Faites glisser les images sur un autre dossier pour les déplacer ; maintenez **⌥** en glissant pour les copier.
- Sélectionnez plusieurs fichiers et appuyez sur **F2** pour le renommage par lot ; **⌫** les envoie à la corbeille.

　　Les fichiers coupés ou copiés avec ⌘X / ⌘C peuvent aussi être collés dans le Finder, et les images copiées depuis le Finder reviennent directement dans Librae Lens. Entre Librae Lens et QuadCut, la coupe est un vrai déplacement ; avec les autres apps qui ne comprennent que les URL de fichiers, elle devient une copie. Pourquoi ? La FAQ plus bas explique tout.

　　**⌘D** ajoute aux favoris. La section Favoris de la barre latérale réunit les favoris de plusieurs dossiers ; ouvrez-la pour naviguer, passer en Double vue ou entrer en Mode comparaison. Les favoris retiennent le chemin du fichier : déplacé, il disparaît un temps, puis revient lorsqu’on le remet.

## Renommage par lot : sélectionnez, F2, comme dans ACDSee

<p align="center"><img src="docs/screenshots/F2.png" width="780" alt="La fenêtre de renommage par lot ouverte avec F2 après avoir sélectionné plusieurs photos"></p>

　　Sélectionnez plusieurs photos et appuyez sur **F2** pour les renommer par lot, comme dans ACDSee. Le nombre de `#` donne le nombre de chiffres : `Photo###` devient `Photo001`, `Photo002`… ; `2026-##-Trip` devient `2026-01-Trip`… . Sans `#`, le numéro est ajouté à la fin du nom. Si un nom est déjà pris, le numéro passe au suivant sans écraser de fichier.

## Six thèmes de couleurs pour changer d’humeur

<p align="center"><img src="docs/screenshots/s.png" width="309" alt="Les six thèmes de couleurs dans le menu Apparence"></p>

　　**Fenêtre ▸ Apparence** propose six thèmes : A Aurora mat, B Nuit graphite, C Menthe, D Sable, E Fleur, F Éditorial. Quatre clairs et deux sombres ; un clic change toute l’interface, sans redémarrage. Le fond du plein écran et du diaporama reste toujours gris foncé, donc un thème clair ne vient jamais l’éblouir.

## Sept langues d’interface, changées en un clic

<p align="center"><img src="docs/screenshots/lg.png" width="130" alt="Menu Langue : chinois simplifié, chinois traditionnel, anglais, japonais, coréen, français, allemand et Suivre le système"></p>

　　Le menu **Langue** propose sept langues d’interface — chinois simplifié, chinois traditionnel, anglais, japonais, coréen, français et allemand — plus « Suivre le système ». Choisissez-en une : les menus et les textes des fenêtres changent tout de suite. Pas besoin de redémarrer.

## Quelques petits détails

　　**Formats pris en charge**

　　`JPG / JPEG / JPE / PNG / GIF / BMP / TIFF / HEIC / HEIF / WebP / AVIF / ICO / ICNS / JP2 / PSD / SVG / EXR / HDR`

　　Fichiers RAW : `DNG / CR2 / NEF / ARW / RAF / ORF / RW2`

　　**Apparence et réglages**

- **Présentation ▸ Dossier au démarrage** : toujours ouvrir le dossier Images, ou se souvenir du dernier dossier.
- **Présentation ▸ Molette de la visionneuse** : la molette simple zoome ou tourne les pages ; **Présentation ▸ Zoom molette magnétique** : pause d’une demi-seconde à 100 % / Ajuster, ou non. Les deux réglages sont mémorisés.
- Pour en faire la visionneuse par défaut : **Librae Lens ▸ Définir comme visionneuse par défaut**.
- La fenêtre peut être tirée au-delà de n’importe quel bord de l’écran ; tant qu’il reste une partie à saisir, elle ne revient pas toute seule à sa place.

　　**Cache et performances**

　　L’analyse des dossiers et le tri se font en arrière-plan. Les rapports d’aspect et les vignettes sont mis en cache localement ; la prochaine visite du même dossier est plus rapide. Une fois le cache de vignettes à 512 Mo, les anciennes entrées sont évincées ; supprimez le dossier de cache et il se reconstruira tout seul.

　　Pour les fichiers RAW, les vignettes du mur de photos privilégient l’aperçu intégré par l’appareil, et ne décodent l’image entière que si cet aperçu est trop petit. Les JPEG et PNG sont toujours lus en entier pour éviter une petite vignette floue. Les rapports d’aspect se lisent en parallèle, alors les grands dossiers se remplissent plus vite.

## Raccourcis : ceux-là suffisent

　　La plupart des actions existent aussi dans les menus. Voici celles qui ont la saveur de Librae Lens :

| Raccourci | Action | Raccourci | Action |
| --- | --- | --- | --- |
| ⇧⌘D | Double vue | ⌘B / ⌥B | Mode comparaison |
| ⇧⌘P | Barre d’aperçu | ⌘R | Afficher / masquer les infos |
| ⌥⌘F / clic central | Afficher en plein écran | ⇧⌘F | Diaporama |
| ⌘D | Favori / retirer | F2 | Renommage par lot |
| ⌘X / ⌘C / ⌘V | Couper / copier / coller | ⌘Z / ⇧⌘Z | Annuler / rétablir |
| ⌥⌘R | Afficher dans le Finder | ⌃⌘F | Plein écran système |

## En cas de souci, commencez ici

　　**Un double-clic ouvre toujours Aperçu ?**

　　macOS bloque parfois le changement d’application par défaut. Réglez-le à la main : clic droit sur une image dans le Finder → Lire les informations → Ouvrir avec → « Librae Lens » → Tout modifier.

　　**Que devient un favori si le fichier est déplacé ?**

　　Les favoris retiennent le chemin. L’image disparaît tant qu’elle est ailleurs, mais la fiche reste ; remettez-la et elle réapparaît.

　　**Pourquoi une coupe dans Librae Lens devient-elle une copie dans le Finder ?**

　　Le presse-papiers de fichiers de macOS ne porte que des URL de fichiers et n’a pas de marque standard « ceci est une coupe » ; le Finder ne gère que copier / coller. Pour déplacer des fichiers dans le Finder, faites ⌘C puis ⌥⌘V. QuadCut reconnaît la marque de coupe de Librae Lens : ces deux apps peuvent donc vraiment déplacer les fichiers entre elles ; une fois la coupe sortie de Librae Lens, elle passe en copie et l’image redevient nette.

　　**Pourquoi le zoom s’arrête-t-il à 100 % ou à Ajuster ?**

　　C’est voulu : à 100 % de pixels réels ou pile à la taille de la fenêtre, le zoom à la molette marque une pause d’environ 0,5 seconde, le temps de relâcher la molette et de rester à un format standard. La vue simple, le plein écran et la Double vue le font ; en Double vue, dès que l’une des images atteint son point, ça s’arrête. Le clavier, les boutons et le zoom par pincement ne marquent pas de pause. Pas votre truc ? Désactivez **Présentation ▸ Zoom molette magnétique**.

　　**L’app s’ouvre sur un dossier vide ?**

　　Choisissez **Présentation ▸ Dossier au démarrage → Images** pour toujours ouvrir le dossier Images du système, ou « Mémoriser » pour revenir là où vous vous étiez arrêté.

　　**Le mur de photos sera-t-il lent la première fois avec un gros dossier ?**

　　Il n’attend pas que tout soit terminé. L’analyse tourne en arrière-plan, et le mur mesure les rapports d’aspect et charge les vignettes au passage ; avec un cache, tout se remplit plus vite. Les images dont le rapport est inconnu reçoivent un emplacement 4:3, puis se réorganisent dès que le vrai rapport arrive. Vous pouvez déjà régler la largeur des colonnes ou double-cliquer une photo.

## À propos

　　GitHub : <https://github.com/dungeonlee/LibraeLens/>

　　**Logiciel gratuit · Copyright © 2026 Michael**

　　Librae Lens est un logiciel gratuit à code fermé.

　　Utilisation gratuite, et distribution gratuite de copies complètes et non modifiées de ce logiciel, à condition de conserver cette notice et le programme complet.

　　Sans l’autorisation écrite de l’auteur, aucune modification, décompilation, ingénierie inverse, œuvre dérivée ni distribution payante.

　　Ce logiciel est fourni « en l’état », sans garantie expresse ou implicite, y compris la qualité marchande ou l’adéquation à un usage particulier.

　　L’auteur décline toute responsabilité en cas de perte résultant de l’utilisation ou de l’impossibilité d’utiliser ce logiciel.

---

## Installation

[**Télécharger la dernière version →**](https://github.com/dungeonlee/LibraeLens/releases/latest)

　　**Configuration requise** : macOS 13 Ventura ou version ultérieure, Apple Silicon (série M). Seule la version arm64 est publiée — le fichier dont le nom contient `arm64` est celui destiné à Apple Silicon, et **il ne fonctionnera pas sur un Mac Intel**. Vérifiez votre machine avant de télécharger.

1. Après le téléchargement, glissez `LibraeLens.app` dans Applications.
2. Si au premier lancement le système affiche « LibraeLens est endommagé et ne peut pas être ouvert » — c’est parce que l’application n’est pas signée avec un certificat Apple Developer ; l’application elle-même est intacte. Ouvrez le Terminal et exécutez une fois :
   ```bash
   xattr -cr /Applications/LibraeLens.app
   ```
   Puis double-cliquez de nouveau. (Si le message indique à la place que le développeur ne peut pas être vérifié, allez dans Réglages Système → Confidentialité et sécurité et cliquez sur « Ouvrir quand même ».)
3. Au premier lancement, activez LibraeLens dans Réglages Système → Confidentialité et sécurité → **Accès complet au disque**. Sans cela, l’application ne peut pas lire les dossiers Bureau, Téléchargements ni Documents.

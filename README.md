# 🚀 StarDeck — Votre Deck virtuel pour Star Citizen

![Présentation StarDeck — Votre Deck virtuel](StarDeck-presentation-Votre-Deck-virtuel-apercu.webp)

StarDeck transforme votre tablette (iPad ou Android) en Votre Deck virtuel tactile : une grille 8×8 de boutons personnalisables qui envoient vos raccourcis clavier à Star Citizen, sans acheter de boîtier compatible supplémentaire. L'application tourne sur votre PC Windows, la tablette affiche la grille, et chaque bouton touché envoie l'action au jeu. PC et tablette doivent être sur le même Wi-Fi.

## 📥 Téléchargement

Rendez-vous dans l'onglet **[Releases](../../releases)** et téléchargez la dernière version :

- **`StarDeck-Setup-X.Y.Z.exe`** : installeur Windows recommandé (aucun Python à installer)
- **`StarDeck-X.Y.Z.zip`** : version portable, pour ceux qui préfèrent ne rien installer

## ✨ Ce que vous pouvez faire avec

- Grille 8×8, dossiers, pages et profils : un profil Star Citizen déjà rempli à l'installation (Vaisseau, Combat, À pied, Emotes, Chrono, Sites) et un profil Bureau (volume, multimédia, capture d'écran…)
- Boutons personnalisables : raccourcis clavier, double appui (touche envoyée 2 fois, pour les actions double-tap du jeu), multi-actions, texte, sites web, applications, multimédia, actions Discord, soundboard, chronos
- **Détection clavier** dans l'éditeur : appuyez sur votre combinaison de touches sur le PC, elle se remplit toute seule, pavé numérique compris
- **131 icônes Star Citizen** intégrées, dans un menu dépliant avec recherche, plus vos images personnelles
- Nom de bouton optionnel (icône seule possible) et case pour afficher ou cacher le raccourci sous l'icône
- Glisser-déposer des vignettes en mode Modifier
- 🎨 **Thèmes d'arrière-plan à effets** : Néon, Spatial (étoiles qui défilent), Nébuleuse, Alerte, Or impérial, Glace, Carbone — ou votre image personnelle en fond
- 📤 **Export / import de profils** : partagez votre grille complète en fichier, importez celle d'un autre joueur sans écraser les vôtres
- ⚙️ Tous les réglages dans la **roue crantée Paramètres** : Mode, Profils, Thème, Aide, QR code
- ✨ Animations d'ouverture et d'extinction, aide intégrée sur PC, iPad et Android
- **Mode Jeu par défaut** : les touches sont envoyées en codes physiques, comme un vrai clavier, pour que Star Citizen les accepte dès le premier lancement
- **Icône vert néon bien visible** près de l'horloge Windows, sur le Bureau et dans le menu Démarrer
- Aucune fenêtre console au quotidien, aucun Python à installer
- **Mises à jour simples** : lancez le nouvel installeur par-dessus l'ancien, vos boutons personnalisés sont conservés

## 🚀 Première utilisation — à faire sur le PC d'abord !

1. Installez StarDeck, puis lancez-le depuis **l'icône du Bureau** (ou « StarDeck — Première utilisation » dans le menu Démarrer) : la page s'ouvre directement, sans fenêtre console
2. Personnalisez vos raccourcis sur le PC avec ✏️ Modifier
3. Ouvrez **⚙️ Paramètres → 📱 QR code** et scannez-le avec votre tablette (même Wi-Fi que le PC)
4. La tablette se synchronise : même grille, mêmes raccourcis des deux côtés. Sur iPad, ajoutez-la à l'écran d'accueil pour le plein écran
5. Au quotidien, double-cliquez l'icône StarDeck du Bureau : elle ouvre directement la page pour modifier vos raccourcis

> Sans cette première étape sur le PC, la tablette ne peut pas se connecter : c'est le PC qui héberge StarDeck et vos raccourcis.

## ⚠️ Windows peut bloquer l'application à l'installation, c'est normal

StarDeck est une application communautaire gratuite, son installeur n'est pas signé numériquement (un certificat de signature coûte plusieurs centaines d'euros par an). Windows ne le connaît donc pas encore et se méfie, comme pour tout nouveau programme indépendant :

- **SmartScreen** peut afficher « Windows a protégé votre PC » : cliquez sur **Informations complémentaires → Exécuter quand même** pour lancer l'installation
- Votre **antivirus** peut aussi le signaler ou le mettre en quarantaine à tort : autorisez StarDeck dans votre antivirus si ça arrive
- Pendant l'installation, Windows demandera une **autorisation administrateur** : c'est pour ajouter l'autorisation pare-feu en réseau privé, indispensable pour que la tablette puisse se connecter au PC. Acceptez-la, sinon le QR code ne fonctionnera pas

Ce n'est pas un virus : StarDeck ne fait que servir la page de boutons sur votre réseau local et envoyer les raccourcis clavier que vous touchez sur la tablette. Les empreintes SHA-256 des fichiers sont fournies dans chaque release pour vérifier que vous avez bien les fichiers d'origine.

## 🛠️ Dépannage

- **La tablette ne se connecte pas** : même Wi-Fi que le PC ? StarDeck lancé sur le PC ? Si l'adresse du PC a changé, rescanez le QR code et refaites l'ajout à l'écran d'accueil
- **Les raccourcis marchent hors jeu mais pas dans Star Citizen** : cliquez dans la fenêtre du jeu pour lui donner le focus ; si le jeu est lancé en administrateur, lancez aussi StarDeck en administrateur ; vérifiez dans ⚙️ Paramètres que le 🎮 Mode est sur **Mode : Jeu** (actif par défaut)
- **Pare-feu Windows** : au premier lancement, cliquez « Autoriser l'accès » (réseaux privés), sinon la tablette ne pourra pas se connecter

## 📄 Licence

StarDeck est une application communautaire gratuite, réalisée pour la communauté Star Citizen **Les Pouratres**. Tous droits réservés. Le pack d'icônes Star Citizen est fourni par la communauté.

Bon vol, citoyens ! o7

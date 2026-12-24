# Voile Écarlate — liens de téléchargement (PC Windows)

Action-RPG 3D en trois mondes. Édition **2.6.0** du 24 décembre 2026 (paquet 2.5.0).

Cette page ne contient pas les fichiers du jeu : elle donne les liens pour les télécharger.

## Télécharger la version 2.6.0

Les fichiers sont hébergés sur qu.ax, en dehors de Freebuff, avec l'option « Permanent » de qu.ax : aucune date d'expiration n'est fixée. qu.ax ne garantit toutefois pas une conservation éternelle (les fichiers très longtemps non consultés peuvent être retirés). Après le téléchargement, gardez le zip sur votre PC.

| Fichier | Taille | Lien |
|---|---|---|
| Version portable (zip) : décompressez, puis lancez « Voile Écarlate.exe » | 261 381 069 octets (249,3 Mio) | https://qu.ax/ssB58 |
| Installateur Windows (zip contenant `VoileEcarlate-Setup-2.5.0.exe`) | 204 715 178 octets (195,2 Mio) | https://qu.ax/tSzDZ |

Cliquez sur le lien, puis sur le bouton « Download » de la page qu.ax.

## Nouveautés 2.6.0 — repérage et voyage rapide, monde ouvert, cinématique du sceau, cohérence des clans

- **Repérage et voyage rapide** : une **boussole** en bas de l'écran indique l'objectif (losange doré), la cible de la quête active (losange cyan) et les boss secondaires non vaincus à 3 200 m ou moins (losange violet portant leur niveau), avec la distance et une flèche sur le bord quand la cible est hors champ. La **carte du Voile** (touche **M**, bouton du HUD ou de la pause) montre les trois royaumes, les 18 villages (visité, non visité, corrompu), les 9 boss secondaires (niveau et nom), l'objectif, la position du héros et un zoom « Cœur du royaume » (Cathédrale, Temple, trois autels). Depuis la carte, le **voyage rapide** mène aux trois autels et aux villages déjà visités (un village est découvert à 12 m de son emprise) ; il est bloqué pendant un combat de gardien. Détails : `docs/NAVIGATION_2.6.md`. Captures : `captures/nav_boussole_2.6.png`, `captures/nav_carte_2.6.png`.
- **Monde ouvert** : les portes de brume, l'écran de chargement, les arènes séparées de `x = ±520` et le verrou invisible de la Cathédrale sont supprimés. On marche sans interruption d'un royaume à l'autre ; les falaises qui fermaient la vallée humaine ont disparu. La Cathédrale du Voile se visite librement : le Séraphin Rongé y dort tant que les sceaux de l'Abîme et du Ciel ne sont pas brisés.
- **Hérauts en plein monde** : le Seigneur des Cendres Éteintes vous attend à la forteresse de l'ouest (x = −146), l'Archange du Voile Écarlate au sanctuaire de l'est (x = 146). On les éveille en s'approchant à moins de 24 m ; si on s'éloigne de plus de 42 m, le gardien regagne son sanctuaire, se soigne et se rendort. Après la chute du Séraphin, le Cœur du Chaos s'éveille dans la Cathédrale dès qu'on s'en est éloigné de 32 m puis qu'on y revient. En phase 2, le ciel rougit et les braises s'embrasent au sanctuaire du gardien.
- **Carte moins vide** : 120 lieux remarquables (40 par royaume : fermes, camps, tours…) et 100 ensembles de bord de route (2 160 instances, 490 colliders), soit **18 058 colliders** au total (17 014 de décor sauvage, 490 des lieux sauvages, 120 des villages, 354 du noyau, 80 des grands espaces). Le décor évite les chaussées (marge de 9 m), les villages et les sanctuaires.
- **Créatures errantes** : autour du héros, jusqu'à 8 hostiles dans le royaume déchu et 4 en Terre du Rituel ; aucun dans le royaume choisi ni avant le choix.
- **Cohérence du choix du clan** : le clan choisi reste sain, accueillant et allié. Le sceau du Chaos se rompt et frappe le seul clan adverse : si vous choisissez les Anges, seuls les Démons sont corrompus (villages violacés, habitants remplacés par des Éteints, 8 hostiles du Chaos) ; si vous choisissez les Démons, seuls les Anges succombent.
- **Cinématique de la rupture du sceau** (10,4 s, 2,4 s en mouvement réduit) : le parchemin se referme, le sceau se rompt au-dessus de la forteresse du clan adverse (frappe à 3,3 s), le héros renaît sous sa nouvelle voie à 7,0 s. Capture : `captures/27-cinematique-sceau-frappe.png`.
- **Vérifications** : `scripts/check-250.mjs` : 10 876 contrôles réussis, 0 échec, dont 127 pour « navigation 2.6.0 (boussole, carte, voyage rapide) », 52 pour « monde ouvert, cinematique du sceau et coherence (2.6.0) » et 20 pour la course sans endurance et le vol des Anges.

## Nouveautés 2.5.0 (conservées)

- **Villages et habitants** : 18 villages (6 par royaume : 102 maisons, 18 puits, 54 lanternes) le long de la grand-route et des avenues, avec 90 habitants animés (un ancien et 4 villageois par village). Parlez avec **F** : l'ancien confie une quête secondaire (marqueur « ! »), puis « ? » quand elle est prête à rendre.
- **Corruption** : quand un royaume tombe sous le Chaos au Temple du Choix, ses villages sont corrompus (maisons violacées, éclats du Chaos) et ses 30 habitants remplacés par 24 Éteints hostiles (4 par village) ; ses 5 quêtes ne sont plus proposées et ses quêtes actives sont abandonnées (10 quêtes réalisables par partie : 5 humaines + 5 du royaume choisi).
- **Boss secondaires** : 9 boss (niveaux 4 à 9, 3 par royaume) aux carrefours des grands espaces, chacun avec son arme propre en main qui tombe à terre à leur mort ; leurs dégâts valent 0,95 × (coupe) ou 1,2 × (charge) ceux de leur arme. Les 4 gardiens portent aussi leur arme (niveaux 10 à 15).
- **14 armes** : dégâts = niveau × cadence (de 2 à 39), 10 formes de modèles ; la voie du héros (démon ou ange) teinte la lame.
- **Inventaire** : touche **I** (ou bouton « Inventaire & armes » de la pause) pour voir les armes possédées et en équiper une ; les dégâts de l'arme s'ajoutent à la puissance d'attaque.
- **15 quêtes secondaires** : 9 éliminations (les 9 boss secondaires), 3 collectes (4 braises froides, 3 cornes d'obsidienne, 3 plumes célestes à rapporter) et 3 messages ; récompenses de 220 à 800 âmes, suivi sous l'objectif.
- **Sauvegarde v3** : armes possédées et équipée, quêtes, boss secondaires vaincus, inventaire de matériaux du butin et statistiques du héros ; les sauvegardes 2.4.0 et antérieures restent lisibles.
- **Course et vol des Anges** : sprinter ne consomme plus d'endurance. Avec la voie des Anges, courir fait décoller le héros à environ 0,5 m du sol et ses ailes se déploient et battent selon son allure ; il se pose dès qu'il marche, s'arrête ou agit.

## Installation

1. Décompressez le zip téléchargé.
2. Windows peut afficher « Windows a protégé votre ordinateur », car l'exécutable n'est pas signé : cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».
3. Lancez le jeu. La sauvegarde et les réglages sont enregistrés dans `%APPDATA%\Voile Écarlate`.

## Empreintes SHA-256

```
992280375ec893502a1f417764207455fb0ed751a0df8da4e996f6976393fffb  VoileEcarlate-2.5.0-win-x64.zip
a5adeb3c5c36139114671855373692e8a053479e781cb8ed99783311f9c4ecef  VoileEcarlate-2.5.0-installeur.zip
dec462824ec0922e85ff4e04115fcedfd73a6aa7378381ff7749bbe6b8879405  VoileEcarlate-Setup-2.5.0.exe (contenu de l'installeur zip)
```

Le jeu ne demande ni navigateur ni connexion Internet.

Limites connues : le paquet n'a pas été lancé sur un vrai Windows lors de la préparation ; le rendu tactile mobile n'a pas été essayé sur un appareil réel ; les bords extérieurs des mondes démon et ange sont des bornes invisibles ; les gardiens dans la Cathédrale peuvent rester collés au mur nord de la nef.

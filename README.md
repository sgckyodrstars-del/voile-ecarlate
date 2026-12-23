# Voile Écarlate — liens de téléchargement (PC Windows)

Action-RPG 3D en trois mondes. Édition **2.6.0** du 23 décembre 2026 (paquet 2.5.0).

Cette page ne contient pas les fichiers du jeu : elle donne les liens pour les télécharger.

## Télécharger la version 2.6.0

Les fichiers sont hébergés sur qu.ax, en dehors de Freebuff, avec l'option « Permanent » de qu.ax : aucune date d'expiration n'est fixée. qu.ax ne garantit toutefois pas une conservation éternelle (les fichiers très longtemps non consultés peuvent être retirés). Après le téléchargement, gardez le zip sur votre PC.

| Fichier | Taille | Lien |
|---|---|---|
| Version portable (zip) : décompressez, puis lancez « Voile Écarlate.exe » | 261 362 893 octets (249,3 Mio) | https://qu.ax/VVaUj |
| Installateur Windows (zip contenant `VoileEcarlate-Setup-2.5.0.exe`) | 204 678 796 octets (195,2 Mio) | https://qu.ax/UWLZV |

Cliquez sur le lien, puis sur le bouton « Download » de la page qu.ax.

## Nouveautés 2.6.0 — monde ouvert, cinématique du sceau, cohérence des clans

- **Monde ouvert** : les portes de brume, l'écran de chargement, les arènes séparées de `x = ±520` et le verrou invisible de la Cathédrale sont supprimés. On marche sans interruption d'un royaume à l'autre ; les falaises qui fermaient la vallée humaine ont disparu. La Cathédrale du Voile se visite librement : le Séraphin Rongé y dort tant que les sceaux de l'Abîme et du Ciel ne sont pas brisés.
- **Hérauts en plein monde** : le Seigneur des Cendres Éteintes vous attend à la forteresse de l'ouest (x = −146), l'Archange du Voile Écarlate au sanctuaire de l'est (x = 146). On les éveille en s'approchant à moins de 24 m ; si on s'éloigne de plus de 42 m, le gardien regagne son sanctuaire, se soigne et se rendort. Après la chute du Séraphin, le Cœur du Chaos s'éveille dans la Cathédrale dès qu'on s'en est éloigné de 32 m puis qu'on y revient. En phase 2, le ciel rougit et les braises s'embrasent au sanctuaire du gardien.
- **Carte moins vide** : 120 lieux remarquables (40 par royaume : fermes, camps, tours…) et 100 ensembles de bord de route (2 160 instances, 490 colliders), soit **18 058 colliders** au total (17 014 de décor sauvage, 490 des lieux sauvages, 120 des villages, 354 du noyau, 80 des grands espaces). Le décor évite les chaussées (marge de 9 m), les villages et les sanctuaires.
- **Créatures errantes** : autour du héros, jusqu'à 8 hostiles dans le royaume déchu et 4 en Terre du Rituel ; aucun dans le royaume choisi ni avant le choix.
- **Cohérence du choix du clan** : le clan choisi reste sain, accueillant et allié. Le sceau du Chaos se rompt et frappe le seul clan adverse : si vous choisissez les Anges, seuls les Démons sont corrompus (villages violacés, habitants remplacés par des Éteints, 8 hostiles du Chaos) ; si vous choisissez les Démons, seuls les Anges succombent.
- **Cinématique de la rupture du sceau** (10,4 s, 2,4 s en mouvement réduit) : le parchemin se referme, le sceau se rompt au-dessus de la forteresse du clan adverse (frappe à 3,3 s), le héros renaît sous sa nouvelle voie à 7,0 s. Capture : `captures/27-cinematique-sceau-frappe.png`.
- **Vérifications** : `scripts/check-250.mjs` : 10 749 contrôles réussis, 0 échec, dont une section « monde ouvert, cinematique du sceau et coherence (2.6.0) » de 52 contrôles.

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
f3337f82f0faa8f7c7f2fdece369e3b36d7fd71f1df34e2e1bf45939892a28e0  VoileEcarlate-2.5.0-win-x64.zip
a248879dbaf862589b2b860ae59b5e8e31764f94ee60dd4f075f024e9cdf3633  VoileEcarlate-2.5.0-installeur.zip
690bf402738ca1030d3b67094d96091696410802592a11c96eae8c4c487bc14d  VoileEcarlate-Setup-2.5.0.exe (contenu de l'installeur zip)
```

Le jeu ne demande ni navigateur ni connexion Internet.

Limites connues : le paquet n'a pas été lancé sur un vrai Windows lors de la préparation ; les bords extérieurs des mondes démon et ange sont des bornes invisibles ; les gardiens dans la Cathédrale peuvent rester collés au mur nord de la nef.

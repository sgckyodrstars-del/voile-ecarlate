# Voile Écarlate — liens de téléchargement (PC Windows)

Action-RPG 3D en trois mondes. Version **2.5.0** du 23 décembre 2026.

Cette page ne contient pas les fichiers du jeu : elle donne les liens pour les télécharger.

## Télécharger la version 2.5.0

Les fichiers sont hébergés sur qu.ax, en dehors de Freebuff, avec l'option « Permanent » de qu.ax : aucune date d'expiration n'est fixée. qu.ax ne garantit toutefois pas une conservation éternelle (les fichiers très longtemps non consultés peuvent être retirés). Après le téléchargement, gardez le zip sur votre PC.

| Fichier | Taille | Lien |
|---|---|---|
| Version portable (zip) : décompressez, puis lancez « Voile Écarlate.exe » | 261 354 019 octets (249,3 Mio) | https://qu.ax/n4e3R |
| Installateur Windows (zip contenant `VoileEcarlate-Setup-2.5.0.exe`) | 204 676 074 octets (195,2 Mio) | https://qu.ax/YbXUn |

Cliquez sur le lien, puis sur le bouton « Download » de la page qu.ax.

## Nouveautés 2.5.0

- **Villages et habitants** : 18 villages (6 par royaume : 102 maisons, 18 puits, 54 lanternes) le long de la grand-route et des avenues, avec 90 habitants animés (un ancien et 4 villageois par village). Parlez avec **F** : l'ancien confie une quête secondaire (marqueur « ! »), puis « ? » quand elle est prête à rendre.
- **Corruption** : quand un royaume tombe sous le Chaos au Temple du Choix, ses villages sont corrompus (maisons violacées, éclats du Chaos) et ses 30 habitants remplacés par 24 Éteints hostiles (4 par village) ; ses 5 quêtes ne sont plus proposées et ses quêtes actives sont abandonnées (10 quêtes réalisables par partie : 5 humaines + 5 du royaume choisi).
- **Boss secondaires** : 9 boss (niveaux 4 à 9, 3 par royaume) aux carrefours des grands espaces, chacun avec son arme propre en main qui tombe à terre à leur mort ; leurs dégâts valent 0,95 × (coupe) ou 1,2 × (charge) ceux de leur arme. Les 4 gardiens portent aussi leur arme (niveaux 10 à 15).
- **14 armes** : dégâts = niveau × cadence (de 2 à 39), 10 formes de modèles ; la voie du héros (démon ou ange) teinte la lame.
- **Inventaire** : touche **I** (ou bouton « Inventaire & armes » de la pause) pour voir les armes possédées et en équiper une ; les dégâts de l'arme s'ajoutent à la puissance d'attaque.
- **15 quêtes secondaires** : 9 éliminations (les 9 boss secondaires), 3 collectes (4 braises froides, 3 cornes d'obsidienne, 3 plumes célestes à rapporter) et 3 messages ; récompenses de 220 à 800 âmes, suivi sous l'objectif.
- **Sauvegarde v3** : armes possédées et équipée, quêtes, boss secondaires vaincus, inventaire de matériaux du butin et statistiques du héros ; les sauvegardes 2.4.0 et antérieures restent lisibles.
- **Carte moins vide** : 17 018 colliders de décor sauvage + 120 colliders de villages = 17 668 colliders solides ; mares de lave et décor sauvage évitent les villages et les arènes des boss secondaires.

## Installation

1. Décompressez le zip téléchargé.
2. Windows peut afficher « Windows a protégé votre ordinateur », car l'exécutable n'est pas signé : cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».
3. Lancez le jeu. La sauvegarde et les réglages sont enregistrés dans `%APPDATA%\Voile Écarlate`.

## Empreintes SHA-256

```
1a7a2a5355aa48f8ab6c60ac526d66a98de332c600bfa9973701c9bd13a6e33a  VoileEcarlate-2.5.0-win-x64.zip
b13a3b8b2363cf75d2c17588ecd1a445c614369b7379134a35920b75ab61a3fe  VoileEcarlate-2.5.0-installeur.zip
93b5fb4ae79b64ada679a0959c6380967c22711a92ab2082c9c428aa1867fa97  VoileEcarlate-Setup-2.5.0.exe (contenu de l'installeur zip)
```

Le jeu ne demande ni navigateur ni connexion Internet.

Limites connues : le paquet n'a pas été lancé sur un vrai Windows lors de la préparation ; l'aspect visuel de la 2.5.0 (villages, habitants, armes en main, HUD mobile, toast) n'a pas pu être contrôlé par capture d'écran (outil de capture expiré) ; les bords extérieurs des mondes démon et ange sont des bornes invisibles ; la corruption remplace les habitants du royaume déchu par des Éteints.

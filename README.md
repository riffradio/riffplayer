# Riff Player for Windows

Le Riff Player est un client Icecast/Shoutcast conçu pour les besoins de la webradio Riff. Il récupère les données de flux Icecast et des métadonnées fournies par l'API d'Azuracast.

![Fenêtre principale du Riff Player v1.9x](.github/assets/riffplayer19.png)

## Principales fonctionnalités

- Lecture des flux radio, avec choix de la qualité, et prise en charge des métadonnées ICY.
- Affichage de multiples données tels que le type de programme en cours de diffusion, le nombre d'auditeurs, etc. depuis l'API Azuracast.
- Accès rapide au chat de la radio et aux principales pages web
- Affichage de la durée du morceau en cours et barre de progression (activable/désactivable et personnalisable par l'utilisateur)
- Fonction de lecture automatique lorsqu'une émission directe ou une playlist spéciale démarre (configurable par l'utilisateur)
- Fonction « réveil matin » (lecture automatique à une heure déterminée par l'utilisateur)
- Multiples easter eggs et surprises
- Empreinte mémoire et CPU légère et très large compatibilité avec toutes les versions de Windows (Vista à 11)
- Interface simple et légère - bien qu'un peu old school

Plus généralement, le Riff Player est une façon confortable, pratique, complète et légère d'écouter Riff dans d'excellentes conditions depuis un PC Windows.

## Configuration requise

- Windows Vista SP1/7/8/9/10/11 ou Wine
- N'importe quel CPU même single core de ces 25 dernières années.
- N'importe quelle quantité de RAM (comptez environ 20Mo pour le Riff Player)
- Une connexion internet minimale (128kbps minimum, 1Mbps recommandé)
- Un écran et de quoi écouter du son

Le Riff Player est *vraiment* léger.

## Installation

Lancez le programme d'installation, suivez les instructions à l'écran. Une fois installé, lancez-le depuis le Menu Démarrer ou le Bureau Windows, comme n'importe quel logiciel.

## Message à l'attention des développeurs

Le logiciel a été initialement développé sous Multimedia Fusion 2.0, dont il porte encore certains stigmates, puis poursuivi sous Fusion 2.5 Dev. Il est basé sur la bibliothèque BASS d'un4seen Developments.

Une publication de la source du player lui-même, expurgée de ses dépendances propriétaires, est prévue à moyen terme sous Mozilla Public License. Nous nous excusons d'avance pour cette horreur de spaghetti-nocode bricolée de façon précaire au fil des années.

## Informations de sécurité informatique

Le Riff Player peut être détecté comme malveillant par certains antivirus. Il s'agit de faux positifs liés à la manière dont l'exécutable est empaqueté par Fusion 2.5. De plus, l'Association Riff n'a malheureusement pas les moyens de signer ses logiciels. 

Le Riff Player n'effectue aucune action nuisible, n'espionne pas, ne collecte aucune donnée, et ne se connecte que pour recevoir le flux audio et les données de l'API.

## Licence

Pour le moment, le Riff Player est la propriété de [GauthierC-io](https://github.com/gauthierc-io) et de l'Association Riff, tous droits réservés.

La bibliothèque Bass est la propriété d'[un4seen Developments](https://www.un4seen.com/), tous droits réservés.

Le logo Riff et le logo Riff Player sont la propriété de l'Association Riff, tous droits réservés.
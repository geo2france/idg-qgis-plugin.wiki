## La raison d'être du plugin

Le but du plugin est-il de faciliter la découvrabilité des données ? C’est plutôt le rôle du Datahub.

## Bref historique

Pour garder en tête les raisons qui ont fait qu'on en est arrivé là. Le fait, notamment qu'on a choisi d'éviter que chaque plateforme fasse un fork du projet initial.

## Les modalités du pilotage du projet

* Sur quoi portent les décisions à prendre ?
  * Acceptation d’une nouvelle plateforme
  * Règles de nommage ?
  * Structuration de l’arborescence des couches, des plateformes ?
  * Développement d’une nouvelle fonctionnalité
  * Besoin d’avancer sur la « ligne éditoriale »
  * Besoin d’un guide des bonnes pratiques
  * Besoin en rapport avec mviewer ?
  * Restreindre ou pas les accès aux couches (avec authentification) ? (pb pour la géoplateforme, par ex. pour des couches de données confidentielles sur des espèces protégées)

* Qui pilote ? Quels sont les rôles de chacun ? <br>
C’est-à-dire qui arbitre au final sur les décisions ? quelle légitimité leur est reconnue par l’ensemble des parties prenantes (expertise tech, initiative du projet, etc.) ?
  * Qui est copilote ? (Définir en quoi consistent les attributions de chaque rôle)
  * Qui est associé à la concertation en amont des décisions ?
  * Qui assure le secrétariat / reporting du pilotage ?
  * Comment sont-ils désignés/cooptés ? comment sont-ils renouvelés ? 
  * Quelle place dans la gouvernance pour les utilisateurs du Plugin ? ils seraient représentés par un des membres du groupe de travail ? ou ils seraient parfois sollicités via des enquêtes/formulaires en ligne ?

* Comment sont prises les décisions ?
  * Consensus, majorité, ou arbitrage du (des) pilote(s) après concertation ?
  * Comment sont informées/sollicitées les parties prenantes en amont ? combien de temps au minimum avant les réunions décisionnelles ?
  * Pour certains sujets une phase de test peut être nécessaire avant de décider
  * Comment sont restituées les décisions prises auprès des parties prenantes ?
  * Où sont affichées ces règles de pilotage ? Dans une « Charte du plugin » ?

* Une gouvernance formalisée ne serait mobilisée que pour les sujets qui ne sont pas consensuels, lorsque des divergences apparaissent dans les discussions habituelles, informelles.

* Quels outils/supports sont utilisés pour gérer ce pilotage ?

* Qui administre ces outils ?
  * Mails, github, jitsi, etc ?
  * Canal « Matrix » ?

## Comment contribuer au code

## Règles d'acceptation d'une nouvelle plateforme référencée

* Une des raisons d'être du plugin est d'éviter de "bassiner" nos utilisateurs avec des thermes techniques (WMS, vecteurs, raster, etc.), aussi les plateformes présentes dans le plugin devraient présenter une arborescence thématique et non technique. 
* Les couches proposées doivent être relativement génériques (zonages, photo, etc.) et pas trop spécifiques (ex : Ensoleillement sur le village de Machin-Chose le 8 avril 2024). Les emprises temporelles et spatiales ne devraient pas être trop restreintes. Dans la pratique, fixer le curseur sera probablement un exercice délicat. 
* Peut-être qu'une plateforme qui souhaite proposer des couches très (trop) spécialisées peut avoir plusieurs fichiers projets ? 
* Rester vigilant à ce que les plateformes intégrées dans le plugin ne soient pas que des miroirs des catalogues de données. Les couches présentées dans le plugin devraient être le fruit d'une sélection pertinente. 

* S'assurer que le fichier projet distant soit disponible sur un serveur stable et performant
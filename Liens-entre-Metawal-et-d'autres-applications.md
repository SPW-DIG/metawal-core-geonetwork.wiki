Cette page recense et décrit les liens connus entre Metawal et d'autres applications.

# Ecosystème InfraSIG
## Géoportail de la Wallonie
### Catalogue
Le Géoportail réplique une partie du contenu de Metawal
* En prod : Moissonnage du point d'accès GeoportailWal en CSW 1x/24h + à la demande pour alimenter le catalogue du Géoportail (à vérifier si c'est pas déjà via API)

* En valid et en test : Moissonnage du point d'accès GéoportailWal via API 1x/24h + à la demande pour alimenter le catalogue du Géoportail

Référence pour le mapping : [Mapping Géoportail Metawal](https://walloniegov.sharepoint.com/:x:/r/sites/Metawal-Goportail/Documents%20partages/General/Mapping%20Geoportail%20Metawal.xlsx?d=w3b60e03a087848228df6e5ef6e5892d2&csf=1&web=1&e=6g5172)

![image](https://github.com/user-attachments/assets/e92552cf-1454-4989-92be-0d7107c0c5bb)


### Nombre de vue des fiches
* Depuis le catalogue, le GP augmente le compteur de vues de fiches via la méthode xx

### Page Mapstore
Le Géoportail consomme en direct Metawal
* En prod : Utilisation des webcomposants v4 pour la page Mapstore
* Valid, test : ?

### Page HVD
Le Géoportail consomme en direct Metawal
Utilisation prévue des webcomposants v5 pour la page Mapstore


### Page webservices
Suite à la disparition des fiches de services dans le catalogue du GP, une page basée sur les webcomposant est créée (en cours)

## Intranet SPW


## Portail DGARNE

pour le moment en temp
Webcomposant configuré sur metawal.test - https://metawal.test.wallonie.be/geonetwork/srv/api/pages/fre/PortailEnvi/content et intégré sur le portail environnement : https://environnement-temp.wallonie.be/home/gestion-environnementale/donnees-environnementales/cartographie.html

Intégration aussi d'un catalogue des applications - https://environnement-temp.wallonie.be/home/gestion-environnementale/donnees-environnementales/inventaire-des-applications.html

Des demandes ont été faites pour exploiter l'API GN mais statut incertain pour le moment.

## Data extractor
Connexion via API pour récupérer notamment les CAU.
Actuellement, la connexion API n'est pas dispo depuis le FME server, donc un workaround est mis en place via CSW

Connexion au point d'accès [opendata](https://metawal.wallonie.be/geonetwork/opendata) pour définir si une donnée est en téléchargement libre

## Data Loader


## QC/QL


## FME Store

## Catalogue de WOM
En développement : le module mini-catalogue va interroger directement MW et ne plus passer par le GP.
Pour le moment un connecteur CSW a été développé - Un connecteur API GN est en cours de développement

## Import fiches métadonnées ESRI
FBE importe des métadonnées XML 19139 dans ESRI

## CS Geo - Mappping des services et de leur id
Le CS Geo fait tourner quotidiennement une routine pour vérifier que chaque service ESRI REST dispose bien de sa fiche de métadonnée


***

# Hors écosystème InfraSIG 
## Portail INSPIRE
https://inspire-geoportal.ec.europa.eu/srv/eng/catalog.search#/results?country=be&view=thematicOverview&theme=none&iacs=none&legislation=none&envdomain=none&basedomain=0

Moissonne le point d'accès https://metawal.wallonie.be/geonetwork/inspire

## Portail Open Data belge + portail européen de données
https://data.gov.be/fr/datasets?f%5B0%5D=organisation%3A143
https://data.europa.eu/data/combined?locale=fr&dataScope=countryData&country=be&page=1&is_hvd=true&query=r%C3%A9gion+wallonne

Moissonne le point d'accès https://metawal.wallonie.be/geonetwork/hvd

## CKAN du Belgian climate center
https://www.climatecentre.be/
Récupère les fiches sur Metawal général

## Portail open data wallon
Essais avec ODWB mais peu de métadonnées sont récupérées.

## Transportdata.be
Travaux en cours - MobilityDCAT à développer côté MW.




***

# Moissonnages effectués par Metawal
## IGN


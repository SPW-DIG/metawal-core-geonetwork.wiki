Bienvenue sur le wiki de Metawal.
Vous retrouvez ici les différentes rubriques liées au projet.

# Metawal et le Géoportail (màj septembre 2021)
## Situation actuelle (septembre 2019)
### Catalogue du GP : Moissonnage et mapping ISO 19139
Le géoportail requête toutes les 24h ou à la demande le catalogue Metawal via le point d’accès CSW public. Il parse ensuite les informations contenues dans les fiches de métadonnées et les stocke dans une base interne. Le parsing se fait sur base d’un mapping qui a été défini en 2013 pour des fiches en ISO 19139.
* Catalogues du géoportail : http://geoportail.wallonie.be/catalogue-donnees-et-services
* Point d'accès CSW public : http://metawal.wallonie.be/geonetwork/srv/fre/csw?SERVICE=CSW&VERSION=2.0.2&REQUEST=GetCapabilities
* Mapping ISO 19139 - GP tel que défini en 2015 : https://walloniegov.sharepoint.com/:x:/s/Metawal-Goportail/EYHmkcr8FD9FvA5uDwQgM3UBXsTsUxoEfcheAypBT3bYhg?e=SdrwAV
* Test du mapping lors du passage de MW en version 4 (effectué en 2019) : https://docs.google.com/document/d/1abY2vrIaMfMTKXiT-H4VSiD4n0LMZeTrNv4qfwFvxTI/edit?usp=sharing
* Mapping ISO 19139 - GP version implémentée (juillet 2021) : https://walloniegov.sharepoint.com/:x:/s/Metawal-Goportail/EU2bwjDH1oNHve6GT-bb5QwB8iMGZ_Jmyl6547omHfWQyA?e=Y26paN
* Test et modifications du mapping (septembre 2021) : **TODO**

### Mini-Catalogue WalOnMap
Ce mini catalogue est géré par l'équipe Jahia, conjointement au catalogue classique du GP.
**TODO** : Quelles règles/conditions pour l'affichage des données ?


## Evolution envisagée

### Mapping sur base d'Elastic Search
L’index Elastic Search (ES) de Metawal mis en place depuis la version 4 contient toute l’information pour la recherche et l’affichage des fiches. Cet index est créé et mis à jour par parsing des informations contenues dans les fiches de métadonnées et est géré par le composant ES.
La proposition est de répliquer l'index ES vers le géoportail en remplacement du mapping actuel.

Le processus envisagé effectuera une copie partielle de l’index vers le géoportail. La copie ne concernera que les fiches publiques. Cette copie sera programmée sur base régulière (1x/24h) et pourra également être déclenchée à la demande.

L’avantage du système est que le mapping entre les fiches XML et l’index est géré directement côté Metawal en ISO 19115-3. Chaque modification des règles d’encodage peut être rapidement répercutée dans l’index. La synchronisation sera aussi déclenchée depuis Metawal, lieu où s'effectuent les changements dans les fiches.

### Statistiques
L'index ES sous-tend l'affichage des tableaux de bord dans Kibana. 
La réplication de l’index dans le géoportail permet aussi de contourner le problème de sécurité qui empêche la visualisation des tableaux de bord en mode public.

### Transfert des informations de consultation GP --> MW


### Composants GNUI




# Metawal et INSPIRE


# Workflow dans Metawal

## Validation des fiches sur le GP valid
Attention, le passage au mode de communication ES rend caduc le processus actuel de prévisualisation des fiches.


# Metawal et les besoins internes SPW


# Metawal et open data

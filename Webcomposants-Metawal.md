# Webcomposants v4

Documentation : https://spw-dig.github.io/icho/

## Configurations créées
### 1. Mapstore Géoportail
https://geoportail.wallonie.be/mapstore

Ce composant affiche les applications dans le géoportail sous forme de 'cards'

```html
<link href=https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css rel="stylesheet" />
<link href=https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css rel="stylesheet" />

<div style="margin: 2.5em">

<catalogue-results-card 
catalogueurl=https://metawal.wallonie.be/geonetwork/mapstore 
fields='{
     "imageIndex": "overview", "imageJsonPath":"$[0].url",
     "titleIndex": "resourceTitleObject", "titleJsonPath":"$.default", "titleSize":"h4",
     "subTitleIndex": "ownerOrgForResource", "subTitleJsonPath":"",
     "textIndex": "resourceHookAbstractObject", "textJsonPath":"$.default",
     "linkIndex": "mw-gp-thematicMap", "linkJsonPath":"$[0].urlObject.default", "linkIcon":"map", "linkButtonColor":"#0676C5", "linkHook":"Découvrir",
     "additionalInfoIndex":"cl_accessConstraints", "additionalInfoJsonPath":"$[0].key"
     }
     '

filter="+(resourceType:application) -(th_infraSIG.default:Reporting_INSPIRE) -(cl_status.key:obsolete)" 
fulltextfilter="resourceHookAbstractObject.langfre, resourceTitleObject.langfre"
search_placeholder="Recherche libre"
filterfield_2="th_Themes_geoportail_wallon_hierarchy.default"
filterfield_2_placeholder="Thème"
filterfield="ownerOrgForResource"
filterfield_placeholder="Propriétaire" 
linkmdt="false"
imageheight="172" 
itemsperrow="3" size="12" marginx="1.2" margintoolsbottom="1.5" marginbottom="2" 
sorttype="asc" sortby="resourceTitleObject.default.keyword"
sortbylist='{"sortIndexRef":"resourceTitleObject.default.keyword", "sortName":"Titre"} | {"sortIndexRef":"popularity", "sortName":"Popularité"}'
> 
</catalogue-results-card>
</div>

<script src=https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js  type="module"></script>
<script src=https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js type="module"></script>
<script src=https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js type="module"></script>
```
<br>   


### 2. Tableau des données intranet
https://intranet.spw.wallonie.be/accueil-geomatique/donnees-accessibles/intranet-data-table-1.html

Présente les données accessibles en interne SPW sous forme compacte, avec des informations d'exploitation utiles.

```html
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css" rel="stylesheet" />
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css" rel="stylesheet" />
<div style="margin: 2.5em">
<p>&nbsp;</p>
<catalogue-results-table catalogueurl="https://metawal.wallonie.be/geonetwork/intranet" 
fields='
    {"columnName":"Nom de la donnée","columnIndex":"resourceTitleObject","columnJsonPath":"$.langfre","columnWidth":"2"} |
    {"columnName":"Nom de la donnée","columnIndex":"overview","columnJsonPath":"$[0].url","columnWidth":"2"} |
    {"columnName":"Identifiant","columnIndex":"mw-gp-localIdentifier","columnJsonPath":"","columnWidth":"2"} |
    {"columnName":"Type","columnIndex":"resourceType","columnJsonPath":"$[0]","columnIcon":{"series":"copy outline","dataset":"file outline"},"columnLabel":{"series":"blue","dataset":"teal"},"columnFormatter":"withouttext","columnWidth":"1"} |
    {"columnName":"BD","columnIndex":"mw-gp-localIdentifierCodespace","columnJsonPath":"","columnValue":{"BE.SPW.INFRASIG.GINET":"G","BE.SPW.INFRASIG.CARTON":"I","BE.SPW.INFRASIG.ENTREPOT":"E"},"columnLabel":{"BE.SPW.INFRASIG.GINET":"green","BE.SPW.INFRASIG.CARTON":"pink","BE.SPW.INFRASIG.ENTREPOT":"yellow"},"columnWidth":"1"} |
    {"columnName":"Statut","columnIndex":"cl_status","columnJsonPath":"$[0].key","columnPopup":"true","columnIcon":{"onGoing":"sync alternate","completed":"check","obsolete":"ban","planned":"calendar alternate outline","superseded":"ban"}, "columnIconColor":{"onGoing":"violet","completed":"green","obsolete":"red","planned":"orange","superseded":"red"},"columnFormatter":"withouttext","columnWidth":"1"}  |
    {"columnName":"Modèle et légende","columnIndex":"link","columnJsonPath":"$[?(@.function==\"featureCatalogue\")].url","columnIcon":"th","columnWidth":"2"} |
    {"columnName":"Modèle et légende","columnIndex":"link","columnJsonPath":"$[?(@.function==\"legend\")].url","columnIcon":"paint brush","columnWidth":"2"} |
    {"columnName":"Consulter (applications et services)","columnIndex":"mw-gp-thematicMap","columnJsonPath":"$[*].url","columnIcon":"map","columnWidth":"3"} |
    {"columnName":"Consulter (applications et services)","columnIndex":"mw-gp-allWebServices","columnJsonPath":"$[*].url","columnIcon":"world","columnWidth":"3"}|
    {"columnName":"Crédits","columnIndex":"resourceCreditObject","columnJsonPath":"$[0].langfre","columnWidth":"2"}|
    {"columnName":"Note","columnIndex":"supplementalInformationObject","columnJsonPath":"$.langfre","columnWidth":"3"}
	'
	filter="+(resourceType:dataset or resourceType:series)" 
	filterfield="th_Themes_geoportail_wallon_hierarchy.default"
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css" rel="stylesheet" />
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css" rel="stylesheet" />
<div style="margin: 2.5em">
<p>&nbsp;</p>
<catalogue-results-table catalogueurl="https://metawal.wallonie.be/geonetwork/geoportailwal" 
fields='
    {"columnName":"Nom du service","columnIndex":"resourceTitleObject","columnJsonPath":"$.langfre","columnWidth":"3"} |
    {"columnName":"Protocole","columnIndex":"linkProtocol","columnJsonPath":"$[0]","columnWidth":"1"} |
    {"columnName":"Accès et infos","columnIndex":"linkUrl","columnJsonPath":"","columnWidth":"5"} |
    {"columnName":"Données servies","columnIndex":"recordLink","columnJsonPath":"$[*].title","columnWidth":"5"}
	'
	filter="+(resourceType:service)" 
	filterfield="th_Themes_geoportail_wallon_hierarchy.default" 
fulltextfilter="mw_default_query"
	size="20" 
	sortby="linkUrl" 
	sorttype="asc" 
	togglebuttonstyle='{"bg":"rgb(104 169 191)", "bg_active":"rgb(104 169 191)","text_color":"grey","text_color_active":"black"}' 
	togglefilterfield="linkProtocol" 
	toggleismultiselect="true" 
	togglelabel='{"label": "ESRI REST", "value": "ESRI:REST"} | {"label": "OGC WMS", "value": "OGC:WMS"} | {"label": "OGC WMTS", "value": "OGC:WMTS"} | {"label": "Atom feed", "value": "atom:feed"} | {"label": "OGC WFS", "value": "OGC:WFS"} | {"label": "OGC WCS", "value": "OGC:WCS"} |  {"label": "OGC CSW", "value": "OGC:CSW"}'
	> 
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js"  type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js" type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js" type="module"></script>
</catalogue-results-table>
</div>
	size="25" sortby="mw-gp-localIdentifier" 
	sorttype="asc" 
	togglebuttonstyle='{"bg":"rgb(204 0 0)", "bg_active":"rgb(204 0 0)","text_color":"rgb(200 200 200)","text_color_active":"white"}' 
	togglefilterfield="mw-gp-localIdentifierCodespace" 
	toggleismultiselect="true" 
	togglelabel='{"label": "BDREF SIG ARNE", "value": "BE.SPW.INFRASIG.GINET"} | {"label": "BD_INFRASIG", "value": "BE.SPW.INFRASIG.CARTON"} | {"label": "ENTREPOT", "value": "BE.SPW.INFRASIG.ENTREPOT"}'
	> 
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js"  type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js" type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js" type="module"></script>
</catalogue-results-table>
</div>

````
<br>   


### 3. Mapstore intranet
https://intranet.spw.wallonie.be/accueil-geomatique/webgis.html

Liste des applications WebGIS accessibles en interne au SPW, sous forme de 'cards'

```html
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css" rel="stylesheet" />
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css" rel="stylesheet" />

<div style="margin: 2.5em">
<catalogue-results-card 
catalogueurl="https://metawal.wallonie.be/geonetwork/mapstore-intranet" 
fields='{
	"imageIndex": "overview", "imageJsonPath":"$[0].url",
	"titleIndex": "resourceTitleObject", "titleJsonPath":"$.default", "titleSize":"h4",
	"subTitleIndex": "ownerOrgForResource", "subTitleJsonPath":"",
	"textIndex": "purposeObject", "textJsonPath":"$.default",
	"linkIndex": "mw-gp-thematicMap", "linkJsonPath":"$[0].urlObject.default", "linkIcon":"map", "linkButtonColor":"#0676C5", "linkHook":"Découvrir",
	"additionalInfoIndex":"cl_accessConstraints", "additionalInfoJsonPath":"$[0].key"
	}'
filter='+(resourceType:application) -(th_infraSIG.default:Reporting_INSPIRE) -(cl_status.key:obsolete)' 
fulltextfilter="resourceTitleObject.default, resourceHookAbstractObject.default"
search_placeholder="Recherche libre"
filterfield_2="th_Themes_geoportail_wallon_hierarchy.default"
filterfield_2_placeholder="Thème"
filterfield="resourceTypeNameObject.default"
filterfield_placeholder="Type d'application" 
linkmdt="false"
imageheight="172" 
itemsperrow="3" size="12" marginx="1.2" margintoolsbottom="1.5" marginbottom="2" 
sorttype="desc" sortby="popularity"
sortbylist='{"sortIndexRef":"resourceTitleObject.default.keyword", "sortName":"Titre"} | {"sortIndexRef":"popularity", "sortName":"Popularité"}'
> 
</catalogue-results-card>
</div>

<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js"  type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js" type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js" type="module"></script>
```
<br>   

### 4. Tableau des licences spécifiques
https://metawal.wallonie.be/geonetwork/srv/api/pages/fre/licences/content

Ca tableau reprend les données qui sont disponibles sous licences spécifiques, à destination du helpdesk pour la gestion des demandes d'accès aux données.

```html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    
<title>Tableau des données à licences particulières</title>

<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css" rel="stylesheet" />
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css" rel="stylesheet" />

<div style="margin: 2.5em">

<catalogue-results-table 
catalogueurl="https://metawal.wallonie.be/geonetwork/srv" 
fields='
   {"columnName":"Nom de la donnée","columnIndex":"resourceTitleObject","columnJsonPath":"$.langfre","columnWidth":"2"} |
   {"columnName":"GUID","columnIndex":"_id","columnJsonPath":"","columnWidth":"3"} |
   {"columnName":"CGA","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CGA/.test(@.link))].link","columnWidth":"2"} |
   {"columnName":"CPA","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CPA/.test(@.link))].link","columnWidth":"2"} |
   {"columnName":"CGU","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CGU/.test(@.link))].link","columnWidth":"2"} |
   {"columnName":"CPU","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CPU/.test(@.link))].link","columnWidth":"2"} 
' 

filter="+(resourceType:dataset or resourceType:series) -(th_infraSIG.default:Reporting INSPIRE) -(cl_status.key:obsolete) +(mw-gp-constraintsObject.link:*DataSPW-CPA-TypeD1* or mw-gp-constraintsObject.link:*DataSPW-CPA-TypeB2*.pdf or mw-gp-constraintsObject.link:*DataSPW-CPA-TypeA1*.pdf)" 
filterfield="mw-gp-constraintsObject.link" 
fulltextfilter="mw_default_query"
size="25" 
sortby="mw-gp-localIdentifier" 
sorttype="asc" 
togglefilterfield="mw-gp-constraintsObject.link" 
toggleismultiselect="true" 
togglelabel='{"label": "Licence A1", "value": "https://geoportail.wallonie.be/files/documents/ConditionsSPW/DataSPW-CPA-TypeA1.pdf"} | {"label": "Licence B2", "value": "https://geoportail.wallonie.be/files/documents/ConditionsSPW/DataSPW-CPA-TypeB2.pdf"} |{"label": "Licence D1", "value": "https://geoportail.wallonie.be/files/documents/ConditionsSPW/DataSPW-CPA-TypeD1.pdf"}'
toggleButtonStyle='{"bg":"rgb(204 0 0)", "bg_active":"rgb(204 0 0)","text_color":"rgb(200 200 200)","text_color_active":"white"}'
>
</catalogue-results-table>
</div>

<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js"  type="module"></script><script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js" type="module"></script><script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js" type="module"></script>
```

### 5. Tableau des licences SPW
https://metawal.wallonie.be/geonetwork/srv/api/pages/fre/licenceall/content

Page présentant un tableau des données utilisant au moins une licence spécifique SPW (tout type)

```html
<!DOCTYPE html>
<html lang="fr"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    
<title>Tableau des données utilisant des licences SPW</title>
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css" rel="stylesheet" />
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css" rel="stylesheet" />
<div style="margin: 2.5em">
<catalogue-results-table 
catalogueurl="https://metawal.wallonie.be/geonetwork/srv" 
fields='
    {"columnName":"Nom de la donnée","columnIndex":"resourceTitleObject","columnJsonPath":"$.langfre","columnWidth":"2"} |
    {"columnName":"GUID","columnIndex":"_id","columnJsonPath":"","columnWidth":"2"} |
    {"columnName":"CGA","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CGA/.test(@.link))].link","columnWidth":"2"} |
    {"columnName":"CPA-TypeA1","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CPA-TypeA1/.test(@.link))].link","columnWidth":"1"} |
    {"columnName":"CPA-TypeC4","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CPA-TypeC4/.test(@.link))].link","columnWidth":"1"} |
    {"columnName":"CPA-TypeD1","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CPA-TypeD1/.test(@.link))].link","columnWidth":"1"} |
    {"columnName":"CGU","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CGU/.test(@.link))].link","columnWidth":"2"} |
    {"columnName":"CPU-TypeA","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CPU-TypeA/.test(@.link))].link","columnWidth":"1"} |
    {"columnName":"CPU-TypeB","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CPU-TypeB/.test(@.link))].link","columnWidth":"1"} |
    {"columnName":"CPU-TypeC","columnIndex":"mw-gp-constraintsObject","columnJsonPath":"$[?(/CPU-TypeC/.test(@.link))].link","columnWidth":"1"} 
	' 
filter="+(resourceType:dataset or resourceType:series)" 
filterfield="mw-gp-constraintsObject.link" 
fulltextfilter="mw_default_query"
size="20" 
sortby="mw-gp-localIdentifier" 
sorttype="asc" 
>
</catalogue-results-table>
</div>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js"  type="module"></script><script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js" type="module"></script><script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js" type="module"></script>
```
<br>   


### 6. Demo - Tableau des relations entre les données
https://metawal.wallonie.be/geonetwork/srv/api/pages/fre/demorelated/content

Tableau des relations entre les données (filiation, etc)

```html
<!DOCTYPE html>
<html lang="fr"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
   
<title>Related demo</title>
	
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css" rel="stylesheet" />
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css" rel="stylesheet" />

<div style="margin: 2.5em">
<h1>Données associées</h1>

<catalogue-results-table
catalogueurl="https://metawal.wallonie.be/geonetwork/srv"
fields='
    {"columnName":"Nom de la donnée","columnIndex":"resourceTitleObject","columnJsonPath":"$.langfre","columnWidth":"2"} |
    {"columnName":"Identifiant","columnIndex":"mw-gp-localIdentifier","columnJsonPath":"","columnWidth":"2"} |
    {"columnName":"Fait partie de","columnIndex":"related","columnJsonPath":"$.parent[*]._source.resourceTitleObject.langfre","columnWidth":"2" , "columnIcon":"th","columnFormatter":"withtext"} |
    {"columnName":"Est constitué de","columnIndex":"related","columnJsonPath":"$.children[*]._source.resourceTitleObject.langfre","columnWidth":"2", "columnIcon":"th","columnFormatter":"withtext"} |
    {"columnName":"Sert de source pour","columnIndex":"related","columnJsonPath":"$.hassources[*]._source.resourceTitleObject.langfre","columnWidth":"2", "columnIcon":"th","columnFormatter":"withtext"}|
    {"columnName":"Est dérivé de","columnIndex":"related","columnJsonPath":"$.sources[*]._source.resourceTitleObject.langfre","columnWidth":"2", "columnIcon":"th","columnFormatter":"withtext"} |
    {"columnName":"Est une révision de","columnIndex":"related","columnJsonPath":"$.siblings[?(@.properties.associationType==\"revisionOf\")]._source.resourceTitleObject.default","columnWidth":"2", "columnIcon":"th","columnFormatter":"withtext"}|
    {"columnName":"En lien avec","columnIndex":"related","columnJsonPath":"$.associated[*]._source.resourceTitleObject.default","columnWidth":"2", "columnIcon":"th","columnFormatter":"withtext"}
	'
size="10"
fulltextfilter="mw_default_query"
filter="+(resourceType:dataset or resourceType:series)"
filterfield="resourceType"
sortby="mw-gp-localIdentifier"
sorttype="asc"
>
</catalogue-results-table>
</div>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js"  type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js" type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js" type="module"></script>
</html>
```
<br>   


### 7. Liste des données de la DGO3 pour le portail environnement



```html

```
<br>   

### 7b. Mapstore SPWARNE
[Inventaire des applications - L'Environnement en Wallonie](https://environnement-temp.wallonie.be/home/gestion-environnementale/donnees-environnementales/inventaire-des-applications.html)

### 8. Liste des données HVD



```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <title>Tableau HVD version 4</title>
  </head>
 <body>

<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css" rel="stylesheet" />
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css" rel="stylesheet" />

<div style="margin: 2.5em">
<p>     </p>
<h1>Tableau des données HVD</h1>
<p>     </p>
<catalogue-results-table 
catalogueurl="https://metawal.wallonie.be/geonetwork/hvd" 
fields='
    {"columnName":"Aperçu","columnIndex":"overview","columnJsonPath":"$[0].url","columnWidth":"1"} |
    {"columnName":"Titre","columnIndex":"resourceTitleObject","columnJsonPath":"$.langfre","columnWidth":"3"} |
    {"columnName":"Type","columnIndex":"resourceType","columnJsonPath":"$[0]","columnIcon":{"series":"copy outline","dataset":"file outline"},"columnLabel":{"series":"blue","dataset":"teal"},"columnFormatter":"withouttext","columnWidth":"1"} |
    {"columnName":"Catégories HVD","columnIndex":"th_high-value-dataset-category","columnJsonPath":"$[*].default","columnWidth":"2"} |
    {"columnName":"Législations","columnIndex":"th_applicable-legislation","columnJsonPath":"$[*].default","columnWidth":"1"} |
    {"columnName":"Statut","columnIndex":"cl_status","columnJsonPath":"$[0].default","columnWidth":"1"}  |
    {"columnName":"Lien API","columnIndex":"link","columnJsonPath":"$[?(@.protocol==\"atom:feed\")].urlObject.default","columnIcon":"arrow alternate circle down","columnWidth":"3"} |
    {"columnName":"Lien API","columnIndex":"link","columnJsonPath":"$[?(@.protocol==\"OGC:WFS\")].urlObject.default","columnIcon":"arrow alternate circle down","columnWidth":"3"} |
    {"columnName":"Lien API","columnIndex":"link","columnJsonPath":"$[?(@.protocol==\"OGC:WMS\")].urlObject.default","columnIcon":"eye","columnWidth":"3"} |
    {"columnName":"Lien API","columnIndex":"link","columnJsonPath":"$[?(@.protocol==\"ESRI:REST\")].urlObject.default","columnIcon":"eye","columnWidth":"3"} |
	{"columnName":"Organisme","columnIndex":"ownerOrgForResourceObject","columnJsonPath":"$.langfre","columnWidth":"2"}
	' 
filter="+isTemplate:n +isPublishedToAll:true -resourceType:service -resourceType:application" 
fulltextfilter="mw_default_query"
search_placeholder="Recherche libre"
filterfield="th_high-value-dataset-category.default"
filterfield_placeholder="Filtrer par catégorie HVD"
size="15" 
asortby="mw-gp-localIdentifier" 
sorttype="desc"

>
</catalogue-results-table>
</div>


<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js"  type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js" type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js" type="module"></script>


 </body>
</html>
```
<br>   

### 9. Liste des webservices pour le Géoportail

https://geoportail.wallonie.be/home/cartes-et-donnees/webservices.html

Démo : https://metawal.wallonie.be/geonetwork/srv/api/pages/fre/gp_services/content 

Liste des webservices qui apparaissaient avant dans l'onglet "service" du catalogue du Géoportail (onglet supprimé suite à décision de recentrer le catalogue sur les données)


```html
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css" rel="stylesheet" />
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css" rel="stylesheet" />
<div style="margin: 2.5em">
<p>&nbsp;</p>
<catalogue-results-table catalogueurl="https://metawal.wallonie.be/geonetwork/geoportailwal" 
fields='
    {"columnName":"Nom du service","columnIndex":"resourceTitleObject","columnJsonPath":"$.langfre"} |
    {"columnName":"Protocole","columnIndex":"linkProtocol","columnJsonPath":"$[0]","columnWidth":"1"} |
    {"columnName":"Accès et infos","columnIndex":"linkUrl","columnJsonPath":""} |
    {"columnName":"Données servies","columnIndex":"related","columnJsonPath":"$.datasets[*]._source.resourceTitleObject.langfre"}
	'
	filter="+(resourceType:service)" 
	filterfield="th_Themes_geoportail_wallon_hierarchy.default" 
	fulltextfilter="mw_default_query"
	size="20" 
	sortby="linkUrl" 
	sorttype="asc" 
	togglebuttonstyle='{"bg":"rgb(104 169 191)", "bg_active":"rgb(104 169 191)","text_color":"grey","text_color_active":"black"}' 
	togglefilterfield="linkProtocol" 
	toggleismultiselect="true" 
	togglelabel='{"label": "REST", "value": "ESRI:REST"} | {"label": "WMS", "value": "OGC:WMS"} | {"label": "Autre", "value": "atom:feed,OGC:WMTS,OGC:WFS,OGC:WCS,OGC:CSW,WWW:LINK,OGC API - Features,OGC API - Records,UKST"}'
	> 
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js"  type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js" type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js" type="module"></script>
</catalogue-results-table>
</div>
```
<br>   

### 10. Liste des données INSPIRE

page à publie

Démo : https://metawal.wallonie.be/geonetwork/srv/api/pages/fre/INSPIRE/content 

Liste des données INSPIRE avec thème et liens vers view et download service


```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <title>Tableau des données INSPIRE</title>
  </head>
 <body>

<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/styles.css" rel="stylesheet" />
<link href="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.css" rel="stylesheet" />

<div style="margin: 2.5em">
<p>     </p>
<h1>Tableau des données INSPIRE</h1>
<p>     </p>
<catalogue-results-table 
catalogueurl="https://metawal.wallonie.be/geonetwork/inspire" 
fields='
    {"columnName":"Aperçu","columnIndex":"overview","columnJsonPath":"$[0].url","columnWidth":"1"} |
    {"columnName":"Titre","columnIndex":"resourceTitleObject","columnJsonPath":"$.langfre","columnWidth":"3"} |
    {"columnName":"Type","columnIndex":"resourceType","columnJsonPath":"$[0]","columnIcon":{"series":"copy outline","dataset":"file outline"},"columnLabel":{"series":"blue","dataset":"teal"},"columnFormatter":"withouttext","columnWidth":"1"} |
    {"columnName":"Thème INSPIRE","columnIndex":"th_httpinspireeceuropaeutheme-theme","columnJsonPath":"$[*].default","columnWidth":"2"} |
    {"columnName":"Législation donnée prioritaire","columnIndex":"th_httpinspireeceuropaeumetadatacodelistPriorityDataset-PriorityDataset","columnJsonPath":"$[*].default","columnWidth":"2"} |
    {"columnName":"Statut","columnIndex":"cl_status","columnJsonPath":"$[0].default","columnWidth":"1"}  |
    {"columnName":"View and download services","columnIndex":"link","columnJsonPath":"$[?(@.protocol==\"OGC:WMS\")].urlObject.default","columnIcon":"eye","columnWidth":"3"} |
    {"columnName":"View and download services","columnIndex":"link","columnJsonPath":"$[?(@.protocol==\"atom:feed\")].urlObject.default","columnIcon":"arrow alternate circle down","columnWidth":"3"} |
	{"columnName":"Organisme","columnIndex":"ownerOrgForResourceObject","columnJsonPath":"$.langfre","columnWidth":"2"}
	' 
filter="+isTemplate:n +isPublishedToAll:true -resourceType:service -resourceType:application" 
fulltextfilter="mw_default_query"
search_placeholder="Recherche libre"
filterfield="th_httpinspireeceuropaeutheme-theme.default"
filterfield_placeholder="Filtrer par thème INSPIRE"
size="15" 
asortby="mw-gp-localIdentifier" 
sorttype="desc"

>
</catalogue-results-table>
</div>


<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/runtime.esm.js"  type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/polyfills.esm.js" type="module"></script>
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/icho/main.esm.js" type="module"></script>


 </body>
</html>
```
<br>   



# Webcomposants v5

## Configurations
### 1. Mapstore Géoportail
To do
<br>   

### 2. Tableau des données intranet
To do
<br>  

### 3. Mapstore intranet
To do
<br>  

### 4. Tableau des licences spécifiques
To do
<br>  

### 5. Tableau des licences SPW
Utile sous forme de Webcomposant ?
<br>  

### 6. Demo - Tableau des relations entre les données
To do
<br>  

### 7. Liste des données de la DGO3 pour le portail environnement

[Inventaire des données et cartographie - L'Environnement en Wallonie](https://environnement-temp.wallonie.be/home/gestion-environnementale/donnees-environnementales/cartographie.html)
<br>  

### 7b. Mapstore SPWARNE
[Inventaire des applications - L'Environnement en Wallonie](https://environnement-temp.wallonie.be/home/gestion-environnementale/donnees-environnementales/inventaire-des-applications.html)
<br>  

### 8. Liste des données HVD
https://metawal.wallonie.be/geonetwork/srv/api/pages/fre/hvd/content

Présente une liste des données HVD, leur statut de publication et les liens d'accès

```html
<div style="margin: 10px">
    
<script src="https://apps.titellus.net/webcomponents/main.js" type="module"></script>
<link rel="stylesheet" href="https://apps.titellus.net/webcomponents/styles.css" media="all" onload="this.media='all'">
<gc-search-results-table-component
          api-url="https://metawal.wallonie.be/geonetwork/srv/api"
          filter="+th_high-value-dataset-category.link:* +isTemplate:n +isPublishedToAll:true -resourceType:service -resourceType:application"
          size="15"
          list-of-label="Aperçu,Titre,Type,Catégories HVD,Législations,Status,API,Organisme"
          list-of-field="overview[*],resourceTitleObject.default,resourceType[0],th_high-value-dataset-category[*],th_high-value-dataset-applicable-legislation[*],cl_status[0].default,link[?(@.protocol == 'OGC:WMS' || @.protocol == 'OGC:WFS' || @.protocol == 'ESRI:REST' || @.protocol == 'atom:feed')],ownerOrgForResource_tree"
          list-of-filter="resourceType,th_high-value-dataset-category.default,th_applicable-legislation.default,cl_status.default,ownerOrgForResourceObject.default"
          landing-page="https://geodata.wallonie.be/id/${uuid}"
          landing-page-link-on="resourceTitleObject.default"
          scroll-height="80vh"></gc-search-results-table-component>
</div>
```
<br>


### 9. Listing des données GOT pour intégration dans le site GOT

https://metawal.wallonie.be/geonetwork/srv/api/pages/fre/demoGOT/content

Webcomposant créé en vue de présenter une liste des données GOT sur le site GOT en attendant la mise en place d'un catalogue pour le projet.
Il y a deux webcomposants : 1 en fre et 1 en dut. Chacun renvoie vers le portail GOT dans la langue correspondante

```html
<div style="margin: 10px">
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/wc5/main.js" type="module"></script>
<link rel="stylesheet" href="https://metawal.wallonie.be/geonetwork/catalog/lib/wc5/styles.css" media="all" onload="this.media='all'">
<gc-search-results-table-component
  api-url="https://metawal.wallonie.be/geonetwork/got/api"
  size="15"
  export="true"
  list-of-label="Aperçu,Titre,Thème GOT,Statut,Gestionnaire"
  list-of-field="$._source.overview[*],$._source.resourceTitleObject.langfre,$._source['th_GOTThemes'][*],$._source.cl_status[0].langfre,$._source.custodianOrgForResourceObject.default"
  list-of-filter="th_GOTThemes.langfre"
  landing-page="https://metawal.wallonie.be/geonetwork/got/fre/catalog.search#/metadata/${uuid}"
  landing-page-link-on="$._source.resourceTitleObject.langfre"
  scroll-height="80vh"></gc-search-results-table-component>
</div>
```
```html
<div style="margin: 10px">
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/wc5/main.js" type="module"></script>
<link rel="stylesheet" href="https://metawal.wallonie.be/geonetwork/catalog/lib/wc5/styles.css" media="all" onload="this.media='all'">
<gc-search-results-table-component
	api-url="https://metawal.wallonie.be/geonetwork/got/api"
	size="15"
	export="true"
	list-of-label="Overzicht,Titel,GOT Thema,Status,Beheerder"
	list-of-field="$._source.overview[*],$._source.resourceTitleObject.langdut,$._source.allKeywords.th_GOTThemes.keywords[*].langdut,$._source.cl_status[0].langdut,$._source.custodianOrgForResourceObject.default"
	list-of-filter="th_GOTThemes.langdut"
	landing-page="https://metawal.wallonie.be/geonetwork/got/dut/catalog.search#/metadata/${uuid}"
	landing-page-link-on="$._source.resourceTitleObject.langdut"
	scroll-height="80vh"></gc-search-results-table-component>
</div>
```

### 10. Portail Data SPW
https://metawal.wallonie.be/geonetwork/srv/api/pages/fre/dataspw/content

Présente une liste des données SPW (internes et publiques)

Version page complète (codée en partie par IA)

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>Démonstration Webcomponent Metawal - Data Wallonie</title>

    <!-- Scripts/CSS du webcomponent Metawal -->
    <!-- Adapter les URLs en fonction de votre environnement -->
    <!--
    <script type="module" src="https://metawal.wallonie.be/webcomponents/metawal.esm.js"></script>
    <link rel="stylesheet" href="https://metawal.wallonie.be/webcomponents/metawal.css">
    -->

    <style>
        body {
            margin: 0;
            font-family: Arial, Helvetica, sans-serif;
            background: #f5f7fa;
            color: #333;
        }

        

header {
    background: #005a9c;
    color: white;
    padding: 1.5rem 2rem;
    position: relative;
    min-height: 90px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.header-logo {
    position: absolute;
    left: 2rem;
}

.header-logo img {
    height: 60px;
    width: auto;
}

.header-content {
    text-align: center;
}

.header-content h1 {
    margin: 0;
    font-size: 1.8rem;
}

.header-content p {
    margin-top: 0.5rem;
    opacity: 0.9;
}


        header h1 {
            margin: 0;
            font-size: 1.8rem;
        }

        header p {
            margin-top: 0.5rem;
            opacity: 0.9;
        }

        main {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 2rem;
        }

        .demo-container {
            background: white;
            border-radius: 6px;
            padding: 2rem;
            box-shadow: 0 2px 10px rgba(0,0,0,0.08);
        }

        .demo-title {
            margin-top: 0;
            color: #005a9c;
        }

        .component-zone {
            margin-top: 1.5rem;
            border: 2px dashed #c7d4e2;
            padding: 1.5rem;
            min-height: 300px;
            background: #fafbfd;
        }
    </style>
</head>

<body>


<header>

    <div class="header-logo">
        
<img src="https://metawal.wallonie.be/geonetwork/images/harvesting/spw_fr_bn.png"
     alt="Logo SPW">

    </div>

    <div class="header-content">
        <h1>Catalogue du portail Data SPW</h1>
        <p>Exemple d'intégration d'un webcomponent Metawal dans une page de projet</p>
    </div>

</header>


<main>
    <div class="demo-container">

        <h2 class="demo-title">Catalogue de données SPW</h2>

        <p>
            Cette page démontre l'intégration d'un composant Metawal
            directement dans une page web du projet.
        </p>

        <div class="component-zone">

            <!-- ===================================================== -->
            <!-- COLLER ICI LE CODE DU WEBCOMPONENT METAWAL            -->
            <!-- ===================================================== -->

            <!-- Exemple fictif -->
            <!--
            <mw-search
                api-url="https://..."
                theme="light">
            </mw-search>
            -->
            <style>
    @font-face {
        font-family: "Font Awesome 6 Free";
        font-style: normal;
        font-weight: 900;
        font-display: block;
        src: url("/geonetwork/catalog/lib/style/font-awesome/webfonts/fa-solid-900.woff2") format("woff2"),url("/geonetwork/catalog/lib/style/font-awesome/webfonts/fa-solid-900.ttf") format("truetype")
    }
</style>
            
            <script src="https://metawal.wallonie.be/geonetwork/catalog/lib/wc5/main.js" type="module"></script>
<link rel="stylesheet" href="https://metawal.wallonie.be/geonetwork/catalog/lib/wc5/styles.css" media="all" onload="this.media='all'">
<gc-search-results-table-component
          api-url="https://metawal.wallonie.be/geonetwork/dataspw/api"
          size="15"
		  export="true"
          list-of-label="Aperçu,Titre,Gestionnaire,Accès,Voir sur le GP,Télécharger"
          list-of-field="$._source.overview[*],$._source.resourceTitleObject.langfre,$._source.custodianOrgForResource_tree[1],$._source.MD_LegalConstraintsaccessConstraints,$._source.link[?(@.applicationProfile == 'WalOnMap')],$._source.link[?(@.function == 'download')]"
          list-of-filter="th_Themes_geoportail_wallon_hierarchy.default,resourceType"
		  list-of-filter-placeholder="Thématique,Type de ressource"
		  selection-mode="selectionMode"
          landing-page="https://metawal.wallonie.be/geonetwork/srv/fre/catalog.search#/metadata/${uuid}"
          landing-page-link-on="$._source.resourceTitleObject.langfre"
          scroll-height="80vh"></gc-search-results-table-component>

        </div>

    </div>
</main>

</body>
</html>
```
<br>

Version webcomposant uniquement

```html
<div style="margin: 10px">
    
<script src="https://metawal.wallonie.be/geonetwork/catalog/lib/wc5/main.js" type="module"></script>
<link rel="stylesheet" href="https://metawal.wallonie.be/geonetwork/catalog/lib/wc5/styles.css" media="all" onload="this.media='all'">
<gc-search-results-table-component
          api-url="https://metawal.wallonie.be/geonetwork/dataspw/api"
          size="15"
		  export="true"
          list-of-label="Aperçu,Titre,Gestionnaire,Accès,Voir sur le GP,Télécharger"
          list-of-field="$._source.overview[*],$._source.resourceTitleObject.langfre,$._source.custodianOrgForResource_tree[1],$._source.MD_LegalConstraintsaccessConstraints,$._source.link[?(@.applicationProfile == 'WalOnMap')],$._source.link[?(@.function == 'download')]"
          list-of-filter="th_Themes_geoportail_wallon_hierarchy.default,resourceType"
		  list-of-filter-placeholder="Thématique,Type de ressource"
		  selection-mode="selectionMode"
          landing-page="https://metawal.wallonie.be/geonetwork/srv/fre/catalog.search#/metadata/${uuid}"
          landing-page-link-on="$._source.resourceTitleObject.langfre"
          scroll-height="80vh"></gc-search-results-table-component>
</div>
```
<br>


Cette page reprend les actions menées pour implémenter le règlement HVD sur Metawal

 
# 1. Conditions d'accès et d'utilisation - Licence CC-BY-4.0
 
* Passer à deux blocs : 1 pour l'accès (avec restriction code pour accessConstraints) et pour l'utilisation (avec restriction code pour useConstraints)
* Indiquer les bons restrictions codes pour l'accès et l'utilisation relatifs à la CC-BY
* Adapter les textes othrtRestrictions pour qu'ils soient explicite sur ce qui est autorisé et à quelles conditions (usage) et pour les autorisations d'accès
* Indiquer les bonnes URI dans Other constraints pour l'accès (INSPIRE) et l'utilisation (CC-BY)
 
# 2. Crédits en lien avec CC-BY-4.0
## Comment renseigne-t-on les crédits ? 
* La routine "citation" n'est pas répercutée par une valeur au sein de la fiche et ne sera donc pas visible en l'état ailleurs que sur Metawal ou le GP
* La lettre HVD indique une généralisation du crédit à SPW - vérifier que c'est le cas. 
* En cas de codétention des droits - nécessaire d'avoir les bons crédits (via ajout des propriétaires/ayant droit)
* Si on indique les crédits dans Reconnaissance, est-ce propagé ? Vaut-il mieux les indiquer dans les CAU ?

## Comment et où indiquer les instructions sur la façon de créditer
* Règles pour citer ? --> en fonction de la place, du médium... (en abrégé, via un lien, etc…)
* Où indiquer ces règles ?  --> sur Géoportail ? Dans la fiche ? ...

 
# 3. Valeurs spécifiques pour DCAT HVD
* Ajout des domaines et catégories
* Ajout des législations
* Autres exigences à vérifier dans le mapping ISO-->DCAT-AP/HVD : thésaurus supplémentaires et encodage
 

# 4. Distributions
HVD demande les distributions suivantes, qui sont encodées comme online ressources
## Téléchargement direct (Machine Readable) 
* --> création d'une routine d'import depuis fichier atom - https://github.com/SPW-DIG/metawal-core-geonetwork/issues/647
* Besoin de filtrer sur l'id de la donnée
* Besoin de pouvoir faire une mise à jour (effacer et réécrire les nouvelles infos)
* Adaptation pour côté MW pour remapper les title/description et côté atom pour une meilleure description
* Besoin de pouvoir appeler la routine depuis FME avec l'id de la donnée en paramètre
## Téléchargement direct (Human Readable) 
* --> besoin d'encoder une page html lisible humain (page sur laquelle apparaissent les packages à télécharger ou page qui explique que ce n'est pas open et indique la procédure de téléchargement). 
* Option idéale : encodage de la page PID de téléchargement si existante. Actuellement la page PID de téléchargement ne fonctionne que pour les données tagguées open (qui remontent dans le flux opendat --> à prendre en compte qud on vérifie si elle est fonctionnelle). Une action sera faite côté DE pour la rendre disponible dans tous les cas. Si open --> affiche les liens de téléchargement. Sinon --> redirige vers page de téléchargement du GP.  
* Si PID pas existant et qu'il existe un atom qui donne une sortie html. Encoder l'atom comme page de téléchargement HR
* Correctif pour le codage des liens de téléchargement direct --> https://github.com/SPW-DIG/metawal-core-geonetwork/issues/951
## Lien API
### OGC API Feature pour le Géo
* Fiche de service : Créer une fiche de service type avec tous les éléments demandés par DCAT/HVD
* Fiche de données > Online resource : Définir title, description, fonction, protocol, linkage (endpoint brut ou avec requête doc HR)  
### Atom, WMS, WMTS, WFS…
•	Vérifier le bon codage des différentes infos
## Quel codage pour toutes ces online ressource ?
*  linkage - function - protocol - title - description
 

# 5. Traduction ISO --> DCAT
* Mapping des éléments entre ISO et DCAT - https://github.com/SPW-DIG/metawal-core-geonetwork/issues/952
- [x] Définir les éléments importants (éléments obligatoires, recommandés, optionnels). Basé sur la spec DCAT https://semiceu.github.io/DCAT-AP/releases/3.0.0/#quick-reference et sur le metadata quality assessment https://data.europa.eu/mqa/methodology?locale=en#inline-nav-6
* Schematron pour les éléments importants
* routines de conversions + validation sur fiches exemples
* Intégration remarques BOSA
* Notion de série différente entre DCAT et Metawal. On fait quoi ? - https://semiceu.github.io/DCAT-AP/releases/3.0.0/#usage-guide-on-dataset-series

# 6. Point d'accès et remontée vers portail européen 
* --> via https://metawal.wallonie.be/geonetwork/hvd/fre/csw visisble sur  https://metawal.wallonie.be/geonetwork/hvd  - condition +th_high-value-dataset-category.link:*
* Vérifier la présence de la catégorie hvd dans les fiches --> cf. schematron
* Vérifier bonne interprétation des fiches sur data.gov.be + corrections éventuelles - https://github.com/Fedict/dcattools/blob/master/scrapers/src/main/resources/be/gov/data/scrapers/metawal/scraper.properties
* Vérifier que les données arrivent sur portail européen + corrections éventuelles
* Actions pour doublons provenant de ODWB


# 7. Encodage
* Création de snippets xml
* Voir possibilités de batch
* Validation avec schematron

# Déploiements
- mise en prod effective v1 pour le 29-31 janvier 

# Ressources
* [Fiches test](https://metawal.test.wallonie.be/geonetwork/srv/fre/catalog.edit#/board?sortBy=changeDate&sortOrder=desc&isTemplate=%5B%22y%22,%22n%22%5D&draft=%5B%22n%22,%22e%22%5D&resultType=manager&from=1&to=30&languageStrategy=searchInThatLanguage:fre&query_string=%7B%22groupPublishedId%22:%7B%2214690%22:true%7D%7D)
* Fiches type - Service - Data
* [DCAT for HVD sprint ‐ décembre 2024](https://github.com/SPW-DIG/metawal-core-geonetwork/wiki/DCAT-for-HVD-sprint-%E2%80%90-d%C3%A9cembre-2024)
* [Versions de DCAT dans Metawal transformation ISO --> DCAT](https://github.com/SPW-DIG/metawal-core-geonetwork/wiki/DCAT)
* [Mapping DCAT-AP](https://walloniegov-my.sharepoint.com/:x:/r/personal/vincent_bombaerts_spw_wallonie_be/Documents/Metawal-VBO/mappings/Mapping_DCAT_AP.xlsx?d=w760c6d8a313749609d73f48072be482b&csf=1&web=1&e=Kd9QL5)
* [Mapping DCAT-AP HVD](https://walloniegov-my.sharepoint.com/:x:/r/personal/vincent_bombaerts_spw_wallonie_be/Documents/Metawal-VBO/mappings/Mapping_DCAT_HVD.xlsx?d=w7bb50fed427f4dee86145a2f9dcb5069&csf=1&web=1&e=lw9Lvu)
* Schematron DCAT-AP
* [Schematron DCAT-AP HVD](https://github.com/geonetwork/core-geonetwork/blob/main/schemas/iso19115-3.2018/src/main/plugin/iso19115-3.2018/schematron/schematron-rules-dcat-ap-hvd.sch)
* **Validateur **- https://www.itb.ec.europa.eu/shacl/dcat-ap/upload
* Metadata quality Dashboard - https://data.europa.eu/mqa/?locale=en

# Documentation
* HVD regulation - https://eur-lex.europa.eu/eli/reg_impl/2023/138/oj/
* DCAT-AP 3.0.0 spec - https://semiceu.github.io/DCAT-AP/releases/3.0.0/
* DCAT-AP for HVD spec - https://semiceu.github.io/DCAT-AP/releases/2.2.0-hvd/ et notamment https://semiceu.github.io/DCAT-AP/releases/2.2.0-hvd/#mapping-the-hvd-ir-to-dcat-ap
* Reporting Guidelines for HVD - https://dataeuropa.gitlab.io/data-provider-manual/hvd/Reporting_guidelines_for_HVDs/


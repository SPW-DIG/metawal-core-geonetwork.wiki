# Où & Quand ?
* En remote, le 17 décembre 2024
* Première réunion à 9h30 par Teams

# Objectifs ?
* Avancer dans l'opérationnalisation du support HVD dans Metawal
* Vérifier connexion avec site BOSA

# Qui ?
* François Prunayre (titellus)
* Géry Nicolay (Spacebel)
* Marceau Louis (SPW)
* Vincent Bombaerts (SPW)

# Agenda/idées
## Contenu
* Identifier et documenter les obligations supplémentaires pour HVD par rapport à l'usage d'encodage classique
* Avoir des fiches exemples pour la validation, y compris des fiches portant sur les catalogues (Marceau) - [Fiches test](https://metawal.test.wallonie.be/geonetwork/srv/fre/catalog.edit#/board?sortBy=changeDate&sortOrder=desc&isTemplate=%5B%22y%22,%22n%22%5D&draft=%5B%22n%22,%22e%22%5D&resultType=manager&from=1&to=30&languageStrategy=searchInThatLanguage:fre&query_string=%7B%22groupPublishedId%22:%7B%2214690%22:true%7D%7D)

## Validation DCAT-AP et DCAT-AP HVD
* Vérifier règles de mapping pour éléments obligatoires - [Mapping DCAT-AP](https://walloniegov-my.sharepoint.com/:x:/r/personal/vincent_bombaerts_spw_wallonie_be/Documents/Metawal-VBO/mappings/Mapping_DCAT_AP.xlsx?d=w760c6d8a313749609d73f48072be482b&csf=1&web=1&e=Kd9QL5) - [Mapping DCAT-AP HVD](https://walloniegov-my.sharepoint.com/:x:/r/personal/vincent_bombaerts_spw_wallonie_be/Documents/Metawal-VBO/mappings/Mapping_DCAT_HVD.xlsx?d=w7bb50fed427f4dee86145a2f9dcb5069&csf=1&web=1&e=lw9Lvu)
* Schematron DCAT-AP (François)
  * cf. https://github.com/geonetwork/core-geonetwork/blob/main/schemas/iso19115-3.2018/src/main/plugin/iso19115-3.2018/schematron/schematron-rules-dcat-ap-hvd.sch
  * DCAT AP HVD 
    * (recommended) Add a domain specific legislation
    * Specification can now be defined in a vocabulary (The default sample vocabulary contains INSPIRE technical guidelines and can be extended for non INSPIRE specifications)
  * DCAT AP
    * Validation of mandatory elements
  * https://github.com/geonetwork/core-geonetwork/pull/8571
  
* Si temps restant, vérifier mapping pour éléments non-obligatoires

## Ressources en ligne
* Mapper les différentes ressources en ligne Metawal avec les éléments de DCAT (Vincent)

## Thésaurus / vocabulaires controlés
* Identifier les vocabulaire controlés du DCAT qui doivent être encodés directement dans la fiche, ceux qui font l'objet d'un mapping depuis les valeurs équivalentes de l'ISO, ceux de l'ISO qui doivent être étendus
* Outil d'import de vocabulaires controlés depuis http://publications.europa.eu/ 
* Compléter le thésaurus des technical guidelines pour les données non-INSPIRE

## Liens de téléchargement
* Travailler encodage automatique du PID ou de l’atom pour les données ouvertes avec priorité sur les HVD (Géry) - https://github.com/SPW-DIG/metawal-core-geonetwork/issues/647
  * Tester l'usage du mimefiletype https://github.com/geonetwork/core-geonetwork/pull/6411
* Vérifier mapping vers éléments de type distribution (liens direct) vs service (API, webservices)

## Licences open data
* Clarifier et simplifier les licences

## BOSA
* Analyse remarques BOSA
* Vérifier qualité des fiches sur data.gov.be, notamment pour HVD mais aussi potentiels doublons avec données provenant d'ODWB
* Clarifier flux pour données ouvertes non HVD (point d'accès différent ?)
* Thèmes du portail data.gov.be --> ajouter aux fiches
* Identifiant unique des organisations

# Documentation
* HVD regulation - https://eur-lex.europa.eu/eli/reg_impl/2023/138/oj/
* DCAT-AP 3.0.0 spec - https://semiceu.github.io/DCAT-AP/releases/3.0.0/
* DCAT-AP for HVD spec - https://semiceu.github.io/DCAT-AP/releases/2.2.0-hvd/ et notamment https://semiceu.github.io/DCAT-AP/releases/2.2.0-hvd/#mapping-the-hvd-ir-to-dcat-ap
* Reporting Guidelines for HVD - https://dataeuropa.gitlab.io/data-provider-manual/hvd/Reporting_guidelines_for_HVDs/
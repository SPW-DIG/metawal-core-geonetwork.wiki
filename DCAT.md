# Standards DCAT implémentés dans Metawal

| Standard | version | Status | link |
| ------------- | ------------- |------------ |------------ |
| DCAT | version 3 | proposed recommandation | [https://www.w3.org/TR/vocab-dcat-3/](https://www.w3.org/TR/vocab-dcat-3/) |
| DCAT-AP | version 3.0.0 | SEMIC recommandation published at 2024-06-14 | https://semiceu.github.io/DCAT-AP/releases/3.0.0/ |
| GeoDCAT-AP | version 3 | draft | https://semiceu.github.io/GeoDCAT-AP/releases/3.0.0/ |
| DCAT-AP HVD | version 2.2.0 | SEMIC Recommendation published at 2023-12-14 | https://semiceu.github.io/DCAT-AP/releases/2.2.0-hvd/ |
| MobilityDCAT-AP | version 1.0.0 | NAPCORE Recommendation 16 October 2023 | https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/1.0.0/index.html |


See

[https://github.com/geonetwork/core-geonetwork/pull/7600](https://github.com/geonetwork/core-geonetwork/pull/7600)

## Vue hiérarchique des profils DCAT
![image](https://github.com/user-attachments/assets/e516662f-becb-461c-8378-d3ae409274ad)

ISO-19115-3 to DCAT Mapping

## Structure de la solution

![image](https://github.com/user-attachments/assets/c87bd123-be5e-4fb5-a637-8f9f37800531)

Les fiches sont stockées en XML au format ISO 19115-3 dans Postgres.
Elastic Search est utilisé pour indexer certaines propriétés de ces fiches (facilitant ainsi leur recherche)
Ces fiches ne sont pas modélisées (mappées) en Objets Java.
Il existe déjà des formatters dans Geonetwork, permettant d’exporter une fiche dans un autre format. Ces formatters utilisent des règles XSLT afin de transormer les fiches dans le format désiré. L’utilisation de règles XSLT afin de convertir les fiches au format DCAT apporte différents avantages :

Intégration avec la mécanique existante de Geonetwork
Consistance dans les développements (réutilisation de l’existant)
Structure adaptée aux profils spécifiques via les templates et hiérarchie des règles (en réutilisant les templates et définissant de nouvelles règles prioritaires dans le cas des profils spécifiques)

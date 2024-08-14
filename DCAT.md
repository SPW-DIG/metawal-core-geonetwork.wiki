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

## Règles de transformation ISO -> DCAT

Les règles de transformation, regroupées par profil sont exécutées de façon hiérarchique dans l’ordre suivant :

* Dcat
* Eu-dcat-ap
* Eu-dcat-ap-hvd / eu-dcat-ap-mobility /Geodcat-ap

![image](https://github.com/user-attachments/assets/e8ba20bc-e4f3-45fc-9732-08a09abf0863)

L’application des règles de façon hiérarchique est possible car les spécifications des profils DCAT sont définies de façon hiérarchique (DCAT-AP-HVD ajoute des contraintes au profil DCAT-AP, qui lui-même ajoute des contraintes au profil DCAT).
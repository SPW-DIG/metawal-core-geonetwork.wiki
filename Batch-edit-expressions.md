Supprimer tous les fichiers de téléchargement csv créés à partir de l'atom

il faut enchainer les deux expressions suivantes

1. suppression des online ressource de type csv qui proviennent de spw data download

```xml
{"field":"Distribution / Supprimer les fichiers de téléchargement csv","insertMode":"gn_delete","xpath":"/mdb:MD_Metadata/mdb:distributionInfo/*/mrd:transferOptions/*/mrd:onLine[*/cit:linkage/gco:CharacterString[starts-with(.,'https://geoservices.wallonie.be/geotraitement/spwdatadownload/results/') and substring(.,string-length(.)-3)='.csv']]","value":"","isXpath":true,"condition":""}
```
2. suppression des transfer size orphelins
```xml
{"field":"Thésaurus / Supprimer les transfer sizes qui ne sont pas associés à un téléchargement","insertMode":"gn_delete","xpath":"/mdb:MD_Metadata/mdb:distributionInfo/*/mrd:transferOptions[count(mrd:MD_DigitalTransferOptions/*)=1 and mrd:MD_DigitalTransferOptions/mrd:transferSize]","value":"","isXpath":true,"condition":""}
```
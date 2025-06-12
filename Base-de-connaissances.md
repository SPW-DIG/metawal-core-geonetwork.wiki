Les compteurs de connexion à la base de données de l'interface d'admin
https://github.com/spacebelGIS/metawal-core-geonetwork/issues/100

Le mapping des liens de distribution vers les champs spécifiques de l'index
https://github.com/SPW-DIG/metawal-core-geonetwork/blob/metawal-4.4.x/schemas/iso19115-3.2018/src/main/plugin/iso19115-3.2018/index-fields/index.xsl#L1405-L1420

Emplacement des thésaurus
https://github.com/SPW-DIG/metawal-core-geonetwork/tree/metawal-4.4.x/web/src/main/webapp/WEB-INF/data/config/codelist/external/thesauri/theme

Facettes sur base de listes de valeurs
`"test": {`
    `"filters": {`
      `"filters": {`
        `"with_one_url": {`
          `"query_string": {`
            `"query": "+licenseObject.link:\"https://creativecommons.org/licenses/by/4.0/\""`
          `}`
        `},`
        `"with_or": {`
          `"query_string": {`
            `"query": "+licenseObject.link:(\"http://inspire.ec.europa.eu/metadata-codelist/LimitationsOnPublicAccess/noLimitations\" OR \"https://creativecommons.org/licenses/by/4.0/\")"`
          `}`
        `},`
        `"with_regex": {`
          `"query_string": {`
            `"query": "+licenseObject.link:/https:\\/\\/creativecommons.org.*/"`
          `}`
        `}`
      `}`
    `}`
  `},`
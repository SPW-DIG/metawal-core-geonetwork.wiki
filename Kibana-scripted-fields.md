# Recueil de scripted/runtime fields pour création des tableaux de bord

L'idée est de pouvoir créer des champs dérivés à partir des informations stockées dans l'index (sans avoir à modifier l'indexation).

## Type de champs 


On distinguera runtime et scripted fields.

* Runtime field (cf. https://www.elastic.co/guide/en/elasticsearch/reference/current/runtime.html)
* Scripted fields sont évalués
  * dans une requête https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-script-query.html
  * après la recherche, pour ajouter des champs calculés https://www.elastic.co/guide/en/elasticsearch/reference/current/search-fields.html#script-fields

Runtime fields semblent plus flexible et sont immédiatement utilisables pour les recherches, les aggrégations, les résultats.


## Gestion des runtime fields

Pour créer un runtime field, il est possible de l'ajouter au mapping de l'index via une opération de type `PUT`. eg. :

```js
PUT mw-records/_mappings
{
  "runtime": {
    "level1": {
      "type": "keyword",
      "script": """
      if (params["_source"].size() > 0) {
        def themes = params._source.th_Themes_geoportail_wallon_hierarchy;
        if (themes != null && themes.size() > 0) {
         for (t in themes) {
           if (t.link.indexOf('#ThemesGeoportailWallon') != -1) {
            emit(t.default);
           }
          }
        }
      }
      """
    }
  }
}
```

Ils sont alors visibles dans le mapping de l'index `http://localhost:9200/mw-records/_mapping` :

![image](https://github.com/user-attachments/assets/9af7f7b8-13b7-481e-82f7-5b9eb2514e51)


Un runtime field peut être mis à jour en relancant l'opération `PUT`. Si le field = `null`, il est supprimé. cf. https://www.elastic.co/guide/en/elasticsearch/reference/current/runtime-mapping-fields.html#runtime-updating-scripts

```js
PUT mw-records/_mappings
{
  "runtime": {
    "level1": null
  }
}
```


## Le langage: Painless

Le language de script est `painless` https://www.elastic.co/guide/en/elasticsearch/painless/current/painless-guide.html

Pour accèder aux champs du document, 2 méthodes :

* `doc['resourceIdentifier.code']`
* `params._source.resourceIdentifier.code`

`doc` est plus rapide, `params._source` parse le JSON et permet un accès complet à l'objet.

Cf. https://www.elastic.co/guide/en/elasticsearch/painless/8.17/painless-runtime-fields-context.html

## Use cases

### sc_localIdentifier

Exemple de scripted field retournant l'identifiant de la resource ne contenant pas de `-` :


```js
    if (doc['resourceIdentifier.code'].size() > 0) {
        for(int i = 0; i < doc['resourceIdentifier.code'].size(); i++){
            if (!doc['resourceIdentifier.code'][i].contains('-')) {
             return doc['resourceIdentifier.code'][i];
            }
         }
    }
    return 'undefined'
```

Champ dans l'index:

```json
    "resourceIdentifier": [
      {
        "code": "47b348f1-6e7a-4baa-963c-0232a43c0cff",
        "codeSpace": "http://geodata.wallonie.be/id/",
        "link": ""
      },
      {
        "code": "WAL_OCS_IA__2020",
        "codeSpace": "BE.SPW.INFRASIG.ENTREPOT",
        "link": ""
      }
    ],
```

### Le thème GP et le sous-thème GP sont dans le même champ. Comment les séparer en deux champs ?

Champ dans l'index:

```json
"th_Themes_geoportail_wallon_hierarchy": [
      {
        "default": "A pied et à vélo",
        "langfre": "A pied et à vélo",
        "link": "https://metawal.wallonie.be/thesaurus/theme-geoportail-wallon#SubThemesGeoportailWallon/3020"
      },
      {
        "default": "Mobilité",
        "langfre": "Mobilité",
        "link": "https://metawal.wallonie.be/thesaurus/theme-geoportail-wallon#ThemesGeoportailWallon/30"
      },
      {
        "default": "Loisirs",
        "langfre": "Loisirs",
        "link": "https://metawal.wallonie.be/thesaurus/theme-geoportail-wallon#SubThemesGeoportailWallon/4020"
      },
      {
        "default": "Tourisme et loisir",
        "langfre": "Tourisme et loisir",
        "link": "https://metawal.wallonie.be/thesaurus/theme-geoportail-wallon#ThemesGeoportailWallon/40"
      },
      {
        "default": "Tourisme",
        "langfre": "Tourisme",
        "link": "https://metawal.wallonie.be/thesaurus/theme-geoportail-wallon#SubThemesGeoportailWallon/4010"
      }
    ],
```

`ThemesGeoportailWallon` et `SubThemesGeoportailWallon` peuvent permettre de faire la distinction entre les 2 types.

Ajout de 2 runtime fields:
* `level1` de type `keyword` ayant `#ThemesGeoportailWallon` dans le champ `link`
* `level2` de type `keyword` ayant `#SubThemesGeoportailWallon` dans le champ `link`

```js
PUT mw-records/_mappings
{
  "runtime": {
    "level1": {
      "type": "keyword",
      "script": """
      if (params["_source"].size() > 0) {
        def themes = params._source.th_Themes_geoportail_wallon_hierarchy;
        if (themes != null && themes.size() > 0) {
         for (t in themes) {
           if (t.link.indexOf('#ThemesGeoportailWallon') != -1) {
            emit(t.default);
           }
          }
        }
      }
      """
    },
    "level2": {
      "type": "keyword",
      "script": """
      if (params["_source"].size() > 0) {
        def themes = params._source.th_Themes_geoportail_wallon_hierarchy;
        if (themes != null && themes.size() > 0) {
         for (t in themes) {
           if (t.link.indexOf('#SubThemesGeoportailWallon') != -1) {
            emit(t.default);
           }
          }
        }
      }
      """
    }
  }
}
```

Exemple d'utilisation dans la recherche, aggégration et résultat :

```js
GET /mw-records/_search
{
  "size": 1,
  "query": {
    "query_string": {
      "query": "_exists_:level2"
    }
  }, 
  "aggs": {
    "NAME": {
      "terms": {
        "field": "level1"
      }
    }
  },
  "fields": ["level1", "level2"],
  "_source": ["resourceTitleObject.default"]
}
```



### Comment vérifier que dans les thèmes et sous-thèmes indiqués on n'a pas de thème sans au moins un sous-thème ou de sous-thème sans le thème correspondant ?

Pour les thémes :
* Récupération de la clé eg. `30`
* Appel de la function `hasSubTheme` pour vérifier si un mot clé a un link contenant `SubThemesGeoportailWallon/30`

```js
PUT mw-records/_mappings
{
  "runtime": {
    "themesWithMissingSubTheme": {
      "type": "keyword",
      "script": {
        "source": """        
        boolean hasSubTheme(def themeKey, def themeList) { 
          for (t in themeList) {
            if (t.link.indexOf('#ThemesGeoportailWallon') == -1 
            && t.link.indexOf('#SubThemesGeoportailWallon/' + themeKey) != -1) {
              return true;
            }
          }
          return false;
        }
        
        def themes = params._source['th_Themes_geoportail_wallon_hierarchy'];
        if (themes != null) {
          for (t in themes) {
            if (t.link.indexOf('#ThemesGeoportailWallon') != -1) {
              def themeKey = t.link.replace('https://metawal.wallonie.be/thesaurus/theme-geoportail-wallon#ThemesGeoportailWallon/', '');
              if (!hasSubTheme(themeKey, themes)) {
                emit(t.default); 
              }
            }
          }
        }
        """
      }
    },
    "subthemesWithMissingTheme": {
      "type": "keyword",
      "script": {
        "source": """
        boolean hasTheme(def themeKey, def themeList) { 
          for (t in themeList) {
            if (t.link.indexOf('#SubThemesGeoportailWallon') == -1 
            && t.link.indexOf('#ThemesGeoportailWallon/' + themeKey) != -1) {
              return true;
            }
          }
          return false;
        }
        
        def themes = params._source['th_Themes_geoportail_wallon_hierarchy'];
        if (themes != null) {
          for (t in themes) {
            if (t.link.indexOf('#SubThemesGeoportailWallon') != -1) {
              def themeKey = t.link.replace('https://metawal.wallonie.be/thesaurus/theme-geoportail-wallon#SubThemesGeoportailWallon/', '').substring(0, 2);
              if (!hasTheme(themeKey, themes)) {
                emit(t.default); 
              }
            }
          }
        }
        """
      }
    }
  }
}
```



```js
GET /mw-records/_search
{
  "size": 10,
  "query": {
    "query_string": {
      "query": "_exists_:themesWithMissingSubTheme"
    }
  }, 
  "fields": ["level1", "level2", "themesWithMissingSubTheme"],
  "_source": ["resourceTitleObject.default", "th_Themes_geoportail_wallon_hierarchy"]
}



GET /mw-records/_search
{
  "size": 10,
  "query": {
    "query_string": {
      "query": "_exists_:subthemesWithMissingTheme"
    }
  }, 
  "fields": ["level1", "level2", "subthemesWithMissingTheme"],
  "_source": ["resourceTitleObject.default", "th_Themes_geoportail_wallon_hierarchy"]
}

```




## Tickets associés

* https://github.com/SPW-DIG/metawal-core-geonetwork/issues/1011
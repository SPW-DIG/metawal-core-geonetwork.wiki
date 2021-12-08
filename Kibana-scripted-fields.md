## Recueil de scripted fields pour création des tableaux de bord Kibana

### sc_localIdentifier

string

    if (doc['resourceIdentifier.code'].size() > 0) {
        for(int i = 0; i < doc['resourceIdentifier.code'].size(); i++){
            if (!doc['resourceIdentifier.code'][i].contains('-')) {
             return doc['resourceIdentifier.code'][i];
            }
         }
    }
    return 'undefined'


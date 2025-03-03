# OpenAPI documentation

![image](https://github.com/user-attachments/assets/a4cf9936-67f0-41a4-8a76-aed955a6f931)

# Prerequisites

## Authentication request

An authentication request is need in order to retrieve the XSRF-TOKEN from the cookie and cache it for later requests.

**POSTMAN**

![image](https://github.com/user-attachments/assets/37a9cae3-6179-4cf7-ad8e-4d4d566ff545)

**CURL**

rm -f /tmp/cookie;
curl -s -c /tmp/cookie -o /dev/null \
  -X GET \
  -H "Accept: application/json" \
  "$CATALOG/srv/api/me";
TOKEN=`grep XSRF-TOKEN /tmp/cookie | cut -f 7`;

## Required Header

The XSRF-TKEN should be provided in the following Header:

* X-XSRF-TOKEN

# Passage en CC-BY 4.0

# Mise à jour de la citation quand la donnée est mise à jour

# Création des liens de téléchargement direct des données à partir de l'atom feed
**Process**: add-online-resource-from-atom

# Mise à jour des liens de téléchargement direct lors de la mise à jour d'un atom feed
**Process**: add-online-resource-from-atom


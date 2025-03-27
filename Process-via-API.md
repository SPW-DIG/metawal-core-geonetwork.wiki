# OpenAPI documentation

![image](https://github.com/user-attachments/assets/a4cf9936-67f0-41a4-8a76-aed955a6f931)

# POSTMAN Collection

Collection: 
[Processing.postman_collection.json](https://github.com/user-attachments/files/19244474/Processing.postman_collection.json)


# Prerequisites

## Authentication request

An authentication request is need in order to retrieve the XSRF-TOKEN from the cookie and cache it for later requests.

**POSTMAN**


![image](https://github.com/user-attachments/assets/37a9cae3-6179-4cf7-ad8e-4d4d566ff545)

**CURL**

```sh
rm -f /tmp/cookie;
curl -s -c /tmp/cookie -o /dev/null \
  -X GET \
  -H "Accept: application/json" \
  "$CATALOG/srv/api/me";
TOKEN=`grep XSRF-TOKEN /tmp/cookie | cut -f 7`;
```


## Required Header

The XSRF-TKEN should be provided in the following Header:

* X-XSRF-TOKEN

## Define POSTMAN Environment

When using POSTMAN, connection properties shall be defined in the Environment panel:
* endpoint: metawal url (example: https://metawal.test.wallonie.be
* XSRF-TOKEN: leave empty
* catalog_user: username
* catalog_pass: password

![image](https://github.com/user-attachments/assets/e6289277-9182-462c-8b8c-f5fb0910559c)

# Passage en CC-BY 4.0

**Process**: mw-constraints-ccby

parameters:
* UUID: dataset identifier

**CURL**:

```sh
curl  --request POST 'https://metawal.test.wallonie.be/geonetwork/srv/api/processes/mw-constraints-ccby?uuids={{UUID}}&updateDateStamp=true&index=true' \
--header 'Content-Type: application/json;charset=UTF-8' \
--header 'X-XSRF-TOKEN: {{XSRF-TOKEN}}' \
--header 'Accept: application/json' \
--data ''
```


# Mise à jour de la citation quand la donnée est mise à jour

**Process**: mw-update-ccby

parameters:
* UUID: dataset identifier


**CURL**:

```sh
curl  --request POST 'https://metawal.test.wallonie.be/geonetwork/srv/api/processes/mw-update-ccby?uuids={{UUID}}&updateDateStamp=true&index=true' \
--header 'Content-Type: application/json;charset=UTF-8' \
--header 'X-XSRF-TOKEN: {{XSRF-TOKEN}}' \
--header 'Accept: application/json' \
--data ''
```


# Création des liens de téléchargement direct des données à partir de l'atom feed
**Process**: add-online-resource-from-atom

parameters:
* UUID: dataset identifier
* ATOM-URL: atom feed url.

**CURL**:

```sh
curl --request POST 'https://metawal.test.wallonie.be/geonetwork/srv/api/processes/add-online-resource-from-atom?uuids={{UUID}}&atomfeedUrl={{ATOM-URL}}&updateDateStamp=true&index=true' \
--header 'Content-Type: application/json;charset=UTF-8' \
--header 'X-XSRF-TOKEN: {{XSRF-TOKEN}}' \
--header 'Accept: application/json' \
--data ''
```


# Mise à jour des liens de téléchargement direct lors de la mise à jour d'un atom feed
**Process**: add-online-resource-from-atom

parameters:
* UUID: dataset identifier
* ATOM-URL: atom feed url.

**CURL**:

```sh
curl --request POST 'https://metawal.test.wallonie.be/geonetwork/srv/api/processes/add-online-resource-from-atom?uuids={{UUID}}&atomfeedUrl={{ATOM-URL}}&updateDateStamp=true&index=true' \
--header 'Content-Type: application/json;charset=UTF-8' \
--header 'X-XSRF-TOKEN: {{XSRF-TOKEN}}' \
--header 'Accept: application/json' \
--data ''
```

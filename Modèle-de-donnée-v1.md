# But de ce document

présenter une première version du modèle de donnée générique : les champs clés ainsi que leur format.
> - Le nom des colonnes des fichier csv est flexible, il suffira ensuite de mapper le nom de la colonne avec le nom du champ générique
> - Des ajustement sont bien sûr possible après concertation

# Liste des champs clés

> A fournir dans les fichiers csv

- [nom du lieu](#nom-du-lieu)
- [type de lieu](#type-de-lieu)
- [adresse complète du lieu](#adresse-du-lieu)
- [contact : téléphone](#contact--telephone)
- [contact : email](#contact--email)
- [contact : site web](#contact--site-web)
- [horaires d'ouverture (accès public)](#horaires-douverture)
- [services proposés](#services-proposés)
- [labels: France Service, Aidants Connect, APTIC, ...](#labels)

# Liste des champs secondaires

> A fournir optionnellement dans les fichiers csv

- [description du lieu](#description-du-lieu)
- [public cible (jeunes, demandeurs d'emplois, ...)](#public-cible)
- [modalités d'accès (libre, adhérents, sur rendez-vous, ...)](#modalités-daccès)
- [modalités d'accompagnement (individuel, collectif, ...)](#modalités-daccompagnement)
- [tarifs](#tarifs)
- [accessibilité (personnes à mobilité réduite, ...)](#accessibilité)
- [siret](#siret)
- [itinérant](#itinérant)
- [contact : page facebook](#contact--page-facebook)



# Détails des champs clés

## nom du lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`name`|chaine de caractère libre|- `Médiathèque d'Oullins`|

## type de lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|`type`|chaine de caractère, avec mapping|- `epn`|**UNE SEULE valeur possible**<br>- Centre social<br>- Organisme de sécurité sociale (CAF, CPAM, CARSAT, MSA...)<br>- Tiers-lieu & coworking, FabLab<br>- Association<br>- Maison de quartier<br>- Point Information Médiation Multi Services (PIMMS)<br>- Maison de Service au Public (MSAP)<br>- Bibliothèque - Médiathèque<br>- Organisme de formations<br>- Pôle Emploi<br>- Commune (Ville, CCAS, Centre Culturel...)<br>- Intercommunalité (EPCI)<br>- Administration - Collectivité territoriale<br>- Département (UTPAS, MDS, MDSI, UTAS...)<br>- Préfecture, Sous-Préfecture<br>- Autre, Inconnu|

## adresse du lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|- `address_raw` (champ pour l'adresse brut fournie dans le CSV)|chaine de caractère, dans une ou plusieurs colonnes, avec post-processing|- `25 rue Paul Persil 47120 DURAS` (1 colonne)<br>- `2`, `Av. de la résistance`, `47550`, `Boé` (plusieurs colonnes)|

⚙️ champs post-processing (obtenus grâce à [l'API Adresse](https://adresse.data.gouv.fr/)) : `address_housenumber`, `address_street`, `address_postcode`, `address_citycode`, `address_city`, `address_departement_code`, `address_departement_name`, `address_region_name`, `latitude`, `longitude`

## contact : téléphone

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|- `contact_phone_raw` (champ pour le téléphone brut fournie dans le CSV)|chaine de caractère avec post-processing|- `01 23 45 67 89`<br>- `01.23.45.67.89`<br>- `01-23-45-67-89`|

⚙️ champ post-processing : `contact_phone`

ℹ️ Il y a aussi un champ `contact_phone_details` pour indiquer des détails en texte libre sur le téléphone (horaires, prix, ...). Exemple : `(0,06 €/mn + prix appel)  Un conseiller vous répond du lundi au vendredi de 9h à 16h00`

## contact : email

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`contact_email`|chaine de caractère au format email|- `mairie-stmartin-bois@wanadoo.fr`|

## contact : site web

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`contact_website_url`|chaine de caractère au format url|- `https://www.mairie-begles.fr/accueil-jeunesse/`|

## horaires d'ouverture

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|- `opening_hours_raw` (champ pour les horaires bruts fournie dans le CSV)|chaine de caractère, dans une ou plusieurs colonnes, avec post-processing|- `Du lundi au vendredi de 8h30 à 12h et de 14h à 17h30` (1 colonne)<br>- `9h - 18h`, `14h00 à 18h30`, `9h - 18h`, `fermé` (plusieurs colonnes, Lundi, Mardi, ...)|

⚙️ champ post-processing : `opening_hours_osm_format` (format de l'horaire au format OpenStreetMap, qui permet de générer facilement les horaires de la semaine, savoir si le lieu est ouvert maintenant, etc...). Exemples : `Mo-Fr 09:00-19:00`, `Mo-Th 08:00-18:00; Fr 10:00-18:00; Sa 08:30-12:30`

ℹ️ Il y a aussi un champ `opening_hours_details` pour indiquer des détails en texte libre sur les horaires. Exemple : `sur rendez-vous le Mardi`

## services proposés

TODO
équipements à disposition

## labels

TODO


# Détails des champs secondaires

## description du lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`description`|chaine de caractère libre|- `Une courte ou longue description du lieu`|

## public cible

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `target_audience_raw` (champ pour le public cible brut fournie dans le CSV)|chaine de caractère, multi-valeur, avec mapping|- `Droits des étrangers` <br>- `Personnes en situation de handicap, Personnes en recherche d'emploi`|**PLUSIEURS valeurs possibles**<br>- Tout public<br>- Allocataires<br>- Demandeurs d'emploi<br>- Étrangers<br>- Familles<br>- -25 ans, Jeunes<br>- Personnes en situation de handicap<br>- Séniors|

⚙️ champ après mapping: `target_audience`

ℹ️ Information au niveau du lieu. Le champs pour être différent à la maille service.

## modalités d'accès

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `support_access_raw` (champ pour le(s) modalité(s) d'accès brut fournie dans le CSV)|chaine de caractère, multi-valeur, avec mapping|- ``|**PLUSIEURS valeurs possibles**<br>- Accès libre<br>- Sur inscription ou rendez-vous<br>- Public cible uniquement<br>- Adhérents uniquement|

⚙️ champ après mapping: `support_access`

ℹ️ Information au niveau du lieu. Le champs pour être différent à la maille service.

## modalités d'accompagnement

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `support_mode_raw` (champ pour le(s) modalité(s) d'accompagnement brut fournie dans le CSV)|chaine de caractère, multi-valeur, avec mapping|- ``|**PLUSIEURS valeurs possibles**<br>- Individuel, Personnalisé<br>- Collectif|

⚙️ champ après mapping: `support_mode`

ℹ️ Information au niveau du lieu. Le champs pour être différent à la maille service.

## tarifs

> Si le lieu n'est pas 100% gratuit, l'indiquer dans le csv dans une colonne spécifique, avec les détails (texte libre).

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`is_free`|vrai ou faux|faux si la colonne n'est pas vide|
|`price_details`|chaine de caractère libre|- `Gratuit pour les adhérents`|

## accessibilité

TODO

## siret

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`siret`|chaine de caractère libre|- ``|

## itinérant

> Si le lieu est itinérant, l'indiquer dans le csv dans une colonne spécifique, avec les détails (texte libre).

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`is_itinerant`|vrai ou faux|vrai si la colonne n'est pas vide|
|`itinerant_details` (si `itinerant_details` est vrai)|chaine de caractère|- ``|

## contact : page facebook

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`contact_facebook_url`|chaine de caractère au format url|- `https://www.facebook.com/lacali.jeunesse`|

ℹ️ Il y a aussi `contact_twitter_url` et `contact_youtube_url`. Vous avez un autre lien à rajouter ? dites-le nous !




# Questions / réponses

## chaine de caractère multi-valeur ?

Le champ peut contenir plusieurs valeur, séparés par une virgule `,`

## chaine de caractère avec mapping ?

Le champ doit rentrer dans une liste prédéfinie.

Il est possible de ne pas avoir exactement le même nom, pour cela un fichier de mapping sera disponible pour rattacher le nom à une des valeur de la liste.

Exemples : 
- type de lieu : `Espace de coworking` dans le csv --> mapping --> `Tiers-lieu & coworking, FabLab` dans la carto nationale

## chaine de caractère dans une ou plusieurs colonnes ?

Exemples : 
- adresse du lieu dans une colonne : `adresse du lieu` dans le csv
- adresse du lieu dans plusieurs colonnes : `Adresse postale`, `Code postal` et `Ville` dans le csv

## chaine de caractère avec post-processing ?

Le champ va être ensuite processé par l'application, en utilisant un script ou une API externe, afin de récupérer d'avantage d'informations.

Exemples : 
- adresse du lieu : 

# Comment se passe l'import ?

1. CSV du fournisseur de donnée
2. Fichier de configuration pour mapper les colonnes du CSV avec les noms des champs définis dans la carto nationale
3. Import

## Questions en suspens

Si un lieu offre plusieurs services, comment avoir des public cibles/conditions d'accès/tarifs spécifiques au service ?

# Exemple complet

Fichier csv

|||||
|-|-|-|-|
|||||

Fichier de "mapping"

|champ du csv|champ du modèle de donnée générique|
|-|-|
|||

# Aller plus loin

Voir [Modèle de donnée (code)](https://github.com/betagouv/Aidants_Connect_Carto/wiki/Mod%C3%A8le-de-donn%C3%A9e-(code))
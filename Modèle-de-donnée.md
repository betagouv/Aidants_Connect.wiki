## Le trouver

- en texte (Markdown): [aidants_connect_carto/apps/core/documentation/models.md](https://github.com/betagouv/Aidants_Connect_Carto/blob/master/aidants_connect_carto/apps/core/documentation/models.md)
- en code Python: [aidants_connect_carto/apps/core/models.py](https://github.com/betagouv/Aidants_Connect_Carto/blob/master/aidants_connect_carto/apps/core/models.py)

## Le générer

```
python manage.py listing_models --app core --format md --output aidants_connect_carto/apps/core/documentation/models.md
```

## Améliorations

Afficher un choice par ligne:
- https://github.com/tell-k/django-modelsdoc/issues/8
- `MODELSDOC_FIELD_WRAPPER = 'aidants_connect_carto.apps.core.documentation.custom_field_wrapper'`
# Database
Samen met de admin interface van de strapi app en door in de code te duiken, omdat strapi helemaal open-source en in javascript is kan dit, ben ik tot een paar JSON schema's gekomen waarvan het CMS zijn structuur krijgt. Hieronder zijn alle schema's met bijbehorende component/collection type naam:
```json
{
  "kind": "collectionType",
  "collectionName": "volumes",
  "info": {
    "singularName": "volume",
    "pluralName": "volumes",
    "displayName": "volume",
    "description": ""
  },
  "options": {
    "draftAndPublish": true
  },
  "pluginOptions": {},
  "attributes": {
    "intro": {
      "type": "component",
      "repeatable": false,
      "component": "content.content",
      "required": true
    },
    "chapters": {
      "type": "component",
      "repeatable": true,
      "component": "chapter.chapter"
    }
  }
}
```
Dit is het JSON schema van de volume collection type. Entries van dit type zijn, als ze gepublished zijn, beschikbaar via de api. Dit geld niet voor components deze maak je alleen aan binnen een collection type en zijn daarom niet direct beschikbaar vanuit een api endpoint
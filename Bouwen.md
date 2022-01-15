## Database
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
<br/>
```json
{
  "collectionName": "components_content_contents",
  "info": {
    "displayName": "content",
    "icon": "align-justify"
  },
  "options": {},
  "attributes": {
    "title": {
      "type": "string"
    },
    "color": {
      "type": "enumeration",
      "enum": [
        "blue",
        "green",
        "yellow",
        "orange"
      ]
    },
    "markdown": {
      "type": "richtext"
    }
  }
}
```
Dit is het schema van de component type Content.
<br/>
```json
{
  "collectionName": "components_chapter_chapters",
  "info": {
    "displayName": "chapter",
    "icon": "angle-right",
    "description": ""
  },
  "options": {},
  "attributes": {
    "intro": {
      "type": "component",
      "repeatable": false,
      "component": "content.content"
    },
    "subchapters": {
      "type": "component",
      "repeatable": true,
      "component": "subchapter.subchapter"
    }
  }
}
```
Dit is het schema van de chapter component type.
<br/>
```json
{
  "collectionName": "components_subchapter_subchapters",
  "info": {
    "displayName": "subchapter",
    "icon": "angle-double-right"
  },
  "options": {},
  "attributes": {
    "theory": {
      "type": "component",
      "repeatable": false,
      "component": "content.content"
    },
    "practice": {
      "type": "component",
      "repeatable": false,
      "component": "content.content"
    },
    "action": {
      "type": "component",
      "repeatable": false,
      "component": "content.content"
    },
    "exercise": {
      "type": "component",
      "repeatable": false,
      "component": "content.content"
    }
  }
}
```
Dit is het uiteindelijk gebouwde json schema van de subchapter component type.
Tijdens de [integratie](https://github.com/beaupd/the-startup-game-of-tones/wiki/Integreren) integreren we de json schema's op de strapi

### Iteratie 2
Het bouwen lukt en is in principe hetzelfde als bij de vorige iteratie alleen volg ik nu een [netlifyCMS](https://www.netlifycms.org/docs/nextjs/) setup guide. [Integreren](https://github.com/beaupd/the-startup-game-of-tones/wiki/Integreren)

### Iteratie 3
De syntax van de schema's zien er iets anders uit in sanity. Hieronder kan je alle uiteindelijk gebruike schema's zien:
```js
export default {
    name: 'volume',
    title: 'Volume',
    type: "document",
    fields: [
      {
        name: 'intro',
        title: 'Introduction of Volume',
	type: 'content',
      },
      {
        type: "array",
        name: "chapters",
        title: "Chapters",
        of: [{type: "chapter"}]
      }
    ]
  };
```
Dit is het schema van een volume
```js
export default {
    export default {
    name: 'chapter',
    title: 'Chapter',
    type: "object",
    fields: [
        {
            name: 'intro',
            title: 'Introduction of Chapter',
            type: 'content',
        },
        {
            type: "array",
            name: "subchapters",
            title: "Subchapters",
            of: [{ type: "subchapter" }]
        }
    ]
};
```
Dit is het schema van een chapter
```javascript
export default {
    name: 'subchapter',
    title: 'Subchapter',
    type: "object",
    fields: [
        {
            name: 'theory',
            title: 'In theory',
            type: 'content',
        },
        {
            name: 'practice',
            title: 'In practice',
            type: 'content',
        },
        {
            name: 'action',
            title: 'In action',
            type: 'content',
        },
        {
            name: 'exercise',
            title: 'In exercise',
            type: 'content',
        },
    ]
};
```
Dit is het schema van een subchapter
```javascript
export default {
    name: 'content',
    title: 'Content',
    type: 'object',
    fields: [
        {
            name: 'title',
            title: 'Side Title',
            type: 'string',
        },
        {
            name: 'color',
            title: 'Color',
            type: 'string',
        },
        {
            name: 'content',
            title: 'Content',
            type: 'markdown',
        },
    ],
};
```
Dit is het schema van de content type. Dit type schema is voor alle content onderdelen gebruikt. In de content type is er een content veld waar markdown in kan zitten. Hierin kan MDX geschreven worden, zo kunnen we alle dynamische content en interactieve componenten binnen de lesmethode handig vormgeven. [integratie](https://github.com/beaupd/the-startup-game-of-tones/wiki/Integreren)
## Database
De opdrachtgevers hebben meerdere gave complexe functies in gedachten. Zoals gebruikers met hun eigen progressie (hoe ver ze zijn in de app welk volume, chapter, subchapter en les) en eigen recordings (zelf opgenomen geluidsfragmenten bij bepaalde lessen). Hier komt een Database bij kijken. Daarnaast is de routing van de app erg complex je hebt volumes, chapters, subchapters en elke subchapter heeft 4 lessen van theory naar praktijk gericht. Om dit zo dynamisch mogelijk te maken gaan wij een CMS(content management system) gebruiken. Een zo goed als mogelijk CMS heeft een goede structuur. Omdat dit CMS erg belangrijk is voor het grootste aantal van de pagina's ga ik hiermee beginnen. Allereerst ga ik bedenken hoe de structuur van de routing is en daarna hoe de structuur binnen het CMS is. In het vorige prototype heb ik al uitgedacht wat de structuur van de routing is, maar heb ik een nogal chaotische structuur binnen het CMS hierdoor liep het hele project een beetje inefficient. Daarom ga ik nu uitdenken hoe ik een logische structuur binnen het CMS ga hanteren. 

Allereerst is hier de routing structuur van de website vanaf pages:
![Routing diagram van het project](https://github.com/beaupd/the-startup-game-of-tones/blob/main/assets/route_diagram.png)
Er zijn dus meerdere volumes, chapters per volumes en subchapters per chapter. Zoals aangegeven in het diagram. De dynamische content vanuit het CMS is alleen voor deze pagina's en Theory, Practice, Action en Exercise per subchapter. Eerst heb ik de database types bedacht die nodig zijn om een volledige structuur te maken voor deze dynamische content. Allereerst heb ik een [schets]() gemaakt. De uiteindelijke types kan je ook mooier hieronder zien:

```jsx
Content
  |- Title -> String
  |- Color -> Option(String) // Blue, Green, Yellow of Orange
  |- Markdown -> Rich Text // Markdown met jsx (MDX)

Subchapter
  |- Theory -> Content
  |- Practice -> Content
  |- Action -> Content
  |- Exercise -> Content

Chapter
  |- Intro -> Content
  |- Subchapters -> Array(Subchapter) // Een array van het type Subchapter

Volume
  |- Intro -> Content
  |- Chapters -> Array(Chapter) // Een array van het type Chapter
```
In het [Ontwerp](https://github.com/beaupd/the-startup-game-of-tones/wiki/Ontwerpen) gaan we het geanalyseerde ontwerpen om het te kunnen gebruiken binnen de strapi app.

### Iteratie 2 
Na een tijdje zoeken lijkt netlifyCMS, een goede optie omdat dit makkelijk in het bestaande project geintegreerd kan worden en binnen de static files bereikbaar is. Eerst maar even [Ontwerpen](https://github.com/beaupd/the-startup-game-of-tones/wiki/Ontwerpen).

### Iteratie 3
Na nog veel meer CMS's te hebben bekeken lijkt sanity wel een goeie oplossing. Omdat deze gratis deployment heeft en gebruik en erg toegankelijk oogt.

## Dynamische pagina's vanuit CMS
Omdat er zoveel pagina's zijn binnen de lesmethode met super diverse content hebben wij besloten om vanuit een CMS content in te laden. Maar ook laden we pagina's vanuit een CMS want die zijn ook dynamisch
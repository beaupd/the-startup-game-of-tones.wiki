## Database
De database gaan we maken met [strapi](https://strapi.io/), Strapi is een headless open-source CMS. Strapi maakt de api endpoints en de structuur, maar op de achtergrond gebruikt strapi nu sqlite als database. In de toekomst is het misschien handig om strapi te koppelen aan een database als mongodb voor de echte productie omgeving, gelukkig gaat dit heel makkelijk want alle logica ligt in strapi. Tijdens de analyseren fase hebben we helemaal uitgedacht wat de structuur is van de data binnen het CMS. Alleen werkt strapi met collection types, single types en components. Ik hoef alleen het geanalyseerde om te schrijven in een ontwerp wat strapi kan gebruiken. Dit zal ik deels doen met de handige frontend die bij het maken van een strapi app helemaal klaar voor gebruik is. Voor de content maak ik een eigen component aan met de fields zoals aangegeven in het geanalyseerde. Hetzelfde geld voor chapters en subchapters. Voor volumes maak ik een eigen collection type aan met daarin alle andere components. Hieronder zie je het geanalyseerde vertaald naar een ontwerp wat in strapi gebruikt kan worden:

```jsx
Content -> Component
  |- Title -> Text
  |- Color -> Enumeration
  |- Markdown -> Rich Text 

Subchapter
  |- Theory -> Content : Component
  |- Practice -> Content : Component
  |- Action -> Content : Component
  |- Exercise -> Content : Component

Chapter
  |- Intro -> Content : Component
  |- Subchapters -> Subchapters : Component (repeatable)

Volume
  |- Intro -> Content : Component
  |- Chapters -> Chapters : Component (repeatable)
```
Tijdens het [bouwen](https://github.com/beaupd/the-startup-game-of-tones/wiki/Bouwen) gaan we het geontwerpte bouwen op de strapi app.

### Iteratie 2 
Het ontwerp is voor nu het zelfde maar eerst gaan we het [bouwen](https://github.com/beaupd/the-startup-game-of-tones/wiki/Bouwen).

### Iteratie 3
Het ontwerp voor de schema's in sanity zijn voor nu genoeg hetzelfde en daarom maak ik geen herontwerp hiervan. [bouwen](https://github.com/beaupd/the-startup-game-of-tones/wiki/Bouwen).

## Schetsen

Omdat er in het prototype nog geen profielpagina aanwezig was heb ik een simpele schets met pen en papier gemaakt.

[[https://github.com/beaupd/the-startup-game-of-tones/blob/main/assets/20220112_144830(1).jpg|alt=Profielpagina schets | width=50% | height=50%]]


# Database
De database gaan we maken met [strapi](https://strapi.io/), Strapi is een headless open-source CMS. Strapi maakt de api endpoints en de structuur, maar op de achtergrond gebruikt strapi nu sqlite als database. In de toekomst is het misschien handig om strapi te koppelen aan een database als mongodb voor de echte productie omgeving, gelukkig gaat dit heel makkelijk want alle logica ligt in strapi. Tijdens de analyseren fase hebben we helemaal uitgedacht wat de structuur is van de data binnen het CMS. Alleen werkt strapi met collection types, single types en components. Ik hoef alleen het geanalyseerde om te schrijven in een ontwerp wat strapi kan gebruiken. Dit zal ik deels doen met de handige frontend die bij het maken van een strapi app helemaal klaar voor gebruik is. Voor de content maak ik een eigen component aan met de fields zoals aangegeven in het geanalyseerde. Hetzelfde geld voor chapters en subchapters. Voor volumes maak ik een eigen collection type aan met daarin alle andere components. Hieronder zie je het geanalyseerde vertaald naar een ontwerp wat in strapi gebruikt kan worden:

```json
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

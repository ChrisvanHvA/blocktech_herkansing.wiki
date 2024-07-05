
Om met het team een zo netjes en consistent mogelijke code te houden hebben wij een aantal regels over het schrijven van code en alles daar omheen.
Deze coding standards zijn opgesteld om de kwaliteit, leesbaarheid en onderhoud van onze code te waarborgen. 

Door de richtlijnen te volgen, kunnen we efficiënter samenwerken en ervoor zorgen dat onze code begrijpelijk en toegankelijk is voor zowel huidige als toekomstige developers.

## algemeen
- Gebruik duidelijke namen voor variabelen, functies en klassen.
- Vermijd afkortingen, tenzij het duidelijke zijn.
- probeer zoveel mogelijk comments toe te voegen, zodat de code op latere momenten makkelijk te snappen is.
- Schrijf documentatie voor alle belangrijke functies en klassen.
- Als je twee woorden wilt gebruiken bij een benaming, geef de tweede woord een hoofdletter (nieuweFunctie)
- Voer regelmatig codereviews uit met teamgenoten, zodat iedereen op een lijn blijft en we elkaars fouten kunnen spotten.


## HTML
- Gebruik zo min mogelijk `<div>`'s. Probeer hier meer semantisch correcte tags voor te gebruiken zoals `<section>` of `<article>`. [Bekijk hier een lijst van mogelijke tags](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
- Waar nodig, gebruik comments on code duidelijk te maken.
- Gebruik regelmatig formatters om code netjes te maken.
- Afbeeldingen moeten bij voorkeur zo klein mogelijk zijn. Probeer hiervoor svg's, jpg's en [WebP](https://developers.google.com/speed/webp) te gebruiken. Voor accessibility maak met voorkeur gebruik van de `<picture>` tag.

voorbeeld `<picture>` tag gebruik:
```xml
    <picture>
        <source type="image/webp" srcset="/images/user-image1.webp" />
        <source type="image/jpg" srcset="/images/user-image1.jpg" />
        <img src="/images/user-image1.jpg" alt="" />
    </picture>
```
> suggestie: converteer afbeeldingen naar webp met [XnConvert](https://www.xnview.com/en/xnconvert/)

## CSS

- Probeer css properties samen te groeperen. bijv. width en height samen, display: flex met positioning samen etc.
- Maak gebruik van CSS variables
- Groepeer css met comments, bijv. alles van navigatie bij elkaar.
- Gebruik met voorkeur EM's en percentages. geen pixels behalve misschien voor borders en shadows.
- Gebruik geen floats. Voorkeur Flexbox.
- Probeer shorthands te gebruiken voor minder code.

Voorbeeld: 
in plaats van:
```css
    background-image: url(../images/menu-open.svg);
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center;
```
gebruik je:
```css
	background: url(../images/menu-open.svg) no-repeat center;
```

## Javascript

- Gebruik ES6 syntax   
    - Arrow functions
    - let, const
- Variables moeten duidelijke namen hebben. maak gebruik van [camelCase](https://programmeerplaats.nl/camelcase/)
- Voorkeur `querySelector` over `getElementById`
- Gebruik comments voor duidelijkheid.
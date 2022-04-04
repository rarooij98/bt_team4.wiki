### Wat kan je doen met components en bundlers?

Wanneer een project groter wordt, wordt het steeds moeilijker om in één css bestand te werken. Je loopt het risico dat er conflicten ontstaan in de styling. Je moet dan veel classes en id's gaan gebruiken om verschillende delen van de applicatie te benoemen, dit kan al snel overzichtelijk worden, vooral als je samenwerkt in een team. 

Een goede manier om dit op te lossen is het gebruiken van css components. Dit houdt in dat je de applicatie opdeelt in onderdelen (de components) en voor elk onderdeel kun je aparte css schrijven. Wanneer je samenwerkt in een team waarbij elk teamlid een eigen css bestand heeft voor zijn feature, kun je deze bestanden aanroepen en laten combineren. Een bundler, zoals webpack, zorgt uiteindelijk voor het samenvoegen van alle modules tot één css bestand. Er wordt een unieke 'class name' gegenereerd in de DOM voor elke component, waardoor de scope van de css wordt gelimiteerd tot een component. Bijvoorbeeld zo: `<div class="_dXGhaRn5sCToFGGGDCh">`.

### Hoe gebruik je components en bundlers?

Wanneer je op een pagina bijvoorbeeld twee componenten hebt, Header en Content, kun je deze apart van elkaar stylen. Je kan dan aparte css bestanden aanmaken voor Header en Content: 

`Header.module.css`

`Content.module.css`

Deze kun je vervolgens importeren in index.js:

`import {HeaderCSS} from './components/Header';`

`import {ContentCSS} from './components/Content';`

Normaal gesproken zouden allebei de CSS bestanden toegepast worden, de styling voor de header zou dus ook toegepast worden op de content. Maar wanneer we op een element de geïmporteerde CSS module aanroepen, wordt alleen deze toegepast, bijvoorbeeld zo:

`<div className={HeaderCSS} > <a href="./login"> Login </a> </div>`

Om een style te schrijven die toegepast wordt op alle components kun je dit aanroepen met `:global`, bijvoorbeeld zo: `:global body {margin: 0; padding: 0;}`.

### Hoe hebben we dit toegepast op ons project?
Ons team heeft hier geen gebruik van gemaakt, want we hebben veel css hergebruikt tussen verschillende pagina's en features, en onze css is hierdoor ook nooit zo uitgebreid geworden om voor veel problemen te zorgen. We hebben bijvoorbeeld overal dezelfde styling van buttons en forms toegepast.

### Bronnen:
- H. Karakaya (2021, 9 september). How to configure CSS Modules for webpack. *LogRocket*. Geraadpleegd op 25 maart, van [https://blog.logrocket.com/how-to-configure-css-modules-webpack/](https://blog.logrocket.com/how-to-configure-css-modules-webpack/).
- Sampaio, T. (2021). Styling React Components with CSS Modules. Geraadpleegd op 2 april, van [https://www.youtube.com/watch?v=ZawAwPYrxGA](https://www.youtube.com/watch?v=ZawAwPYrxGA).
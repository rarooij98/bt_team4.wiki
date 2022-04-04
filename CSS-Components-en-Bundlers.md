### Wat kan je doen met components en bundlers?

Wanneer een project groter wordt, wordt het steeds moeilijker om in 1 css bestand te werken. Je loopt het risico dat er conflicten ontstaan in de styling. Je moet dan veel classes en id's gaan gebruiken om verschillende delen van de applicatie te benoemen, dit kan al snel overzichtelijk worden en kan moeilijk zijn als je moet samenwerken in een team.

Een goede manier om dit op te lossen is het gebruiken van css components. Dit houdt in dat je de applicatie opdeelt in onderdelen (de components) en voor elk onderdeel kun je aparte css schrijven. Er wordt een unieke 'class name' aangemaakt voor elke component, waardoor de scope van de css wordt gelimiteerd tot die component. 

Een bundler, zoals webpack, zorgt uiteindelijk voor het samenvoegen van alle modules tot 1 css bestand. Het zorgt ervoor dat we css kunnen importen in een javascript bestand met `import styles from './style.css';`. Er worden dan unieke class names gegenereerd in de DOM, bijvoorbeeld `<div class="_dXGhaRn5sCToFGGGDCh">`.

### Hoe gebruik je css components?
Om gebruik te maken van css components met je `style-loader` en `css-loader` installeren voor je project. 
Loaders vertellen webpack hoe bestanden moeten worden gewijzigd voordat ze aan de afhankelijkheidsgrafiek worden toegevoegd.



Om een style te schrijven die toegepast wordt op alle components kun je :global gebruiken, bijvoorbeeld zo: `:global body {margin: 0; padding: 0;}`.

### Waarom hebben wij het niet/wel/hoe gebruikt met ons team?
Ons team heeft hier geen gebruik van gemaakt, want we hebben veel css hergebruikt tussen verschillende pagina's en features, en onze css file is nooit te uitgebreid is geworden om voor veel problemen te zorgen. 

### Bronnen:
- H. Karakaya (2021, 9 september). How to configure CSS Modules for webpack. *LogRocket*. Geraadpleegd op 25 maart, van [https://blog.logrocket.com/how-to-configure-css-modules-webpack/](https://blog.logrocket.com/how-to-configure-css-modules-webpack/).
### Wat voor dingen kunnen we doen om de performance van de app te verbeteren?

**Lean().** <br>
We kunnen de lean() functie van mongoose gebruiken om de queries te versnellen. Deze methode returnt namelijk geen mongoose documenten (bijvoorbeeld find()) maar alleen vanilla JavaScript objecten, waardoor er minder execution time nodig is. Wij gebruiken de lean() al in sommige functies, bijvoorbeeld hier bij het filteren van de match resultaten: `const filtered = await scholen.find(query, null, options).lean();`

**Try catch en promises.** <br>
Wanneer uitzonderingen niet correct afgehandeld worden zal de app crashen en offline gaan. Daarom moet je altijd rekening houden met uitzonderingen, bijvoorbeeld door try-catch te gebruiken. In ons project hebben we dat ook gedaan, bijvoorbeeld bij het inloggen: `try { //code voor het inloggen} catch (error) {throw new Error(error)}`.

**G-zip compression.** <br>
Dit maakt je response body kleiner waardoor de web app sneller zal zijn. Want het verkort de tijd die de gebruiker nodig heeft om de gegenereerde pagina te downloaden. Om dit te gebruiken heb je de compression middleware nodig: `const compression = require('compression')`.

**Caching**. <br>
Een cache is een manier van tijdelijke opslag. Hierdoor kan je gegevens sneller ophalen dan wanneer je het telkens iets uit de hoofdbron moet ophalen, bijvoorbeeld uit een database. Dit wordt meestal gebruikt voor veelgebruikte gegevens, want deze kunnen dan steeds hergebruikt worden in plaats van dat er telkens iets opgehaald moet worden. 

**Lazy loading**. <br>
Wanneer iemand een applicatie gebruikt is niet alle informatie meteen nodig. Een afbeelding onderaan de pagina hoeft bijvoorbeeld pas geladen te worden wanneer de gebruiker naar beneden scrolt. Lazy loading zorgt ervoor dat alleen de informatie wordt geladen die de gebruiker op dat moment nodig heeft, en dit verbetert de performance. Dit is toepasbaar op code maar je zou lazy loading ook kunnen toepassen op modules, dan worden alleen de modules geladen die op dat moment nodig zijn.

### Bronnen:
- Express (z.d.). Production best practices: performance and reliability. Geraadpleegd op 25 maart 2022, van [https://expressjs.com/en/advanced/best-practice-performance.html](https://expressjs.com/en/advanced/best-practice-performance.html).
- Isaiah, A. (2021, 24 nov). 7 Ways to Improve Node.js Performance at Scale. *Appsignal*. Geraadpleegd op 25 maart 2022, van [https://blog.appsignal.com/2021/11/24/7-ways-to-improve-nodejs-performance-at-scale.html](https://blog.appsignal.com/2021/11/24/7-ways-to-improve-nodejs-performance-at-scale.html).
- Data Pilot (2019, 11 nov). How To Use Mongoose Lean. *Object Rocket*. Geraadpleegd op 25 maart 2022, van [https://kb.objectrocket.com/mongo-db/how-to-use-mongoose-lean-926](https://kb.objectrocket.com/mongo-db/how-to-use-mongoose-lean-926).
- Mongoose Docs (z.d.). Faster Mongoose Queries With Lean. Geraadpleegd op 25 maart 2022, van [https://mongoosejs.com/docs/tutorials/lean.html](https://mongoosejs.com/docs/tutorials/lean.html).
- Santa (2012, 12 okt). Gzip or not gzip. *Stack Overflow*. Geraadpleegd op 4 april 2022, van [https://stackoverflow.com/questions/3915820/gzip-or-not-gzip](https://stackoverflow.com/questions/3915820/gzip-or-not-gzip).
- Webpack (z.d.). Lazy Loading. Geraadpleegd op 4 april 2022, van [https://webpack.js.org/guides/lazy-loading/](https://webpack.js.org/guides/lazy-loading/).
- Docs Nest.js (z.d.). Lazy-loading modules. Geraadpleegd op 4 april 2022, van [https://docs.nestjs.com/fundamentals/lazy-loading-modules](https://docs.nestjs.com/fundamentals/lazy-loading-modules).
### Wat voor dingen kunnen we doen om de performance van de app te verbeteren?

**Lean().** <br>
We kunnen de lean() functie van mongoose gebruiken om de queries te versnellen. Deze methode returnt namelijk geen mongoose documenten (bijvoorbeeld find()) maar alleen vanilla JavaScript objecten, waardoor er minder execution time nodig is. Wij gebruiken de lean() al in sommige functies, bijvoorbeeld hier bij het filteren van de match resultaten: `const filtered = await scholen.find(query, null, options).lean();`

**Try catch en promises.**
Wanneer uitzonderingen niet correct afgehandeld worden zal de app crashen en offline gaan. Daarom moet je altijd rekening houden met uitzonderingen, bijvoorbeeld door try-catch te gebruiken. In ons project hebben we dat ook gedaan, bijvoorbeeld bij het inloggen: `try { //code voor het inloggen} catch (error) {throw new Error(error)}`.

**G-zip compression.** <br>
Dit maakt je response body kleiner waardoor de web app sneller zal zijn. Om dit te gebruiken heb je de compression middleware nodig: `const compression = require('compression')`.

**Caching**
Een cache is een manier van tijdelijke opslag. Hierdoor kan je gegevens sneller ophalen dan wanneer je het telkens iets uit de hoofdbron moet ophalen, bijvoorbeeld uit een database. Dit wordt meestal gebruikt voor veelgebruikte gegevens, want deze kunnen dan steeds hergebruikt worden in plaats van dat er telkens iets opgehaald moet worden. 

**Lazy loading**

**Clustering**

### Bronnen:
- https://expressjs.com/en/advanced/best-practice-performance.html
- https://blog.appsignal.com/2021/11/24/7-ways-to-improve-nodejs-performance-at-scale.html
- https://kb.objectrocket.com/mongo-db/how-to-use-mongoose-lean-926
- https://mongoosejs.com/docs/tutorials/lean.html
- https://stackoverflow.com/questions/3915820/gzip-or-not-gzip
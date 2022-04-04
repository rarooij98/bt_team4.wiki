### Wat voor dingen kunnen we doen om de performance van de app te verbeteren?

**Lean().** <br>
We kunnen de lean() functie van mongoose gebruiken om de queries te versnellen. Deze methode returnt namelijk geen mongoose documenten (bijvoorbeeld find()) maar alleen vanilla JavaScript objecten, waardoor er minder execution time nodig is. Wij gebruiken de lean() al in sommige functies, bijvoorbeeld hier bij het filteren van de match resultaten: `const filtered = await scholen.find(query, null, options).lean();`

**G-zip compression.** <br>
Dit maakt je response body kleiner waardoor de web app sneller zal zijn. Om dit te gebruiken heb je de compression middleware nodig: `const compression = require('compression')`.

**Lazy loading**

**Caching**

**Clustering**

### Bronnen:
- https://expressjs.com/en/advanced/best-practice-performance.html
- https://blog.appsignal.com/2021/11/24/7-ways-to-improve-nodejs-performance-at-scale.html
- https://kb.objectrocket.com/mongo-db/how-to-use-mongoose-lean-926
- https://mongoosejs.com/docs/tutorials/lean.html
- https://stackoverflow.com/questions/3915820/gzip-or-not-gzip
Wat voor dingen kunnen we doen om de performance van de app te verbeteren?

- Lazy loading 
- Gzip
- Caching
- Clustering
- lean() functie van mongoose gebruiken (https://kb.objectrocket.com/mongo-db/how-to-use-mongoose-lean-926)

G-zip compression.
Dit maakt je response body kleiner waardoor de web app sneller zal zijn. Om dit te gebruiken heb je de compression middleware nodig: `const compression = require('compression')`.

Sources:

- https://expressjs.com/en/advanced/best-practice-performance.html
- https://blog.appsignal.com/2021/11/24/7-ways-to-improve-nodejs-performance-at-scale.html
Error handling houdt in dat express er voor zorgt dat er bij errors een bepaald iets wordt uitgevoerd. Express heeft een vooringestelde error, dus deze hoef je niet zelf te schrijven, namelijk:

`throw new Error('voorbeeld error')`

Als je een error aanroept vanuit een asynchrone functie, moet je dit op een andere manier doen: 

```
(req, res, next)
if (err){
next(err)
}
```

je roept hier het woord `next` aan. Daardoor kan express zelf de error handling doorgeven. Dit gaat dan allemaal vanzelf. 

Error handling in express is een middleware functie. Een middleware functie houdt in dat de functie toegang heeft tot alle requests die je doorvoert in de geschreven code. Hierdoor kan express dus zien wat voor een request je doet, en waar dit dan fout gaat. 


**Bronnen:** <br>
Express error handling. (z.d.). Express. Geraadpleegd op 4 april 2022, van https://expressjs.com/en/guide/error-handling.html

Build and Understand Express Middleware through Examples. (2018, 13 september). Okta Developer. Geraadpleegd op 4 april 2022, van https://developer.okta.com/blog/2018/09/13/build-and-understand-express-middleware-through-examples#:%7E:text=Middleware%20literally%20means%20anything%20you,or%20path)%20it’s%20attached%20to.

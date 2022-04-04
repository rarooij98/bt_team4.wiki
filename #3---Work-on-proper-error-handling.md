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
Error handling houdt in dat express er voor zorgt dat er bij errors een bepaald iets wordt uitgevoerd. Express heeft een vooringestelde error, dus deze hoef je niet zelf te schrijven, namelijk:

`throw new Error('voorbeeld error')`

Als je een error aanroept vanuit een asynchrone functie, moet je dit op een andere manier doen: 

`(req, res, next)`
`if (err){`
`next(err)`
`}`


# Password Hashing 
### Waarom?
Wanneer je een web applicatie maakt die gebruikersinformatie verwerkt is het geen onverstandig idee dat je de gegevens goed indekt.
In de database bijvoorbeeld kan je zo alle gebruikers en hun wachtwoorden bekijken. Als je deze informatie als gevoelig gaat beschouwen zouden wachtwoorden in de database gehasht worden.<br>

In plaats van gevoelige informatie te versleutelen met de wetenschap dat deze op een dag kan worden ontsleuteld, is het beter om deze gevoelige gegevens te hashen omdat hashen een eenrichtingsproces is.
Zo zorg je ervoor dat de gebruikers informatie die een gebruiker aan jou toevertrouwd niet zomaar in verkeerde handen terecht kan komen.
***

## Hoe?
Voor het hashen van wachtwoorden in de database in MongoDB kan je het NPM pakketje bcryptjs gebruiken.
We kijken naar het hashen van wachtwoordgegevens met bcryptjs voordat we deze opslaan in MongoDB met Mongoose en Node.js.

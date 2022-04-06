# Password Hashing 
### Waarom?
Wanneer je een web applicatie maakt die gebruikersinformatie verwerkt is het geen onverstandig <br>
idee dat je de gegevens goed indekt.In de database bijvoorbeeld kan je zo alle gebruikers en hun <br>
wachtwoorden bekijken. Als je deze informatie als gevoelig gaat beschouwen zouden wachtwoorden in de <br>
database gehasht worden.<br> Dus voor dat de data word opgeslagen in de database word deze gehasht <br>
waardoor je dus in de database enkel een lange code die eruit kan zien als hieronder.

`"$2b$10$aaIOtM/H6Tnj0fe28xKXqe7XBdVuFsrLNyIMYSe5E8lr7iFEQ5B9a"`

Hierdoor kan dus ook degene die de database beheerd het wachtwoord niet inzien en is deze moeilijker <br>
te hacken bijvoorbeeld 

In plaats van gevoelige informatie te versleutelen met de wetenschap dat deze op een dag kan worden ontsleuteld, is het beter om deze gevoelige gegevens te hashen omdat hashen een eenrichtingsproces is.
Zo zorg je ervoor dat de gebruikers informatie die een gebruiker aan jou toevertrouwd niet zomaar in verkeerde handen terecht kan komen.
***

### Hoe?
Verscheidene bestaande NPM Packages kunnen helpen bij het hashen in jou applicatie.<br>
Hieronder doe ik kort onderzoek naar de verschillende packages om te kijken welke voor <br>
mijn case het meeste geschikt is. 

#### Optie 1 : Node-Argon2


#### Optie 2 : Bcrypt 
Bcrypt is in mijn ogen de bekendste package als het gaat om het hashen van wachtwoorden. <br>
Voor het hashen van wachtwoorden in de database in MongoDB kan je het NPM pakketje bcryptjs gebruiken.
We kijken naar het hashen van wachtwoordgegevens met bcryptjs voordat we deze opslaan in MongoDB met Mongoose en Node.js.

`npm install bcrypt`

Wel moest ik goed uitzoeken hoe het decrypten van de wachtwoorden werkte. 

#### Optie 3 : Hasha
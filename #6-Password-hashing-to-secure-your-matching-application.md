# Password Hashing 
### Waarom?
Wanneer je een web applicatie maakt die gebruikersinformatie verwerkt is het geen onverstandig <br>
idee dat je de gegevens goed indekt.In de database bijvoorbeeld kan je zo alle gebruikers en hun <br>
wachtwoorden bekijken. Als je deze informatie als gevoelig gaat beschouwen zouden wachtwoorden in de <br>
database gehasht worden.<br> Dus voor dat de data word opgeslagen in de database word deze gehasht <br>
waardoor je dus in de database enkel een lange code die eruit kan zien als hieronder.<br>

`"$2b$10$aaIOtM/H6Tnj0fe28xKXqe7XBdVuFsrLNyIMYSe5E8lr7iFEQ5B9a"`<br>

Hierdoor kan dus ook degene die de database beheerd het wachtwoord niet inzien en is deze moeilijker <br>
te hacken bijvoorbeeld 

In plaats van gevoelige informatie te versleutelen met de wetenschap dat deze op een dag kan worden ontsleuteld, is het beter om deze <br>gevoelige gegevens te hashen omdat hashen een eenrichtingsproces is.<br>
Zo zorg je ervoor dat de gebruikers informatie die een gebruiker aan jou toevertrouwd niet zomaar in verkeerde handen terecht kan komen.<br>
***

### Hoe?
Verscheidene bestaande NPM Packages kunnen helpen bij het hashen in jou applicatie.<br>
Hieronder doe ik kort onderzoek naar de verschillende packages om te kijken welke voor <br>
mijn case het meeste geschikt is. <br>

#### Optie 1 : Node-Argon2<br>
> Voor mijn onderzoek naar deze hashing methode heb ik gekeken naar hun GitHub page.<br>
> Node-Argon2 word wel hoog aangeschreven maar de wekelijkse downloads valt tegen <br>
> en staat nu op 73.939 downloads per week. Dat is het laagste van deze selectie van 3.<br>
> Toch is dit pakketje recent nog geüpdatet, vorige maand om precies te zijn.<br>
> Maar de downloads schrikken mij wel een beetje af.<br>

Voor het downloaden van Argon2 word gezegd dat je homebrew moet gebruiken. <br>
Dat zou er dan zo uit moeten zien <br>

`$ brew install gcc`<br>

`$ npm install -g node-gyp`<br>

`$ CXX=g++-6 npm install argon2`<br>

[Bron 1 - Node-Argon2](https://github.com/ranisalt/node-argon2)<br>
[Bron 2 - Npm Argon2](https://www.npmjs.com/package/argon2)<br>

#### Optie 2 : Bcrypt <br>
> Bcrypt is in mijn ogen de bekendste package als het gaat om het hashen van wachtwoorden en is de oudste. <br>
> De wekelijkse download van Bcrypt is de twee na hoogste van de 3 en staat op 909.653 downloads.<br>
> Dit pakketje is redelijk recent nog geüpdatet, 1 jaar geleden om precies te zijn.<br>

> Als je zoekt op hoe je hashen moet doen is Bcrypt het pakketje wat ze gebruiken in de voorbeelden. <br>
> Voor het hashen van wachtwoorden in de database in MongoDB kan je het NPM pakketje bcryptjs gebruiken.<br>
> We kijken naar het hashen van wachtwoordgegevens met bcryptjs voordat we deze opslaan in MongoDB met Mongoose en Node.js.<br>
> Als ik kijk naar de documentatie is dit degene die ik het beste begrijp. En bovendien is dit de gene waar ik zonodig <br>
> ook het meeste over kan vinden in voorbeelden en filmpjes etc. voor als ik ergens op vastloop.<br>
> Wel moest ik goed uitzoeken hoe het decrypten van de wachtwoorden werkte, dat was wel even moeilijk.<br>

##### Het installeren <br>

`npm install bcrypt`<br>

Door het vervolgens in je bestand te require'en kan je het gaan gebruiken in de code.<br>
Dit doe je zo!<br>

`const bcrypt = require('bcrypt');`<br>

Later in de code kan je het op deze manier toepassen.<br>
<img width="572" alt="Schermafbeelding 2022-04-11 om 03 49 48" src="https://user-images.githubusercontent.com/55765650/162651825-f16afe31-02b5-4e69-8bc1-dc6dacae1984.png"><br>

Zoals ik eerder vermeldde was het decreten van het password om weer in te loggen even zoeken.<br>
Want dat stond eigenlijk niet in de documentatie van Bcrypt en moest je apart uitzoeken.<br>

[Bron 3 - Bcrypt](https://github.com/kelektiv/node.bcrypt.js/)<br>
[Bron 4 - NPM Bcrypt](https://www.npmjs.com/package/bcrypt)<br>

#### Optie 3 : Hasha<br>
> De wekelijkse download van Hasha is de hoogste van de 3 en staat nu op 3.675.595 downloads.<br>
> Toch is deze niet zo recent geüpdatet, 2 jaar geleden om precies te zijn.<br>
> Hasha word omschreven als een hele simpele manier van Password Hashing en de download ervan<br>
> is zeker niet ingewikkeld.<br>

`$ npm install hasha`<br>

Ook hier geld dat je hem moet require'en in je bestand, dit doe je zoals hieronder. <br>

`const hasha = require('hasha');`<br>

Enkel vanaf hier vond ik de code zelf een beetje ingewikkeld worden. Ik begreep deze gewoon <br>
niet net zo goed als Bcrypt en kon hier minder over vinden. <br>

[Bron 5 - Hasha](https://github.com/sindresorhus/hasha)<br>
[Bron 6 - NPM Hasha](https://www.npmjs.com/package/hasha)<br>

***

## Mijn keuze
Mijn keuze is gevallen op [Bcrypt](https://www.npmjs.com/package/bcrypt).<br>
Dit omdat ik deze het meest logisch vond werken en ik deze het snelste snapte.<br>
Alleen het decrypten was even moeilijk maar ook daar ben ik uiteindelijk uit gekomen.<br>

Ik heb deze manier van hashen ook toegepast in de A2 applicatie.<br>
Dat ziet er dan als volgt uit:<br>

Eerst require je Bcrypt bovenin in je Javascript.<br>

`const bcrypt = require('bcrypt');`<br>

Dan zorg je dat je in je functie van registratie Bcrypt toevoegt. <br>

<img width="572" alt="Schermafbeelding 2022-04-11 om 03 49 48" src="https://user-images.githubusercontent.com/55765650/162651825-f16afe31-02b5-4e69-8bc1-dc6dacae1984.png"><br>

Als hij deze functie heeft uitgevoerd komt de data zo in je database te staan.<br>

<img width="885" alt="Schermafbeelding 2022-04-11 om 04 03 29" src="https://user-images.githubusercontent.com/55765650/162652956-018018a7-87b8-4e4b-b350-1cf718f1eac1.png"><br>

Zoals je misschien al opvalt zie je het wachtwoord niet meer in de database zoals eerder.<br>
Nu moet je hem alleen nog decrypten bij het inloggen. Want heb ingevulde wachtwoord komt <br>
nu niet meer overheen met het wachtwoord in de database.<br>

Hieronder zie je in de code dat hij de wachtwoorden recht trekt en vergelijkt. <br>
Als deze dus overeenkomen word er een session gestart en logt de gebruiker in.<br>
<img width="574" alt="Schermafbeelding 2022-04-11 om 04 05 25" src="https://user-images.githubusercontent.com/55765650/162653143-bc6b7585-2b0d-45cb-8f81-ebfffa87ec1a.png">





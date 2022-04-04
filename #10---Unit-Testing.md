Voor mijn topic heb ik research gedaan naar het testen van onze code. Met Unit Testing kan je onderdelen van je applicatie los van elkaar testen. Dit heet Unit Testing omdat je hiermee kan gaan kijken naar de kleinste onderdelen - “units” - van je code. Dit maakt het makkelijker om bugs te vinden. Het schrijven van tests voor je applicatie kan je uiteindelijk ook veel tijd en werk besparen, omdat je niet handmatig elke functie in de browser hoeft uit te proberen nadat je iets in je code hebt aangepast. 
 
### Welk testing framework kunnen we gebruiken?

Er zijn verschillende testing frameworks waarmee je een node.js app kan testen voordat je de deployment doet. Populaire frameworks zijn bijvoorbeeld Jest, Mocha, Jasmine en AVA. Volgens ‘The State of JS’ in 2020 werd Jest toen door 96% van de developers gebruikt, Mocha door 74%, Jasmine door 62% en AVA door 61%.

- Jest is een JavaScript test framework dat is ontwikkeld door Facebook. Het kan tests parallel uitvoeren, net als AVA. Het is hierdoor snel en ook heeft het veel ingebouwde functies. Nadelen zijn dat het meer dependencies nodig heeft tijdens de eerste installatie en dat het meerdere foutmeldingen weergeeft voor dezelfde fout.
- Mocha maakt gebruik van third-party assertions, mocking en spying tools zoals bijvoorbeeld de assertion library Chai. Het kan goed uitgebreid worden en ondersteunt veel verschillende libraries. Hierdoor is het erg vrij en flexibel. Dit kan wel wat extra moeite kosten tijdens het configureren.
- Jasmine bestaat al sinds 2010 en heeft hierdoor een goede community met veel documentatie, tutorials en libraries, het is daarom makkelijk te implementeren. Wel heeft het een minder uitgebreide assertion library dan bijvoorbeeld Chai en geeft het minder gebruiksvriendelijke error logs.
- AVA is minimalistisch en snel, het maakt geen gebruik van globals. Het voert tests tegelijkertijd uit, met een afzonderlijk proces voor elk testbestand. Omdat het vrij nieuw is kan het zijn dat er nog open issues zijn met dit framework.

### Hoe gebruik je een testing framework?

Voor dit project zullen we Mocha gebruiken, omdat het flexibel is om te combineren met allerlei assertion libraries, het is ook gemakkelijk om hier async functies mee te testen, en omdat we de documentatie en tutorials daarvoor heel duidelijk vinden. Om Mocha te gebruiken moet je een nieuw bestand aanmaken in je project, bijvoorbeeld met de naam ‘test.js’. Hierin moet je verwijzen naar het document dat je wil gaan testen met require: `const login = require('../login')`. 

Om iets te kunnen testen moet je de voorwaarden voor passing en failing benoemen. Hiervoor heb je assert nodig: `const assert = require('assert');`, assert bepaalt wanneer je code een succes of fail is. Bijvoorbeeld:

- `it('should return 2', () => {assert.equal(1 + 1, 2)})` returns passing, want 1+1 = 2.
- `it('should return 2', () => {assert.equal(1 + 6, 2)})` returns failing, want 1+6 != 2.

Met de assertion library van Chai kun je in plaats van `assert` ook `expect` of `should` gebruiken als je assertion style, samen met language chains om je code leesbaarder te maken zoals `a`, `be`, en `not`. Dat kan er bijvoorbeeld zo uitzien: `expect(1 + 1).to.not.equal(3)`.  

Het keyword `describe` kan gebruikt worden om een groep van regels te maken, bijvoorbeeld: `describe('Simple Test', () => { }` Hierdoor is het resultaat van de test duidelijk leesbaar in je terminal en kan je tests in groepen opdelen.

Het keyword `it` kan gebruikt worden om een enkele regel te maken, bijvoorbeeld: `it.. should return x`. 

Ten slotte voeg je mocha toe aan je package.json test script: `"scripts": {”test”:”mocha”}` Nu kun je de test aanroepen met `npm run test`. Of als je alleen een specifiek bestand wil testen voer je ook de pad naar dat test bestand in, bijvoorbeeld: `npm run test test/login.test.js`.

### Hoe kunnen we testen toepassen op ons project?

Elk onderdeel van je code waarin logica voorkomt kan in principe getest worden. Voor dit project hebben we 2 dingen getest:
1. Worden de keuzes die de gebruiker in het formulier invult correct opgeslagen in de database? We testen hier of de POST request werkt. Ook testen we of alle benodigde velden worden opgeslagen (locatie, niveau en onderwerp veld). De test is failing in het geval dat de POST request niet gedaan kan worden of wanneer er een veld mist.

Op deze manier testen we dat:

![](images/postroute.PNG)

Op dit moment is de test passing. In de database zie je inderdaad dat er een document wordt gepost:
![](images/testdoc.PNG)

2. Op dezelfde manier kunnen we ook de GET routes testen, in dit geval hebben we de GET route voor het login formulier getest.
Op deze manier testen we dat: <br>

![](images/getroute.PNG)

Zo zie je in de terminal dat de test is geslaagd, de login pagina kan worden opgehaald: <br>

![](images/loginpass.PNG)

Om dit soort requests naar de database te kunnen testen hadden ook `chai-http` nodig, waarmee je http apps kan testen. `chai-http` biedt een interface voor live integratietests met `supertest`. Een integratietest is net iets anders dan een unit test, een integratietest test namelijk niet alleen een op zichzelf staande functie maar een functie die afhankelijk is van een andere functie of connectie. Maar aangezien ons project voornamelijk uit functies bestaat die geschikt zijn voor integratietests hebben we zo'n soort test geschreven. Na het schrijven van deze tests hoeven we bijvoorbeeld niet meer na elke POST request de MongoDB database te checken of het is gelukt. 

### Bronnen:

- Chinda, G. (2020, 13 november). Mocha.js, the JavaScript test framework: A tutorial. *LogRocket.* Geraadpleegd op op 23 maart 2022, van [https://blog.logrocket.com/a-quick-and-complete-guide-to-mocha-testing-d0e0ea09f09d/](https://blog.logrocket.com/a-quick-and-complete-guide-to-mocha-testing-d0e0ea09f09d/).
- Greif, S. & Benitte, R. (2021, 13 januari). State of JS 2020. *State of JS.* Geraadpleegd op 22 maart 2022, van [https://2020.stateofjs.com/en-US/](https://2020.stateofjs.com/en-US/).
- Kithome, J. (2021, 12 februari). Comparing Node.js unit testing frameworks. *LogRocket*. Geraadpleegd op 22 maart 2022, van [https://blog.logrocket.com/the-best-unit-testing-frameworks-for-node-js/](https://blog.logrocket.com/the-best-unit-testing-frameworks-for-node-js/).
- Serverless Guru (2019, 21 oktober). How to Unit Test with NodeJS? *Medium.* Geraadpleegd op 22 maart 2022, van [https://medium.com/serverlessguru/how-to-unit-test-with-nodejs-76967019ba56](https://medium.com/serverlessguru/how-to-unit-test-with-nodejs-76967019ba56).
- Testim (2021, 20 augustus). Node.js Unit Testing: Get Started Quickly With Examples. *Testim*. Geraadpleegd op 23 maart 2022, van [https://www.testim.io/blog/node-js-unit-testing-get-started-quickly-with-examples/#:~:text=Node.-,js Unit Testing%3A Get Started Quickly With Examples,of code in your application](https://www.testim.io/blog/node-js-unit-testing-get-started-quickly-with-examples/#:~:text=Node.-,js%20Unit%20Testing%3A%20Get%20Started%20Quickly%20With%20Examples,of%20code%20in%20your%20application).
- Garuba, O.M. (2017, 14 april). All You Need to Know About Integration Testing: SuperTest, Mocha, and Chai. *Codementor*. Geraadpleegd op 2 april 2022, van [https://www.codementor.io/@olatundegaruba/integration-testing-supertest-mocha-chai-6zbh6sefz](https://www.codementor.io/@olatundegaruba/integration-testing-supertest-mocha-chai-6zbh6sefz).
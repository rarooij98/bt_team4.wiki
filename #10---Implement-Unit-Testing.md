Voor mijn topic heb ik research gedaan naar Unit Testing. Met Unit Testing kan je onderdelen van je applicatie los van elkaar testen. Het heet Unit Testing omdat je hiermee kan gaan kijken naar de kleinste onderdelen - “units” - van je code. Dit maakt het makkelijker om bugs te vinden. Het schrijven van tests voor je applicatie kan je uiteindelijk ook veel tijd en werk besparen, omdat je niet handmatig elke functie in de browser hoeft uit te proberen nadat je iets in je code hebt aangepast. 
 
### Welk testing framework kunnen we gebruiken?

Er zijn verschillende testing frameworks waarmee je een node.js app kan testen voordat je de deployment doet. Populaire frameworks zijn bijvoorbeeld Jest, Mocha, Jasmine en AVA. Volgens ‘The State of JS’ in 2020 werd Jest toen door 96% van de developers gebruikt, Mocha door 74%, Jasmine door 62% en AVA door 61%.

- Jest is een JavaScript test framework dat is ontwikkeld door Facebook. Het kan tests parallel uitvoeren, net als AVA. Het is hierdoor snel en ook heeft het veel ingebouwde functies. Nadelen zijn dat het meer dependencies nodig heeft tijdens de eerste installatie en dat het meerdere foutmeldingen weergeeft voor dezelfde fout.
- Mocha maakt gebruik van third-party assertions, mocking en spying tools zoals bijvoorbeeld Chai. Het kan goed uitgebreid worden en ondersteunt veel verschillende libraries. Hierdoor is het erg vrij en flexibel. Dit kan wel wat extra moeite kosten tijdens het configureren.
- Jasmine bestaat al sinds 2010 en heeft hierdoor een goede community met veel documentatie, tutorials en libraries, het is daarom makkelijk te implementeren. Wel heeft het een minder uitgebreide assertion library dan bijvoorbeeld Chai en geeft het minder gebruiksvriendelijke error logs.
- AVA is minimalistisch en snel, het maakt geen gebruik van globals. Het voert tests tegelijkertijd uit, met een afzonderlijk proces voor elk testbestand. Omdat het vrij nieuw is kan het zijn dat er nog open issues zijn met dit framework.

### Hoe gebruik je een testing framework?

Voor dit project zullen we Mocha met Chai gebruiken. Om Mocha te gebruiken moet je een nieuw bestand aanmaken in je database, bijvoorbeeld met de naam ‘test.js’. Hierin moet je verwijzen naar het document dat je wil gaan testen met require: `const login = require('../login')`. 

Om iets te kunnen testen moet je de voorwaarden voor passing en failing benoemen. Hiervoor heb je assert nodig: `const assert = require('assert');`, assert bepaalt wanneer je code een succes of fail is. Bijvoorbeeld:

- `it('should return 2', () => {assert.equal(1 + 1, 2)})` returns passing, want 1+1 = 2.
- `it('should return 2', () => {assert.equal(1 + 6, 2)})` returns failing, want 1+6 != 2.

Het keyword `describe` kan gebruikt worden om een groep van regels te maken, bijvoorbeeld: `describe('Simple Test', () => { }` Hierdoor is het resultaat van de test ook duidelijk leesbaar in je terminal.

Het keyword `it` kan gebruikt worden om een enkele regel te maken, bijvoorbeeld: `it.. should return x`. 

Dan voeg je mocha toe aan je package.json test script: `"scripts": {”test”:”mocha”}` Nu kun je de test aanroepen met `npm run test`. Of als je alleen een specifiek bestand wil testen voer je ook de pad naar dat test bestand in, bijvoorbeeld: `npm run test test/login.test.js`.

Daarnaast kan je ook Chai gebruiken om een test te schrijven in zinnen die wat makkelijker te lezen zijn, bijvoorbeeld: `expect(1 + 1).to.equal(2)`. 

### Hoe kunnen we Unit Testing toepassen op ons project?

Elk onderdeel van je code waarin logica voorkomt kan in principe getest worden. Wij kunnen bijvoorbeeld testen schrijven voor deze onderdelen:

- Wordt de error regel weergeven wanneer er geen matches gevonden kunnen worden?
- Wordt voor elke school die voldoet aan de filters een lijstje met info aangemaakt op de resultaten pagina?
- Wordt de sessie correct gestart/beëindigd?
- Wordt de gebruiker correct geregistreerd en/of ingelogd?

### Bronnen:

- Chinda, G. (2020, 13 november). Mocha.js, the JavaScript test framework: A tutorial. *LogRocket.* Geraadpleegd op op 23 maart 2022, van [https://blog.logrocket.com/a-quick-and-complete-guide-to-mocha-testing-d0e0ea09f09d/](https://blog.logrocket.com/a-quick-and-complete-guide-to-mocha-testing-d0e0ea09f09d/).
- Greif, S. & Benitte, R. (2021, 13 januari). State of JS 2020. *State of JS.* Geraadpleegd op 22 maart 2022, van [https://2020.stateofjs.com/en-US/](https://2020.stateofjs.com/en-US/).
- Kithome, J. (2021, 12 februari). Comparing Node.js unit testing frameworks. *LogRocket*. Geraadpleegd op 22 maart 2022, van [https://blog.logrocket.com/the-best-unit-testing-frameworks-for-node-js/](https://blog.logrocket.com/the-best-unit-testing-frameworks-for-node-js/).
- Serverless Guru (2019, 21 oktober). How to Unit Test with NodeJS? *Medium.* Geraadpleegd op 22 maart 2022, van [https://medium.com/serverlessguru/how-to-unit-test-with-nodejs-76967019ba56](https://medium.com/serverlessguru/how-to-unit-test-with-nodejs-76967019ba56).
- Testim (2021, 20 augustus). Node.js Unit Testing: Get Started Quickly With Examples. *Testim*. Geraadpleegd op 23 maart 2022, van [https://www.testim.io/blog/node-js-unit-testing-get-started-quickly-with-examples/#:~:text=Node.-,js Unit Testing%3A Get Started Quickly With Examples,of code in your application](https://www.testim.io/blog/node-js-unit-testing-get-started-quickly-with-examples/#:~:text=Node.-,js%20Unit%20Testing%3A%20Get%20Started%20Quickly%20With%20Examples,of%20code%20in%20your%20application).
- https://www.youtube.com/watch?v=r9HdJ8P6GQI
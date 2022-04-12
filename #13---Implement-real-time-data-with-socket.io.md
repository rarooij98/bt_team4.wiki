Mijn topic ging eigenlijk hand in hand met mijn feature of toekomstige feature. Mijn feature was een messagebord die de mogelijkheid zou moeten geven om met elkaar te kunnen chatten. Socket.io gaf deze mogelijkheid. Socket.IO geeft de mogelijkheid om te communiceren tussen de client en de server. Hier kun je een room mee aanmaken en als 2 clients hier aan connecten is communicatie mogelijk.
 
### Hoe wil ik socket.io implementeren?
De bedoeling van onze app is dat je kunt inloggen en op basis van bepaalde voorkeuren een lijst met matches krijgt van scholen die bij de voorkeuren passen. Daarna zou je dan de mogelijkheid moeten krijgen om in contact te komen met deze opleidingen. Bij het klikken op een van deze opleidingen zou er een roomid moeten worden meegegeven en deze geeft toegang tot een chatroom waar je samen met andere vragen kunt stellen aan een mod van de school. 

### Toepassen
Je begint natuurlijk met:
```
npm install socket.io
```

Hierna moet socketio nog required worden in de server.js. Hier kun je ook gelijk een http server opzetten - wat nodig is om socket te gebruiken

Door middel van emits kun je berichten laten weergeven. Hier word naar geluisterd 

Door middel van een form waar gebruik van maak kan de gebruiker via een input veld content typen en versturen

Deze wordt dan teruggestuurd, zodat een andere gebruiker het kan zien.




### Bronnen:
* https://socket.io/docs/v4/
* https://www.youtube.com/watch?v=jD7FnbI76Hg&t=1741s

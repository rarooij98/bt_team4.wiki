Mijn topic ging eigenlijk hand in hand met mijn feature of toekomstige feature. Mijn feature was een messagebord die de mogelijkheid zou moeten geven om met elkaar te kunnen chatten. Socket.io gaf deze mogelijkheid. Socket.IO geeft de mogelijkheid om te communiceren tussen de client en de server. Hier kun je een room mee aanmaken en als 2 clients hier aan connecten is communicatie mogelijk.
 
### Hoe wil ik socket.io implementeren?
De bedoeling van onze app is dat je kunt inloggen en op basis van bepaalde voorkeuren een lijst met matches krijgt van scholen die bij de voorkeuren passen. Daarna zou je dan de mogelijkheid moeten krijgen om in contact te komen met deze opleidingen. Bij het klikken op een van deze opleidingen zou er een roomid moeten worden meegegeven en deze geeft toegang tot een chatroom waar je samen met andere vragen kunt stellen aan een mod van de school. 

### Toepassen
Je begint natuurlijk met:
```
npm install socket.io
```

Hierna moet socketio nog required worden in de server.js. Hier kun je ook gelijk een http server opzetten - wat nodig is om socket te gebruiken

<img width="510" alt="Screenshot 2022-04-12 at 4 10 35 AM" src="https://user-images.githubusercontent.com/90356313/162865228-78824984-bea0-4b75-9a5e-45dcd405dec2.png">

Door middel van emits kun je berichten laten weergeven. Hier word naar geluisterd door de listeners. Die worden als volgt gebruikt. 
```
// emit opzetten
socket.emit(event, message)

// listener
socket.on(event, (message) => {
	function
});
```
<img width="490" alt="Screenshot 2022-04-12 at 4 10 46 AM" src="https://user-images.githubusercontent.com/90356313/162865315-9ee3852e-39a0-4785-a189-8870074488a8.png">

Door middel van een form waar gebruik van maak kan de gebruiker via een input veld content typen en versturen.
preventDefault() zorgt ervoor dat de form niet submit wordt en een andere pagina laadt. 

<img width="342" alt="Screenshot 2022-04-12 at 4 07 32 AM" src="https://user-images.githubusercontent.com/90356313/162865270-859b45e1-42a8-4102-b59a-f0d1d1d48b6f.png">

Deze wordt dan teruggestuurd, zodat een andere gebruiker het kan zien.
<img width="433" alt="Screenshot 2022-04-12 at 4 07 37 AM" src="https://user-images.githubusercontent.com/90356313/162865376-a436e6a7-92f6-4050-9d48-6b21304e1a53.png">

### Bronnen:
* https://socket.io/docs/v4/
* https://www.youtube.com/watch?v=jD7FnbI76Hg&t=1741s

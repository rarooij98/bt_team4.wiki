Ik was een van de vier die voor de A1 / individuele feature een registreer en login functie had gemaakt. Om nog iets extra's toe te voegen heb ik ervoor gekozen om een Google login te maken en hier de passport.js aan te hangen. 

Iets als passport heb je eigenlijk bij alle webapplicaties wel nodig. Stel ik pak mijn inlog en registreer functie van de A1. Als ik op de inlogpagina zit hoef ik niet persee in te loggen om op de volgende pagina te komen. Je kan in de navigatie bar navigeren naar een andere pagina en dan kan je de login ontwijken! Dit wil je natuurlijk niet en daarom is er zoiets als passport wat de pagina's in feiten beschermd. Als je passport gebruikt bijvoorbeeld bij het inloggen in je account, en je zit in de url /account dan kan je er hoe dan ook niet in komen. Alleen als je inlogt. 

### Google OAuth 2.0
Met deze strategie kan je authenticatie met Google toevoegen in je applicatie. Je kan de Google authenticatie aansluiten op Passport. De strategie van Google OAuth 2.0 verifieert gebruikers met een Google-account en OAuth 2.0-tokens. De strategie gebruikt een callback, die oproepen doet voor de gebruiker. En er zijn opties voor het specificeren van een client-ID, clientgeheim en callback-URL.

De configuratie

```
var passport = require('passport');
var GoogleStrategy = require( 'passport-google-oauth2' ).Strategy;
require('dotenv').config()

passport.use(new GoogleStrategy({
    clientID: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    callbackURL: "http://localhost:8000/google/callback",
    passReqToCallback: true
  },
  function(request, accessToken, refreshToken, profile, done) {
    return done(null, profile);
  }
));
```

Gebruik paspoort.authenticate(), met vermelding samen met google om te verifiëren.

```
app.get('/auth/google',
  passport.authenticate('google', { scope:
      [ 'email', 'profile' ] }
));

app.get( '/auth/google/callback',
    passport.authenticate( 'google', {
        successRedirect: '/auth/google/success',
        failureRedirect: '/auth/google/failure'
}));
```
### Passport
Passport is authenticatie-middleware voor Node.js. Extreem flexibel en modulair, Passport kan toegevoegd worden aan op Express webapplicaties. Je kan veel strategieën gebruiken voor authenticatie. Dit kan bijvoorbeeld met een gebruikersnaam en wachtwoord, maar ook met social media accounts zoals Facebook, Twitter en meer.

Van alle sites voor documentatie van packages is dit de eerste die ik tegenkom die ik ook echt overzichtelijk is en een duidelijke documentatie heeft. Het is heel erg tot the point met hoe je een strategie moet opzetten en hoe je deze kan gebruiken. Je wordt niet meteen overladen met informatie je waarschijnlijk niet eens gaat gebruiken. Alleen de dingen staan er die je altijd nodig zal hebben. Ik vind het een fijne site, omdat ik nog niet veel ervaring heb en eerst goed de basis wil snappen voordat ik allemaal andere dingen erbij haal. 



## Stappen

1. Het eerste wat ik heb gedaan is in de bestaande login een knop gemaakt die verwijst naar de Google login. Deze heb ik met basis styling gemaakt met een link erin. 

2. Daarna ben ik bezig geweest met het maken van de inlog in Google. Door middel van de passport.js site en youtube tutorials ben ik deze gaan maken. Ik heb de Google strategie opgezocht en deze gekopieerd in een apart js bestand die dient als configuratie. Om een connectie te krijgen met Google heb ik een credential / client id aangemaakt die je in je .env kan zetten om een Google login te krijgen. 

Dit was best goed te doen. De documentatie op de passport.js site was heel duidelijk welke code je moest hebben om een connectie te maken. Volgens een tutorial heb ik gevolgd hoe je een credential aanmaakt en dit was eigenlijk helemaal niet lastig. Toen ik de client id van credential in mijn .env had gezet werkte dit eigenlijk wel meteen. Het inloggen in je browser met je Google account was goed te doen. 

3. Daarna ben ik bezig geweest met het redirecten van welke pagina je krijgt als je met je Google bent ingelogd en het toe voegen van passport.js aan deze pagina. Dit was wel heel lastig. Ik heb het voor elkaar gekregen dat je authenticatie nodig hebt om op de pagina te komen nadat je bent ingelogd. Als je niet bent ingelogd en via url bar naar de pagina navigeert, dan laat hij hem niet zien. Als je inlogd laat hij wel de pagina zien.

Het probleem waar ik mee zat en eigenlijk nu nog steeds mee zit het na het inloggen fout gaat. Als ik naar de home pagina ga, kan ik op de button klikken en die verwijst mij naar de Google login. Ik kan inloggen met mijn Google account, maar vanaf hier gaat het fout. Als ik ben ingelogd dan krijg ik de error in de browser en in de terminal: Failed to obtain access token.

Vrijdag op school kreeg ik deze error en heb ik gekeken hoe ik dit moest oplossen, maar dit was niet gelukt. In het weekend ben ik er nog een keer naar gaan kijken en toen had ik het opgelost. Ik had mijn goede code gepushed naar de branche waar alleen ik in werk. Nu ben ik na het weekend weer op school en krijg ik precies dezelfde error terwijl er niets is veranderd.

## Bronnen
* [https://www.passportjs.org](https://www.passportjs.org)
* [https://www.passportjs.org/packages/passport-google-oauth2/](https://www.passportjs.org/packages/passport-google-oauth2/)
* [https://console.cloud.google.com/apis/credentials](https://console.cloud.google.com/apis/credentials)
* [https://developers.google.com/identity/protocols/oauth2](https://developers.google.com/identity/protocols/oauth2)
* [https://www.youtube.com/watch?v=Q0a0594tOrc&list=WL&index=5&t=1079s](https://www.youtube.com/watch?v=Q0a0594tOrc&list=WL&index=5&t=1079s)
* [https://stackoverflow.com/questions/21129989/internaloautherror-failed-to-obtain-access-token](https://stackoverflow.com/questions/21129989/internaloautherror-failed-to-obtain-access-token)
* [https://www.youtube.com/watch?v=-RCnNyD0L-s&list=WL&index=1](https://www.youtube.com/watch?v=-RCnNyD0L-s&list=WL&index=1)
* [https://www.youtube.com/watch?v=o9e3ex-axzA&t=296s](https://www.youtube.com/watch?v=o9e3ex-axzA&t=296s)
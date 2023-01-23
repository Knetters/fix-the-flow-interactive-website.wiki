## 📯 Inhoud
* Analyseren
* Ontwerpen
* Bouwen
* Testen 
* Integreren

## 📯 Analyseren
Het was de bedoeling dat je een animatie aan je project toevoegt. Ik wilde graag dat het inlog scherm naar boven bewoog wanneer je je gebruikers naam en wachtwoord correct invult. Ik wil ook de informatie kaartjes aan de cirkels op de kaart linken.

## 📯 Ontwerpen
Het login scherm was al ontworpen en ik wilde dat het omhoog schoof wanneer je op de submit knop drukt. Dit ga ik doen door middel van een `translateY(-100vh);` Wanneer een gebruiker op een gemarkeerde cirkel op de kaart klikt wordt er het bijbehorende informatie vakje getoond met een animatie in het scherm (de animatie bestaat al).

![IMG_5836](https://user-images.githubusercontent.com/60781257/213994500-11f5cb72-facb-46f2-aefe-86fba76660b6.jpeg)

De cirkel die hier staat moest linken naar dit element.

<img width="312" alt="Screenshot 2023-01-23 at 09 34 15" src="https://user-images.githubusercontent.com/60781257/213996211-e329fa8f-9abb-41b1-a6b7-2a003d9e09e5.png">

Dit ga ik doen met JavaScript.

## 📯 Bouwen
Het bouwen ging in het begin heel snel. Ik had al een goed idee omdat ik snel was begonnen met schetsen. Ik had een losse info.html pagina en dat heb ik later met Milan samengevoegd tot een index.html pagina met daarbinnen een slider waar de info in staat. Daarna ben ik bezig geweest met de kaart van de index pagina. 

Dit is hoe een info tab er uit ziet in html:
```
            <section id="1" class="slide">
                <div class="preview-tab">
                    <img class="preview-img" id="details-map" src="./assets/Foto_02.jpg">
                </div>
                <div class="info-tab">
                    <div class="header-content">
                        <div class="content-row">
                            <div class="info-item">
                                <p><span class="smart-funtcion">Parkeren</span></p>
                            </div>
                            <div class="info-item right">
                                <p><span>
                                        <button class="close-button js-more-info"><i class="fa fa-remove"></i></button>
                                    </span>
                                </p>
                            </div>
                        </div>
                        <h2 class="smart-title">Tijn</h2>
                        <p class="smart-city"><i class="fa fa-map-marker" aria-hidden="true"></i> Twijnstraat 26, Utrecht</p>
                    </div>
                    <div class="gray-back">
                        <div class="content-row">
                            <div class="info-item">
                                <p class="info-title">Gebruikt</p>
                                <p class="info-content">48%</p>
                            </div>
                            <div class="info-item">
                                <p class="info-title">Grootte</p>
                                <p class="info-content">1,5 plek</p>
                            </div>
                            <div class="info-item">
                                <p class="info-title">Tijden</p>
                                <p class="info-content">07:00 - 17:00</p>
                            </div>
                        </div>
                    </div>
                    <div class="info-text-row">
                        <p class="info-title">Beschrijving</p>
                        <p class="info-content">Eerste Smart Zone in Nederland</p>
                    </div>
                    <div class="button-row">
                        <a class="route-link" href="https://www.google.com/maps/dir//Twijnstraat+26,+3511+ZL+Utrecht/@52.0830209,5.1235336,17z/data=!4m17!1m7!3m6!1s0x47c66f5709453a2d:0xeddeff6c8e693f0a!2sTwijnstraat+26,+3511+ZL+Utrecht!3b1!8m2!3d52.0830209!4d5.1235336!4m8!1m0!1m5!1m1!1s0x47c66f5709453a2d:0xeddeff6c8e693f0a!2m2!1d5.1235336!2d52.0830209!3e3"><button class="route-btn">route</button></a>
                        <button class="locate-btn" onClick="javascript:locateSmartzone1();"><i class="fa fa-location-arrow"></i></button>
                    </div>
                </div>
            </section>
```

Ik gebruik [Leafletjs](https://leafletjs.com/) om een dynamische kaart te tonen op de pagina. Dit ben ik gaan gebruiken nadat google maps geen optie meer was. Je hebt tegenwoordig een API key nodig van google en dat kost geld, ook voor studenten. Binnen leaflet.js kan je een kaart toevoegen en die zo stylen dat hij op de achtergrond komt te staan. Je kan markers en pop-ups toevoegen en je kan de kaart naar verschillende locaties sturen. Het enige nadeel is dat je niet alle vrijheid hebt om de kaart op te maken met een eigen thema. Dit is de reden dat we eerst google maps wilde gebruiken.

Ik heb met javascript er voor kunnen zorgen dat de kaart naar je huidige locatie gaat en dat eventuele elementen die over de kaart heen komen te staan verdwijnen. Dit heb ik gedaan door middel van deze code in javascript:
```
function closeSlide() {
    if (ondergrond.classList.contains("active")) {
        
        ondergrond.classList.toggle("active")
        slide.classList.toggle("active")  
        box.classList.toggle("active")
        gradient.classList.toggle("active")
        flecxon.classList.toggle("active")
    }
}
```
Ik heb de markers op de kaart ook kleuren gegeven aan de hand van de functie van de smartzone. De kleuren heb ik in variables gezet boven aan het `map.js` bestand:
```
var parkeren = "#524dd0"
var recreatie = "#00998f"
var ladenEnLossen = "#00ffec"
var deelmobiliteit = "#84389e"
```

Ik wilde heel graag pop-ups met informatie op de markers van de smartzones hebben. Uiteindelijk heb ik een hele andere manier van markers plaatsen moeten gebruiken om de pop-ups vast te zetten aan de markers. Uiteindelijk ziet een pop-up er nu zo uit:

![](https://user-images.githubusercontent.com/60781257/195634924-e80f18bf-1f7c-44e8-93fb-cf692017a7ab.png)


## 📯 Testen
Tijdens het testen heb ik een schermbreedte van 390 pixels aangehouden omdat dit het meest lijkt op mijn eigen telefoon. Vaak zagen er dingen niet zo uit als ze in het responsive scherm van google chrome waren. Op je eigen telefoon was de positie van een hoop elementen toch een beetje anders. Je kon de website ook alleen maar testen door hem te pushen naar github-pages.

Achteraf wilde we toch een ander thema van de kaart omdat het er een beetje saai uit zag anders. Nu heeft de kaart wat meer kleur in de plaats van zwart-wit en de straatnamen zijn zichtbaar. Ik heb ook een hele hoop in de inspector zitten testen welke z-index nu hoger stond dan de andere omdat knoppen niet klikbaar waren.

## 📯 Integreren
Via github ben ik in mijn eigen bestand gaan werken. Daarna heb ik het met Milan gecombineerd. Doormiddel van stackoverflow heb ik heel veel informatie over de leaflet.js kaarten kunnen vinden. 
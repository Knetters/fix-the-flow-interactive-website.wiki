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
Het bouwen ging in het begin heel snel. Ik had al een goed idee omdat ik snel was begonnen met schetsen. De login animatie was snel klaar en is in een regel gelukt. Het koppelen met de cirkels op de kaart ging wel moeizaam. Ik moest heel veel JavaScript gebruiken om het te laten werken.

Ik heb een functie aan mijn marker toegevoegd die linkt naar de functie die de informatie tab inlaad.

`var smartLocation1 = L.circle([52.083010, 5.123620], { color: parkeren, fillOpacity: 0.5, radius: 10 }).addTo(map).on('click', function() {`
  `loadInfoTab(1)`
`});`

Met de parameter die je mee geeft zeg je welke info tab je moet inladen. Dit kan je koppelen een de marker. 

Zo ziet de loadInfoTab() functie er uit:

`function loadInfoTab(Id) {`
  `var insertedContent = document.querySelector(".insertedContent");`
  `if(insertedContent) {`
    `insertedContent.parentNode.removeChild(insertedContent);`
  `}`
  
  `fetch("https://knetters.github.io/coding-the-curbs/scripts/smartzones.json")`
  `.then(res => res.json())`
    `.then(data => {`
      `data.forEach(smartzone => {`
        `console.log(smartzone);`
        `if (smartzone.smartzoneId == Id) {`
          
          `desktop_tabEl.insertAdjacentHTML("afterend", ``
          `<div class="desktop-info-box insertedContent">`
            `<h2>${smartzone.name} <span class="status-marker ${smartzone.status}"><i class="fa fa-circle"></i></span></h2>`
            `<p class="description">${smartzone.description}</p>`
          `<div class="button-row">`
            `<a id="selectItem" class="route-link" href="https://www.google.com/maps/dir//${smartzone.location}" target="_blank"><button class="route-btn">Route</button></a>`
          `</div>`
            `<div class="content-row">`
              `<div class="info-item item1">`
                `<p class="info-icon"><img class="icon-sizing" src="./assets/iconeninfo-02.png" alt="Groote van de plek"></p>`
                `<p class="info-content">${smartzone.size}</p>`
              `</div>`
            `<div class="info-item item2">`
              `<p class="info-icon"><img class="icon-sizing" src="./assets/iconeninfo-01.png" alt="Percentage gebruikt"></p>`
              `<p class="info-content">${smartzone.utilization}</p>`
            `</div>`
            `<div class="info-item item3">`
              `<p class="info-icon"><img class="icon-sizing" src="./assets/iconeninfo-03.png" alt="Tijden actief"></p>`
              `<p class="info-content">${smartzone.time}</p>`
            `</div>`
          `</div>`
            `<p class="info-title-top better-margin">Locatie</p>`
            `<p class="desk-box">${smartzone.location}<br>${smartzone.town}. Nederland</p>`
            `<p class="info-title-top">Functie</p>`
            `<p class="desk-box">${smartzone.function}</p>`
            `<div class="button-cointainer-height">`
              `<div class="bottom-button-row">`
                `<button name="Terug knop" class="back-btn" onClick="goBack()">Terug</button>`
                `<button name="Reserveren" class="reserve-button" onClick="toggleReserveMenu()">Reserveren</button>`
              `</div>`
            `</div>`
          `</div>`
        ``);`
      `};`
    `});`
  `});`
`}`


## 📯 Testen
Tijdens het testen heb ik een schermbreedte van 390 pixels aangehouden omdat dit het meest lijkt op mijn eigen telefoon. Vaak zagen er dingen niet zo uit als ze in het responsive scherm van google chrome waren. Op je eigen telefoon was de positie van een hoop elementen toch een beetje anders. Je kon de website ook alleen maar testen door hem te pushen naar github-pages.

Achteraf wilde we toch een ander thema van de kaart omdat het er een beetje saai uit zag anders. Nu heeft de kaart wat meer kleur in de plaats van zwart-wit en de straatnamen zijn zichtbaar. Ik heb ook een hele hoop in de inspector zitten testen welke z-index nu hoger stond dan de andere omdat knoppen niet klikbaar waren.

## 📯 Integreren
Via github ben ik in mijn eigen bestand gaan werken. Daarna heb ik het met Milan gecombineerd. Doormiddel van stackoverflow heb ik heel veel informatie over de leaflet.js kaarten kunnen vinden. 
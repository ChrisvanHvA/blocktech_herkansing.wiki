## Browser api-Fullscreen

Gamers gebruiken vaak een 65% keyboard. Deze kleinere toetsenborden hebben één nadeel: de F1-12 toetsen zijn lastig te bereiken.
Dat kan vervelend zijn als je snel iets wilt doen, zoals fullscreen gaan in je browser. 

![image](https://github.com/ChrisvanHvA/blocktech_herkansing/assets/90341211/64e23ef5-24d5-4b47-9318-da3a38dc0c98)


Daarom heb ik een handige browser API in mijn applicatie ingebouwd. Hiermee kun je simpelweg op de Enter-toets drukken om fullscreen te gaan. Super handig en je hoeft niet meer te zoeken naar die moeilijk te bereiken toetsen!

De API heb ik [Hier gevonden](https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API/Guide). Gamers gaan best vaak fullscreen als ze gefocused willen zijn, en de mogelijkheid om dit met een toestdruk te doen (voor het geval dat ze geen makkelijk bereikbare F-toetsen hebben) leek mij een goede oplossing.

``
//luistert of er op escape is geclicked en voert daarna de functie toggleFullscreen uit
document.addEventListener(
  "keydown",
  (e) => {
    if (e.key === "Enter") {
      fullscreenMode();
    }
  },
  false,
);
// functie kijkt of de applicatie al fullscreen is, zo niet enabled hij het.
function fullscreenMode() {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen();
  } else if (document.exitFullscreen) {
    document.exitFullscreen();
  }
}
``

Om de ervaring te verbeteren, had ik ook een versie gemaakt die in de localstorage opslaat of je fullscreen bent, en je dan fullscreen houd als je van pagina's wisselt. alleen mag dit niet van browsers, je krijgt dan de error 'API can only be initiated by a user gesture'.
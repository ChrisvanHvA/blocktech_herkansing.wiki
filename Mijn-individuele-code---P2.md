# versie 2

Voor de tweede versie heb ik de code uitgebreid en opgeschoont, alle bestanden waarin ik gewerkt heb zijn terug te vinden in de Readme.
Mijn originele code paste helaas niet goed tussen de features die mijn mede studenten in mijn team hadden dus heb ik een nieuwe feature gemaakt die de matches ophaalt aan de gebruiker laat zien.
<img src="https://user-images.githubusercontent.com/90341211/163141644-488f2441-4b09-4246-9275-0887f2087713.png"

Met handlebars worden alle partials opgehaald, deze vormen de layout voor de website.
de If/else statements zorgen ervoor dat wanneer er geen data is om te displayen, er ook nog een zero state is 
die de gebruiker onderweg helpt met het maken van matches.

<img src="https://user-images.githubusercontent.com/90341211/163142099-f7aaad08-38ea-4bde-94de-56e23d54a85f.png>
de JS checkt eerst of de gebruiker is ingelogd, zo niet wordt hij naar de login pagina verwezen, vervolgens haalt hij alle gebruikers die een match zijn op - de gebruiker zelf en voegt hij de styling toe aan de opgehaalde informatie.

# nodemailer

Voor de topic heb ik besloten om nodemailer toe te passen, omdat het idee van emails versturen best interessant leek voor mij.

De topic zelf heb ik verwerkt in de matches page (overzicht van de mensen waarmee je gematched hebt) als een report functie, mochten er mensen naar tegen je gedaan hebben, kan je ons erover mailen.

de nodemailer stuurd mailtjes vanuit je eigen email-adres, en geeft je dan de kans om emails in te voeren waar het naartoe gaat, dit kan je gebruiken voor nieuwsbrieven, confirmaties en veel meer, maar je kan het ook naar jezelf laten mailen en iemands email invoeren van wie het zou moeten zijn, met deze setup kunnen andere mensen gemakkelijk contact met je op nemen.

## coding

Als allereerst had ik in HTML een paar input fields en textareas geplaatst met een submit knop, vervolgens heb ik het wat styling gegeven en tot slot heb ik het gelinked aan een javascript bestand, dat was het makkelijke gedeelte.
Daarna heb ik het javascript bestand de ingevoerde textareas laten ophalen en gezorgd dat de submitknop niet de pagina herlaad.
hierna heb ik gebruik gemaakt van AJAX (asynchronous JavaScript and XML)
AJAX XHR haalt informatie op uit een URL zonder dat de hele pagina hoeft te herladen, zo verstoord het de gebruiker niet al te veel.
[[https://user-images.githubusercontent.com/90341211/163137123-6bbfeb4e-6ced-45bf-9a13-456505eb9b0a.png]]
de stringify maakt er een json van die vervolgens na de submit doorgestuurd wordt.

in de app.js wordt het opgehaald en en via de nodemailer doorgestuurd naar de ingevoerde email, de 'subject' is de ingevoerde emailadres van de gebruiker en de text in de email is wat de gebruiker in het 'textarea'.

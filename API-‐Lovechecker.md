# Lovechecker
![](https://github.com/ChrisvanHvA/blocktech_herkansing/blob/main/public/images/meter.png)

De Love Calculator API vis een leuke tool waarmee je de compatibiliteit tussen twee namen kunt berekenen. Het werkt eenvoudig: je stuurt de namen van twee personen naar de API, en die geeft je een percentage en een beschrijving terug die aangeeft hoe goed deze twee bij elkaar passen.

Het toevoegen had ik eerst client sided gedaan: 
````
const apiKey = "4";
const endpoint = 'https://api.apiverve.com/v1/lovecalculator';

// api uitvoeren
async function getLoveCalculation(name1, name2) {
   
    const url = `${endpoint}?name1=${encodeURIComponent(name1)}&name2=${encodeURIComponent(name2)}`;
    
    try {
        // Get request sturen
        const response = await fetch(url, {
            method: 'GET',
            headers: {
                'Authorization': `Bearer ${apiKey}`
            }
        });

      
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }

     
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Error fetching love calculation:', error);
    }}
// wachten tot het formulier ingevuld is en gesubmit is
document.getElementById('loveForm').addEventListener('submit', async (event) => {
    event.preventDefault();
    const name1 = document.getElementById('name1').value;
    const name2 = document.getElementById('name2').value;
    const result = await getLoveCalculation(name1, name2);
console.log(result);
console.log(result.data.lovePercentage);
    // resultaat weergeven
    document.getElementById('result').innerText = JSON.stringify(result.data.response);
    

    // dit maakt de balk even groot als de percentage is
    const progressBar = document.getElementById('progressBar');
    progressBar.style.width = `${result.data.lovePercentage}`;
    progressBar.innerText = `${result.data.lovePercentage}`;
});
````

Deze versie maakte een snelle api request, en verwerkt de resultaten naar de pagina, om het een beetje interessanter te maken is er ook een balk die vult met hoe hoger het percentage is.

## Het probleem:
De hele applicatie zelf is natuurlijk server sided, maar dat maakt het wel moeilijk om de API key te verbergen, om mijn applicatie veiliger te maken, is de code omgezet naar een server sided versie.

bronvermelding: https://apiverve.com/marketplace/api/lovecalculator
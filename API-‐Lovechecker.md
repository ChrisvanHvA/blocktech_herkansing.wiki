# Lovechecker
![](https://github.com/ChrisvanHvA/blocktech_herkansing/blob/main/public/images/meter.png)

De Love Calculator API vis een leuke tool waarmee je de compatibiliteit tussen twee namen kunt berekenen. Het werkt eenvoudig: je stuurt de namen van twee personen naar de API, en die geeft je een percentage en een beschrijving terug die aangeeft hoe goed deze twee bij elkaar passen.

## Concept
Het idee kwam van herrinering die ik vroeger had, waarbij mijn klasgenootjes altijd naar websites gingen zoals [deze](http://www.mylovecal.com/) om te kijken wie samen zouden kunnen daten. dit leek mij wel een leuke toevoeging op de applicatie die ik met mijn team had gebouwd.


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
````

async function lovechecker(req, res) {
  try {
    const userid = req.session.userid;
    const currentUser = await userModel.findOne({ email: userid }).lean();

    await res.render("lovechecker", {
      layout: "index",
      data: currentUser,
    });
  } catch (error) {
    console.error(error);
  }
}

const endpoint = 'https://api.apiverve.com/v1/lovecalculator';

// Route to handle form submission
router.post("/result", authenticate, async function (req, res) {
    
  const { name1, name2 } = req.body;

  try {
    const result = await getLoveData(name1, name2);

    console.log(result.data)

    res.render("lovechecker", {
      layout: "index",
      data: result.data,
    });
  }catch (err) {
    console.error(err);
  }
});

const getLoveData = async (name1, name2) => {
  try {
    const url = `${endpoint}?name1=${name1}&name2=${name2}`;

    const response = await fetch(url, {
      method: "GET",
      headers: {
        'x-api-key': process.env.API_KEY,
      },
    });

    const data = await response.json();
    
    return data;
  } catch (error) {
    console.error(error);
  }
}
````
De vernieuwde versie stuurt de gegevens op met de router.post, daarna haalt hij de gegevens op door te fetchen, daarna wordt het opgehaald en op de pagina geshowcased.

bronvermelding: https://apiverve.com/marketplace/api/lovecalculator
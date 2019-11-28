Omdat ik per jaar een aantal beelden bij de huidige waarde moet optellen moet ik dus een array gaan maken waar ik de waardes bij optel in een interval. Bij het opschonen van de data voor het vorige blok heb ik de jaartallen opgeschoond, maar dat zorgt er dus wel voor dat ik jaartallen heb waar geen waarde heb. Om dit in te vullen moet ik dus gaan zorgen dat elk jaar een waarde krijgt. Als het jaartal geen beelden bevat worden alle waarden op 0 gezet. Hoe ik dit doe? Ik ga het je uitleggen.

## Recap van data cleaning v2
Bij de vorige opdracht had ik uitgelegd hoe ik objecten had gemaakt van de beelden zodat je kon zien hoeveel beelden van welk materiaal in het archief zitten. Uit dat stuk code kwam er een array van objecten uit die aangaven hoeveel beelden van welk materiaal zijn per jaar. Lees de details hier [Data Cleaning v2](https://github.com/Wiebsonice/functional-programming/wiki/Cleaning-data-v2).

# Wat moet er in de v3 gebeuren?
We hebben de array met per jaar waar beelden van zijn. Nu moeten we om een reele visualisatie te kunnen maken per jaar data invullen. Dus de lege gaten invullen. Hoe doe ik dat?

### D3.nest
Om van mijn data een bruikbare array te maken voor d3 ga ik deze omzetten met de `.nest()` functie.

```javascript
// Data is hier het ogeschoonde object uit data cleaning v2
function d3Chart(data) {

	// Get huidige jaar
	var dt = new Date().getFullYear();
        
        // Hier gaan we nesten
	var materialsPerYear = d3.nest()
                // maak een key aan de hand van de "year" waarde van het data object
		.key(function(d) { return d.year; })
                // Maak ook een key met de waarde material
		.key(function(d) { return d.material; })
                // Nu gebruiken we rollup, om een array in de key material te plaatsen
		.rollup(function(v) { return v.length})
                // De entries halen we uit de data
  		.entries(data)
                // Dan gebruiken we de map functie om de keys te hernamen. 
		.map(function(group) {
		    return {
                        // Key year bevat nu de key uit group
		    	year: Number(group.key),
                        // materials bevat nu de group met waarden van de materialen
		    	materials: group.values
		    }
		})
                // tot slot voeg ik een filter toe om te zorgen dat als er een "raar" jaar terug komt
                // zorg ik dat alle waarden boven het huidige jaar niet gereturnd worden.
		.filter(function(group) { return group.year <= dt; });

                // Deze sorteer ik van laag naar hoog
		materialsPerYear.sort(function(x, y){
		   return d3.ascending(x.year, y.year);
		})

        // nu zijn de objecten netjes, en ga ik de lege jaren vullen.
	var allYears = fillInYears(materialsPerYear)

        // Hier maken we de chart maar die ga ik later pas uitleggen.
	makeD3Chart(allYears);
}
```

### Nu gaan we de gaten vullen.
Zoals je bij de vorige functie kon lezen heb ik de data goed geformuleerd, nu moet ik nog per jaar waar ik geen data voor heb een lege waarde invullen. Dat gebeurt in de `.fillInYears()` functie. Hoe deze werkt ga ik nu uitleggen.

```javascript
function fillInYears(data) {
        // Assign het huidige jaar aan de variabele
	var yearDate = new Date().getFullYear();
        // een i als counter
	var i;
        // Vars voor object en arrays
	var yearsObject = {}
	var yearsArr = []

        // Hier loop ik van 0 naar het huidige jaar
	for (i = 0; i <= yearDate; i++) {
                // Zo word er voor elk jaar een object gemaakt.
		yearsObject[i] = {
                        // Hier komt het jaar
			year: i,
                        // Hier worden alle keys op hout, 0 gezet.
                        // Deze overwrite ik in de volgende functie.
			materials: [{
				key: "hout", value: 0
			}]
		};
                // Hier ga ik kijken of het jaar, echte waarde heeft.
		overwriteWithRealData(i, data, yearsObject)
	}

	return yearsObject
}
```

### Overwrite met real data
Zoals je bij het vorige kopje zag stuurde ik de years door naar de functie `overwriteWithRealData()`, hoe deze werkt valt hier te lezen.

```javascript
      function overwriteWithRealData(counter, data, yearsObject) {
                // Hij gaat door elk data object heen
                // Hier staan alle jaartallen met echte data.
		data.forEach(singleData => {
                        // als het jaar van de dummy array overeenkomt met de echte data
			if (yearsObject[counter].year == singleData.year){
                                // Overwrite ik de dummy data met echte data
				yearsObject[counter] = {
					year: counter,
					materials: singleData.materials
				}
			}
		})
	}
```

## Tada! 
Dit geeft mij de data door die ik in mijn chart kan zetten. 

```javascript
// ...
150: {...},
151: {
        "year": 151
        "materials": {
          "hout": "4",
          "aarde": "16"
        }
},
152: {...},
153: {...},
// ...
```

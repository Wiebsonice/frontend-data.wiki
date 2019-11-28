Een van de meest krachtige functies van D3 zijn de `Update`,`Enter` & `exit` functies. Maar hoe werken deze en welke heb ik toegepast? het is best simpel om een statische visualisatie te maken in D3, maar wat gebeurt er als er nieuwe datain komt, of data weg gaat? Dat word opgelost met de update enter en exit.

## index
* [.Enter()](https://github.com/Wiebsonice/frontend-data/wiki/D3-Enter,-Update,-Exit#enter)
* [.Update?](https://github.com/Wiebsonice/frontend-data/wiki/D3-Enter,-Update,-Exit#update)
* [.Exit()](https://github.com/Wiebsonice/frontend-data/wiki/D3-Enter,-Update,-Exit#exit)

## .Enter()
Denk aan de enter selectie als een kamer met een bepaald aantal stoelen (de stoelen zijn de DOM elementen). En een aantal gasten (dit is onze data). Elke gast zit op een stoel omdat we de data gejoind hebben met de dom elementen. Maar wat is die `Enter` functie nou? Je kan het zien als een wachtkamer voor gasten. Ze zijn de kamer ingekomen maar hebben nog geen stoel. Iemmand moet dus nieuwe stoelen gaan halen, dat doet d3 dus voor ons. De `enter()` zorgt er dus voor dat alleen de gasten in de wachtkamer een stoel krijgen.  
  
In mijn code heb ik dus labels die ik inlaad aan de hand van mijn data. Dat zier er alsvolgt uit:
```javascript
var labels = svg.selectAll("text")
	         .data(data)
                 // Hier zeg ik dus, voeg voor elk punt in mij data die nog niet in de dom zit
                 // een nieuw text element toe.
	         .enter()
	         .append("text")
	         .text(function(d) { return d.key + ": " + d.value })
	         .attr("y", function(d) { return y(d.key); })
	         .attr("transform", "translate(5, 35)")
	         .attr("x", function(d, i) { return d.value })
``` 

## .Update?
De update is iets anders dan een enter of exit functie. Eigenlijk maak je vaak een functie die data aan iets joind. Op moment dat je dus data aan bijvoorbeeld alle rects geeft update je de data eigenlijk. Als je dus later op een klik andere data wil inladen in de zelfde chart kan je door `.data(data)` je parameter te updaten, je visualisatie aanpassen. In combinatie met enter en Exit kan je hier hele snelle dingen mee maken. Hoe ik dit heb toegepast is hier te zien bij bijvoorbeeld de labels die ik hierboven noemde.

```javascript
// omdat ik elk jaar een update vuur zit het in een interval. Ik update hier mijn data in.
// de functie die ik dan vuur daar geef ik nieuwe data aan mee.
function intervalFunc(allYears) {
	var i = 0;
	var interval;

	var interval = d3.interval(function(elapsed) {
                updateBars(counterData)
		var year = i
		updateYear(i)
                i ++;
	}, 30);
}

function updateBars(data) {
        // Hier geef ik dus de nieuwe data door aan de bestaande labels
	labels.data(data)
              // waarbij ik hier de text aanpas.
	      .text(function(d) { return d.key + ": " + d.value})
}
```

## .Exit()
Om terug te komen op het stoelen voorbeeld wat de exit voor ons doet is dat op het moment dat er bijvoorbeeld een spreker klaar is, en gasten beslissen om weg te gaan dan haalt D3 de stoelen weg die niet meer gebruikt worden. Ik heb zelf niet een exit patroon maar ga wel een voorbeeld geven van hoe dit in zijn werking gaat.
  
  
D3 herkent als er een waarde minder is, en kan deze zelf weghalen voor je

```javascript
// .exit is dus een selectie elementen waar de waarde niet meer van bestaat
// Met .remove haal je de elementen uit de exit selectie weg uit de DOM
selection.exit().remove();
```

# Wat update ik nog allemaal?
Mijn hele update patern is te lezen op deze pagina: [D3 update patern](https://github.com/Wiebsonice/frontend-data/wiki/D3-Update-pattern)
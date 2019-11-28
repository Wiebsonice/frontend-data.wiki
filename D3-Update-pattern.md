Omdat mijn concept geen user input heeft werk ik met een `interval`. Deze `interval` gaat dus per tick nieuwe data inladen. Dus ik moet eigenlijk elke tick een update gaan doen. Ik ga eerst de `interval` uitleggen daarna ga ik elk element wat ik update uitleggen.

## De interval
Ik gebruik niet de standaard javasceript `interval` maar de `d3.interval`. Dit doe ik omdat de `d3.interval` werkt met `animation frames`. Dit zorgt dus voor betere overall performance.

**De oude interval**
<details><summary>Details over de oude interval</summary>
<p>

#### Dit is mijn oude interval,
gebruik gemaakt van de javascript `interval`
```javascript
function timeOut(data){
	var yearDate = new Date().getFullYear();
	var result = {ijzer: 0, hout: 0, brons: 0, aarde: 0, klei: 0, koper: 0, goud: 0};
	var i = 0;
	var intervalTimer = setInterval(function(){
		i ++;
		var year = i
	
		var testdit = counter(data[i], result)
		if (i >= yearDate){
			clearInterval(intervalTimer)
			result = counter(data[i], result)
			console.log("result: ", result)
			console.log("Year: ", year)
		}
	}, 1);
}
```
</p>
</details>

### De huidige d3.interval

```javascript
function intervalFunc(allYears) {
        // De variabele die ik gebruik in de functie
        var yearDate = new Date().getFullYear();
        var result = {ijzer: 0, hout: 0, brons: 0, aarde: 0, klei: 0, koper: 0, goud: 0};
	var i = 0;
	var interval;

        // Hier maak ik de interval aan
	var interval = d3.interval(function(elapsed) {
                // elke tick update het jaartal in de counter
		updateYear(i)
                // Hier voeg ik de waarde van het totaal aantal beelden aan een var
		var counterData = d3.map(counter(allYears[i], result)).entries()

                // om voor een smooth animatie te zorgen, update ik elke 20 jaar.
		if(i % 20 === 0){
                        //Update bars functie
			updateBars(counterData)
		}

                // als i gelijk is aan het huidige jaar
		if ( i >= yearDate) {
                        // Stopt de interval
			interval.stop();
                        // Voer ik nog een keer de update functie uit
                        // in "counter" telt hij de jaren bij elkaar op
			updateBars(d3.map(counter(allYears[i], result)).entries())
                        // En de jaarteller update
			updateYear(i)
		}
                // Teller +1
		i ++;
        // De tijd van de interval
	}, 30);
}

```

### counter()
De counter functie die je opgevallen is telt de waarde van het nieuwe jaar bij de bestaande waarde op. Deze ziet er alsvolgt uit: 

```javascript
function counter(dataRow, result) {
	// voor elke datarow kijk ik of de key er is, en voeg het huidige toe aan de nieuwe waarde
        // voor die specefieke key
	dataRow.materials.forEach(function(material) {
		result[material.key] += material.value
	})
	return result
}
```


### .updateBars()
De update bars functie doet eigenlijk de meeste magie. Zo past hij de Bars, Labels, X axis, Y axis en fill aan. Hoe deze werkt laat ik je hier zien.

```javascript
function updateBars(data) {
var transitionTime = 100;

    // Een sorteer functie om de waardes value van laag naar hoog te krijgen.
    data = data.sort(function (a, b) {
        return d3.ascending(a.value, b.value);
    })

    // Hier pas ik de bars aan.
    var bars = svg.selectAll(".bar")
        // ik geef ze de nieuwe data
	bars.data(data)
		.attr("class", function(d){return "bar " + d.key })
                // Hier geef ik een transitie aan de veranderde data
		.transition()
                // de width word opnieuw berekend aan de hand van X
		.attr("width", function(d) { return x(d.value); } )
                // Hier pas ik ook de Y positie aan
		.attr("y", function(d) { return y(d.key); });

	// Dit is de fill array die ik op de pagina "img fill" uitleg
	var barClassArr = ["aarde", "hout", "brons", "koper", "klei", "ijzer", "goud"]

	// assign classes to fill uitgelegd in "img fill"
	barClassArr.forEach(el =>
		svg.selectAll("." + el).attr("fill", function(d){return myColor(d.key) })
		   .attr("fill", "url(#" + el + ")")
	)

        // Hier update ik de X en Y axis aan de hand van de nieuwe data
	y.domain(data.map(function(d) { return d.key; }));
	x.domain([0, d3.max(data, function(d){ return d.value; })])

        // Hier laad ik de nieuwe xAxis
  	svg.select(".xAxis")
           .transition()
  	   .call(d3.axisBottom(x));

        // Hier laad ik de nieuwe yAxis
	svg.select(".yAxis")
	   .transition()
	   .call(d3.axisLeft(y));

        // Ik pas ook de labels van de bars aan.
	labels.data(data)
                // Update de text aan de hand van de nieuwe data
		.text(function(d) { return d.key + ": " + d.value})
                // Maak het label onzichtbaar als de waarde 0 is
		.style("opacity", function(d) {
		       if (d.value >= 1) {return 1}
		        else { return 0}
		;})
                // Voegt de transitie toe
		.transition()
                // Bereken de nieuwe Y positie
		.attr("y", function(d) { return y(d.key); })
                // Berekent de nieuwe x positie aan de hand van de value
		.attr("x", function(d) {
			if (x(d.value) >= 750) {return x(d.value) - 85; }
			else {return x(d.value) + 20; }
		})
                // Kiest de fill aan de hand van de waarde
		.attr("fill", function(d) {
			if (x(d.value) >= 750) {return "white" }
			else {return "black" }
		});
}
```

### updateYear()
Ik heb ook een counter aangemaakt, deze moet ik ook updaten. Dit doe ik met de updateYear functie.

```javascript
function updateYear(activeYear) {
      // Relatief simpele functie omdat ik alleen de i waarde
      // in de html van de counter aanpas
      counterDiv.html((activeYear));
}
```

# Thats it! Mijn update patern
Als je naar de link gaat kun je nu de visualisatie bekijken.  
[visualisatie link](https://wiebsonice.github.io/frontend-data/)
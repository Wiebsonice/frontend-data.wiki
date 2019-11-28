Omdat ik de gebruiker de optie wil bieden om informatie over een barchart te krijgen op moment dat hij hovert heb ik gekeken naar tooltips. Een tooltip is in principe een soort label met informatie over de balk. Hoe ik deze heb toegepast is hier te lezen.

### Het aanmaken van de tooltip in D3
Hier maak ik de tooltip aan, en zeg ik waar deze moet staan.

```javascript
  // tooltip:
  var tooltip = d3.select("body").append("div").attr("class", "toolTip");

  var bars = svg.selectAll(".bar")
       .enter()
       .append("g")
       .data(data)
       .enter().append("rect")
       .attr("class", function(d){return "bar " + d.key })
       .attr("width", function(d) {return x(d.value); } )
       .attr("y", function(d) { return y(d.key); })

             // Hier faden we de tooltip weg als de muis uit het object gaat
	     .on("mouseleave", function(d){
  		   tooltip.style("opacity", 0)
  	     })
             // Hier updaten we hem als de gebruiker beweegt op de bar
	     .on("mousemove", function(d){
  		tooltip.style("left", d3.event.pageX - 50 + "px")
  		       .style("top", d3.event.pageY - 70 + "px")
  		       .style("opacity", 1)
  		       .style("display", "inline-block")
  		       .html((d.key) + "<br>" + (d.value));
  	      })
	.attr("height", y.bandwidth());
```


## Aanschouw hier de tooltip
![Tooltip](https://github.com/Wiebsonice/frontend-data/raw/master/wiki-assets/Screenshot%202019-11-27%20at%2017.31.45.png)
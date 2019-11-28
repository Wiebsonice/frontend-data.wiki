Om mijn barchart visueel leuker te maken leek het mij leuk om de bars met een afbeelding te bedekken. Maar wat voor afbeelding? Ik dacht dat het voor kinderen misschien een relatief minder begrijpbare infographic zou zijn. Dus wilde ik de bars bedekken met minecraft textures om het voor de kinderen een leuke visualisatie te maken. Maar hoe heb ik dat gedaan?

## Defs!
Wat zijn defs?
> The <defs> element is used to store graphical objects that will be used at a later time. Objects created inside a <defs> element are not rendered directly. To display them you have to reference them (with a <use> element for example). - [Mozilla Defs](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/defs)

### Het aanmaken van defs in D3
Om de defs te kunnen gebruiken moeten we ze eerst aanmaken.
```javascript
// het specefiseren van defs
var defs = svg.append('svg:defs');

// Een array met de afbeeldings url met materiaal id
var materialImgArr = [
			{ material: "aarde", url: "https://static.planetminecraft.com/files/resource_media/screenshot/1236/pack_3530346.jpg"},
			{ material: "hout", url: "https://lh3.googleusercontent.com/jThaL5Qb1SRGBrxs9SEkSmuJu2p7InXKVawlyRsyt9il_BnsE9rZhsG_5RatPeFx97q5nuVFE3VWjrzaDwgVDg"},
			{ material: "koper", url: "https://lh3.googleusercontent.com/PaIsOYu8KvxKNf3HBfL9iR-KHXiosdhX4qAdcw615I5Xn3DPEUOHZ9q0J899C31s409blV83k4BYWPx0GEqjzg"},
			{ material: "klei", url: "https://lh3.googleusercontent.com/6cWf1CSNI0OTLHInMQI5gHmWrJlbbPDWoyHTYQAKUewAeeOuxzxrh8U0wbVeNQCX2FbHQqyNKA1y-z84chsy"},
			{ material: "ijzer", url: "https://lh3.googleusercontent.com/r6hcRC36CzWCl30MUbabHMUI_KT_yFarwA2bFmBMnvYJ4KpesmjTQvGM_-5rn64JbJYzQRf7N8rYrm0q_BE"},
			{ material: "goud", url: "https://www.tynker.com/minecraft/api/block?id=5adf641d1c36d1c16b8b4585&w=800&h=800&width=800&height=800"},
			{ material: "brons", url: "https://www.tynker.com/minecraft/api/block?id=57277eeb65e4f220738b456d&w=800&h=800&width=800&height=800"}
		]

		// Deze functie maakt voor elk materiaal een def met afbeelding
		function defRhymz(id, url) {
			defs.append('svg:pattern')
                            // Hier zet ik de id aan de hand van de parameter "id"
			    .attr('id', `${id}`)
			    .attr("width", 55)
			    .attr("height", 55)
			    .attr("patternUnits", "userSpaceOnUse")
			    .append("svg:image")
                            // Hier assign ik de url van de img aan de href
			    .attr("xlink:href", `${url}`)
			    .attr("width", 55)
			    .attr("height", 55)
		}

		// Deze forEach zorgt dat voor elk object uit de array geloopt word
                // En een def met id en afbeelding Url gemaakt word.
		materialImgArr.forEach(material => {
			defRhymz(material.material, material.url)
		})
```


### De defs zijn aangemaakt
Nu moet ik de defs aan de juiste bars assignen. Dat doe ik ook met een loop.
```javascript
// De array met alle values
var barClassArr = ["aarde", "hout", "brons", "koper", "klei", "ijzer", "goud"]

// ForEach loop over de values array.
barClassArr.forEach(el =>
     // select de bar met class .(value)
     svg.selectAll("." + el).attr("fill", function(d){return myColor(d.key) })
                            // overwrite de kleur met def id(value)
                            .attr("fill", "url(#" + el + ")")
)
```

## De achtergrond is daar!
De achtergrond is dus eigenlijk een element over een svg element, waarbij het svg element dient als een clipping mask.
  
Het ziet er nu zo uit:
![bar img](https://github.com/Wiebsonice/frontend-data/raw/master/wiki-assets/Screenshot%202019-11-27%20at%2017.31.45.png)

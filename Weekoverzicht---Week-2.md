Week 2, de tweede week en tevens laatste week van het tech track in leiden. Hoe zagen mijn dagen er uit en waar heb ik me het meest mee bezig gehouden?

## Maandag
Ik heb maandag mijn interval omgebouwd naar een d3 interval. Dit heb ik gedaan omdat deze interval werkt met animationFrames, wat beter is voor prestaties van je website. In de middag ben ik bezig geweest met mijn update patern. Eerst had ik hem redelijk simpel gemaakt, maar merkte dat door het ontbreken van transities en updaten van de labels het niet het gewenste resultaat opleverde. Dus heb ik daar een goed begin mee gemaakt, en kan ik daar morgen weer mee verder.

## Dinsdag
Ik heb gelukkig vrij snel mijn update patroon gemaakt. En door hier en daar een `transition()` toe te voegen ziet de annimatie er al een stuk beter uit. Ik heb ook uitgevonden dat ik opnieuw de x en y axes moest updaten in het patroon. Dit heb ik dus ook gedaan en is te lezen in [D3 update pattern](https://github.com/Wiebsonice/frontend-data/wiki/D3-Update-pattern).  
  
Ik wilde ook een tooltip toevoegen, daar had ik nog een middagje voor dus ben ik mee aan de slag gegaan. Ik heb het voorbeeld van [bl.ocks.org](https://bl.ocks.org/alandunning/274bf248fd0f362d64674920e85c1eb7) gebruikt. De tooltip was vrij makkelijk toe te voegen, wel heb ik wat aanpassingen gemaakt, zo fade de tooltip uit als de gebruiker van een balk af hovert. Lees hoe ik dit heb toegepast hier [D3 Tooltip](https://github.com/Wiebsonice/frontend-data/wiki/D3-Tooltip).

## Woensdag
Woensdag wilde ik besteden om mijn visualisatie wat beter voor het oog te maken. Dus heb ik besloten om afbeelingen als fill te gebruiken op de bars. Dit bleek uitdagender dan verwacht. Ik moest gaan werken met Defs. Eerst had ik her werkend gekregen door voor elke bar een eigen def te schrijven en voor elk e update dit ook per elke bar een eigen fill te geven. Dit heb ik met hulp van Robert omgezet naar een `forEach()` functie zodat het minder code was en meer functioneel. Hoe ik dit heb toegepast kun je lezen hier [D3 img fill](https://github.com/Wiebsonice/frontend-data/wiki/D3-Img-Fill)

## Donderdag
Donderdag was voor mij een wiki dag. Ik heb hier eigenlijk alle tijd gestoken in het maken van goede en boeiende documentatie. Ook ben ik langs gegaan bij mensen om te kijken waar ik ze nog mee kon helpen. Op de dag heb ik ook alle issues van de peer reviews geresolved. Terwijl ik aan het kijken was naar de rubic kwam ik er achter dat ik geen exit functie heb gebruikt. Dus heb ik besloten een pagina te schrijven waarin ik uitleg hoe deze `enter` `update` en `exit` werken, om te laten zien dat ik wel weet hoe ze werken, en ingezet worden. Dit kan je lezen op [D3 enter, update, exit](https://github.com/Wiebsonice/frontend-data/wiki/D3-Enter,-Update,-Exit). Ook heb ik een reflectie geschreven over mijn geleerde skills deze twee weken. Lees mijn reflecite hier [Reflectie](https://github.com/Wiebsonice/frontend-data/wiki/Reflectie)

## Vrijdag
D day, Decision day, Beoordelingsdag.

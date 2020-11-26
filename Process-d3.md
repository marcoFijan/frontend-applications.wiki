Nu ging ik aan de slag naar het vertalen van mijn d3 bar naar svelte. Ik begon met simpleweg het maken van de rectangles aangezien daar gelijk resultaat ziet wanneer dit werkt.

## d3 Data laden
Ik gebruikte een nieuwe helper om de data die ik nodig had voor d3 op te halen. Dit is te lezen in deze wiki op [deze pagina](https://github.com/marcoFijan/frontend-applications/wiki/Opschonen-van-Data). 

Ik importeerde de helper in de content-component en haalde data op met een await in de async onMount function.
```javascript
onMount(async function () {
   console.log('component mounted')
   data = await setupCBSData();  
   const rdwData = await setupRDWData();
   console.log('rdw', rdwData); 
});
```

## Chart component opzet
Daarna ging ik aan de slag met een chart component. Niet alles moet natuurlijk in de content-component.

Hierin schreef ik eerst mijn variable over van mijn d3 applicatie.
```javascript
    let dataRDW;
    let stackedBars = [];
    stackedBars = stackGenerator(dataRDW);
    let filteredData
    const width = 700
    const height = 400
    const margin = { left: 70, right: 20, bottom: 100, top: 50 }
    const innerWidth = width - margin.left - margin.right
    const innerHeight = height - margin.top - margin.bottom
    const stackGenerator = d3.stack().keys(['totalDisabledCapacity', 'totalNotDisabledCapacity'])
```

Ook herschreef ik mijn scaling functions en sloeg deze op in reactive variablen
```javascript 
$: colorScale = d3.scaleOrdinal()
    .domain(['totalDisabledCapacity', 'totalNotDisabledCapacity'])
    .range(['#BA3E8D', '#1A6E93'])

$: scaleY = d3.scaleLinear()
    .domain([d3.max(stackedBars, layer => d3.max(layer, subLayer => subLayer[1])), 0])
        .range([0, innerHeight])
        .nice()

$: scaleX = d3.scaleBand()
        .domain(dataRDW.map(valueX)) // Select all the provinces for the domain
        .range([0, innerWidth])
        .padding(0.2)
```

De styling van mijn chart heb ik in 1 keer overgenomen van mijn d3 applicatie en geplakt in de style. Styling die uiteindelijk niet is, verwijder ik dan.

## Elementen aanmaken
Aan de hand van de scaling variablen moest ik nu zelf de html elementen aanmaken. Dit was nog wel even gepuzzel en ik dacht dat dit best lastig zou worden. Maar toen ik eenmaal bezig was viel het wel mee. Ik hield mijn oorspronkelijk d3 chart ernaast en inspecteerde deze om te zien waar alle elementen nu precies staan. 

### Bars
Ik begon met simpelweg het creëren van de stacked bars.
```javascript 
<g class="xAxis">
        {#each stackedBars as layer, i}
            <g class="layer">
                {#each layer as bar, i}
                <rect
                    width={scaleX.bandwidth()}
                    height={scaleY(bar[0]) - scaleY(bar[1])}
                    x={scaleX(bar.data.province)}
                    y={scaleY(bar[1])}
                /> 
                {/each}
            </g>
        {/each}
    </g>
```

En al vrijwel gelijk waren mijn bars zichtbaar! Het enige wat ik niet aan praat kreeg was het toevoegen van mijn colorScale om de bars kleur te geven. Uiteindelijk heb ik de bars maar gekleurd met styling en de colorScale verwijderd. 

### Ticks
Om ticks te krijgen moest ik nieuwe scale aanmaken. Dit deed ik met hulp van de voorbeeldcode van [Gijs Laarman](https://github.com/gijslaarman/d3-svelte/tree/master/src).

Uiteindelijk kwam hier deze functie uit:
```javascript 
 $: yTicks = function () {
        const [highestPoint, startPoint] = scaleY.domain();
        let ticks = [];
        for (let i = startPoint; i <= highestPoint; i=i+steps) {
            ticks.push(i);
        }
        return ticks;
}
```

Hiermee creëerde ik de ticks op y-as
```javascript
<g class="yAxis">
        {#each yTicks() as tick}
          <g class="tick tick-{tick}" transform="translate(0, {scaleY(tick)})">
            <line x2="100%" />
            <text y="-4">{tick}</text>
          </g>
        {/each}
      </g>
```

Maar dit gaf geen ticks, maar een achtergrondkleur, of tenminste dat dacht ik eerst. Mijn y-as gaat van 0 naar 280.000. Er werden dus 280.000 ticks aangemaakt. Dit maakte de browser ook erg traag bij het reloaden. 
Ik herschreef mijn functie om ticks te genereren dus zo dat er ten alle tijden maar 10 ticks getekend worden.
```javascript 
 $: yTicks = function () {
        const [highestPoint, startPoint] = scaleY.domain();
        let ticks = [];
        const steps = (highestPoint - startPoint) / 10;
        for (let i = startPoint; i <= highestPoint; i=i+steps) {
            ticks.push(i);
        }
        return ticks;
}
```

Nu moest alleen mijn x-as nog labels krijgen. Toen bedacht ik me ook dat de bars eigenlijk niet gemaakt moeten waarde een group genaamd xAxis maar dit zijn eigen group moet krijgen. Ik hernoemde xAxis naar layers en voegde nog een maintitle toe om bovenaan de chart weer te geven.
```javascript 
<g class="layers">
            <text class='mainTitle' y={margin.top/2} x="{(innerWidth/2)+margin.left}">{mainTitle}</text>
            <!-- FOR EACH LAYER CREATE MULTIPLE BARS -->
            {#each stackedBars as layer}
                <g class="layer">
                    {#each layer as bar}
                    <rect
                        width={scaleX.bandwidth()}
                        height={scaleY(bar[0]) - scaleY(bar[1])}
                        x={scaleX(bar.data.province)+margin.left}
                        y={scaleY(bar[1])+margin.top}
                    /> 
                    <text class="label" x={scaleX(bar.data.province)+margin.left + (scaleX.bandwidth() / 2)} y={scaleY(bar[1])+margin.top}>{bar[1].toFixed(1)}</text>
                    {/each}
                </g>
            {/each}
</g>
```

Ik maakte vervolgens een nieuwe group genaamd xAxis aan en gebruikte de yAxis html als basis. Ik veranderde de code waar de data opgehaald werd naar de code die gebruikte in mijn d3 visualisatie. Uiteindelijk werd dit mijn nieuwe xAxis.
```javascript 
<g class="xAxis">
            <text class='subtitle' y="{height}" x="{(innerWidth/2)+margin.left}">{xAxisTitle}</text>
            {#each stackedBars as layer }
                <g class="tick" transform="translate({scaleX(layer)},{innerHeight})">
                    {#each layer as bar}
                        <text x={scaleX(bar.data.province)+margin.left} y={innerHeight+margin.top+12}>{bar.data.province}</text>
                    {/each}
                </g>
            {/each}
        </g>
```

En nu had ik de basis van mijn chart gevisualiseerd!
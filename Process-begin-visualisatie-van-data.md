Ik wilde eerst beginnen met een simpele visualisatie zonder nog met d3 te werken. Ik wilde een nieuwe simpele visualisatie maken die kon aantonen hoeveel mensen, volgens de dataset van het CBS, een lichamelijk beperking heeft per provincie. Deze data wilde ik namelijk gaan vergelijken met de hoeveelheid beschikbare parkeerplekken voor mensen met een lichamelijke beperking.

## Visualiseren van lokale data
Ik begon met een atom te maken genaamd 'bubble'. Dit is 1 bolletje die de data weergeeft van 1 provincie.
```javascript
<script>
</script>

<style>
    div{
        background: white;
        color: black;
        border: 1px solid #dd9536;
        border-radius: 1em;
        min-width: 10em;
        min-height: 10em;
        text-align: center;
    }
</style>

<div><slot/></div> 
```

Er was ook molecuul nodig om de slot in die atom te vullen. Hiervoor maakte ik de LocationBubble.svelte
```javascript
<script>
    import Bubble from '/src/components/atoms/Bubble.svelte';
    import P from '/src/components/atoms/Paragraph.svelte';
    import H3 from '/src/components/atoms/Header3.svelte';
    export let h3Text;
    export let pText;
</script>

<style>
    p{
        font-size: 3em;
        font-family: 'Roboto', sans-serif;
        font-weight: 500;
    }
</style>

<Bubble>
  <H3 content={h3Text}/>
  <p>{pText}</p>
</Bubble> 
```

Als laatste maakte ik die bubbles aan in een article in een content-component. Dit deed ik voor de lokale data van het CBS. Later zette ik deze data nog online. 
```javascript
<Article 
    h2Content='Hoeveel inwoners zijn er invalide?'
    pContent='lijst met percentage gemeddeld nederland en gemiddeld per provincie...'>
    <section>
    {#each provinces as province}
      <LocationBubble 
      h3Text={province.province}
      pText={province.percentage}
      />
    {/each}
    </section>
</Article>
```

## Data ophalen in een helper 
Nu wilde ik de data ophalen vanuit een api. Dit deed ik met hulp van een helper. Een helper is los javascript bestand die de componenten ondersteund. Een helper kan gebruikt worden wanneer de javascript te groot is om dit allemaal in de component te gebruiken.

De getCBSData helper heb ik gemaakt met de hulp van eerdere code die ik had gemaakt in frontend-data. 
```javascript 
const cbsUrl =
  "https://raw.githubusercontent.com/marcoFijan/hostRDWData/main/provincesCBS.json";

let data = [];

export async function setupData() {
  data = await getData();
  const averagePercentage = getAverage(data);
  data.push({
    location: "Nederland",
    percentage: averagePercentage,
  });
  return data;
}

async function getData() {
  const response = await fetch(cbsUrl);
  const json = await response.json();
  return await json;
}

function getAverage(array) {
  let sum = 0;
  for (let i = 0; i < array.length; i++) {
    sum = sum + array[i].percentage;
  }
  return sum / array.length;
}
```

Dit haalde ik voor nu zo op in mijn content-compontent:
```javascript
async function getLocation() {
   const data = await setupData();
   for (let i = 0; i < data.length; i++) {
       if (data[i].location === "Limburg") {
           return data[i];
       }
   }
}

{#await getLocationPromise}
   <p>...waiting</p>
{:then locations}
   <p>{locations.location}</p>
{:catch error}
    <p style="color: red">{error.message}</p>
{/await}
```

Ik herschreef de functie nog een beetje zodat ik specifieke provincies opvragen en ging verder met het storen van data.
```javascript
async function getLocation(locationName) {
        const data = await setupData();
        for (let i = 0; i < data.length; i++) {
            if (data[i].location === locationName) {
            return data[i];
            }
        }
    }

{:then location}
       <LocationBubble 
           h3Text={location.location}
           pText={location.percentage+'%'}
       />

```



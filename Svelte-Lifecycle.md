## Lifecycle basics
Elke component heeft zijn eigen 'lifecycle' dat begint wanneer hij aangemaakt wordt, en eindigt wanneer de component wordt verwijderd. In de lifecycle kun je bepaalde functies uitvoeren op specifieke 'tijdstippen'. Deze functies heten 'lifecycle-hooks' en zijn:
* onMount - Wordt uitgevoerd voor het aanroepen van de component
* onDestroy - Wordt uitgevoerd nadat de component verwijderd wordt van de pagina
* beforeUpdate - Wordt uitgevoerd net voordat je een update uitvoerd
* afterUpdate - Wordt uitgevoerd net nadat je een update hebt uitgevoerd.

Om deze lifecycle-hooks te gebruiken moet je deze eerst importeren:
```javascript
import { onMount } from 'svelte';
import { onDestroy} from 'svelte';
import { beforeUpdate} from 'svelte';
import { afterUpdate} from 'svelte';
```

### onMount
Onmount wordt aangeroepen voordat het component wordt gecreëerd. Ook wanneer de pagina herlaad, wordt deze dus uitgevoerd. In onMount kun je functies aanroepen en variabelen definiëren die je component nodig heeft om je component succesvol te gebruiken. 
In de meeste gevallen is het aangeraden om {:each} te gebruiken in plaats van onMount. Met {:each} wordt namelijk je component al geladen, alleen wacht hij op de data van each. Bij onMount wordt je component nog niet geladen totdat onMount succesvol heeft gedraaid. 
onMount kun je alsvolgt gebruiken:  
```javascript
onMount(() {
        console.log('rdw', dataRDW);
        subscribeStores();
        if(!chartData[0]){
            chartData = dataRDW
        } 
        userInputLocations = userInputLocations;
        console.log(userInputLocations)
        return userInputLocations;
    }) 
```

Je kunt ook een async function maken van onMount. Dit is handig wanneer je moet wachten op een promise en je kunt geen {:each} gebruiken.
```javascript
onMount(async function () {
        // fetch data from CBS
        dataCBS = await setupCBSData(); 
        // fetch data from RDW
        dataRDW = await setupRDWData();
        console.log('rdw', dataRDW);
    }) 
```
### onDestroy
Ondestroy wordt uitgevoerd wanneer het component wordt afgebroken. OnDestroy is voornamelijk nuttig om memory te besparen. Wanneer je bijvoorbeeld subscribed naar een store, subscribed je component elke keer opnieuw naar de store wanneer je component opnieuw gebouwd wordt. Uitendelijk raakt het geheugen vol en kan de website traag gaan werken. 
Het is daarom belangrijk om ook te unsubscriben wanneer je het component niet meer gebruikt. Dat kan dus met onDestroy. 
```javascript
onDestroy(() =>{
        console.log('component destroyed'); 
        CBSProvincesStore.update(() => { 
            return provinces;   
        });
        CBSStore.update(() => {
            return userInputLocations;
        })
        unsubProvince(); 
        unsubCBS(); 
    });  
```
Daarnaast kan onDestroy() natuurlijk ook nog gebruikt worden om je store te updaten.

### AfterUpdate en BeforeUpdate
Svelte heeft ook nog AfterUpdate en BeforeUpdate. Deze worden uitgevoerd wanneer net voordat het component geüpdate wordt. Dus wanneer bijvoorbeeld de state aangepast wordt. ```javascript
beforeUpdate(() => {
});

afterUpdate(() => {
});
```

### Ticks
Als laatste heeft svelte ticks. Ticks kunnen overal aangeroepen worden. Hiermee kun je ervoor zorgen dat reactivity beter wordt wordt gevisualiseerd. Svelte werkt erg snel en soms skipt hij hierdoor transities. Je kunt dan tick toevoegen om even te wachten tot de transitie voldaan is. 
```javascript
await tick();
```
### Bronnen
* [Svelte lifecycle tutorial](https://svelte.dev/tutorial/onmount)
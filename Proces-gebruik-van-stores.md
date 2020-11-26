## Store de data
Vervolgens wilde ik de data opslaan in een store. Ik probeerde eerst de url te fetchen in de store. 
```javascript
import { readable } from "svelte/store";
import { writable } from "svelte/store";

const CBSStore = readable();
const cbsUrl =
  "https://raw.githubusercontent.com/marcoFijan/hostRDWData/main/provincesCBS.json";
let disabledAmount = [];

async function getData() {
  const response = await fetch(cbsUrl);
  disabledAmount = await response.json();
}

const data = getData();

const CBSStore = writable(data);

export default CBSStore;
```

Dit ging niet. Ik probeerde het voor nu eerst met een andere store die alleen lokale data heeft:

_CBSProvincesStore _
```javascript 
import { writable } from "svelte/store";

let provinces = [
  {
    name: "Groningen",
    clicked: false,
  },
  {
    name: "Friesland",
    clicked: false,
  },
  {
    name: "Overijssel",
    clicked: false,
  },
  {
    name: "Drenthe",
    clicked: false,
  },
  {
    name: "Gelderland",
    clicked: false,
  },
  {
    name: "Limburg",
    clicked: false,
  },
  {
    name: "Noord-Brabant",
    clicked: false,
  },
  {
    name: "Zuid-Holland",
    clicked: false,
  },
  {
    name: "Noord-Holland",
    clicked: false,
  },
  {
    name: "Zeeland",
    clicked: false,
  },
  {
    name: "Utrecht",
    clicked: false,
  },
  {
    name: "Flevoland",
    clicked: false,
  },
  {
    name: "Nederland",
    clicked: true,
  },
];

const CBSProvincesStore = writable(provinces);
export default CBSProvincesStore;
```

En dit ging goed. Ik subscribed, en unsubscribed van de store
```javascript
onMount(async function () {
        console.log('component mounted')
        data = await setupData();  
        unsubCBS = CBSStore.subscribe(storeData => {
            userInputLocations = storeData;  
        });
        unsubProvince = CBSProvincesStore.subscribe(data => {
            provinces = data; 
            console.log('data', provinces) 
        });  
        if(!userInputLocations[0]){
            userInputLocations.push(data[12])   
        } 
        userInputLocations = userInputLocations;
        console.log(userInputLocations)
        return userInputLocations;
})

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

Daarna herschreef ik de andere store ook door de data simpelweg op te vangen en die vervolgens op te slaan (zoals het ook hoort bij stores).

_CBSStore_
```javascript
import { writable } from "svelte/store";

let data = [];

const CBSStore = writable(data);

export default CBSStore;
```

En dit ging zo allemaal goed. Het enige wat ik nu nog wilde aanpassen. Was hoe ik dit kon opslaan in de local storage...
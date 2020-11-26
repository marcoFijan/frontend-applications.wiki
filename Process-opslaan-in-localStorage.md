## Herschrijven
Het opslaan van localStorage gaf me veel hoofdpijn. Het kostte me veel tijd voordat ik erachter kwam hoe localStorage data precies opslaat. 

Ik herschreef mijn CBSStore eerst van 
```javascript 
import { writable } from "svelte/store";

let data = [];

const CBSStore = writable(data);

export default CBSStore;
```
Naar: 
```javascript
let data = [];

let storedData = localStorage.getItem("provincesValues");
const CBSStore = writable(storedData || data);

export default CBSStore;
CBSStore.subscribe((value) => {
  localStorage.setItem(
    "provincesValues",
    typeof value === undefined ? data : value
  );
});
```

En dit gaf allemaal rare errors. Mijn each-loop gaf soms de melding dat alleen over array elementen geloopt kan worden, en soms gaf hij deze melding niet. Wanneer ik de data zelf ging loggen, of wanneer ik keek in mijn localstorage, zag ik keurig een array die gebruikt zou moeten worden. 

## Frustraties
Ik heb een lange tijd zitten debuggen om te zien waar het nou fout gaat. Uiteindelijk zette ik een console.log in het each-block. Hier zag ik eindelijk het probleem. Er werd niet over een array geloopt, maar over alle losse characters. Wat blijkt, localStorage ondersteund alleen strings. De data moest ik dus omzetten naar een string en bij ophalen weer omzetten naar een json. 
```javascript
let data = [];

let storedData = JSON.parse(localStorage.getItem("provincesValues"));
const CBSStore = writable(storedData || data);

export default CBSStore;
CBSStore.subscribe((value) => {
  localStorage.setItem(
    "provincesValues",
    typeof value === undefined ? JSON.stringify(data) : JSON.stringify(value)
  );
});
```

Dit gaf me al een beter resultaat, maar werkte nog niet top. Wanneer er geen data was in de localStorage ging het fout. Dit was mijn eigen fout, want ik return een array. Dus de returnwaarde, ofwel value, is nooit undefined. Wanneer ik undefined veranderde naar null, werkte het eindelijk.
```javascript 
let data = [];

let storedData = JSON.parse(localStorage.getItem("provincesValues"));
const CBSStore = writable(storedData || data);

export default CBSStore;
CBSStore.subscribe((value) => {
  localStorage.setItem(
    "provincesValues",
    value === null ? JSON.stringify(data) : JSON.stringify(value)
  );
});
```



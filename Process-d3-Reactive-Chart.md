Nu wilde ik mijn filters gaan toevoegen. 
Dit ging in svelte vrij makkelijk. Data wordt automatisch geüpdate wanneer de waarde veranderd. De schalen waren al compleet reactive het enige wat ik hoeft doen wanneer de data veranderd was de stackGenerator opnieuw asignen. Doordat deze generator gelijk data nodig heeft en deze moet berekenen, was het niet mogelijk om deze reactive te maken. Ook omdat stackGenerator gebruik maakt van d3 zou dit gaan botsen. 

## Filter onbekende provincie
Ik kon vrijwel mijn code voor de berekening letterlijk overnemen. Alleen moest ik hier stackedbars opnieuw aanroepen en controleren of de checkbox gecheckt was met een gebind boolean.
```javascript 
function removeUnknown(){
      if(hasKnown){
        dataRDWFilter = dataRDWFilter.filter(province => province.province !== 'onbekend') // return array without that highestCapacity
      }
      else{
        dataRDWFilter = dataRDW;  
      }
      stackedBars = stackGenerator(dataRDWFilter);
  }



<li>
   <input type="checkbox" id="filterUnknown" name="filterUnknown" bind:checked={hasKnown} on:change={removeUnknown}>
   <label for="filterUnknown">Verwijder data van onbekende provincie</label>
</li>
```

## Meerdere filters en store
Wanneer ik meerdere filters ging toevoegen werd het wat meer puzzelen. Ik kon nu namelijk niet simpelweg de data weer terug zetten naar het origineel aangezien er andere filters aan kunnen zijn. Daarvoor maakte ik een extra if / else statement.
```javascript 
function removeUnknown(){
      if(hasKnown){
        dataRDWFilter = dataRDWFilter.filter(province => province.province !== 'onbekend') // return array without that highestCapacity
      }
      else{
        dataRDWFilter = dataRDW;  
        if(hasNoBigBar){
            removeBigBar();
        }
      }
      console.log(dataRDWFilter)
      stackedBars = stackGenerator(dataRDWFilter);
      updateFilter();
  }
```  

Ook zorgde ik voor een updateFilter function die de store update zodat wanneer er reload plaats vind, de filters nog steeds aanstaan
```javascript 
function updateFilter(){
    FilterStore.update(() => { 
       return {
        hasNoBigBar: hasNoBigBar,
        isPercentage: isPercentage,
        hasKnown: hasKnown
        };       
    }); 
}
```

## Overige stores
Naast de filter die de onbekende provincie uit de data haalt, maakte ik ook nog een filter die de data in percentages weergeeft en een en een filter die de bestaande provincie verwijderd die de meeste parkeergarages heeft. 
Uiteindelijk zagen mijn filters er dus zo uit:
_Filter Functions_
```javascript
function showPercentage(){
    if(isPercentage){
        barKeys = ['percentageAvailible'];
        stackGenerator = d3.stack().keys(barKeys)
        stackedBars = stackGenerator(dataRDWFilter);
        yAxisTitle = "Invalide parkeerplaatsen (%)";
    }
    else{
        barKeys = ['totalDisabledCapacity', 'totalNotDisabledCapacity'];
        stackGenerator = d3.stack().keys(barKeys)
        stackedBars = stackGenerator(dataRDWFilter);
        yAxisTitle = "Aantal parkeerplaatsen";
    }
    console.log(dataRDWFilter)
    updateFilter();
  }

  function removeUnknown(){
      if(hasKnown){
        dataRDWFilter = dataRDWFilter.filter(province => province.province !== 'onbekend') // return array without that highestCapacity
      }
      else{
        dataRDWFilter = dataRDW;  
        if(hasNoBigBar){
            removeBigBar();
        }
      }
      console.log(dataRDWFilter)
      stackedBars = stackGenerator(dataRDWFilter);
      updateFilter();
  }
  
  function removeBigBar(){
    if (hasNoBigBar){
        const noUnknownProvinces = dataRDW.filter(garage => garage.province !== 'onbekend')  // Don't filter the unknown province data
        const highestCapacity = d3.max(noUnknownProvinces.map(province => province.totalCapacity)) // calculate province with highestCapacity
        dataRDWFilter = dataRDWFilter.filter(province => province.totalCapacity !== highestCapacity) // return array without that highestCapacity
    }
    else {
        dataRDWFilter = dataRDW;
        if(hasKnown){
            removeUnknown();
        }
    }
    console.log(dataRDWFilter)
    stackedBars = stackGenerator(dataRDWFilter);
    updateFilter();
  }

  function updateFilter(){
    FilterStore.update(() => { 
       return {
        hasNoBigBar: hasNoBigBar,
        isPercentage: isPercentage,
        hasKnown: hasKnown
        };       
    }); 
  }
```

_HTML_
```HTML
<section>
            <H3 content='Filters'/>
            <ul>
                <li>
                <input type="checkbox" id="showPercentage" name="showPercentage" disabled={hasNoBigBar} bind:checked={isPercentage} on:change={showPercentage}>
                <label for="showPercentage">Percentages</label>
                </li>
                <li>
                <input type="checkbox" id="filterUnknown" name="filterUnknown" bind:checked={hasKnown} on:change={removeUnknown}>
                <label for="filterUnknown">Verwijder data van onbekende provincie</label>
                </li>
                <li>
                    <input type="checkbox" id="filterBigBar" name="filterBigBar" bind:checked={hasNoBigBar} disabled={isPercentage} on:change={removeBigBar}>
                    <label for="filterBigBar">Verwijder provincie met de meeste parkeerplaatsen</label>
                </li>
            </ul>
</section>
```
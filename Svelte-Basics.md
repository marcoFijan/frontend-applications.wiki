## Cheatsheet
Met svelte krijgen de html pagina's de volgende bestandstype: _index.svelte_

|Code|Betekenis|
|----|---------|
|.svelte|Bestandstype waar mee gewerkt wordt|
|{ ... }|Handlebar om variablen of stukjes code op te halen van javascript|
|on:submit={_function_}|In de html-tag, voeg dit toe om een function uit te voeren wanneer er op de submit knop geklikt wordt|
|on:click={_function_}|In de html-tag, voeg dit toe om een function uit te voeren wanneer er op het element geklikt wordt|
|bind:value={_variableName_}|In de html-Input-tag, voeg dit toe om waarden te binden aan een variable om die data reactive op te halen en te gebuiken|
|$:|Zet dit voor een variable om die live te laten updaten wanneer de variable veranderd|
|#if|Voor als er alleen elementen aangemaakt mogen worden voor speciale gevallen|
|#each|Voor als er elementen aangemaakt moeten worden voor de complete array|
|#await|Voor als de elementen alleen aangemaakt worden als de promise klaar is met pending|
|@html|Voor als je html markup wilt gebruiken zoals < strong >|
|import _ComponentName_ from _ComponentLocatoin_|Importeer je Component.svelte naar je algemene app.svelte|
|export let name|Exporteer een variable die je vervolgens specifiek kunt ophalen, of kan definieëren in de .svelte waar je dit importeert|
|<slot />|data van app.svelte inladen in de component|

## Events
Om een event toe te voegen gebruik je _on:_ Vervolgens geef je gelijk acher de _on:_ aan welke event je wilt toevoegen, bijvoorbeeld _click_.
Na dat je de event hebt aangegeven geef je een functie mee die uitgevoerd moet worden. Dit doe je zonder de ( ) haakjes achter de functie.
```javascript
<form on:submit={submitFunction}>
</form>
```

Het is ook mogelijk om zelf je event gelijk te beschrijven in plaats van een functie aan te roepen:
```javascript
<form on:submit={x = 5 / 3}>
</form>
```

### Event modifiers
Net zoals in elke eventlistener kun je ook event modifiers toevoegen zoals preventDefault. Dit geef je aan met de 'streep', |. 
```javascript
<form on:submit|preventDefault={submitFunction}>
```

### Lijst modeifiers
Lijst met mogelijke event modifiers:
* **preventDefault** Voorkom de standaard uitvoer functie. Handig bij submit knoppen
* **stopPropagation** Voorkom dat de event het volgende element bereikt. 
* **passive** Verbetered scroll performance op zowel touchscreen als scrollwheel eventen. Svelte voegt dit automatisch al toe waar dit veilig toegepast kan worden.
* **nonpassive** Zet de passive functie uit. Voorkomt dat svelte dit automatisch aanzet
* **capture** Oplossing voor als er 2 dezelfde events uitgevoerd worden. Zie [MDN](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Events#Event_bubbling_and_capture)
* **once** Verwijderd de event handler na dat deze 1 keer is uitgevoerd
* **self** Voert de event alleen uit als de event.target gelijk is aan het element zelf

Je kunt events stacken door ze achterelkaar te schrijven:
```javascript
on:click|once|capture={...}
```

## Binding
Het is mogelijk om waardes te 'binden' aan elementen met _bind:value_. Met _bind:value={searchTerm}_ kun je waarde meegeven aan een element die je ergens anders vandaan haalt. Bijvoorbeeld uit user input. 
```javascript
<script>
  export let required;
  let searchTerm = ""
</script>

<input bind:value={searchTerm} type="search" {required} />
```
de bind:value kan ook gesplaatst worden op:
* textarea
* select

### Integers
Met bind zet svelte de inputwaarde automatisch om naar een nummer als dit mogelijk is. Wanneer je dus een input gebruikt waar je mogelijk integers moet opvangen, kun je de value binden om dit eventueel om te zetten naar nummers:
```javascript
<input type=range value={a} min=0 max=10> // uses strings
// ############################################################
<input type=range bind:value={a} min=0 max=10> // uses integers
```

### Checkbox
Om checkbox te binden, gebruiken we niet de value maar checked. 
```javascript
<input type=checkbox bind:checked={yes}>
```
De variable 'yes' kun je dan gebruiken met een if/else-statement om andere dingen te laten. 'yes' Gebruikt een boolean om de checked waarde door te geven.

### Group
Bindings kunnen ook toegepast worden op groups. Zo kun je een verzamelijk aan checkboxes of radiobuttons ook binden om daar, op basis van user input, verschillende functies op los te laten
```javascript
<label>
  <input type=checkbox bind:group={flavours} value="Cookies and cream">
  Cookies and cream
</label>

<label>
  <input type=checkbox bind:group={flavours} value="Mint choc chip">
  Mint choc chip
</label>

<label>
  <input type=checkbox bind:group={flavours} value="Raspberry ripple">
  Raspberry ripple
</label>
```

### Media
Zelfs <audio> en <video> hebben verschillende eigenschappen die gebind kunnen worden. Die bindings kun je dan weergeven in een video. Zo kun je een volledig custom videoplayer maken. 

#### Eigenschappen die gebind kunnen worden

**Read-only**
* _duration_
* _duration_
* _duration_

**Read-and-Write**


## Reactivity
Met svelte kun je makkelijk interactiviteit toevoegen aan je elementen. Svelte heeft daar zijn eigen declaratie voor: _$:_.

Variablen die zelf 'los staan' en geen verder geen berekeningen uitvoeren worden zelf door svelte reactive aangepast. Stel je hebt een variable _let age = 32_ En die wil je met een knop optellen. Dit kan makkelijk met een event:
```javascript
<script>
  let age = 32
  function handleClick() {
    age++
  }
</script>
<h1>{age}</h1> // <<< Dit wordt nu zonder problemen live geupdate met de button hieronder
<button on:click={handleClick}>Voeg nummer toe </button>
```

Maar wanneer je een berekening plaatst, zoals dit
```javascript
  let age = 32 * 2
```
Wordt de header niet meer live geupdate met de waarde van age. Om dit op te lossen, gebruiken we $:
```javascript 
  $: age = 32 * 2
```
Nu wordt de header wel weer live geupdate met de waarde van age. 

$: is te gebruiken voor bijna alles. Als iets live geupdate moet worden, probeer eerst dit om te zien of dat werkt. 

## Array's
Om door een array te loopen en daar bijvoorbeeld een lijst van te weergeven op je svelte, gebruik je de #each.
```HTML
<ul>
  {#each data as element}
    <li>
       <a href={element.url}>{element.title}</a>
    </li>
  {/each}
</ul>
```

Als er specifieke data nodig is, gebruik je #if. 
```javascript 
{#if x > 10}
  <p>{x} is greater than 10</p>
{:else}
  {#if 5 > x}
    <p>{x} is less than 5</p>
  {:else}
    <p>{x} is between 5 and 10</p>
  {/if}
{/if}
```

Denk eraan dat je de if statement ook altijd moet afsluiten met {/if} alsof het een html tag is.

## Promises
Voor promisses heeft svelte ook een functie, namelijk #await. Hier geef je in de #await de async function mee, en daarna vang je met :then en :catch de data op. 
```javascript
{#await promise}
  <p>...waiting</p>
{:then number}
  <p>The number is {number}</p>
{:catch error}
  <p style="color: red">{error.message}</p>
{/await}
```
Denk ook hier weer aan het afsluiten van de await met {/await}.

## Components
Met svelte kun je je website makkelijk opdelen in losse stukjes 'components'. En zo'n component kun je bijvoorbeeld de header, footer of een algemeen content stukje inladen. Je kunt een component inladen door het volgende bovenaan je app.svelte te plaatsen:
```javascript
<script>
  import Comp from "./components/Comp.svelte";
</script>
```
Daarnaast is het ook mogelijk om per component andere javascript en styling in te laden. Dit kun je doen door op die component een aparte <script> en <style> tag te maken boven je markdown (je inhoud van de component). 
```javascript
<script>
 // your script goes here
</script>

<style>
 // your styles go here
</style>

 // markup goes here
<h1>Hello component</h1>
```
Het is misschien ook mogelijk om in plaats van je styling en script in tags te schrijven, ook css en js bestanden in te laden.

### Import
Om je losse component te gebruiken in je app.svelte, gebruik je _import_. Door import te gebruiken kun je markup van je component gebruiken. 
**Component: Content.svelte**
```javascript
//Content.svelte
<script>
  let name = 'Marco'
</script>

<p>Hello and welcome! My name is {name}</p>
```

**App.svelte**
```javascript
import Content from ./components/Content.svelte

<h1>My svelte app</h1>
<Conent />
```
Dit zorgt ervoor dat de 'content' van Content.svelte wordt opgehaald en gevisualiseerd wordt onder de h1 in App.svelte

### Export
Het is ook mogelijk om _props_ properties te exporteren. Dit doe je met _export_. 
**Component: Content.svelte**
```javascript
//Content.svelte
<script>
  let name = 'Marco';
  export let age; // export new variable age
</script>

<p>Hello and welcome! My name is {name}</p>
<p>My age is {age}</p> // use the new variable age
```

Dit geeft undefined terug want nergens wordt age gedefinieerd. Om age een waarde mee te geven, kun je dit doen bij het callen van de component:

**App.svelte**
```javascript
import Content from ./components/Content.svelte

<h1>My svelte app</h1>
<Conent age="324"/>
```
Nu geeft de paragraaf aan dat de age gelijk is aan 324. 

Er kan ook een default waarde meegegeven worden. Dit doe je in de component zelf bij de export
```javascript
  export let age = 1; // export new variable age
```

### Slot
Wanneer je slot aangeeft in je component, kun je in je app.svelte de data aangeven voor die slot.
**Slot.svelte**
```javascript
<h2>data equals:</h2>
<slot/>
```

**App.svelte**
```javascript
<script>
  import Slot from ./components/Slot.svelte
</script>

<h1>Content of Slot.svelte is:</h1>
<Slot>
  Hello Wooooooorld!
</Slot>
```

Dit geeft het volgende terug:
> # Content of Slot.svelte is:
> ## data equals
> Hello Woooooooorld!



## Bronnen
* [Svelte beginners guide in 2020 by Program with Erik](https://www.youtube.com/watch?v=FKP-hllHA74)
* [Svelte development tutorial](https://svelte.dev/tutorial/)

## Starting up
Ik begon met opzetten van de svelte app door een svelte starter te laden. Op tip van Didier kon ik de volgende command uitvoeren:
```
npx svite create -sg -t svelte-preprocess-auto --force
``` 

Dit creëert een map genaamd svelte-preprocess-auto die een kant en klare svelte starter meegeeft met verschillende componenten, een index.html en main.js die de app doorleiden naar die componenten en een public folder waar je je bestanden kwijt kunt die je app online nodig heeft. 
Daarnaast creëert het ook een geüpdatede package.json met alle packages die je nodig hebt om svelte probleemloos te runnen.

## Atomic design
Ik zag bij Didier dat hij gebruik maakt van atomic design. Ook in een college kwam dit een keer aan bod. Dit leek mij ook een interessante manier om structuur aan te brengen. Ik wilde dit dus ook gaan toepassen in mijn app. 
Eerst deed ik wat onderzoek over hoe atomic design precies in elkaar zit, en vervolgens ging ik aan de slag. 

Ik begon met het maken van een naviagatiebar met atomic design. Ik maakte eerst verschillende atoms aan:
[![afbeelding.png](https://i.postimg.cc/yxtZvmxV/afbeelding.png)](https://postimg.cc/K37jYgtV)
Hier maakte ik simpele html-tags en gaf ik gelijk styling mee:
```javascript
<script>
    export let content = 'Header 1';
</script>

<style>
    p{
        color: #2A292F;
        font-size: 1em;
    }
</style>

<p>{content}</p>
```

Vervolgens import ik die atoms in een molecuul genaamd NavigationBar.svelte:
```javascript
<script type="text/javascript">
  import Nav from '/src/components/atoms/Nav.svelte';
  import NavList from '/src/components/atoms/NavList.svelte';
  import NavListItem from '/src/components/atoms/NavListItem.svelte';
    // export let name = 'unknown';
</script>

<Nav>
    <NavList>
        <NavListItem url='tweakers.net' content='tweakers'/>
    </NavList>
</Nav>
```

Vervolgens riep ik de NavigationBar.svelte in mijn App.svelte om dit component te weergeven. 
```javascript
<script type="text/javascript">
  import Nested from './Nested.svelte';
  import H1 from '/src/components/atoms/Header1.svelte';
  import H2 from '/src/components/atoms/Header2.svelte';
  import H3 from '/src/components/atoms/Header3.svelte';
  import H4 from '/src/components/atoms/Header4.svelte';
  import P from '/src/components/atoms/Paragraph.svelte';
  import NavBar from '/src/components/molecules/NavigationBar.svelte';
  // import Nav from '/src/components/atoms/Nav.svelte';
  // import NavList from '/src/components/atoms/NavList.svelte';
  // import NavListItem from '/src/components/atoms/NavListItem.svelte';
  // export let name = 'unknown';
</script>

<H1 content='test'/>
<P content='Welkom op mijn svelte template'/>
<H2 content='hoi'/>
<P content='Ik ben nog veel aan het spelen'/>
<H3 content='ding'/>
<P content='Maar langzaam maar zeker begin ik het te'/>
<H4 content='Begrijpen'/>
<NavBar/>
```

En dit werkte prima. Vervolgens ben ik steeds componenten aan gaan maken zoals headers en paragraphs in een article component zetten en header, content en footer components voor organismes. 
### Atoms
[![afbeelding.png](https://i.postimg.cc/63L4x8cX/afbeelding.png)](https://postimg.cc/DJ0wqyRj)

### Molecules
[![afbeelding.png](https://i.postimg.cc/tgnFwR8q/afbeelding.png)](https://postimg.cc/bG8G2PzW)

### Organisme
[![afbeelding.png](https://i.postimg.cc/tgB8SkQQ/afbeelding.png)](https://postimg.cc/DWbCmqwB)

### Template
[![afbeelding.png](https://i.postimg.cc/zG0d8fdT/afbeelding.png)](https://postimg.cc/G4TPjbnp)
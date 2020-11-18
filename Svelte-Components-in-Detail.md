## Kleine componenten
Components kunnen gemaakt worden voor de kleinste dingen en elementen. Zo kan er een algemene component aangemaakt worden voor buttons. Je maakt dan een component waar je de styling en markup zet van je button en die noem je dan bijvoorbeeld Button.svelte. 
```javascript
<style>
button {
	height: 4rem;
	width: 8rem;
	background-color: #aaa;
}
</style>

<button>Click me</button>
```

Vervolgens kun je die button importeren met import in de App.svelte
```javascript
<script>
	import CustomButton from './CustomButton.svelte';

	function handleClick() {
		alert('clicked');
	}
</script>

<CustomButton on:click={handleClick}/>
```

### Events
Om een handler toe te voegen aan de CustomButton zoals hierboven, moet er ook een event toegevoegd worden aan de oorspronkelijke button in Button.svelte:
```javascript
<button on:click>
  Click me
</button>
```

Dit is ook mogelijk voor andere elementen als headers, paragrafen, footers, headers, navigatie etc.

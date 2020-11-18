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
* _buffered_
* _seekable_
* _played_
* _seeking_
* _ended_

**Read-and-Write**
* _currentTime_
* _playbackRate_
* _paused_
* _volume_
* _muted_
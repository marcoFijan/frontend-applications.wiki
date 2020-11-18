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

### onDestroy

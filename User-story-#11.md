## User-story #11: [Als ouder wil ik bij het openen van Mijn Vini Mini persoonlijk advies behorende bij de betreffende dag kunnen lezen, zodat de kans op een allergische reactie bij mijn kind kleiner wordt](https://github.com/fdnd-agency/vini-mini/issues/11)

## Development Life Cycle:

### Analyseren:

User-Story#11 had ik al aan gewerkt bij de cliënt. Door deze sprint leerde ik door het maken van de living-styleguide veel over de huisstijl van een website. Na het maken van de living-styleguide heb ik besloten om user-story #11 opnieuw te maken maar dan met zoveel mogelijk rekening te houden met de huisstijl. Lees verder over hoe ik dit heb uitgewerkt.

### Schetsen:

Ik wilde bij het schetsen de huisstijl gebruiken van Vini Mini, maar ik was ook al best wel tevreden over wat ik bij de cliënt had gemaakt dus heb dit samen gecombineerd. Dit volgende heb ik toen geschetst voor mobiel en desktop:

![schets#11](https://user-images.githubusercontent.com/101579892/204091152-3a3e5b16-a9cb-4a6b-af75-9298dfb9edb0.jpg)
![schets2#11](https://user-images.githubusercontent.com/101579892/204091180-935e6c8e-a22a-432b-bd68-4ea604880ac8.jpg)

### Bouwen:

Bij het bouwen was ik per ongeluk eerst begonnen met het maken van de desktop versie. Toen ben ik daarmee gestopt en begon met de mobiele versie vanwege mobile first. Ik wilde goed gaan oefenen met flexbox dus heb dit toen ook gebruikt voor de navigatie. Ook heb ik gelijk geoefend met custom properties in de :root te zetten, vond dit heel handig om met de kleuren te doen:

```CSS
:root{
    --lichtblauw:#72AFA6;
    --donkerblauw:#152a42;
    --geel:#F4EB34;
}
```
Nadat ik klaar was met mobile first ging ik verder met het maken van de desktop versie. Dit deed ik door een mediaquerie toe te voegen:

```CSS
@media screen and (min-width: 975px){
}
```

Ik wilde graag dat de elementen die bij mobile first onder elkaar stonden, bij de desktop versie naast elkaar kwamen te staan.
Ik kon het welkomstbericht naast het notificatieblok zetten door ze eerst allebei een width te geven van 50%. Daarna gaf ik de container waar ik ze allebei in had gezet display:flex; hierdoor kwamen ze naast elkaar:

```CSS
/* welkomstbericht */
#desktopwelkom{
    display:flex;
    margin-top: 180px;
}
.welkomstbericht{
    position:relative;
    margin-top: 0px;
    margin-left: 30px;
    width:50%;
}

/* notificatieblok */

.notificatie{
    width: 50%;
    height: 200px;
    border-radius:27.5px;
    margin-top: 0px;
    margin-bottom:60px;
    background-color: var(--geel);
    display:flex;
    flex-direction:column;
    row-gap: 35px
```

Om de andere onderdelen zoals de knoppen ook onder elkaar te krijgen heb ik ook flexbox gebruikt.
Om de huisstijl toe te passen heb ik gebruik gemaakt van de living-styleguide die we hadden gemaakt, en ik heb ook veel op de website van Vini Mini gekeken.

Ik heb een `a` element uit de `ul` parent gehaald en een `button` toegevoegd. Ik heb geleerd dat je een button kan linken aan een andere pagina met de volgende code:
```HTML
<button onclick="window.location.href='agenda.html';">
```

Wat ik nog wilde maken was dat de knoppen/buttons mooi van kleur veranderd bij een hover. Ik heb dit uiteindelijk gemaakt door transition-duration te gebruiken en daar een waarde aan te geven in ms omdat dat beter samenwerkt dan s straks met javascript ook. bekijk de code hieronder:

```css
button{
    border: 1px solid #72afa6;
    background-color: white;
    display:flex;
    justify-content:center;
    font-weight: 700;
    border-radius: 27.5px;
    color:var(--lichtblauw);
    letter-spacing: 2px;
    font-size: 12px;
    line-height: 22px;
    padding: 15px 30px;
    margin:auto;
    transition-duration: 300ms;
}
```

### Integreren:

Eerst wist ik niet dat ik deze opdracht in de repository kon maken dus had eerst gewerkt in de repository r20222/ViniMini#11. Later heb ik al die code upgeload naar deze repository en ook via pages online gezet. 

### Testen:

Ik heb steeds na elke verandering getest of het resultaat was wat ik wilde. Ik heb nu een hele handige browser waardoor ik meerdere scherformaten tegelijk kan testen. Nadat ik tevreden was met het uiterlijk ben ik begonnen met het doen van een lighthouse test. Hier was de score eerst best laag omdat ik nog verschillende alt attributen was vergeten toe te voegen en omdat ik een a element in een ul had gezet. Ook is het contrast van de kleuren van Vini Mini niet accessible genoeg. Na het toevoegen van de `alt` attributen en het weghalen van de `<a>` binnen de `<ul>` en het te vervangen met `<button>` is mijn lighthouse score 95%! 👍 

![image](https://user-images.githubusercontent.com/101579892/204262000-3eb895a2-986c-47c1-85a4-d5e34b76383b.png)

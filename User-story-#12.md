## User-story #12:[Als ouder wil ik in een agenda overzicht krijgen, zodat ik weet op welke dag ik een supplement voor een allergie moet geven](https://github.com/fdnd-agency/vini-mini/issues/12)

### Analyseren
### Schetsen
### Bouwen
Ik heb dit youtube filmpje gekeken om een idee te krijgen van hoe ik een kalender kon maken met alleen HTML en CSS: [Kalender HTML/CSS](https://www.youtube.com/watch?v=IxBrniRhShE).

Ik kwam hier de volgende elementen tegen `<table><tr><th><td>`. Hierdoor leerde ik een soort tabel maken. Ik heb de kalender gecentreert door middel van flexbox. Ik wil de data getallen links bovenin zetten, maar met flexbox lukte mij dit helaas niet. Dus ik heb opgezocht hoe je de tekst verticaal kan aanpassen zonder flexbox. Dit lukte door de volgende code te gebruiken:

```CSS
td{
    vertical-align: text-top;
}
```

### Integreren
### Testen
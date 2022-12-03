## User-story #12:[Als ouder wil ik in een agenda overzicht krijgen, zodat ik weet op welke dag ik een supplement voor een allergie moet geven](https://github.com/fdnd-agency/vini-mini/issues/12)

### Analyseren

Bij het analyseren van deze user-story dacht ik aan het maken van een soort kalender. Mijn feedback van Vini Mini bij the-cliënt was dat ik dagboek en agenda moest samenvoegen. Daarom wil ik in de agenda/kalender een functie toevoegen waar je een soort dagboek kan bijhouden.

### Schetsen
Deze schetsen heb ik gemaakt:

Mobiele versie:
![IMG_20221127_180107 2574](https://user-images.githubusercontent.com/101579892/204149463-d112df50-df91-42f1-93e5-4d9cd9ad4f00.jpg)

Desktop versie:
![IMG_20221127_180047 2576](https://user-images.githubusercontent.com/101579892/204149494-caf32f67-95ac-48ec-bce8-667261ff130a.jpg)

### Bouwen
Ik heb dit youtube filmpje gekeken om een idee te krijgen van hoe ik een kalender kon maken met alleen HTML en CSS: [Kalender HTML/CSS](https://www.youtube.com/watch?v=IxBrniRhShE).

Ik kwam hier de volgende elementen tegen `<table><tr><th><td>`. Hierdoor leerde ik een soort tabel maken. Ik heb de kalender gecentreert door middel van flexbox. Ik wil de data getallen links bovenin zetten, maar met flexbox lukte mij dit helaas niet. Dus ik heb opgezocht hoe je de tekst verticaal kan aanpassen zonder flexbox. Dit lukte door de volgende code te gebruiken:

```CSS
td{
    vertical-align: text-top;
}
```

Ik heb bij het bouwen van de kalender voor het eerst in mijn leven viewport width gebruikt. Hierdoor is mijn kalender heel mooi responsive geworden. Bekijk de code hieronder:

```CSS
th{
        font-size: 36px;
        color:var(--donkerblauw);
        min-width: 12vw;  
    }
```

### Integreren

Ik heb agenda gelinkt aan de index. Dus je kan via de index doorklikken naar agenda. Als je op het Vini Mini logo drukt ga je weer terug naar de index.

### Testen

Ik heb steeds getest voordat ik iets online zette. Alleen had ik toen nog niet getest op de accessibility. Na de user-story#11 getest te hebben met lighthouse, en de verschillende punten te hebben verbeterd, heb ik ook op user-story#12 een lighthouse test gedaan:
![image](https://user-images.githubusercontent.com/101579892/204264272-9cef3781-a520-4592-9f2b-ae7519e3121c.png)

Nu ga ik verder met handmatige tests:

Met het tabben kan ik niet de individuele dagen in de kalender tabben. Dit zou wel moeten kunnen. Dit ga ik maken zodra je de dagen ook echt kan aandrukken. En onderin de website zijn de linkjes nog niet tabbaar omdat ik die nog niet gelinkt heb.

 
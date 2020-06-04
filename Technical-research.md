# Linters
Een linter is een tool die je  code analyseert en onder andere programmeerfouten en stilistische fouten markeert. Op deze manier kan je de codekwaliteit verbeteren. Linters kunnen potentiële bugs detecteren, maar ook code die bijvoorbeeld moeilijk te onderhouden is.
Ook is het fijn als je werk met een team. Doordat er bepaalde ‘rules’ zijn ingesteld, wordt de code op dezelfde manier geschreven. Op deze manier lijkt het net alsof de code door 1 persoon is geschreven en is de code een stuk beter leesbaar.

Een linter analyseert, dus de code en laat een lijst zien met mogelijke verbeterpunten. Hieronder zie je een voorbeeld:

```
function sayHello(name){
    alert("Hello " + name);
}

name = "Douglas Crockford";
sayHello(name)
```

Lijst met verbeterpunten:
1) Expected one space between ')' and '{'.
```function sayHello(name){```
2) Expected 'use strict' before 'alert'.
```alert("Hello " + name);```
3) Undeclared 'name'.
```name = "Douglas Crockford";```
4) Undeclared 'name'.
```sayHello(name)```
5) Expected ';' and instead saw '(end)'.
```sayHello(name)```


## Ik heb gekeken naar 2 soorten linters: JSlint en ESlint

### JSlint
JSlint is gemaakt in 2002 door Douglas Crockford. Hierdoor wordt het door veel Javascript-programmeurs als een soort van Javascript-god beschouwd. JS lint is gemaakt aan de hand van de ‘goede delen van Javascript’. Hiermee wordt bedoeld dat het door veel programmeurs de beste manier is om te zorgen dat de hoogste standaarden in javascript worden toegepast.
Een ander voordeel van JSLint is dat het voorgeconfigureerd is en je het dus gelijk kan gebruiken.
Dit is ook weer een groot nadeel. De regels kunnen niet worden gewijzigd of worden uitgeschakeld. Hierdoor blijven er altijd waarschuwingen staan terwijl je code misschien wel voldoet aan de huidige standaarden.


### ESlint
De grootste reden dan programmeurs voor ESlint kiezen omdat het heel erg configureerbaar is. Dit houd in dat je zelf de regels kan aanpassen. Ook kan je zelf regels toevoegen.
ESlint heeft ook een goede ondersteuning voor ES6 en je kan regels toepassen voor Node. Al deze voordelen hebben mij ervan overtuigd dat ESlint voor mij een betere Linter is den ESlint. Met de onderstaande code kan je gemakkelijk alle aanbevolen rules toevoegen.

``` "extends": "eslint:recommended" ```

### .eslintignore
Sommige bestanden wil je niet laten analyseren door je ESlint. Deze bestanden kan je in het bestand .eslintignore zetten en worden dan genegeerd. Mijn mapje met node_modules is daar een goed voorbeeld van. Het is niet handig als deze geanalyseerd wordt door ESlint, omdat je daar geen eigen code hoeft te schrijven en er anders misschien bugs door kunnen ontstaan.

### Bronnen linters
* A Comparison of JavaScript Linting Tools — SitePoint. (2015, 15 maart). Geraadpleegd op 28 mei 2020, van https://www.sitepoint.com/comparison-javascript-linting-tools/
* Getting Started with ESLint. (z.d.). Geraadpleegd op 28 mei 2020, van https://eslint.org/docs/user-guide/getting-started
* JSlint  vs ESlint. (z.d.). Geraadpleegd op 28 mei 2020, van https://www.slant.co/versus/8626/8628/~jslint_vs_eslint
* What is a linter and why your team should use it? (2020, 6 april). Geraadpleegd op 28 mei 2020, van https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it

# Editors
Ik heb eigenlijk een hele tijd brackets gebruikt en wilde nu overstappen op een andere editor. Van veel studiegenoten hoorde ik goede dingen over Atom en VS-code. Deze 2 editors ben ik ook even gaan onderzoek om zo een juiste keuze voor mijzelf te maken.
Beide editors hebben een Git-integratie, wat natuurlijk erg handig is voor dit project aangezien we alles via GitHub doen. Atom heeft hierbij wel wat meer functies dan VSCode.

### VSCode
Het grootste voordeel van VSCode een veel ingebouwde basisfunctionaliteiten. Verder kan je altijd zelf de extensions installeren die jij fijn vindt werken. Ook heeft VSCode een geïntegreerde editor, wat erg handig is aangezien we die veel gebruiken tijdens dit project.

### Atom 
Atom heeft niet veel standaard functionaliteiten, maar in plaats daarvan kan je het zelf instellen zoals jij wil door het installeren van extensions. Zo heeft atom geen geïntegreerde terminal,  maar hier kan je dan ook weer een extension voor installeren. Het nadeel hiervan is wel dat Atom steeds langzamer wordt naarmate je meer extensions installeert. Een voordeel van Atom is dat Atom een volledige Git- en Github ondersteuning heeft van GitHub zelf.

### Mijn keuze
Al met al kies ik toch voor VSCode vanwege de vele basisfunctionaliteiten die het heeft. Aangezien ik nog niet heel veel verstand heb van extensions is dit erg fijn. Zelf wil ik dan nog onderzoek doen naar wat voor extensions nog handig zijn om te installeren

### Bronnen editors
* A hackable text editor for the 21st Century. (z.d.). Geraadpleegd op 15 mei 2020, van https://atom.io/
* P, S. (2019, 1 juli). VS Code or Atom? Geraadpleegd op 15 mei 2020, van https://medium.com/@p.sunny2831/vs-code-or-atom-f5dcb28fff08
* Visual Studio Code - Code Editing. Redefined. (z.d.). Geraadpleegd op 15 mei 2020, van https://code.visualstudio.com/
* Visual Studio Code vs. Atom: Which Text Editor Is Right for You? (z.d.). Geraadpleegd op 15 mei 2020, van https://www.makeuseof.com/tag/visual-studio-code-vs-atom/#:%7E:text=Visual%20Studio%20Code%20vs.,and%20other%20Electron%2Dbased%20apps.&text=Visual%20Studio%20Code%20fares%20better,Vim%20or%20even%20Sublime%20Text.

# Extension
Ik heb onderzoek gedaan naar handige extensions voor VSCode en heb de volgende extensions geïnstalleerd:
* **Emmet** - Met Emmet kan je gemakkelijk een html pagina opzetten. Er zitten veel handige functionaliteiten bij waarbij je sneller en makkelijker code kan schrijven. 
* **Material theme** - Met Material theme kan je verschillende kleuren thema's kiezen. Zelf heb ik gekozen voor ocean high contrast.
* **Material icon theme** - Material icon theme zorgt ervoor dat er icoontjes voor de bestanden komen te staan. Op deze manier zie in één oog opslag in welke soort bestanden je aan het werk bent.
* **CSS peek** - CSS peek is erg handig als je een lange stylesheet hebt. Wanneer je in een html document op een class klikt, zie je welke styling het heeft. Ook kan je vanaf hier doorlinken naar de plek in het stylesheet om het aan te passen.
* **Auto rename Tag** - Met Auto rename Tag kan je gemakkelijk html tags aanpassen. Wanneer je de begin-tag aanpast, wordt namelijk automatisch de sluitingstag aangepast. Dit is vooral handig als je grote blokken code hebt.
* **Bracket pair colorizer 2** - Hiermee krijgen je brackets, haakjes etc. ook een kleur waardoor je ze makkelijker kan onderscheiden. De kleuren kan ze zelf instellen.

### Bronnen Extensions
* codeSTACKr. (2019). Top 10 Best VS Code Extensions (2020) [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=c5GAS_PMXDs
* Emmet — the essential toolkit for web-developers. (z.d.). Geraadpleegd op 17 mei 2020, van https://emmet.io/
* Material Icons. (z.d.). Geraadpleegd op 17 mei 2020, van https://material.io/resources/icons/?style=baseline
* Onmisbare Visual Studio Code Plugins. (z.d.). Geraadpleegd op 17 mei 2020, van https://www.wieni.be/handboek/proces/frontend-development/onmisbare-visual-studio-code-plugins

# Template engines
Een template engine maakt het mogelijk om statische template files te gebruiken in jouw applicatie.
Doormiddel van template engines is het mogelijk om 1 template aan te maken die je kan gebruiken voor meerdere pagina's. Zo hoef je bijvoorbeeld voor de detailpagina van een profiel maar 1 template aan te maken en kan je hiermee verschillende data op verschillende pagina's weergeven.
Ik heb onderzoek gedaan naar de 2 bekendste template engines voor node.js en dat waren EJS en Handlebars. Ook heb ik ze beide uitgeprobeerd. Beide template engines werken een beetje op dezelfde manier. Vooral de notatie is anders Zelf vond ik EJS fijner werken. Ook vond ik het fijn dat alle voorbeelden in de les met EJS werden gedaan. Op deze manier kon ik de code beter volgen.

### EJS
Met EJS kan je de code ophalen die je vanaf je server hebt meegegeven. In de onderstaande code is weergegeven hoe ik de naam ophaal. In EJS wordt dit gedaan met <%  %>
``` <h1>Mijn naam is<%= data.naam %></h1> ```

### Handlebars 
Met handlebars doe je precies hetzelfde alleen is de notatie anders. In de onderstaande code is weergegeven hoe ik de naam ophaal. In Handlebars wordt dit gedaan met {{   }}
``` <h1>Mijn naam is {{ naam }}</h1> ```

### Mijn keuze
Omdat EJS meer weg heeft van javascript, vind ik dit makkelijker te begrijpen. Handlebars was ook wel interessant en het lijkt me daarom leuk om mij daar later nog wat meer in te verdiepen.

### Bronnen template engines
* EJS. (z.d.). Geraadpleegd op 17 mei 2020, van https://ejs.co/#about
* EJS & 10 Node.js Template Engines every developer must Try. (2020, 3 maart). Geraadpleegd op 19 mei 2020, van https://shieldfy.io/blog/template-engines-nodejs-developers/
* EJS vs Handlebars.js | 2020 Comparison. (z.d.). Geraadpleegd op 17 mei 2020, van https://stackshare.io/stackups/ejs-vs-handlebars
* Handlebars. (z.d.). Geraadpleegd op 17 mei 2020, van https://handlebarsjs.com/

# Packages
Voor mijn feature gebruik ik de volgende packages:
* ** nodemon** - Nodemon zorgt ervoor dat mijn server opnieuw opgestart wordt wanneer ik een bestand heb aangepast. Deze package heb ik gekozen omdat dit een erg handige functie hebt als je vele aanpassingen moet doen aan je project. Zo hoef je niet telkens de server handmatig op te starten.
* ** ejs** - EJS is een template engine. Deze gebruik ik om statische template files toe te passen in mijn applicatie. Waarom ik voor EJS als template engine heb gekozen heb ik al eerder beschreven.
* ** express** - Express gebruik ik om mijn server op te draaien. 
* ** body-parser** - Body-parser gebruik ik om informatie op te halen uit het formulier. Ik heb hiermee leren werken tijdens de input opdracht van backend
* ** mongodb** - Mongodb heb ik nodig om verbinding te kunnen maken met mijn database. Ook gebruik ik het om data toe te voegen, aan te passen en te verwijderen.
* ** array-find** - Array-find spreekt voor zichzelf. Het vind array elementen. Deze package gebruik ik om arrays op te halen uit mijn database.
* ** multer** - Multer gebruik ik om een profielfoto te kunnen uploaden voor op je profiel. Multer is hiervoor de meest bekende package.
* ** dotenv** - Dotenv heb ik nodig om belangrijke informatie, die ik heb opgeslagen in een .env bestand, op te halen. Dit gebruik ik voor de naam van mijn database en mijn URI.




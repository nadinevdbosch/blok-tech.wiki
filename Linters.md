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



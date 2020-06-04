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


Hoisting is het javascript-meganisme dat ervoor zorgt dat functieverklaringen en variabelen naar boven worden verplaatst voordat de code wordt uitgevoerd.

## Het verschil tussen undefined en ReferenceError
* Wanneer je in javascript bijvoorbeeld ```console.log(typeof car)``` wilt uitvoeren zonder dat er een variabele met de naam 'car' is gedefineerd, krijg je ```undefined``` terug in de console.
* Wanneer je in javascript bijvoorbeeld ```console.log(car)``` wilt uitvoeren en je dus toegang wilt tot de variabele zelf; krijg je ```ReferenceError: variable is not defined``` terug in de console.

# Hoisting variabelen
In de onderstaande afbeelding zie je de volgorde waarin variabele worden gedeclareerd en geïnitialiseerd.

![hoisting](https://github.com/nadinevdbosch/blok-tech/blob/master/images/hoisting.jpeg)

Je kan in javascript ook een variabele tegelijkertijd declareren als initialiseren. (zie onderstaande code)

```var hello = 'Hello my friend'```

Zoals ik al heb eerder heb genoemd worden alle variabelen- en functiedeclaraties naar de bovenkant van hun bereik 'gehesen'. De variabele declaraties worden ook al verwerkt voordat een code wordt uitgevoerd om zo errors zoals undefined te voorkomen.

Wanneer je een waarde meegeeft aan een niet gedeclareerde variabele, wordt het automatisch een globale variabele.(zie het onderstaande voorbeeld)
```
function numbers {
    var a = 50; //lokale variabele
    b = 30; //globale variabele
}

console.log(a) // ReferenceError: a is not defined
console.log(b) // 30
```

Wel wordt het aangeraden om variabele altijd te declareren om zo verwarring te voorkomen.

Wanneer je de onderstaande code wilt uitvoeren krijg je undefined terug.
```
function hoist() {
  console.log(hello);
  var hello = 'Hello my friend'
}

hoist(); //undefined
```
Dit komt om dat de declaratie wel naar boven wordt verplaatst, maar de waarde wordt nog niet opgeslagen in de variabele. De code wordt eigenlijk in de onderstaande volgorde uitgevoerd:
```
function hoist() {
  var bericht;
  console.log(bericht);
  bericht = 'Hello my friend'
}

hoist();
```

Er is ook een strikte modus beschikbaar. Je kan dan ```'use strict'``` vermelden in je bestand of in je functie. Dan zou de code in de onderstaande volgorde worden uitgevoerd en krijg je dus een reference error.
```
function hoist() {
  console.log(bericht);
  var bericht = 'Hello my friend'
}

hoist(); // ReferenceError: bericht is not defined
```

Met de keywords let en const wordt eigenlijk altijd de strikte modus aangehouden. Je krijgt hier namelijk altijd een reference error terug als je een variabele niet bovenaan declareert.

# Hoisting functions
Je hebt 2 verschillende soorten functies:
1. Function declarations
2. Function expressions

Deze 2 gedragen zich beide anders.
Hieronder zie je een 'function declaration'. Je kan een functie aanroepen voordat hij is gedeclareerd.
```
hello(); // "Hello my friend"

function hello() {
  console.log('Hello my friend');
};
```

In de onderstaande code zie je een 'function expression'. Hierbij kan je geen functie aanroepen voordat hij is gedeclareerd.
```
hello(); // "Hello my friend"

var hello =function() {
  console.log('Hello my friend');
};
```

## Volgorde
Doormiddel van hoisting worden variabelen en functies dus naar boven gehesen. Het is nog wel belangrijk om te onthouden in welke volgorde dit gebeurd. Het is namelijk zo dat Functiedeclaraties over variabele declaraties worden gehesen, maar niet over variabele toewijzingen. Daarom is het gewoon heel belangrijk dat weet in welke volgorde je functies en variabelen moet zetten.

## bronnen
* Hoisting. (2019, 23 maart). Geraadpleegd op 8 juni 2020, van https://developer.mozilla.org/nl/docs/Glossary/Hoisting

* JavaScript | Hoisting. (2020, 8 januari). Geraadpleegd op 8 juni 2020, van https://www.geeksforgeeks.org/javascript-hoisting/

* Sandhu, S. (2020, 5 juni). What is Hoisting in JavaScript? - JavaScript In Plain English. Geraadpleegd op 8 juni 2020, van https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1

* Wakio, M. (2017, 17 januari). Understanding Hoisting in JavaScript. Geraadpleegd op 7 juni 2020, van https://scotch.io/tutorials/understanding-hoisting-in-javascript

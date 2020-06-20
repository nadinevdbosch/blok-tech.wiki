## 'This' keyword
Context is eigenlijk de waarde van het ‘this’ keyword. Het ‘this’ keyword verwijst naar het object dat een soort van de ‘eigenaar’ is van de code die wordt uitgevoerd of de functie waar naar wordt gekeken.

## Window object
Het window in de webbrowser is een globaal object. Wanneer je dus in de global context (dus buiten alle functies) console.log(this) uit zou voeren, krijg je het window object terug (zie onderstaande afbeelding).
Het this keyword kan dus verschillende waarden hebben. Het ligt er maar net aan waar het wordt gebruikt.

![global object](https://github.com/nadinevdbosch/blok-tech/blob/master/images/global-object.png)

## 'This' binnen een object
Wanneer je this gebruikt binnen een object, dan zal this verwijzen naar het gehele object. (zie onderstaande code)
```
const example = {
    functionOne() {
        return this 
    }
    functionTwo() {
        return 'hello'
    }
}
example.functionOne() 

// Geeft het hele object 'example' terug
```

## Classes
In javascript kunnen we ook gebruik maken van classes. Een class is een blok code die een object definieert met specifieke eigenschappen en/of functies voor dat object. In de onderstaande code zie je een voorbeeld van een class.

```
class car {
    constructor(brand, model, color) {
        this.brand = make;
        this.model = model;
        this.color = color;
    }

    getName() {
        return "onze " this.brand + " " + this.model + " is " this.color ;
    }
}

let car = new car("Nissan", "Qashqai", "White");
```

Hier verwijst het woordje this naar het specifieke exemplaar van de class 'car'


## Bronnen
* Engel, D. (2019, 11 juni). Scope vs. Context in JavaScript - Better Programming. Geraadpleegd op 7 juni 2020, van https://medium.com/better-programming/scope-vs-context-in-javascript-b31818f58558

* M. (2018, 13 juni). Javascript Classes — Under The Hood - tajawal. Geraadpleegd op 7 juni 2020, van https://medium.com/tech-tajawal/javascript-classes-under-the-hood-6b26d2667677

* Rascia, T. (2020, 30 maart). Understanding Variables, Scope, and Hoisting in JavaScript. Geraadpleegd op 2 juni 2020, van https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript

* Understanding Javascript ‘this’ keyword. (z.d.). Geraadpleegd op 7 juni 2020, van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786